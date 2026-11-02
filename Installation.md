How to install, update and remove Chatroom.

## Requirements

| Requirement | Needed for |
| --- | --- |
| VS Code 1.106 or newer | Always |
| At least one signed-in agent | Always; see [Setting up agents](Setting-up-agents) |
| [Ollama](https://ollama.com) with a vision/OCR model and an embedding model | Optional: reading scans and meaning-based search in [documents](Documents-and-OCR) |
| Docker Desktop (Windows, macOS) or Docker Engine (Linux) | Optional: the [sandbox](Sandbox) |
| A git repository; git 2.38 or newer applies changes most reliably | Optional: [worktrees](Worktrees) |
| Node.js 20 or newer | Only to build from source |

Chatroom needs a local folder in a trusted workspace. It's disabled in untrusted and virtual workspaces, because agents run commands there.

## From a release

This is the recommended way.

1. Download `chatroom-<version>.vsix` from the [latest release](https://github.com/GhoshSrinjoy/ChatRoom/releases/latest).
2. Install it, either from a terminal:

   ```powershell
   code --install-extension chatroom-<version>.vsix
   ```

   or from the Command Palette with **Extensions: Install from VSIX...**.
3. Run **Developer: Reload Window**.
4. Run **Chatroom: Open Room**.

## From source

```powershell
git clone https://github.com/GhoshSrinjoy/ChatRoom.git
cd ChatRoom
npm ci
npm run package
code --install-extension artifacts/chatroom-<version>.vsix
```

`npm run package` type-checks, builds and writes `artifacts/chatroom-<version>.vsix`. To work on Chatroom itself, see [Development](Development).

## Update

Install the newer `.vsix` the same way and reload the window. Your chats and settings are kept.

```powershell
code --install-extension chatroom-<new-version>.vsix
```

## Check what's installed

```powershell
code --list-extensions --show-versions | Select-String chatroom
```

```text
chatroom-local.chatroom@0.8.0
```

## Remove

```powershell
code --uninstall-extension chatroom-local.chatroom
```

Your CLIs and their logins aren't affected. See [Data and privacy](Data-and-privacy#removing-your-data) for what stays on disk.

## Commands in the Command Palette

| Command | What it does |
| --- | --- |
| **Chatroom: Open Room** | Opens the room in the Secondary Side Bar |
| **Chatroom: Open in Editor** | Opens the room in an editor tab beside your current one |
| **Chatroom: New Room** | Starts a new chat |
| **Chatroom: Refresh Connections** | Finds the CLIs and their tools, skills and models again |
| **Chatroom: Export Conversation** | Saves the chat as Markdown |
| **Chatroom: Sign in to Copilot CLI** | Runs the Copilot sign-in in a terminal |
| **Chatroom: Sign in to Gemini CLI** | Runs `gemini` in a terminal so you can sign in |
