How to use the Gemini CLI as an agent. Chatroom runs it as `gemini --acp`, with its own tools, skills, MCP servers and sessions.

## Set it up

1. Install or update the CLI. Chatroom needs version 0.38 or newer:

   ```powershell
   npm i -g @google/gemini-cli@latest
   gemini --version
   ```

2. Sign in; see below.
3. Add it to a room with **+** in the team strip. New rooms don't include it, so a login that Google refuses doesn't add a skipped agent to every chat.

<img src="images/add-agent.png" width="340" alt="The add agent dialog listing Codex, Claude Code, GitHub Copilot, Gemini CLI and Ollama">

Chatroom looks for `gemini` on your `PATH`, then in npm's global folder on Windows. To use a specific executable:

```json
{ "chatroom.geminiPath": "C:\\tools\\gemini\\bundle\\gemini.js" }
```

## Sign in

Chatroom uses the login of your `gemini` command, or `GEMINI_API_KEY`.

> **Important:** Since June 18, 2026, [Google no longer serves the Gemini CLI to free, Google One, AI Pro and AI Ultra logins](https://developers.googleblog.com/an-important-update-transitioning-gemini-cli-to-antigravity-cli/). It keeps working with a paid Gemini API key, or a Gemini Code Assist Standard or Enterprise license.

| Your login | What to do |
| --- | --- |
| A paid Gemini API key | Set `GEMINI_API_KEY` in the environment VS Code starts from, then run `gemini` once and choose the API key sign-in |
| Code Assist Standard or Enterprise | Run `gemini`, log in with Google, and set your Google Cloud project as your organization requires |
| Free, Google One, AI Pro or AI Ultra | Google refuses these. The agent's card shows Google's reason, and the other agents continue |

**Chatroom: Sign in to Gemini CLI** runs `gemini` in a terminal for you.

> **Note:** Chatroom never lets the CLI open a browser by itself. Agents run with `NO_BROWSER=true`, so a missing login shows as **Signed out**. A Google page opens only after you choose to sign in, from that terminal.

```powershell
# Windows, for your user account. Restart VS Code afterwards.
setx GEMINI_API_KEY "your-key"
```

```bash
# macOS or Linux, in your shell profile
export GEMINI_API_KEY="your-key"
```

> **Tip:** Run `gemini` once in a terminal and choose the API key sign-in. With only the variable set and no saved choice, new sessions work, but a stored session can't be resumed, so each restart begins a new session with the room history.

## If something's wrong

| What you see | What it means | What to do |
| --- | --- | --- |
| **Update needed**, `0.1.18 is too old`, or `Gemini can't run right now (needs an update)` | The CLI is older than 0.38 | Click **Update Gemini CLI** on its card in the **Tools** tab. Chatroom won't start an old CLI, because it speaks an older protocol |
| **Not installed** | No CLI was found | Click **Install Gemini CLI**, or set `chatroom.geminiPath` |
| **Signed out**, with `Sign in to the Gemini CLI` | No usable login | Click **Sign in to Gemini**, or set `GEMINI_API_KEY` |
| `did not answer in time ... waiting for a sign-in` | A Google login is selected with none saved. The CLI is waiting for a console answer it can't get | Run `gemini` in a terminal and log in |
| `Google stopped serving the Gemini CLI to ...` | Google refused this login | Use a paid API key or a Code Assist license |
| **Out of usage** | Rate limit or quota | It's tried again later, or click **Try again now** |

<img src="images/gemini-update.png" width="360" alt="The Gemini card in the Tools tab saying version 0.1.18 is too old, with an Update Gemini CLI button">

After fixing something, click **Refresh** on the agent's card.

## Settings

<img src="images/gemini-settings.png" width="340" alt="Agent settings for Gemini: model, permissions, worktree, web search, MCP servers, skills and extra folders">

| Option | Works? | Notes |
| --- | --- | --- |
| Model | Yes | Listed once the agent connects |
| Permissions | Yes | Plan, Ask, Auto-edit and Full access; see below |
| Worktree | Yes | See [Worktrees](Worktrees) |
| Web search off | Yes | Denies `google_web_search` and `web_fetch` |
| Use my MCP servers | Yes | When off, only room tools remain |
| Use skills | Yes | When off, denies `activate_skill` |
| Extra folders | Yes | Passed with `--include-directories` |
| Use project settings | No | `GEMINI.md` can't be turned off per agent |
| Effort, think harder, Ultra | No | The CLI has no such levels over its protocol |

| Level | Approval mode |
| --- | --- |
| Plan | `plan`; edits and commands are rejected. If plan mode is off in the CLI's settings, it uses `default`, and Chatroom rejects them |
| Ask | `default`; each request is a card. The CLI itself runs read-only commands such as `echo` without one |
| Auto-edit | `autoEdit`; reads and edits inside the workspace and extra folders are allowed, and the rest asks |
| Full access | `yolo`; needs `chatroom.allowFullAccess` |

**Allow for session** never picks the option that saves a rule for all future sessions.

## Tools

The CLI doesn't report its tools, so Chatroom [reads them](Turning-tools-off#where-the-tool-lists-come-from) once per version and lists them to click. Gemini CLI 0.66 has these:

```text
read_file  write_file  replace  list_directory  glob  grep_search
run_shell_command  list_background_processes  read_background_output
web_fetch  google_web_search  invoke_agent  activate_skill
enter_plan_mode  update_topic
```

MCP tools are named `mcp_<server>_<tool>`.

## Commands

```text
@Gemini /memory show
@Gemini /init
@Gemini /about
```

`/memory`, `/extensions`, `/init`, `/restore` and `/about` are available. `/compact` explains that the CLI compresses its own session when it fills up, because its protocol has no compact command.

## Trust and your files

- Chatroom runs only in folders you trust in VS Code, so it tells the CLI this folder is trusted, for that process only (`GEMINI_CLI_TRUST_WORKSPACE`).
- What Chatroom needs from the CLI goes in a small policy file in the extension's storage. Nothing is written to `~/.gemini`.
- Chatroom never calls the CLI's sign-in method, because that can clear a cached login.

## Check your setup without an account

`scripts/test-gemini.ts` runs the driver against a real Gemini CLI with a scripted model. It needs no account or tokens, and doesn't read or change your `~/.gemini`:

```powershell
node --import tsx scripts/test-gemini.ts path\to\gemini-cli\bundle\gemini.js
```

To try it with your real login, which uses real tokens:

```powershell
node --import tsx scripts/test-clients.ts gemini
```

## See also

- [Setting up agents](Setting-up-agents)
- [How each CLI runs](How-each-CLI-runs#gemini-cli)
- [Turning tools off](Turning-tools-off)
