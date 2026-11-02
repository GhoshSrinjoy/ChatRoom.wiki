How to choose who gets a message, run an agent's own commands, and share your open file.

## Who gets a message

| You write | Who gets it |
| --- | --- |
| A message with no mention | The room, in its current [mode](Collaboration-modes) |
| `@Claude ...` | Only that agent |
| `@Codex @Copilot ...` | Only those agents, in order |
| `@all ...`, `@room ...` or `@everyone ...` | Everyone, in the room's mode |
| `@lead ...` | The room's lead |

You can mention an agent anywhere in the message.

```text
Can you take this one @Codex? The failure is in the parser.
```

### How names are matched

1. The agent's display name, ignoring case.
2. A client name, when exactly one enabled agent uses that client: `@claude`, `@codex`, `@copilot`, `@gemini`, `@ollama`.

Put a name with spaces in quotes:

```text
@"Claude Fast" draft the release notes
```

### What isn't a mention

Text inside code, and paths:

```text
Check @src/parser.ts and explain `@decorator` usage in it.
```

Neither of those mentions an agent.

If you mention an agent that's turned off, Chatroom says so rather than sending the message to nobody.

## Hand-offs between agents

An agent that starts a line with `@Name` hands the next turn to that agent:

```text
I found the failing assertion in tests/parser.test.ts.

@Codex can you fix the tokenizer so it keeps comments?
```

Hand-offs per message are capped by `chatroom.maxHandoffs` (default 6), so two agents can't pass work back and forth forever. In Team mode, only the lead hands out work. An agent turned off or unable to run is skipped with a notice.

## Commands

Type `/` to browse them. There are two kinds.

**Room commands** control Chatroom itself:

```text
/status
/mode team
/loop 3
```

**Native commands** belong to an agent's CLI:

```text
@Claude /review
@Codex /goal ship the parser
@Claude /frontend-design
```

If only one agent has a command, you can leave out the mention. If several do, Chatroom asks you to mention one:

```text
Several agents have /review: mention one, e.g. @Claude /review.
```

Commands that would break a headless CLI, such as login, themes and terminal setup, aren't offered.

To send a message that starts with a slash, double it:

```text
//etc/hosts is the file I meant
```

The full list is on the [Commands](Commands) page.

## Share your open file

The file you have open, and your selection, go with your message in each CLI's native format. The chip above the composer shows what's being shared.

| Action | What it does |
| --- | --- |
| Click the file name | Opens the file |
| Click the eye | Stops sharing in this room, until you click it again |
| Click **x** | Skips this file; the next file you open is shared again |

To turn it off everywhere:

```json
{ "chatroom.attachOpenFile": false }
```

## Think harder and Ultra

These apply to one message only.

| Button | Claude Code | Codex | Copilot CLI |
| --- | --- | --- | --- |
| ✦ Think harder | `ultrathink` | One effort level higher | One effort level higher |
| ⚡ Ultra | `ultracode` | Ultra effort | `/fleet` |

Ultra lets each agent run its own sub-agents and can use many times more tokens, so it asks you to confirm. Gemini has neither.

## Good messages

Say what you want split, and what "done" looks like:

```text
Add a CSV export to the report page.
Codex writes the exporter, Claude writes the tests.
All tests must pass before anyone says done.
```

Give an agent a lasting role with **Focus** in its settings, rather than repeating it:

```text
You review for security. Point out what could go wrong; don't rewrite the code.
```

## See also

- [Collaboration modes](Collaboration-modes)
- [Commands](Commands)
- [Agent protocol](Agent-protocol): what agents actually receive.
