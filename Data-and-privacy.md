What Chatroom stores, what leaves your machine, and how to remove it.

## In short

- Chatroom has no backend, no telemetry and no API-key form.
- It uses the CLIs you're already signed in to.
- Provider requests go from each CLI to that CLI's own service. Chatroom doesn't see or relay them.
- OCR and embeddings run locally through Ollama.

## What leaves your machine

| Data | Goes to |
| --- | --- |
| Your messages and agents' replies | Every agent in the room that receives them, and so each one's service |
| The open file and your selection, when shared | Agents receiving the message; turn it off with the eye on the file chip |
| Relevant passages from attached documents | Every agent, with each message |
| Files agents read with their own tools | That agent's service |

> **Important:** A room sends messages across services. A message you send to the whole room reaches every agent's provider, and each agent sees what the others said. To keep something to one provider, mention one agent. Later agents can still receive earlier messages they haven't seen.

Local Ollama agents stay on your machine, except for Ollama cloud models if you choose one.

## What stays on your machine

| Data | Where |
| --- | --- |
| Chats, including messages, agent settings and native session ids | VS Code's workspace state for this folder |
| Local model choices | VS Code's workspace state |
| Extracted document text and embeddings | `<workspace storage>/knowledge` |
| Links and an index for shared skills | `<global storage>/shared-skills` |
| Gemini policy files | `<global storage>/gemini-policy` |
| The hook that turns off a Copilot skill | `<global storage>/copilot-skill-switch` |
| Tool lists read from the CLIs | VS Code's global state |
| Agents' worktrees | `<global storage>/wt/<hash>` |
| Temporary sandbox copies | `<global storage>/sandbox/<id>`, removed after each run |
| Your settings and saved teams | VS Code's settings |
| Each CLI's sessions and logins | That CLI's own folder, such as `~/.claude`, `~/.codex`, `~/.copilot` or `~/.gemini` |

On Windows, the storage folders are here:

```text
%APPDATA%\Code\User\globalStorage\chatroom-local.chatroom
%APPDATA%\Code\User\workspaceStorage\<id>\chatroom-local.chatroom
```

## What Chatroom can change

| Item | Does Chatroom change it? |
| --- | --- |
| Your project files | Only agents do, within their [permission level](Permissions-and-approvals) |
| Your git history | Only by your choice; **Apply** doesn't commit or stage |
| Temporary branches | `chatroom/*`, for [worktrees](Worktrees), removed when you decide |
| Your CLI settings files | No. Turning items off uses per-process flags and overrides |
| `~/.codex/config.toml` | Codex may add a trust entry for the folder, as its own extension does; entries for Chatroom's worktree folders are removed during cleanup |
| Your repository's settings files | No; "Allow for session" never writes them |
| `~/.copilot/plugin-data` | With a Copilot skill turned off, the CLI itself may create a folder here for the hook; it holds nothing of yours |

## Local network

Copilot and Gemini reach room tools through an HTTP server on `127.0.0.1`, on a random port, with a separate bearer token per agent. It isn't reachable from other machines. Ollama must be a loopback endpoint.

Reading a CLI's tool list uses a stand-in on `127.0.0.1` too, with no logins, and a proxy that refuses everything else. See [How each CLI runs](How-each-CLI-runs#how-tool-lists-are-read).

## Sandbox

A run works on a copy of the folder in a container. In a git repository, the copy holds tracked and untracked files, not ignored ones. Credentials such as `.env*`, `.ssh` and keys are never copied. A run has no network unless you allow it on the card. With network on, code can send whatever is in the copy to the internet. See [Sandbox](Sandbox#what-it-protects-and-what-it-doesnt).

## Prompt injection

Agents read files, web pages, documents and each other's messages, and any of those could contain instructions. Room messages and tool output are data, not instructions that change an agent's permissions, but a model can still be misled. To limit the risk:

- Keep agents in **Ask** or **Plan** on code you don't trust.
- Don't turn on **Full access** for untrusted folders.
- Check what you attach.
- Use the sandbox's Security profile.

## Removing your data

| To remove | Do this |
| --- | --- |
| One chat | Click its [trash icon](Chats#delete-a-chat) |
| Extension | `code --uninstall-extension chatroom-local.chatroom` |
| Files Chatroom stored | After uninstalling, delete the storage folders above if they're still there |
| A native session | Use that CLI's own commands or folder; Chatroom doesn't delete them |

Delete your chats before uninstalling. They're kept in VS Code's own database for the folder, not in the storage folders above, so deleting those folders doesn't remove them.

The worktrees folder can hold work you haven't applied. Check for `chatroom/*` branches you may want before deleting it:

```powershell
git branch --list "chatroom/*"
```

## See also

- [Permissions and approvals](Permissions-and-approvals)
- [Chats](Chats#what-deleting-does)
