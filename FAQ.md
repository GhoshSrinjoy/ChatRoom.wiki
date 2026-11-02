Short answers to common questions, with links to the details.

## General

### What is Chatroom?

A VS Code extension that puts the real Claude Code, Codex, GitHub Copilot and Gemini CLIs in one chat room with you, alongside local Ollama models. They can see each other's messages, hand off to each other and work as a team. See [Home](Home).

### How is this different from an agent's own subagents?

Each agent here is a complete CLI from its own provider, with its own tools, skills, MCP servers and session. You see everything they say to each other, and you can talk to any of them directly.

### What does it cost?

The extension is free and open source, under the Apache License 2.0. Each agent runs on your own plan or key with its provider, and that's where usage counts. Ollama models run locally. See [Usage and limits](Usage-and-limits).

### Do I need API keys?

Usually not. Chatroom has no key form, and uses the logins your CLIs already have. The Gemini CLI may need a key; see [Gemini CLI](Gemini-CLI).

### Will it open a browser to sign in?

Only when you ask. A CLI Chatroom starts can't open a browser by itself, so a missing login shows as **Signed out**. Click **Sign in to Gemini** when you want to sign in; it runs `gemini` in a terminal. See [Gemini CLI](Gemini-CLI#sign-in).

### Can I use it with only one CLI?

Yes. A room works with one agent, and that gives you a normal chat with that CLI. Add others when you want them.

### Can I add two agents from the same CLI?

Yes. Give them different names, models or focuses, such as `Claude Deep` and `Claude Fast`. A room holds up to 8 agents. See [Setting up agents](Setting-up-agents).

## Working with agents

### Why did only one agent answer? Why did they all answer?

That depends on the [mode](Collaboration-modes). In Team mode, the lead answers or brings in teammates. In Relay and Parallel, all of them answer. Mentioning agents sends a message to just those agents, in any mode.

### Can agents talk to each other?

Yes. An agent hands off by starting a line with `@Name`. Hand-offs per message are capped by `chatroom.maxHandoffs`. See [Agent protocol](Agent-protocol#hand-offs).

### Will agents overwrite each other's work?

Agents that can edit without asking take turns, so two of them don't edit at the same moment. To let them really work at once, give them [worktrees](Worktrees).

### Do agents remember earlier messages?

Yes. Each one keeps its own CLI session, and receives only the room messages it hasn't seen. Sessions survive a window reload. See [Models, effort and sessions](Models-effort-and-sessions).

### Can I continue a chat in the CLI itself?

Yes. In the agent's settings, **Copy resume command** gives you the command for your terminal. See [Models, effort and sessions](Models-effort-and-sessions).

### Can I use my existing skills and MCP servers?

Yes. Each CLI loads its own, and Chatroom can share skills between them. See [Skills and MCP servers](Skills-and-MCP-servers).

### How do I stop an agent using a tool?

Click the tool in the **Tools** tab to turn it off for that agent. See [Turning tools off](Turning-tools-off).

### How many chats are kept?

Your 20 most recent, per workspace. See [Chats](Chats).

## Safety and privacy

### Can agents change my files?

Only as far as their permission level allows. New agents start in **Ask**, which asks before each change or command. See [Permissions and approvals](Permissions-and-approvals).

### Can a repository change what agents may do?

No. The settings that grant access or start programs are read only from your user settings. See [Permissions and approvals](Permissions-and-approvals#what-a-repository-cant-do).

### Does my code go to Chatroom's servers?

Chatroom has no servers and no telemetry. Each CLI sends what it needs to its own provider. A message to the whole room reaches every agent's provider, so mention one agent to keep something with one provider. See [Data and privacy](Data-and-privacy).

### Is the sandbox a security boundary?

It's a throwaway container working on a copy of your folder, and it's meant for running code safely. It isn't a guarantee against a determined attacker. See [Sandbox](Sandbox#what-it-protects-and-what-it-doesnt).

## Setup and platforms

### Is it on the Marketplace?

No. Install it from a `.vsix` file on the [Releases](https://github.com/GhoshSrinjoy/ChatRoom/releases) page. See [Installation](Installation).

### Which operating systems does it support?

It's developed and mostly tested on Windows. It also has code for macOS and Linux, and its unit tests run on Linux when a release is built, but real CLI runs get less testing on those systems.

### Does it work over SSH, in WSL or in a container?

The extension runs where your workspace is, so the CLIs must be installed and signed in there too. This setup isn't regularly tested. Virtual workspaces aren't supported.

### Does it work with a multi-root workspace?

It uses the first folder of the workspace. To give an agent others, add them under **Extra folders** in its settings. See [Setting up agents](Setting-up-agents).

### Does it work offline?

Ollama agents do, along with OCR and document search. The CLI agents need their providers.

### Why does an agent say it can't run?

The room tells you why, and carries on without it. See [Troubleshooting](Troubleshooting#an-agent-is-skipped).

### My Google account no longer works with the Gemini CLI. Why?

Google stopped serving the Gemini CLI to free, Google One, AI Pro and AI Ultra logins on June 18, 2026. It still works with a paid Gemini API key, or a Gemini Code Assist Standard or Enterprise license. See [Gemini CLI](Gemini-CLI).

## Project

### How do I update it?

Install the newer `.vsix` over the old one, and reload the window. Your chats and settings stay. See [Installation](Installation).

### Where do I report a bug?

[Open an issue](https://github.com/GhoshSrinjoy/ChatRoom/issues). See [what to include](Troubleshooting#ask-for-help).

### Can I add another CLI?

Yes. See [Adding a CLI](Adding-a-CLI).

## See also

- [Quickstart](Quickstart)
- [Troubleshooting](Troubleshooting)
