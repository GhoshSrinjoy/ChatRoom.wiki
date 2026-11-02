How to connect each agent, how Chatroom finds it, and how to add or remove agents in a room.

Chatroom uses the CLIs and logins you already have. There's nothing to configure if a CLI already works in a terminal or through its VS Code extension.

## Check what Chatroom found

1. Click the grid button beside the room title, then **Tools**.
2. Scroll to **Connections**. Each CLI shows its status, version and where it was found.
3. Click **Refresh connections** after installing or signing in to something.

<img src="images/tools.png" width="340" alt="The Tools tab listing each agent's tools, skills, MCP servers and commands">

## Claude Code

1. Install the Claude Code VS Code extension or the CLI.
2. Sign in the way you normally do.

Chatroom prefers the runtime bundled with the extension, then `claude` on your `PATH`. To use a specific executable:

```json
{ "chatroom.claudePath": "C:\\tools\\claude\\claude.exe" }
```

## Codex

1. Install the Codex VS Code extension or the CLI.
2. Sign in the way you normally do.

Chatroom prefers the runtime bundled with the extension, then `codex` on your `PATH`.

```json
{ "chatroom.codexPath": "/usr/local/bin/codex" }
```

> **Note:** When a Codex thread can write in a git repository, Codex may add a trust entry for the folder to `~/.codex/config.toml`, as the official extension does.

## GitHub Copilot

The Copilot CLI is recommended, because it gives Copilot its own tools, skills and sessions:

```powershell
npm i -g @github/copilot
copilot login
```

Or run **Chatroom: Sign in to Copilot CLI**. Chatroom looks on your `PATH`, then in npm's global folder, then for the WinGet link on Windows.

Without the CLI, Copilot runs through VS Code's chat models. It can chat and read files through Chatroom's read-only tools, but it can't edit or run commands. Choose between them in the agent's settings under **Advanced > Copilot runtime**.

`GH_TOKEN` and `GITHUB_TOKEN` aren't passed to the Copilot CLI, because a classic token in your environment breaks its sign-in. To pass them anyway:

```json
{ "chatroom.copilotUseEnvToken": true }
```

## Gemini CLI

```powershell
npm i -g @google/gemini-cli@latest
```

Needs version 0.38 or newer, and new rooms don't include it, so add it with **+**.

> **Important:** Since June 18, 2026, Google no longer serves the Gemini CLI to free, Google One, AI Pro and AI Ultra logins. See [Gemini CLI](Gemini-CLI#sign-in) for what works.

## Ollama

1. Install [Ollama](https://ollama.com) and start it.
2. Pull a model:

   ```powershell
   ollama pull llama3.2
   ```

3. Add an Ollama agent with **+** and choose the model in its settings.

Ollama agents chat and read files through Chatroom's read-only tools. They can't edit or run commands. Only loopback endpoints are supported:

```json
{
  "chatroom.ollamaUrl": "http://127.0.0.1:11434",
  "chatroom.ollamaKeepAlive": "5m"
}
```

To read scans and search documents by meaning, also pull the local models:

```powershell
ollama pull glm-ocr
ollama pull embeddinggemma
```

See [Documents and OCR](Documents-and-OCR).

## Adding and removing agents

<img src="images/add-agent.png" width="340" alt="The add agent dialog listing Codex, Claude Code, GitHub Copilot, Gemini CLI and Ollama">

| To... | Do this |
| --- | --- |
| Add an agent | Click **+** in the team strip and pick a client |
| Add a second model from the same CLI | Add the client again, then set its model and name in its settings |
| Change its name, model, effort or permissions | Click its pill |
| Leave it out for now | Click its pill and turn off the switch at the top, or use **Room setup** |
| Remove it | Click its pill, then **Remove agent** |
| Make it the lead | Click its pill, then **Make Claude the lead**, or run `/lead <name>` |

A room holds up to 8 agents. You can't add or remove agents during a run. An agent's name is how you mention it, so give each one a clear name:

```text
@"Claude Fast" draft the changelog
@"Claude Deep" check it against the diff
```

## An agent's settings

Click a pill to open them.

<img src="images/agent-settings.png" width="620" alt="Agent settings: model, effort, extended thinking, permissions, an optional focus, and the native session">

| Setting | What it does | Available for |
| --- | --- | --- |
| Display name | The name you mention it by | All |
| Model and effort | See [Models, effort and sessions](Models-effort-and-sessions) | Depends on the CLI |
| Extended thinking | Turns Claude's thinking on or off | Claude Code |
| Reasoning summary | How much reasoning Codex shows | Codex |
| Permissions | Plan, Ask, Auto-edit or Full access; see [Permissions and approvals](Permissions-and-approvals) | Native agents |
| Work in its own worktree | See [Worktrees](Worktrees) | Native agents |
| Focus | An optional role, such as "You review for security" | All |
| Advanced | Web search, MCP servers, skills, project settings, extra folders | Depends on the CLI |

An option a CLI doesn't support is greyed out. Changes apply from the agent's next turn.

## See also

- [How each CLI runs](How-each-CLI-runs): the exact commands Chatroom starts.
- [Settings](Settings): every path and option.
- [Troubleshooting](Troubleshooting): when an agent shows **Not installed** or **Signed out**.
