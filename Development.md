How to build, run and test Chatroom from source, and how to release it.

## Requirements

| Tool | Version | Needed for |
| --- | --- | --- |
| Node.js | 20 or newer | Building and testing |
| VS Code | 1.106 or newer | Running the extension |
| Git | Any recent version | The source, and the worktree tests |
| Google Chrome | Any recent version | Optional: UI checks and screenshots |
| Conda | Any recent version | Optional: keeps all the tooling inside the project folder |

## Get the code

```powershell
git clone https://github.com/GhoshSrinjoy/ChatRoom.git
cd ChatRoom
npm ci
npm run check
npm test
```

### Or use Conda

This keeps the development dependencies in a **chatroom** Conda prefix at `.conda/chatroom`. npm packages go under `.conda/chatroom/tooling/node_modules`, and the workspace's `node_modules` is a junction to that folder.

```powershell
# First setup, and whenever dependencies change.
powershell -ExecutionPolicy Bypass -File scripts/bootstrap.ps1

conda activate "$PWD\.conda\chatroom"
npm run check
npm test
```

> **Warning:** In this setup, install or update packages with `scripts/bootstrap.ps1`. `npm install` at the project root may replace the junction with a regular folder.

## Commands

| Command | What it does |
| --- | --- |
| `npm run check` | Type-checks `src` and `tests` |
| `npm test` | Runs the unit tests |
| `npm run build` | Bundles the extension to `dist/extension.js` |
| `npm run package` | Checks, builds and packages `artifacts/chatroom-<version>.vsix` |

## Run it

Open the project in VS Code and press **F5**. The **Run Chatroom** configuration starts a second VS Code window with your build. Reload that window to pick up a new build.

To try your build in your everyday VS Code:

```powershell
npm run package
code --install-extension artifacts/chatroom-0.9.0.vsix --force
```

Then run **Developer: Reload Window**.

## How the code fits together

```mermaid
flowchart LR
  W["Webview<br>media/app.js"] -- WebviewMessage --> H["Host<br>src/extension.ts"]
  H -- StatePayload --> W
  H --> E["Engine<br>src/engine.ts"]
  E --> C["Room logic<br>src/core.ts"]
  E --> D["Drivers<br>src/*-native.ts"]
  E --> L["Chat models<br>Ollama, VS Code models"]
  D -- stdio --> CLI["The CLIs"]
  CLI -- MCP --> T["Room tools<br>src/room-tools.ts"]
```

A message travels like this:

1. The webview sends `{ type: 'send', text, ... }`.
2. `src/extension.ts` validates it, and `src/commands.ts` parses mentions and commands.
3. `src/engine.ts` decides who answers and in what order, from the room's mode.
4. For each turn, `src/core.ts` works out what the agent hasn't seen, and writes the framing and the ask.
5. The agent's driver runs the turn in its CLI, and streams text, activity and approvals back through a `TurnSink`.
6. The host pushes the new state to the webview.

| Files | What they do |
| --- | --- |
| `src/extension.ts` | The VS Code host: validated webview messages, room commands, migration, the driver host, capabilities, skills and editor wiring |
| `src/engine.ts` | Passes, hand-offs, Team plans, custom teams, loops and caps, approvals, inactivity timeouts, one writer at a time, and the tool loop for chat models |
| `src/core.ts` | Room framing, delivery of what each agent hasn't seen, asks, plan parsing, migration |
| `src/types.ts` | Shared types, the driver contract and the webview messages |
| `src/commands.ts` | Composer parsing, mentions, hand-offs, and the arguments of `/loop`, `/team`, `/worktrees` and `/sandbox` |
| `src/claude-native.ts`, `src/codex-native.ts`, `src/copilot-native.ts`, `src/gemini-native.ts` | The drivers: Claude stream-json, Codex app server, Copilot and Gemini over the Agent Client Protocol |
| `src/jsonl.ts` | JSON-lines processes and JSON-RPC |
| `src/providers.ts`, `src/catalog.ts`, `src/process.ts` | Finding CLIs, model catalogs and the process environment |
| `src/room-tools.ts`, `src/tool-specs.ts`, `src/tools.ts` | Room tools over MCP (in-process and loopback HTTP), and the read-only tools for chat models |
| `src/paths.ts` | Safe workspace paths, and the rule for which files count as credentials |
| `src/tool-lists.ts` | Reads the tools Codex, Copilot and Gemini offer their models, and remembers them per version |
| `src/skills.ts` | Skill discovery and sharing |
| `src/editor-context.ts`, `src/editor-tracker.ts` | The open file and selection |
| `src/worktrees.ts` | Per-agent git worktrees, combining and applying changes |
| `src/sandbox.ts` | Throwaway Docker runs |
| `src/extract.ts`, `src/knowledge.ts`, `src/documents.ts`, `src/ollama.ts` | Documents, OCR, embeddings and Ollama |
| `media/app.js`, `media/app.css` | The webview, with no dependencies and a strict content security policy |

## Tests

Unit tests never start a real CLI: drivers run against fake processes and JSON-RPC peers from `tests/helpers.ts`.

```powershell
# Everything
npm test

# One file
node --import tsx --test tests/commands.test.ts

# Tests whose name matches
node --import tsx --test --test-name-pattern "hand-off" tests/commands.test.ts
```

A test looks like this:

```ts
// tests/commands.test.ts
import test from 'node:test';
import assert from 'node:assert/strict';
import { parseLoop } from '../src/commands';

test('/loop takes a number of rounds', () => {
  assert.deepEqual(parseLoop('3'), { loop: { kind: 'rounds', rounds: 3 } });
  assert.deepEqual(parseLoop('rounds 3'), { loop: { kind: 'rounds', rounds: 3 } });
  assert.ok(parseLoop('99').error);
});
```

For drivers, see [Adding a CLI](Adding-a-CLI#step-2-test-it-with-a-fake-cli).

| Helper in `tests/helpers.ts` | What it gives you |
| --- | --- |
| `fakeSpawn(script)` | A stand-in for `spawn`. `script` runs for each process, with a child you can read from and write to |
| `rpcPeer(child, dialect, handlers)` | Answers a driver's JSON-RPC by method; it can also send notifications and requests |
| `fakeHost(patch)` | A `DriverHost` with a fake runtime, settings and room tools |
| `recordingSink(decide)` | A `TurnSink` that records everything; `decide` answers approvals |
| `testAgent(provider, patch)`, `testRoom(agents)` | Sample objects |
| `waitFor(check, ms, what)` | Polls until `check` returns something truthy |

### Other checks

These don't run in `npm test`.

| Command | What it checks | It needs |
| --- | --- | --- |
| `node scripts/test-ui.mjs` | The real webview in a browser, with sample data. It also rewrites `media/icon.png` and files in `artifacts` | Chrome |
| `node --import tsx scripts/test-gemini.ts <gemini.js>` | The Gemini driver against the real CLI, with a scripted model | The npm package; no account or tokens |
| `node --import tsx scripts/test-switches.ts [codex\|copilot\|gemini] [--gemini <path>] [--copilot <path>] [--codex <path>]` | Tool lists and switches against the real CLIs, with a local stand-in: a turned-off tool is gone, and a forced call to it is refused | The CLIs; no account or tokens |
| `node --import tsx scripts/test-clients.ts [claude\|codex\|copilot\|gemini]` | Real turns with each driver. Gemini runs only when you name it | Your logins. **It spends tokens** |
| `node --import tsx scripts/test-team.ts <scan.jpg> [ollama-model]` | A live Team run | Claude Code and Codex logins, Ollama. **It spends tokens** |
| `node --import tsx scripts/test-documents.ts <scan.jpg>` | PDF text, scanned-page OCR, Word, embeddings and search | Ollama, with a vision and an embedding model |
| `node --import tsx scripts/test-local.ts` | That the CLIs launch, plus Ollama embeddings and OCR if those models are installed | Claude Code and Codex CLIs; Ollama |

`scripts/test-sidebar.mjs` is out of date: it looks for an element the webview no longer has. Use `scripts/test-ui.mjs` instead.

### Testing a real CLI without tokens

You can run a real CLI, with its real protocol and its real permission checks, against a local stub instead of its provider. Give it an empty home folder, so that your own settings and logins aren't read or changed.

| CLI | Point it at a stub with | Keep it away from your settings with |
| --- | --- | --- |
| Gemini CLI | `GOOGLE_GEMINI_BASE_URL`, or the `--fake-responses-non-strict` flag for a scripted model | `GEMINI_CLI_HOME` |
| Copilot CLI | `COPILOT_PROVIDER_BASE_URL` and `COPILOT_MODEL` | `COPILOT_HOME` |
| Codex | A `model_providers` entry in its config | `CODEX_HOME` |
| Claude Code | `ANTHROPIC_BASE_URL` | `CLAUDE_CONFIG_DIR` |

Keep a test from opening a sign-in page: set `NO_BROWSER=true` and `BROWSER=www-browser` first, as the scripts here do, and select the API key sign-in in the CLI's settings. Set the CLI's own home variable too. Codex ignores `USERPROFILE`, so without `CODEX_HOME` it reads your real settings.

`scripts/test-gemini.ts` is a full worked example. These were checked against the versions in use when each driver was written, and a CLI can change them.

## Common changes

### Add a room command

1. Add it to `ROOM_COMMANDS` in `src/commands.ts`. `agentScoped` says whether it takes `@mentions`.
2. Handle it in the command switch in `src/extension.ts`.
3. Test its arguments in `tests/commands.test.ts`, if it parses any.
4. Add it to [Commands](Commands).

```ts
// src/commands.ts
{ name: 'status', description: 'Show sessions, models and context use', agentScoped: true },
```

### Add a webview message

Every message from the webview is validated by the host, because the webview's input isn't trusted.

```ts
// src/types.ts: declare it
| { type: 'deleteRoom'; id: string }
```

```ts
// src/extension.ts: check each value before using it
case 'deleteRoom': if (typeof data.id === 'string') await this.deleteRoom(data.id); break;
```

```js
// media/app.js: send it
send('deleteRoom', { id });
```

### Add a setting

1. Declare it in `contributes.configuration` in `package.json`.
2. Use `"scope": "machine"` for anything that grants access or starts a program, so a repository's settings can't change it.
3. Add it to [Settings](Settings).

### Change the webview

`media/app.js` and `media/app.css` have no dependencies and no build step. After a change:

```powershell
node scripts/test-ui.mjs
node scripts/screenshots.mjs
```

`scripts/screenshots.mjs` renders the real webview with sample data, and saves the images to `docs/images`. Its sample data is in the script, so update that too when the UI gains something new.

## Update this wiki

The wiki is its own git repository:

```powershell
git clone https://github.com/GhoshSrinjoy/ChatRoom.wiki.git
```

Pages are Markdown files. A page's file name is its address, so `Adding-a-CLI.md` is linked as `[Adding a CLI](Adding-a-CLI)`. `_Sidebar.md` is the navigation, and `_Footer.md` the footer. Images are in `images`: after new screenshots, copy `docs/images` there.

## Release

The **Release** workflow, in `.github/workflows/release.yml`, builds and publishes from a version tag.

1. Update the version in `package.json`, in both `version` and the file name in the `package` script.
2. Add a `## <version>` section to `CHANGELOG.md`.
3. Commit and push.
4. Tag it and push the tag:

   ```powershell
   git tag v0.10.0
   git push origin v0.10.0
   ```

The workflow then:

1. Refuses a tag that doesn't match `package.json`.
2. Installs with `npm ci`, type-checks, runs the tests and builds.
3. Packages the `.vsix`.
4. Publishes a GitHub Release with the file attached, using that changelog section as its notes.

To run it again for an existing tag, use **Run workflow** in the **Actions** tab. It installs from the committed `package-lock.json`, so commit lockfile changes along with dependency changes.

## See also

- [Adding a CLI](Adding-a-CLI)
- [How each CLI runs](How-each-CLI-runs)
- [Agent protocol](Agent-protocol)
