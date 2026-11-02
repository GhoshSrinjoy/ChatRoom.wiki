Every setting, with its default and allowed values. Open them with the sliders icon at the top of the room, then **VS Code settings**, or search for `@ext:chatroom-local.chatroom` in Settings.

**User only** means VS Code reads it from your user settings, never from a workspace's `.vscode/settings.json`, so a repository can't grant access or start programs.

## Agents

| Setting | Type | Default | What it does | User only |
| --- | --- | --- | --- | --- |
| `chatroom.claudePath` | string | `claude` | Claude executable or CLI JavaScript file. The default prefers the installed extension's runtime, then `PATH` | Yes |
| `chatroom.codexPath` | string | `codex` | Codex executable or CLI JavaScript file. The default prefers the installed extension's runtime, then `PATH` | Yes |
| `chatroom.copilotPath` | string | `copilot` | Copilot CLI executable. The default looks on `PATH`, then for an npm or WinGet install | Yes |
| `chatroom.geminiPath` | string | `gemini` | Gemini CLI executable. The default looks on `PATH`, then for an npm install. Needs 0.38 or newer | Yes |
| `chatroom.copilotUseEnvToken` | boolean | `false` | Passes `GH_TOKEN` and `GITHUB_TOKEN` to the Copilot CLI | Yes |
| `chatroom.idleSessionMinutes` | number, 1 to 240 | `20` | Stops an idle agent's CLI process; its session resumes later | |
| `chatroom.turnTimeoutSeconds` | number, 15 to 3600 | `300` | Stops a turn after this long without activity. Waiting for you doesn't count | |
| `chatroom.contextTokens` | number, 2000 to 64000 | `12000` | Room history budget: what a new session gets once, and what chat models get every turn | |

## Permissions

| Setting | Type | Default | What it does | User only |
| --- | --- | --- | --- | --- |
| `chatroom.defaultPermission` | `plan`, `ask`, `auto-edit`, `full` | `ask` | Level for new agents. `full` needs the setting below | Yes |
| `chatroom.allowFullAccess` | boolean | `false` | Allows Full access (no approvals) | Yes |
| `chatroom.approvalTimeoutSeconds` | number, 30 to 3600 | `300` | Unanswered approvals are denied after this time | |

## Rooms

| Setting | Type | Default | What it does |
| --- | --- | --- | --- |
| `chatroom.executionMode` | `orchestrated`, `sequential`, `parallel`, `pipeline` | `orchestrated` | How agents collaborate in new rooms: Team, Relay, Parallel or Custom team |
| `chatroom.maxParallelAgents` | integer, 1 to 4 | `3` | Most agents or Team steps running at once |
| `chatroom.maxHandoffs` | integer, 0 to 20 | `6` | Most agent-to-agent hand-offs per message |
| `chatroom.attachOpenFile` | boolean | `true` | Shares the open file and selection with agents |
| `chatroom.shareSkills` | boolean | `true` | Shares skills between the CLIs in new rooms |
| `chatroom.teams` | array | `[]` | Your saved teams; see [below](#teams) |

## Models

| Setting | Type | Default | What it does |
| --- | --- | --- | --- |
| `chatroom.modelDefaults` | object | `{ "planning": {}, "drafting": {}, "review": {} }` | Model IDs by preset and client |
| `chatroom.defaultPreset` | `planning`, `drafting`, `review` | `planning` | Preset for new rooms |

```json
{
  "chatroom.modelDefaults": {
    "planning": { "claude": "opus" },
    "drafting": { "claude": "haiku" },
    "review": { "claude": "sonnet" }
  }
}
```

Each preset can set `codex`, `claude`, `copilot`, `gemini` and `ollama`. An empty value lets Chatroom choose from the CLI's list.

## Teams

```json
{
  "chatroom.teams": [
    {
      "name": "Lead and review",
      "wrapUp": true,
      "stages": [
        { "name": "Leads", "agents": ["Claude"], "lead": true },
        { "name": "Review", "agents": ["Codex", "Gemini"], "run": "parallel", "preset": "review", "task": "Check for bugs" }
      ]
    }
  ]
}
```

See [Custom teams](Custom-teams#save-a-team-in-settings) for each field.

## MCP servers

| Setting | Type | Default | What it does | User only |
| --- | --- | --- | --- | --- |
| `chatroom.sharedMcpServers` | object | `{}` | MCP servers for every native agent, in `.mcp.json` format | Yes |

```json
{
  "chatroom.sharedMcpServers": {
    "docs": { "command": "docs-mcp", "args": ["--stdio"] },
    "tickets": { "type": "http", "url": "https://mcp.example.com/tickets" }
  }
}
```

See [Skills and MCP servers](Skills-and-MCP-servers#mcp-servers).

## Worktrees

| Setting | Type | Default | What it does |
| --- | --- | --- | --- |
| `chatroom.worktrees` | `off`, `auto`, `always` | `off` | Gives agents their own git worktree and branch. Each room can override it |
| `chatroom.worktreeCopy` | array of strings | `[]` | Ignored files copied into each new worktree, such as `.env` |
| `chatroom.worktreeLinks` | array of strings | `[]` | Folders linked into each worktree, such as `node_modules`, shared by every agent |
| `chatroom.worktreeAutoApply` | boolean | `false` | Applies combined changes automatically when they merge cleanly |

## Sandbox

| Setting | Type | Default | What it does |
| --- | --- | --- | --- |
| `chatroom.sandbox.enabled` | boolean | `true` | Allows sandbox runs; each one still asks you first. When off, Chatroom never runs Docker |
| `chatroom.sandbox.images` | object | See below | Docker images by language; a missing image is downloaded on first use |
| `chatroom.sandbox.cpus` | number, 0.5 to 16 | `2` | CPUs a run may use |
| `chatroom.sandbox.memoryMb` | integer, 256 to 65536 | `2048` | Memory a run may use, in MB, with no swap |
| `chatroom.sandbox.timeoutSeconds` | integer, 5 to 1800 | `120` | Default time limit of a run |
| `chatroom.sandbox.maxCopyMb` | integer, 1 to 10000 | `200` | Largest folder copied into a run, in MB |

```json
{
  "chatroom.sandbox.images": {
    "bash": "debian:bookworm-slim",
    "python": "python:3.12-slim",
    "node": "node:22-bookworm-slim"
  }
}
```

## Ollama

| Setting | Type | Default | What it does | User only |
| --- | --- | --- | --- | --- |
| `chatroom.ollamaUrl` | string | `http://127.0.0.1:11434` | Ollama endpoint. Only loopback endpoints are supported | Yes |
| `chatroom.ollamaKeepAlive` | string | `5m` | How long Ollama keeps a model loaded after a request | |

## A complete example

```json
{
  "chatroom.defaultPermission": "ask",
  "chatroom.executionMode": "orchestrated",
  "chatroom.maxParallelAgents": 3,
  "chatroom.idleSessionMinutes": 30,
  "chatroom.turnTimeoutSeconds": 600,
  "chatroom.worktrees": "auto",
  "chatroom.worktreeCopy": [".env"],
  "chatroom.worktreeLinks": ["node_modules"],
  "chatroom.sandbox.timeoutSeconds": 300,
  "chatroom.modelDefaults": {
    "planning": { "claude": "opus" },
    "drafting": { "claude": "haiku" },
    "review": { "claude": "sonnet" }
  }
}
```

## Settings stored per room

These live with each chat rather than in VS Code settings. A new room takes its starting value from the matching setting, where there is one.

| Item | Where to change it |
| --- | --- |
| Mode, lead and team | **Team** chip, **Room setup**, `/mode`, `/lead`, `/team` |
| Loop | **Loop** chip, `/loop` |
| Token limit per message, parallel limit | **Usage** tab |
| Sharing the open file | The eye on the file chip |
| Sharing skills | **Tools** tab |
| Worktree mode | **Room setup**, **Team** chip, `/worktrees` |
| Sandbox on or off | **Room setup**, **Tools** tab, `/sandbox` |
| Each agent's model, effort, permissions and turned-off items | Its pill and the **Tools** tab |

## See also

- [Commands](Commands)
- [Permissions and approvals](Permissions-and-approvals#what-a-repository-cant-do)
