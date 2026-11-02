How to add another agent CLI to Chatroom. You write one driver, then wire its id through a short list of files.

This page builds a driver for **Acme**, a made-up CLI. The driver and its tests below compile and pass against the real driver contract. Replace the method names with what your CLI really speaks. The Gemini CLI was added the same way, so `src/gemini-native.ts` and `tests/gemini-native.test.ts` are the full version of everything here.

## Check the CLI first

| The CLI needs | Why |
| --- | --- |
| A machine protocol over stdin and stdout | Chatroom never scrapes a terminal |
| Streaming output | The room shows replies as they arrive |
| A way to ask before it acts | Approval cards, Ask and Auto-edit |
| Sessions it can resume | Agents keep their own context, and a stopped process picks up where it left off |
| A way to use MCP servers | How agents reach [room tools](Room-tools) |

Pick the closest driver to start from:

| If the CLI speaks | Start from |
| --- | --- |
| Agent Client Protocol | `src/gemini-native.ts` or `src/copilot-native.ts` |
| Its own JSON-RPC | `src/codex-native.ts` |
| JSON lines with control messages | `src/claude-native.ts` |

## The driver contract

A driver implements `NativeDriver`, from `src/types.ts`:

```ts
export interface NativeDriver {
  readonly provider: NativeProviderId;
  turn(request: NativeTurnRequest): Promise<NativeTurnResult>;
  /** Spawns and initializes when needed; never starts inference. */
  capabilities(room: Room, agent: Agent): Promise<AgentCapabilities>;
  /** Ends processes or handles of a room (or one agent); stored session ids remain valid. */
  release(roomId: string, agentId?: string): Promise<void>;
  dispose(): Promise<void>;
}
```

A turn arrives as a request, and reports through a sink while it runs:

```ts
export interface NativeTurnRequest {
  room: Room; agent: Agent; kind: TurnKind;
  /** Room framing appended to the CLI's own system prompt for a new session. */
  framing: string;
  /** Rendered room messages this agent has not seen; may be ''. */
  context: string;
  /** Bounded room history, used when a stored session could not be resumed. */
  fullContext: () => string;
  /** Trigger plus turn note; may be ''. */
  ask: string;
  editor?: EditorSnapshot;
  flags: TurnFlags;
  /** Native slash command instead of a prompt (compact, review, skills…). */
  command?: { name: string; args: string };
  signal: AbortSignal;
  sink: TurnSink;
}

export interface TurnSink {
  text(full: string): void;
  thinking(full: string): void;
  /** Upserts by id. */
  activity(item: ActivityItem): void;
  approval(request: ApprovalRequest, signal: AbortSignal): Promise<ApprovalDecision>;
  session(patch: Partial<AgentSession>): void;
  capabilities(caps: AgentCapabilities): void;
  /** The CLI changed an option itself. Permission changes only apply as downgrades, except `exitPlan` (plan → ask after an approved plan). */
  options(patch: Partial<AgentOptions> & { exitPlan?: boolean }): void;
}

export interface NativeTurnResult {
  text: string; usage: Usage; status: 'complete' | 'interrupted';
  /** Interrupted turns: the CLI had already received the input, so its session holds it. */
  delivered?: boolean;
}
```

### Rules every driver follows

| Rule | Why |
| --- | --- |
| `capabilities` never starts inference | It runs for every agent's card, and must not spend tokens |
| `release` leaves stored session ids valid | Switching chats and idling stop processes, and the session must resume later |
| `sink.text` and `sink.thinking` get the whole text so far, not a chunk | The room replaces what it shows |
| Report a new session with `sink.session` | The room stores the id with the agent |
| An interrupted turn resolves with `status: 'interrupted'`; it doesn't throw | Stop isn't a failure |
| Set `delivered` when the CLI received the input before the stop | So the message isn't sent again |
| Failures throw `ProviderError` with the right code | The room decides from the code what to do next |
| Full access only when `allowFullAccess` is on | A saved agent or a repository can't turn it on |
| Use per-process flags and overrides, never edit the user's CLI files | Switches apply to one agent, and leave nothing behind |
| Spawn through `spawnJsonl`, never a shell | Arguments stay arguments |

### Error codes

| `ProviderError` code | What the room does |
| --- | --- |
| `usage-limit` | Marks the agent out of usage until `extra.resetsAt`, or for 15 minutes, and skips it |
| `missing` | Marks it **Not installed**, or **Update needed** if the message says "too old", and skips it |
| `signed-out` | Marks it **Signed out** and skips it |
| `model-unavailable` | Marks its model unavailable and skips it until you pick another |
| `session-lost`, `crashed`, `protocol`, `unsupported`, `failed` | Fails the turn and shows the message |

`extra.action` adds a button to the agent's card, such as `installGemini`. Keep the CLI's own words in the message: people need them to fix the problem.

## Step 1: Write the driver

```ts
// src/acme-native.ts
import { spawn } from 'node:child_process';
import { Agent, AgentCapabilities, DriverHost, DriverSettings, NativeDriver, NativeTurnRequest, NativeTurnResult, PermissionLevel, ProviderError, Room, Runtime, emptyUsage } from './types';
import { JsonlProcess, RpcConnection, RpcError, spawnJsonl } from './jsonl';
import { childEnv } from './process';
import { plainEditorText } from './editor-context';

const MISSING = 'The Acme CLI was not found. Install it to add Acme to the room: npm i -g acme-cli';
const SIGNED_OUT = 'Sign in to the Acme CLI: run "acme login" in a terminal, then try again.';
const LOST = 'Previous session could not be resumed · started a new one with recent room history';
const SESSION_MS = 60_000, PROMPT_MS = 12 * 3_600_000, STOP_MS = 5_000;

interface Turn { req: NativeTurnRequest; text: string }
interface Live {
  key: string; roomId: string; agentId: string; spawnKey: string; proc: JsonlProcess; rpc: RpcConnection; ready: Promise<void>;
  version?: string; sessionId?: string; turn?: Turn; idle?: NodeJS.Timeout; closed: boolean;
}
const keyOf = (roomId: string, agentId: string) => `${roomId}\u0000${agentId}`;
const message = (error: unknown) => error instanceof Error ? error.message : String(error);
/** Full access needs the user's setting, whatever a saved agent says. */
const effectivePermission = (agent: Agent, settings: DriverSettings): PermissionLevel =>
  agent.options?.permission === 'full' && !settings.allowFullAccess ? 'ask' : agent.options?.permission ?? 'ask';

/** Spawn arguments: what the agent's settings decide at start-up. */
export function acmeArgs(agent: Agent): string[] {
  return ['--json-rpc', ...(agent.options.extraDirs ?? []).flatMap(dir => ['--add-dir', dir])];
}
/** Turns what the CLI said into what the room should do about it, keeping the CLI's words. */
function providerError(error: unknown): ProviderError {
  if (error instanceof ProviderError) return error;
  const detail = message(error), code = error instanceof RpcError ? error.code : 0;
  if (code === 401) return new ProviderError(`${SIGNED_OUT} The CLI said: ${detail}`, 'signed-out');
  if (code === 429) return new ProviderError(`Acme usage limit reached: ${detail}`, 'usage-limit');
  if (code === 404 && /model/i.test(detail)) return new ProviderError(`Acme model not available: ${detail}`, 'model-unavailable');
  return new ProviderError(`Acme CLI: ${detail}`, 'failed');
}

/** The Acme CLI over JSON-RPC: one process and one session per (room, agent). */
export class AcmeDriver implements NativeDriver {
  readonly provider = 'acme';
  private readonly lives = new Map<string, Live>();
  constructor(private readonly host: DriverHost, private readonly spawnProcess: typeof spawn = spawn) {}

  async turn(req: NativeTurnRequest): Promise<NativeTurnResult> {
    const { room, agent, signal } = req;
    if (req.command && !agent.session?.id) return { text: `No session yet: nothing to ${req.command.name}.`, usage: emptyUsage(), status: 'complete' };
    if (signal.aborted) return { text: '', usage: emptyUsage(), status: 'interrupted' };
    let live: Live, opened: { fresh: boolean; lost: boolean };
    try {
      live = await this.live(room, agent);
      opened = await this.session(live, room, agent);
    } catch (error) { throw providerError(error); }
    if (live.sessionId !== agent.session?.id) req.sink.session({ id: live.sessionId!, provider: 'acme', startedAt: Date.now() });
    if (opened.lost) req.sink.activity({ id: 'resume', kind: 'info', title: LOST, status: 'done', at: Date.now() });
    // A new session gets the framing once; a lost one also gets the room's history, which the CLI no longer has.
    const prompt = req.command ? `/${req.command.name} ${req.command.args}`.trim()
      : [opened.fresh ? req.framing : '', opened.lost ? req.fullContext() : req.context, req.editor ? plainEditorText(req.editor) : '', req.ask || 'Continue.'].filter(Boolean).join('\n\n');
    try { return await this.prompt(live, req, prompt); }
    finally { this.arm(live); }
  }

  async capabilities(room: Room, agent: Agent): Promise<AgentCapabilities> {
    try {
      const live = await this.live(room, agent);
      this.arm(live);
      return this.caps(live.version ? { version: live.version } : {});
    } catch (error) {
      const failure = providerError(error);
      return this.caps({ status: failure.code === 'missing' || failure.code === 'signed-out' ? failure.code : 'error', detail: failure.message });
    }
  }

  async release(roomId: string, agentId?: string): Promise<void> {
    await Promise.all([...this.lives.values()].filter(l => l.roomId === roomId && (agentId === undefined || l.agentId === agentId)).map(l => this.close(l)));
  }

  async dispose(): Promise<void> {
    await Promise.all([...this.lives.values()].map(live => this.close(live)));
  }

  /** The agent's folder: its worktree while it is isolated, else the workspace. */
  private cwd(room: Room, agent: Agent): string { return this.host.cwdFor?.(room, agent) ?? this.host.cwd(); }

  /** Reuses the agent's process. A changed start-up option applies at the next turn; a running turn keeps its process. */
  private async live(room: Room, agent: Agent): Promise<Live> {
    const runtime = await this.host.runtime('acme');
    if (!runtime) throw new ProviderError(MISSING, 'missing');
    const key = keyOf(room.id, agent.id), cwd = this.cwd(room, agent), args = acmeArgs(agent), spawnKey = JSON.stringify([runtime.executable, args, cwd]);
    let live = this.lives.get(key);
    if (live && !live.closed && live.spawnKey !== spawnKey && !live.turn) { await this.close(live); live = undefined; }
    if (!live || live.closed) live = this.spawn(room.id, agent.id, key, spawnKey, runtime, args, cwd);
    clearTimeout(live.idle);
    try { await live.ready; } catch (error) { await this.close(live); throw error; }
    return live;
  }

  private spawn(roomId: string, agentId: string, key: string, spawnKey: string, runtime: Runtime, args: string[], cwd: string): Live {
    let live!: Live;
    const proc = spawnJsonl(runtime.executable, args, { cwd, env: childEnv(runtime.executable, 'acme'), spawnProcess: this.spawnProcess,
      onMessage: m => live?.rpc.receive(m),
      onExit: code => {
        live.closed = true; clearTimeout(live.idle);
        live.rpc.close(new Error(`The Acme CLI exited (code ${code}). ${proc.stderrTail.trim().slice(-1500)}`));
        if (this.lives.get(key) === live) this.lives.delete(key);
      } });
    const rpc = new RpcConnection(m => proc.send(m), { dialect: 'jsonrpc2',
      onNotification: (method, params) => { if (method === 'turn/update') this.update(live, params); },
      onRequest: async (method, params) => {
        if (method === 'permission/request') return this.permission(live, params);
        throw new RpcError(-32601, `Chatroom does not support ${method}.`);
      } });
    live = { key, roomId, agentId, spawnKey, proc, rpc, ready: Promise.resolve(), closed: false };
    live.ready = rpc.request('initialize', { client: 'chatroom', version: this.host.version }, SESSION_MS).then(result => { live.version = result?.version; });
    live.ready.catch(() => undefined);
    this.lives.set(key, live);
    return live;
  }

  /** Resumes the stored session, or starts a new one when there is none or the CLI no longer has it. */
  private async session(live: Live, room: Room, agent: Agent): Promise<{ fresh: boolean; lost: boolean }> {
    const stored = agent.session?.id;
    if (live.sessionId && live.sessionId === stored) return { fresh: false, lost: false };
    if (stored) {
      try { await live.rpc.request('session/resume', { sessionId: stored }, SESSION_MS); live.sessionId = stored; return { fresh: false, lost: false }; }
      catch (error) { if (error instanceof RpcError && error.code === 401) throw error; }
    }
    // Room tools reach the CLI as an MCP server on loopback, with a token only this agent has.
    const tools = await this.host.roomTools.httpEndpoint(agent.id);
    const result = await live.rpc.request('session/new', { cwd: this.cwd(room, agent), mcpServers: { chatroom: tools } }, SESSION_MS);
    live.sessionId = String(result?.sessionId);
    return { fresh: true, lost: !!stored };
  }

  private prompt(live: Live, req: NativeTurnRequest, prompt: string): Promise<NativeTurnResult> {
    const turn: Turn = { req, text: '' }, signal = req.signal;
    live.turn = turn;
    return new Promise((resolve, reject) => {
      let settled = false, killTimer: NodeJS.Timeout | undefined;
      const interrupted = (delivered: boolean): NativeTurnResult => ({ text: turn.text, usage: emptyUsage(), status: 'interrupted', delivered });
      const finish = (run: () => void) => {
        if (settled) return; settled = true; clearTimeout(killTimer);
        signal.removeEventListener('abort', abort);
        if (live.turn === turn) live.turn = undefined;
        run();
      };
      // Stop asks the CLI first, and kills it if it doesn't stop in time. The stored session stays valid either way.
      const abort = () => {
        live.rpc.notify('turn/cancel', { sessionId: live.sessionId });
        killTimer ??= setTimeout(() => finish(() => { void live.proc.kill(); resolve(interrupted(false)); }), STOP_MS);
      };
      signal.addEventListener('abort', abort, { once: true });
      live.rpc.request('turn/start', { sessionId: live.sessionId, prompt }, PROMPT_MS).then(
        // The CLI answered this turn, so its session holds the message.
        result => finish(() => resolve(result?.cancelled || signal.aborted ? interrupted(true)
          : { text: turn.text, usage: { ...emptyUsage(), input: Number(result?.inputTokens) || 0, output: Number(result?.outputTokens) || 0, requests: 1 }, status: 'complete' })),
        error => finish(() => signal.aborted ? resolve(interrupted(false)) : reject(providerError(error))));
      if (signal.aborted) abort();
    });
  }

  private update(live: Live, params: any): void {
    const turn = live.turn; if (!turn) return;
    if (params?.kind === 'text') { turn.text += String(params.text ?? ''); turn.req.sink.text(turn.text); }
    if (params?.kind === 'tool') turn.req.sink.activity({ id: String(params.id), kind: 'tool', title: String(params.title ?? 'Tool'), status: params.done ? 'done' : 'running', at: Date.now() });
  }

  /** The permission level decides first; everything else goes to the user as a card. */
  private async permission(live: Live, params: any): Promise<{ allow: boolean }> {
    const turn = live.turn, kind = String(params?.kind ?? 'other');
    if (!turn || turn.req.signal.aborted) return { allow: false };
    const level = effectivePermission(turn.req.agent, this.host.settings());
    if (level === 'full') return { allow: true };
    if (level === 'plan' && kind !== 'read') return { allow: false };
    // A real driver also checks that the path is inside the agent's folders: see insideRoots in src/copilot-native.ts.
    if (level === 'auto-edit' && (kind === 'read' || kind === 'edit')) return { allow: true };
    const decision = await turn.req.sink.approval({ kind: kind === 'read' || kind === 'edit' || kind === 'command' ? kind : 'other', tool: kind, title: String(params?.title ?? 'Acme wants to use a tool'), canAllowSession: false }, turn.req.signal);
    return { allow: decision.decision !== 'deny' && !turn.req.signal.aborted };
  }

  /** An idle process stops after the user's setting; its session resumes on the next turn. */
  private arm(live: Live): void {
    clearTimeout(live.idle);
    if (live.closed || live.turn) return;
    live.idle = setTimeout(() => void this.close(live), this.host.settings().idleSessionMs);
    live.idle.unref();
  }

  private async close(live: Live): Promise<void> {
    if (this.lives.get(live.key) === live) this.lives.delete(live.key);
    live.closed = true; clearTimeout(live.idle);
    live.rpc.close(new Error('The Acme CLI was closed.'));
    await live.proc.close();
  }

  private caps(extra: Partial<AgentCapabilities> = {}): AgentCapabilities {
    return { provider: 'acme', runtime: 'cli', status: 'ready', models: [], efforts: [], tools: [], skills: [], commands: [], mcpServers: [],
      supports: { thinking: false, summary: false, sandbox: false, webSearch: false, useMcp: false, useSkills: false, useProjectSettings: false, extraDirs: true,
        ultraSession: false, ultraTurn: false, thinkHard: false, fullAccess: true, customAgent: false },
      updatedAt: Date.now(), ...extra };
  }
}
```

### What a full driver adds

Look these up in `src/gemini-native.ts`:

| Feature | How |
| --- | --- |
| A lock per agent | `locked`: a turn and a capabilities check can't both start a process |
| Models and modes | `applyOptions`: set on the session before each turn |
| Native commands | `caps` lists them through `filterNativeCommands`; `command` checks the one you typed |
| Skills | `SkillWiring`, passed as start-up arguments when the room shares skills |
| Turning things off | `canDisable` says what's possible; `disabledNames` says what the user turned off |
| Shared MCP servers | `mcpServers`: `settings().sharedMcpServers`, `useMcp` and turned-off servers |
| Thinking and activity | `update`: more kinds of update, each mapped to the sink |
| Version checks | `usableRuntime`: `runtime.modern`, and a "too old" message that marks **Update needed** |

Set `supports` and `canDisable` truthfully. They decide which controls the agent's settings and **Tools** tab show, so a control can't exist for something the CLI won't do.

## Step 2: Test it with a fake CLI

Unit tests never start a real CLI. `fakeSpawn` stands in for the process, and `rpcPeer` answers its JSON-RPC:

```ts
// tests/acme-native.test.ts
import test from 'node:test';
import assert from 'node:assert/strict';
import { AcmeDriver, acmeArgs } from '../src/acme-native';
import { Agent, NativeTurnRequest, ProviderError } from '../src/types';
import { fakeHost, fakeSpawn, recordingSink, RecordingSink, rpcPeer, testAgent, testRoom, waitFor } from './helpers';

interface Peer { rpc: ReturnType<typeof rpcPeer> }
type Handlers = Record<string, (params: any) => unknown>;
/** A fake CLI with default answers, which a test can override. */
function setup(custom: (peer: Peer) => Handlers = () => ({}), patch: Partial<Agent> = {}, allowFullAccess = false) {
  const calls: { method: string; params: any }[] = [];
  const fake = fakeSpawn(child => {
    const peer = {} as Peer;
    child.onLine(m => { if (typeof m?.method === 'string') calls.push({ method: m.method, params: m.params }); });
    peer.rpc = rpcPeer(child, 'jsonrpc2', {
      initialize: () => ({ version: '1.2.3' }),
      'session/new': () => ({ sessionId: 'sess-1' }),
      'session/resume': () => ({}),
      'turn/start': () => { peer.rpc.notify('turn/update', { kind: 'text', text: 'Hello' }); return { inputTokens: 10, outputTokens: 2 }; },
      ...custom(peer),
    });
  });
  const host = fakeHost({ settings: () => ({ allowFullAccess, idleSessionMs: 600000, copilotUseEnvToken: false, sharedMcpServers: {} }) });
  const driver = new AcmeDriver(host, fake.spawn), agent = testAgent('acme', patch), room = testRoom([agent]);
  const request = (sink: RecordingSink, extra: Partial<NativeTurnRequest> = {}): NativeTurnRequest =>
    ({ room, agent, kind: 'direct', framing: 'FRAMING', context: 'NEW', fullContext: () => 'HISTORY', ask: 'Do it', flags: {}, signal: new AbortController().signal, sink, ...extra });
  const prompts = () => calls.filter(c => c.method === 'turn/start').map(c => c.params.prompt as string);
  return { ...fake, driver, agent, room, request, prompts };
}
/** A turn that asks for permission once, and keeps the answer. */
function asking(params: object) {
  const answers: any[] = [];
  return { answers, custom: (peer: Peer): Handlers => ({ 'turn/start': async () => { answers.push(await peer.rpc.request('permission/request', params)); return {}; } }) };
}
const withPermission = (permission: 'plan' | 'ask' | 'auto-edit' | 'full') => ({ options: { permission } } as Partial<Agent>);

test('acmeArgs: extra folders', () => {
  assert.deepEqual(acmeArgs(testAgent('acme', { options: { extraDirs: ['/x'] } as any })), ['--json-rpc', '--add-dir', '/x']);
});

test('a first turn sends the framing, streams the text and reports the session', async () => {
  const { driver, request, prompts } = setup(), sink = recordingSink();
  const result = await driver.turn(request(sink));
  assert.equal(result.status, 'complete');
  assert.equal(result.text, 'Hello');
  assert.equal(result.usage.input, 10);
  assert.deepEqual(sink.texts, ['Hello']);
  assert.equal(sink.sessions[0]?.id, 'sess-1');
  assert.deepEqual(prompts(), ['FRAMING\n\nNEW\n\nDo it']);
  await driver.dispose();
});

test('a stored session resumes without the framing', async () => {
  const { driver, request, prompts } = setup(undefined, { session: { id: 'old', provider: 'acme', startedAt: 1 } });
  const sink = recordingSink();
  await driver.turn(request(sink));
  assert.deepEqual(prompts(), ['NEW\n\nDo it']);
  assert.equal(sink.sessions.length, 0);
  await driver.dispose();
});

test('a lost session starts a new one with the room history', async () => {
  const { driver, request, prompts } = setup(() => ({ 'session/resume': () => { throw { code: 404, message: 'No such session' }; } }), { session: { id: 'old', provider: 'acme', startedAt: 1 } });
  const sink = recordingSink();
  await driver.turn(request(sink));
  assert.deepEqual(prompts(), ['FRAMING\n\nHISTORY\n\nDo it']);
  assert.equal(sink.sessions[0]?.id, 'sess-1');
  assert.ok(sink.activities.some(a => a.id === 'resume'));
  await driver.dispose();
});

test('Ask shows a card, and a denied card refuses the tool', async () => {
  const { answers, custom } = asking({ kind: 'command', title: 'Run the tests' });
  const { driver, request } = setup(custom), sink = recordingSink(() => ({ decision: 'deny' }));
  await driver.turn(request(sink));
  assert.equal(sink.approvals[0]?.title, 'Run the tests');
  assert.deepEqual(answers, [{ allow: false }]);
  await driver.dispose();
});

test('Plan refuses changes without a card', async () => {
  const { answers, custom } = asking({ kind: 'edit', title: 'Edit a file' });
  const { driver, request } = setup(custom, withPermission('plan')), sink = recordingSink();
  await driver.turn(request(sink));
  assert.equal(sink.approvals.length, 0);
  assert.deepEqual(answers, [{ allow: false }]);
  await driver.dispose();
});

test('Full access still asks unless the user allowed it', async () => {
  const blocked = asking({ kind: 'command', title: 'Run' });
  const first = setup(blocked.custom, withPermission('full')), cards = recordingSink();
  await first.driver.turn(first.request(cards));
  assert.equal(cards.approvals.length, 1);
  await first.driver.dispose();

  const allowed = asking({ kind: 'command', title: 'Run' });
  const second = setup(allowed.custom, withPermission('full'), true), none = recordingSink();
  await second.driver.turn(second.request(none));
  assert.equal(none.approvals.length, 0);
  assert.deepEqual(allowed.answers, [{ allow: true }]);
  await second.driver.dispose();
});

test('Stop interrupts the turn and keeps its text', async () => {
  let cancel!: (value: unknown) => void;
  const { driver, request } = setup(peer => ({
    'turn/start': () => { peer.rpc.notify('turn/update', { kind: 'text', text: 'Partial' }); return new Promise(done => { cancel = done; }); },
    'turn/cancel': () => cancel({ cancelled: true }),
  }));
  const controller = new AbortController(), sink = recordingSink();
  const running = driver.turn(request(sink, { signal: controller.signal }));
  await waitFor(() => sink.texts.length);
  controller.abort();
  const result = await running;
  assert.equal(result.status, 'interrupted');
  assert.equal(result.text, 'Partial');
  assert.equal(result.delivered, true);
  await driver.dispose();
});

test('a refused sign-in reads as signed out, in the CLI\'s words', async () => {
  const { driver, request } = setup(() => ({ 'session/new': () => { throw { code: 401, message: 'Not logged in' }; } }));
  await assert.rejects(driver.turn(request(recordingSink())), (error: ProviderError) => error.code === 'signed-out' && /Not logged in/.test(error.message));
  await driver.dispose();
});

test('capabilities report the version and never start a turn', async () => {
  const { driver, room, agent, prompts } = setup();
  const caps = await driver.capabilities(room, agent);
  assert.equal(caps.status, 'ready');
  assert.equal(caps.version, '1.2.3');
  assert.deepEqual(prompts(), []);
  await driver.dispose();
});

test('capabilities say when the CLI is missing', async () => {
  const agent = testAgent('acme'), driver = new AcmeDriver(fakeHost({ runtime: async () => undefined }), fakeSpawn(() => {}).spawn);
  const caps = await driver.capabilities(testRoom([agent]), agent);
  assert.equal(caps.status, 'missing');
});

test('release ends the process but keeps the session id', async () => {
  const { driver, request, room, agent, children } = setup(), sink = recordingSink();
  await driver.turn(request(sink));
  agent.session = { id: 'sess-1', provider: 'acme', startedAt: 1 };
  await driver.release(room.id);
  assert.equal(children[0]?.exited, true);
  await driver.turn(request(recordingSink()));
  assert.equal(children.length, 2);
  assert.ok(children[1]?.received.some(m => m.method === 'session/resume' && m.params.sessionId === 'sess-1'));
  await driver.dispose();
});
```

```powershell
node --import tsx --test tests/acme-native.test.ts
```

## Step 3: Wire it in

Add the id to the two unions first. The compiler then finds the places typed `Record<ProviderId, ...>`.

```ts
// src/types.ts
export type ProviderId = 'codex' | 'claude' | 'copilot' | 'gemini' | 'acme' | 'ollama';
export type NativeProviderId = 'codex' | 'claude' | 'copilot' | 'gemini' | 'acme';
```

```powershell
npm run check
```

The compiler only finds some of them, so go through the whole list:

| File | What to change | Does the compiler find it? |
| --- | --- | --- |
| `src/commands.ts` | `NATIVE_COMMAND_DENYLIST`: commands that make no sense headless | Yes |
| `src/commands.ts` | The provider aliases | No |
| `src/core.ts` | `PROVIDER_LABELS` | Yes |
| `src/core.ts` | `migrateAgent`'s provider list, `STAGE_PROVIDERS`, `usesCli`, `runtimeLabel` | No |
| `src/providers.ts` | `EXTENSIONS` | Yes |
| `src/providers.ts` | `Drivers`, `createDrivers`, `nativeDriverFor`, `detectConnections`, a connection function | No |
| `src/extension.ts` | `AGENT_NAMES`, `RUNTIME_LABELS` | Yes |
| `src/extension.ts` | `PROVIDERS`, `liveAvailability`, the resume command, a terminal helper, its message handler, a sign-in command | No |
| `tests/helpers.ts` | `NAMES` | Yes |
| `src/types.ts` | `HintAction` (`installAcme`, `acmeLogin`), `SkillSource`, the webview message `{ type: 'acme'; action: 'install' \| 'login' }` | No |
| `src/catalog.ts` | `candidatePaths`, `isModern`, the checks in `findRuntime` | No |
| `src/process.ts` | `npmTarget`, if it's installed from npm; `childEnv`, for variables it needs | No |
| `src/skills.ts` | `skillRoots`, `prepareSkillWiring`, if it has its own skill folders | No |
| `src/tool-lists.ts` | A plan and `toolNames`, if it doesn't report its tools | No |
| `media/app.js` | `GLYPHS`, `names`, `SUPPORT`, `isNative`, `runtimeLabel`, the add dialog's hints, `hintButtons`, `noticeNode` | No |
| `package.json` | The path setting, the `modelDefaults` keys, the sign-in command, `keywords` | No |

Two of these fail in ways that are easy to miss:

> **Warning:** If you miss `findRuntime` and `candidatePaths`, the build still passes, but an unknown id falls through to the Claude Code extension's folders. Your new agent then starts Claude Code's program.

> **Warning:** If you miss `migrateAgent`, an agent works until the window reloads. It then silently turns into an Ollama agent, because a saved agent with an unknown provider falls back to Ollama.

### Register the driver

```ts
// src/providers.ts
export interface Drivers { claude: ClaudeDriver; codex: CodexDriver; copilot: CopilotDriver; gemini: GeminiDriver; acme: AcmeDriver }
export function createDrivers(host: DriverHost): Drivers {
  return { claude: new ClaudeDriver(host), codex: new CodexDriver(host), copilot: new CopilotDriver(host), gemini: new GeminiDriver(host), acme: new AcmeDriver(host) };
}

export function nativeDriverFor(agent: Agent, drivers: Drivers, connections: Connection[]): NativeDriver | undefined {
  if (agent.provider === 'claude') return drivers.claude;
  if (agent.provider === 'codex') return drivers.codex;
  if (agent.provider === 'gemini') return drivers.gemini;
  if (agent.provider === 'acme') return drivers.acme;
  // ...
}
```

### Add a connection

The connection is what the room knows before an agent starts:

```ts
// src/providers.ts
async function acmeConnection(): Promise<Connection> {
  const runtime = await providerRuntime('acme');
  if (!runtime) return { id: 'acme', status: 'missing', runtime: 'cli', detail: 'Acme CLI not found', models: [], hint: { text: 'Install the Acme CLI: npm i -g acme-cli', action: 'installAcme' } };
  return { id: 'acme', status: 'ready', runtime: 'cli', detail: `Acme CLI ${runtime.version} · sign-in is checked when an agent connects`, models: [], modelSource: 'Acme CLI (models load when the agent connects)', executable: runtime.executable.command, version: runtime.version };
}
```

Add `'acme'` to the list in `detectConnections`, and call this function from it.

### Declare the settings

```json
{
  "contributes": {
    "configuration": {
      "properties": {
        "chatroom.acmePath": {
          "type": "string",
          "default": "acme",
          "scope": "machine",
          "description": "Acme CLI executable. The default looks on PATH."
        }
      }
    }
  }
}
```

Keep `"scope": "machine"`, so a repository can't choose which program Chatroom starts. The name must be `chatroom.<id>Path`: `providerRuntime` reads it by id. Each preset under `chatroom.modelDefaults` also has `additionalProperties: false`, so add `acme` to all three.

## Step 4: Check it against the real CLI

Fakes only show that the driver matches what you expected. Checking the real CLI is how the Gemini driver's bugs were found: its documented behaviour differed from what it really did in several places.

1. Add the CLI to `scripts/test-clients.ts`, which runs real turns with your login.
2. If you can, also test without tokens. Point the CLI at a local stub server or a scripted model, with an empty home folder, as `scripts/test-gemini.ts` does. See [Development](Development#testing-a-real-cli-without-tokens).
3. Prove that each switch really works. For anything you can turn off, ask the CLI to use it and confirm that it can't.

## Step 5: Document it

- `README.md` and `CHANGELOG.md`.
- These wiki pages: [Setting up agents](Setting-up-agents), [How each CLI runs](How-each-CLI-runs), [Commands](Commands), [Settings](Settings), [Skills and MCP servers](Skills-and-MCP-servers) and [Turning tools off](Turning-tools-off).
- The sample data in `scripts/screenshots.mjs`, then new screenshots.

## Checklist

- [ ] `npm run check` passes.
- [ ] `npm test` passes, with a new test file for the driver.
- [ ] `node scripts/test-ui.mjs` passes.
- [ ] A saved agent still loads after a window reload (`migrateAgent`).
- [ ] A real turn works, and so do resuming, Stop, and an approval.
- [ ] Without the CLI, its card says so and offers the fix.
- [ ] Signed out, it says so, in the CLI's own words.
- [ ] Each control the card shows really does what it says.
- [ ] The extension's other agents still work.

## See also

- [How each CLI runs](How-each-CLI-runs)
- [Agent protocol](Agent-protocol)
- [Development](Development)
