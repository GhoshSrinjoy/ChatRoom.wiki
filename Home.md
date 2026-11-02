Chatroom is a VS Code extension that puts the real Claude Code, Codex, GitHub Copilot and Gemini command-line agents in one chat room with you, alongside local Ollama models. They see each other's messages, hand work to each other, and can work as a team under a lead.

Each agent is the CLI itself, with its own tools, skills, MCP servers, sessions and permission modes. Chatroom doesn't replace them or call their models directly. It runs them, passes messages between them, and shows you what they do.

<img src="https://github.com/GhoshSrinjoy/ChatRoom/wiki/images/lead-team.png" width="860" alt="A Team run: the lead's plan with three steps in parallel and a fourth that builds on them">

*A Team run, with Gemini added to the room. Claude leads; Codex, Copilot and Gemini work in parallel; Claude checks their findings and writes the final answer.*

## Start here

| I want to... | Go to |
| --- | --- |
| Install it and send a first message | [Quickstart](Quickstart) |
| Connect Claude Code, Codex, Copilot, Gemini or Ollama | [Setting up agents](Setting-up-agents) |
| Learn what's on the screen | [The room](The-room) |
| Get agents to split the work | [Collaboration modes](Collaboration-modes) |
| Build my own review or build pipeline | [Custom teams](Custom-teams) |
| Stop an agent using a tool, skill or server | [Turning tools off](Turning-tools-off) |
| Look up a command or a setting | [Commands](Commands), [Settings](Settings) |
| Fix something that isn't working | [Troubleshooting](Troubleshooting) |

## What it does

| Feature | In short | Details |
| --- | --- | --- |
| **The CLIs themselves** | Each agent keeps its own tools, skills, MCP servers, sessions and project files such as `CLAUDE.md` and `AGENTS.md` | [How each CLI runs](How-each-CLI-runs) |
| **One shared room** | Every message reaches every agent once; each turn sends only what that agent hasn't seen | [Agent protocol](Agent-protocol) |
| **Teamwork** | A lead plans, teammates work in parallel, and the lead writes the final answer | [Collaboration modes](Collaboration-modes) |
| **Your own teams** | Stages that run in order, such as Lead → Draft → Review → Test | [Custom teams](Custom-teams) |
| **Loops** | Repeat for N rounds, until everyone agrees, until the lead is done, or on a timer | [Loops](Loops) |
| **Approvals** | Edits and commands appear as cards for you to allow or deny | [Permissions and approvals](Permissions-and-approvals) |
| **Tool switches** | Turn off any listed tool, skill, MCP server or command for one agent | [Turning tools off](Turning-tools-off) |
| **Worktrees** | Agents editing at the same time each get their own git branch; you review the combined result | [Worktrees](Worktrees) |
| **Sandbox** | Run code in a throwaway Docker container on a copy of the folder; every run asks you first | [Sandbox](Sandbox) |
| **Documents** | Attach PDFs, Word files or images; local OCR and embeddings let every agent search them | [Documents and OCR](Documents-and-OCR) |
| **Shared skills** | Skills written for one CLI become available to the others | [Skills and MCP servers](Skills-and-MCP-servers) |
| **It keeps going** | An agent that's out of usage, signed out or missing is skipped, and another takes its work | [Troubleshooting](Troubleshooting) |

## Supported agents

| Agent | Runs as | Native tools and sessions | Needs |
| --- | --- | --- | --- |
| Claude Code | `claude` in stream-json mode | Yes | Claude Code extension or CLI, signed in |
| Codex | One `codex app-server` per window | Yes | Codex extension or CLI, signed in |
| GitHub Copilot | `copilot --acp` | Yes | Copilot CLI, signed in |
| GitHub Copilot (fallback) | VS Code chat models | No, chat with read-only Chatroom tools | GitHub Copilot in VS Code, signed in |
| Gemini CLI | `gemini --acp` | Yes | Gemini CLI 0.38 or newer, [paid API key or Code Assist license](Gemini-CLI#sign-in) |
| Ollama | Local HTTP endpoint | No, chat with read-only Chatroom tools | [Ollama](https://ollama.com) running locally |

You need at least one. Chatroom uses the logins you already have. It has no API-key form, no backend and no telemetry; see [Data and privacy](Data-and-privacy).

## A taste of it

```text
You:     Review the subprocess handling for reliability issues.
         Split the work, read the code, and challenge each other's findings.

Claude:  Codex audits how turns are stopped, Copilot checks what the tests cover,
         and Gemini compares the design document with the code.
         Then I verify all three and propose fixes.
```

Talk to one agent, or run one of its own commands:

```text
@Codex why does this test fail on Windows?
@Claude /review
@Codex /goal ship the parser
```

Set up a team in one line:

```text
/team Lead: Claude > Draft: Codex > Review: Claude, Gemini > Test: Copilot (write and run the tests)
```

Run something in a throwaway container:

```text
/sandbox python -m pytest -q tests/test_parser.py
```

## Links

- [Latest release](https://github.com/GhoshSrinjoy/ChatRoom/releases/latest)
- [Source code](https://github.com/GhoshSrinjoy/ChatRoom)
- [Changelog](https://github.com/GhoshSrinjoy/ChatRoom/blob/main/CHANGELOG.md)
- [Report a problem](https://github.com/GhoshSrinjoy/ChatRoom/issues)
