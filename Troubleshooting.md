Find what went wrong and fix it. Messages appear here exactly as Chatroom shows them, so you can search this page for the text on your screen.

## Start here

1. Open the inspector with the grid icon, and go to **Activity**. It's a running log of everything the room did: starts, skips, errors and hand-offs.
2. Go to **Tools**. Each agent's card shows its status and version, says what's wrong, and has a button for the fix when there is one.
3. Click the refresh icon at the top of the room after you install or sign in to something.
4. If nothing changes, run **Developer: Reload Window**.

## An agent is skipped

When an agent can't run, the room skips it, says why, and carries on with the others. You don't lose the message.

<img src="images/unavailable.png" width="420" alt="An agent marked as out of usage, with a Try again now button">

| The agent shows | Why | It's tried again |
| --- | --- | --- |
| `Out of usage · back Thu 23:23` | Its provider's limit ran out | At the reset time, or after 15 minutes if the CLI gives none |
| `Model … unavailable` | The model is gone, or your account can't use it | When you pick another model |
| **Not installed**, **Signed out** or **Update needed** | A problem with the CLI itself; see [below](#an-agent-wont-start) | After **Refresh** |
| `Not running` | Ollama isn't running | Before the next message, at most every 30 seconds |

**Try again now**, in the agent's settings, clears a mark straight away.

What the rest of the room does:

| Situation | What happens |
| --- | --- |
| You sent the message to several agents | The others answer |
| You mentioned only that agent | `Codex can't run right now (out of usage until Thu 23:23). Mention another agent, or press Try again in its settings.` |
| Another agent handed off to it | `Claude asked Codex, but Codex can't run right now (out of usage until Thu 23:23).` |
| The lead can't run in Team mode | Another available agent leads this message |
| A step's agent can't run in Team mode | The step moves to a free agent once, preferring one not in the plan, otherwise the lead. After that, it's skipped |
| A stage's agents can't run in a custom team | Another agent stands in for that stage |

<img src="images/team-run.png" width="420" alt="A Team run with its plan, where one step moved to another agent">

See [Usage and limits](Usage-and-limits).

## An agent won't start

| Message | Fix |
| --- | --- |
| `Claude Code was not found. Install Claude Code or set chatroom.claudePath.` | Install the Claude Code extension or CLI, or set the path |
| `The Codex CLI was not found. Install the Codex VS Code extension or set chatroom.codexPath.` | Install the Codex extension or CLI, or set the path |
| `Sign in to Codex (open the Codex extension or run codex login).` | Sign in, then click **Refresh** |
| `The GitHub Copilot CLI was not found. Install it to give Copilot its own tools, skills and sessions: npm i -g @github/copilot` | Install it, or choose **VS Code chat model** under **Copilot runtime** |
| `Sign in to the GitHub Copilot CLI: run "copilot login" in a terminal, then try again.` | Sign in, then click **Refresh** |
| `The Gemini CLI was not found. Install it to add Gemini to the room: npm i -g @google/gemini-cli` | Click **Install Gemini CLI** |
| `Gemini CLI 0.1.18 is too old: Chatroom needs 0.38.0 or newer. Update it: npm i -g @google/gemini-cli@latest` | Click **Update Gemini CLI** |
| `Sign in to the Gemini CLI: run "gemini" in a terminal and log in, or set GEMINI_API_KEY, then try again.` | See [Gemini CLI](Gemini-CLI) |
| `The Gemini CLI did not answer in time. It is probably waiting for a sign-in it cannot ask for here.` | See [Gemini CLI](Gemini-CLI) |

### It works in a terminal but not in Chatroom

VS Code may not have the same `PATH` as your terminal, especially if you installed the CLI after VS Code started.

1. Restart VS Code fully, not just the window.
2. If that doesn't help, find the CLI in a terminal:

   ```powershell
   Get-Command copilot | Select-Object Source
   ```

   ```bash
   which copilot
   ```

3. Put the result in your user settings:

   ```json
   { "chatroom.copilotPath": "C:\\Users\\you\\AppData\\Roaming\\npm\\copilot.cmd" }
   ```

4. Click the refresh icon.

The same goes for `chatroom.claudePath`, `chatroom.codexPath` and `chatroom.geminiPath`. These work only in user settings; see [Settings](Settings#agents).

### Copilot says it's signed out, but you've signed in

A classic GitHub token in your environment breaks Copilot's sign-in, so Chatroom removes `GH_TOKEN` and `GITHUB_TOKEN` before it starts the CLI. If you do want the CLI to use one of those tokens, turn on `chatroom.copilotUseEnvToken`.

## A tool list is empty or out of date

Codex, Copilot and Gemini lists are [read from the CLI](Turning-tools-off#where-the-tool-lists-come-from) once per version, and arrive a second or two after the agent connects.

| What you see | What to do |
| --- | --- |
| `Could not read the tool list of`, in **Activity** | Click **Refresh connections** to try again. Until then, the card works as before, and you can type tool names for Copilot and Gemini |
| A tool you know of isn't listed | Extensions' tools aren't in the list, because a read has none of your settings. Type its name |
| A Codex tool is dimmed | Codex has no working switch for it. See [Codex built-in tools](Turning-tools-off#codex-built-in-tools) |
| A Copilot skill has no button | That needs Copilot CLI 1.0.92 or newer. Update it with `npm i -g @github/copilot` |

## Messages when sending or setting things up

| Message | What to do |
| --- | --- |
| `Open a local workspace folder to use Chatroom.` | Open a folder. Virtual workspaces aren't supported |
| `Trust this workspace before starting agents.` | Run **Workspaces: Manage Workspace Trust** |
| `Write a message first.` | Type something before you send |
| `Agents are working. Wait or press Stop.` | Wait for the run, or press **Stop**, then send the message |
| `Wait for the agents to finish or press Stop.` | The same |
| `Stop the current run before switching rooms.` | Press **Stop**, then switch chats |
| `Stop the current run before deleting this chat.` | Press **Stop**, then delete it |
| `Pause or stop the run before adding agents.` | The same applies to removing agents, changing room settings and changing the team |
| `A room supports up to 8 agents.` | Remove or turn off an agent, or start a new chat |
| `Unknown command /x. Type / to see the commands.` | Check the name. An agent's own commands appear when you type `@Name /` |
| `Several agents have /x: mention one, e.g. @A /x.` | Add the mention |
| `A has no /x command.` | That agent's CLI doesn't have it, or Chatroom hides it; see [Commands](Commands#native-commands) |
| `/x is turned off for A. Turn it back on in the Tools tab.` | See [Turning tools off](Turning-tools-off) |
| `No agent named @x in this room.` | Check the name, and use quotes if it has a space: `@"Claude Deep"` |
| `A is turned off. Turn it on first.` | Turn it on in its settings |
| `A's models are not loaded yet. Open its settings or press Refresh, then try again.` | Models load when the agent connects |
| `A has no model "x". Choose one of: ...` | Use a listed model |
| `Enable "chatroom.allowFullAccess" in Settings to use Full access.` | Change it in your user settings first |
| `Set up a team first: /team edit or /team Lead: Claude > Review: Codex` | Custom team mode needs a team; see [Custom teams](Custom-teams) |
| `That team has no stage with an agent.` | Name at least one agent in the room |
| `This request is no longer pending.` | The approval expired or its run stopped. Send the message again |

## A turn fails or stops

| What you see | Why | What to do |
| --- | --- | --- |
| The turn stops with no reply | No activity for `chatroom.turnTimeoutSeconds` (300 by default). Waiting for you doesn't count | Raise the setting for slow models, or send the message again |
| An approval is denied by itself | Nobody answered within `chatroom.approvalTimeoutSeconds` (300 by default) | Raise the setting |
| `The agent returned an empty answer.` | The CLI finished without any text, tools or plan | Send the message again. If it keeps happening, try `/clear` for that agent |
| `Previous session could not be resumed · started a new one with recent room history` | The CLI no longer has the session. This is a note, not an error | Nothing: the agent carries on with recent history |
| `Paused at your limit of 50,000 new tokens for this message · Resume to continue, or change the limit in Usage` | You set a token limit per message | Press **Resume**, or change the limit; see [Usage and limits](Usage-and-limits) |

## Agents don't hand off to each other

| What you see in Activity | Why | What to do |
| --- | --- | --- |
| Nothing | The mention wasn't at the start of a line, or was in code | See [how hand-offs are read](Agent-protocol#hand-offs) |
| `Hand-off limit reached` | The message used up `chatroom.maxHandoffs` (6 by default) | Raise the setting |
| `Codex mentioned Claude; in Team mode the lead coordinates.` | In Team mode, only the lead hands out work | This is by design. Use Relay or Parallel for open discussion |

## Worktrees

| Message or symptom | Why | What to do |
| --- | --- | --- |
| `Worktrees need a git repository · agents share the folder.` | The folder isn't a git repository | Run `git init` and commit, or work without worktrees |
| An agent works in your folder although worktrees are on | On Windows, git refuses a worktree whose internal path is longer than about 220 characters. Chatroom logs it | Move the repository to a shorter path |
| A dependency folder is missing in a worktree | Ignored files aren't in a new worktree | Use `chatroom.worktreeCopy` or `chatroom.worktreeLinks` |
| Files have conflict markers after combining | Two agents changed the same lines | Let the merge turn finish, or resolve them yourself; see [Worktrees](Worktrees) |

## Sandbox

| Message | What to do |
| --- | --- |
| `Docker is not installed. Install Docker Desktop to use the sandbox.` | Install Docker Desktop (Windows, macOS) or Docker Engine (Linux) |
| `Docker Desktop is not running. Start it to use the sandbox.` | Click **Start Docker Desktop** |
| `Docker Desktop did not start within 3 minutes.` | Open it yourself, and check that it finishes starting |
| `The sandbox is turned off in Settings (chatroom.sandbox.enabled). Turn it on there to use it.` | Change the setting |
| `The sandbox is off in this room. Turn it on with /sandbox on, or in Room setup.` | Run `/sandbox on` |
| `The folder is larger than the sandbox copy limit (200 MB)...` | Raise `chatroom.sandbox.maxCopyMb`, or run with `--no-files` |
| `timed out after 120 s and was stopped` | Add `--timeout <seconds>`, or raise `chatroom.sandbox.timeoutSeconds` |
| A package install can't reach the network | Sandbox runs have no network by default. Allow it on the card, or add `--network` |

See [Sandbox](Sandbox).

## Documents and OCR

See [Documents and OCR](Documents-and-OCR) for what each step needs. In short:

| Symptom | Why | What to do |
| --- | --- | --- |
| A scan or image gives no text | OCR needs Ollama and a vision model | Start Ollama, and pull the model |
| Search finds only exact words | There's no embedding model, so it falls back to keyword search | Pull an embedding model in Ollama |

## Ask for help

If you're still stuck, [open an issue](https://github.com/GhoshSrinjoy/ChatRoom/issues). Include:

- Your Chatroom version, from the Extensions view.
- Your operating system.
- The output of `/status`, for the agent's CLI and version.
- The relevant lines from **Activity**, and the exact message.

> **Warning:** Read these before posting them. Activity and agents' messages can contain file paths, code and anything else your agents handled.

## See also

- [FAQ](FAQ)
- [Installation](Installation)
- [Setting up agents](Setting-up-agents)
