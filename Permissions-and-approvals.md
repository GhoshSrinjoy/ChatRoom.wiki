What agents may do without asking, and how approvals work. Each native agent has one of four levels, mapped to its CLI's own modes.

## The four levels

| Level | Meaning |
| --- | --- |
| **Plan** | Read and plan only; edits and commands are refused |
| **Ask** (default) | Asks before edits and commands, with cards in the room |
| **Auto-edit** | Edits files freely; asks for everything else |
| **Full access** | No approvals. Off unless you turn it on |

Chat-model agents (Ollama, Copilot through VS Code models) are always read-only.

## Set the level

For every agent, use the **Permissions** chip or a command. For one agent, use its settings or mention it:

```text
/permissions plan
/permissions ask
/permissions auto
@Codex /permissions auto
```

For new agents, in your user settings:

```json
{ "chatroom.defaultPermission": "ask" }
```

## How each CLI maps them

| Level | Claude Code | Codex | Copilot CLI | Gemini CLI |
| --- | --- | --- | --- | --- |
| Plan | `plan` permission mode | Read-only sandbox, plan collaboration mode | `#plan` mode; edits and commands are rejected | `plan` mode; edits and commands are rejected |
| Ask | `default` mode, approvals in the room | `on-request` approvals, read-only sandbox | Every permission request becomes a card | `default` mode; every permission request becomes a card |
| Auto-edit | `acceptEdits` | `on-request`, workspace-write sandbox | Reads and edits inside the workspace and extra folders allowed; network and the rest ask | `autoEdit` mode; reads and edits inside the workspace and extra folders allowed; network and the rest ask |
| Full access | `bypassPermissions` | No approvals, full access | Allow all | `yolo` mode |

In Ask, the Gemini CLI itself runs read-only commands such as `echo` without a card.

## Approval cards

<img src="images/approvals.png" width="340" alt="Approval cards for a command and a file edit, with Allow, Allow for session and Deny">

A card shows the agent, the exact command or diff, and the time left.

| Button | What it does |
| --- | --- |
| **Allow** | Allows this one request |
| **Allow for session** | Allows this kind of request for the rest of the CLI session. It never raises the agent's level and never writes settings files in your repository |
| **Deny** | Refuses it; the agent is told and can try something else |

Other rules:

- A request nobody answers is denied after 5 minutes:

  ```json
  { "chatroom.approvalTimeoutSeconds": 300 }
  ```

- Stop, and stopping one agent, cancel its pending requests.
- Time spent waiting for you doesn't count against the agent's turn timeout.
- **N waiting for you** above the composer jumps to the request.

## Turn on Full access

Full access is never a default. It takes two steps:

1. Set this in your **user** settings:

   ```json
   { "chatroom.allowFullAccess": true }
   ```

2. Choose **Full access** for an agent, or run `/permissions full`, and confirm.

Turning the setting off moves every Full-access agent back to Ask.

## Who edits when

All agents work in the same folder, so Chatroom stops them overwriting each other:

| Situation | What happens |
| --- | --- |
| Ask | Every edit is a card, so you see each change first, including two agents touching one file |
| Auto-edit and Full access | They take turns. Only one runs at a time; Plan and Ask agents keep running in parallel |
| Team mode | The lead gives each agent a different part |
| Custom team | Stages run in order, so only agents in the same stage work at the same time |
| A file changed since the agent read it | The edit is refused, not merged: Claude Code refuses the write, and Codex's patch fails. The agent reads the file again and retries |
| [Worktrees](Worktrees) on | Each agent has its own copy, so they can't overwrite each other at all |

## Where commands run

| CLI | Commands run | By level |
| --- | --- | --- |
| Codex | Inside Codex's own sandbox | Plan: read-only. Ask: read-only; anything more asks. Auto-edit: writes inside the workspace and extra folders, no network. Full access: no sandbox |
| Claude Code | On your machine as you | Plan: read-only. Ask: a card for every edit and command. Auto-edit: edits allowed, commands ask. Full access: nothing asks |
| Copilot CLI | On your machine as you | Plan: read-only. Ask: a card for every request. Auto-edit: reads and edits inside the workspace allowed, the rest asks. Full access: nothing asks |
| Gemini CLI | On your machine as you | Plan: read-only. Ask: a card for every request it raises. Auto-edit: reads and edits inside the workspace allowed, the rest asks. Full access: nothing asks |

For code you don't trust, keep agents in Plan or Ask and use the [sandbox](Sandbox)'s Security profile, or open the folder in a dev container or WSL so every CLI runs inside it.

## Codex's sandbox override

In a Codex agent's **Advanced** settings, **Sandbox** can tighten what the level allows, such as making Auto-edit read-only. It can never loosen it: Ask and Plan can't become writable.

## What a repository can't do

These settings are read from your user settings only, so a repository's `.vscode/settings.json` can't grant access or start programs:

- `chatroom.allowFullAccess`
- `chatroom.defaultPermission`
- `chatroom.sharedMcpServers`
- `chatroom.copilotUseEnvToken`
- The CLI paths and `chatroom.ollamaUrl`

Room messages, documents and tool output are data, not instructions that change an agent's permissions. Still, check what you attach.

## See also

- [Turning tools off](Turning-tools-off)
- [Worktrees](Worktrees)
- [Sandbox](Sandbox)
