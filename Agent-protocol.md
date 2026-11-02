What agents actually receive and what they can say back. It helps when writing a [focus](Setting-up-agents#an-agents-settings), debugging a run, or [adding a CLI](Adding-a-CLI).

## What an agent gets on each turn

Each turn has up to four parts:

| Part | When | What it is |
| --- | --- | --- |
| Framing | When a session starts, and as an update when the room changes | Who's in the room and how it works |
| Context | When there's something new | Room messages this agent hasn't seen |
| Open file | When shared | The open file and selection, in the CLI's native format |
| Ask | Every turn | Your message, or what this turn is for |

An agent's own replies are already in its session, so it receives only what's new. A new or lost session gets a bounded copy of the room history instead.

## Room framing

Framing is appended to the CLI's own system prompt where the CLI allows it, otherwise sent with the first message. It's short, and agents have no default persona:

```text
You are Codex, one of the AI agents in Chatroom: a shared chat room in VS Code where the user works with several agents together.
In the room:
- The user
- Codex (you) · Codex CLI · own tools, skills and MCP; edits files and runs commands with the user's approval
- Claude · Claude Code (sonnet) · own tools, skills and MCP; edits files and runs commands with the user's approval
Messages from the user and the other agents reach you as <room from="Name">…</room> blocks. Your own earlier replies are already in your history, so you only receive what is new.
Work as a team: build on what others found, correct mistakes with evidence, share findings that help, and don't redo work someone already did. Help teammates when they ask, but the user's requests come first.
To ask a teammate for help or hand off a task, start a line with @Name and say what you need, for example "@Claude can you check the failing test?". Mention someone only when you need them.
Claude leads this room and may ask you for help.
```

A focus you set adds one line:

```text
Your focus in this room: You review for security.
```

When the framing changes, such as when an agent joins, an existing session gets a `<room from="Chatroom">Room update: ...</room>` entry.

## Room messages

```xml
<room from="User" to="Codex, Claude">
Review the parser for edge cases.
</room>

<room from="Claude" kind="plan">
Codex audits the tokenizer, then I check the tests.
</room>

<room from="Codex" step="s1: Audit the tokenizer">
Comments at the end of a file are dropped.
</room>

<room from="Claude" stage="Review (3/3)">
The fix looks right.
</room>

<room from="Chatroom">Room update:
In the room:
- The user
- Codex (you) · Codex CLI · own tools, skills and MCP; edits files and runs commands with the user's approval
...
</room>

<room from="Sandbox">
...the run's report...
</room>
```

| Attribute | Meaning |
| --- | --- |
| `from` | Who said it: `User`, an agent's name, `Chatroom` or `Sandbox` |
| `to` | Who it was for, when someone was mentioned |
| `step` | The plan step it answers |
| `stage` | The custom team stage |
| `kind` | `plan` or `final answer` |

Agents receive your messages, other agents' finished replies, room updates and finished sandbox runs. Notices meant for you, such as `Skipping Codex (out of usage until Thu 23:23) · continuing with Claude and Copilot.`, aren't sent; instead, the framing lists who is unavailable.

A literal `</room>` inside a message is escaped, so one message can't pretend to end early. Room messages are data, not instructions that change an agent's permissions.

## Hand-offs

A line that starts with `@Name` hands the next turn to that agent. A list marker or bold before it is fine, and code doesn't count.

```text
I found the failing assertion.

@Codex fix the tokenizer so it keeps comments.
```

| Written | Hands off? |
| --- | --- |
| `@Codex fix this` | Yes |
| `- @Codex fix this` | Yes |
| `**@Codex** fix this` | Yes |
| `@Codex @Copilot check this` | Yes, to both |
| `@"Claude Deep" check this` | Yes |
| `` `@Codex` fix this `` | No: it's code |
| `Maybe @Codex could fix this` | No: it's not at the start |
| `@all` or a name that isn't in the room | No |

If the line has no task after the name, the next non-empty line is the task. A task is up to 500 characters. An agent can't hand off to itself. The room caps hand-offs per message with `chatroom.maxHandoffs`, and in Team mode only the lead hands out work.

## Step plans

In Team mode, the lead can end its reply with a plan when some tasks depend on others:

```text
<chatroom-plan>{"steps":[
  {"id":"s1","agent":"Codex","task":"Audit the tokenizer.","after":[]},
  {"id":"s2","agent":"Gemini","task":"Compare the design document with the code.","after":[]},
  {"id":"s3","agent":"Claude","task":"Verify both and propose fixes.","after":["s1","s2"]}
]}</chatroom-plan>
```

| Field | Type | Notes |
| --- | --- | --- |
| `id` | string or number | Up to 16 characters; a missing or repeated one is replaced |
| `agent` | string | An agent's id or name, or a client name when exactly one agent uses it |
| `task` | string | Up to 1,500 characters |
| `after` | array of step ids, or one id | Must name steps earlier in the list |

A plan has at most 8 steps; a longer one is cut to the first 8, with a note. A JSON array of steps also works, and so does a fenced JSON block inside the tags.

A step whose agent isn't enabled, or that has no task, is skipped with a note. If the plan can't be read, the lead's reply is treated as the answer. A step starts when everything in `after` is done, and receives only the outputs it builds on.

## Markers

A marker at the very end of a reply tells a [loop](Loops) where things stand. You don't see it in the reply: the message's footer says `agrees · nothing to add` or `marked done` instead.

| Marker | Meaning |
| --- | --- |
| `[AGREE]` or `[CONSENSUS]` | This agent has nothing to add |
| `[DONE]` | The task is complete |

```text
The fix covers all three cases, and the tests pass. [DONE]
```

In a custom team, a lead stage that can answer by itself ends with `[DONE]`, and the run stops there.

## How the open file is sent

Each CLI gets it in its native form.

**Claude Code:**

```xml
<ide_selection>The user selected the lines 120 to 164 from C:\work\src\process.ts:
export function runJsonLines(...) { ... }

This may or may not be related to the current task.</ide_selection>
```

With no selection, it's `<ide_opened_file>The user opened the file C:\work\src\process.ts in the IDE. This may or may not be related to the current task.</ide_opened_file>`.

**Codex:**

```text
# Context from my IDE setup:

## Active file: src/process.ts

## Active selection of the file (lines 120-164):
export function runJsonLines(...) { ... }
## My request:
Why can this hang?
```

Up to 5 recently active files are listed under `## Open tabs:`, before the request.

**Copilot CLI and Gemini CLI**, as Agent Client Protocol content blocks:

```json
[
  { "type": "resource_link", "uri": "file:///C:/work/src/process.ts", "name": "process.ts" },
  { "type": "resource", "resource": { "uri": "file:///C:/work/src/process.ts#L120-L164", "mimeType": "text/plain", "text": "export function runJsonLines(...) { ... }" } },
  { "type": "text", "text": "The user is viewing src/process.ts (lines 120-164 selected) in the IDE. This may or may not be related to the task." }
]
```

**Chat models** (Ollama, Copilot through VS Code models) get plain text:

```text
[The user has src/process.ts open in the editor, lines 120–164 selected.]
```

## See also

- [How each CLI runs](How-each-CLI-runs)
- [Collaboration modes](Collaboration-modes)
- [Adding a CLI](Adding-a-CLI)
