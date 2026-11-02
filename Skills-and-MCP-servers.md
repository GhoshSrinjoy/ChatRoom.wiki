Share skills between the CLIs, and give every agent the same MCP servers.

## Shared skills

A skill is a folder with a `SKILL.md` file. Each CLI loads skills from its own folders. Chatroom finds them all and makes them available to the other CLIs, so a skill written for one works for all of them.

Turn sharing on or off for a chat with the switch in the **Tools** tab, or for new rooms:

```json
{ "chatroom.shareSkills": true }
```

### Where skills are found

| Folder | Native to |
| --- | --- |
| `~/.claude/skills` | Claude Code |
| `<workspace>/.claude/skills` | Claude Code, Copilot |
| `~/.claude/plugins/**/skills` | Claude Code |
| `~/.agents/skills` (and nested folders) | Codex, Copilot, Gemini |
| `<workspace>/.agents/skills` | Codex, Copilot, Gemini |
| `~/.codex/skills` | Codex |
| `<workspace>/.codex/skills` | Codex |
| `<workspace>/.github/skills` | Copilot |
| `~/.copilot/skills` | Copilot |
| `~/.gemini/skills` | Gemini |
| `<workspace>/.gemini/skills` | Gemini |

Hidden folders are skipped, and up to 500 skills are read.

### How other CLIs get them

| CLI | How a skill from elsewhere reaches it |
| --- | --- |
| Claude Code | A generated plugin, passed with `--plugin-dir` |
| Codex | Extra skill folders, set through its app server |
| Copilot CLI | A generated folder of links, passed with `--add-dir` |
| Gemini CLI | The skill's folder, passed with `--include-directories`, and the index below |

Every agent also gets an index file listing all the skills, and the room framing tells it to open a `SKILL.md` from there when one fits. Nothing is written to your skill folders.

### Write a skill

```text
.agents/skills/release-notes/SKILL.md
```

```markdown
---
name: release-notes
description: Write release notes from the commits since the last tag. Use when asked for a changelog or release notes.
---

# Release notes

1. List the commits since the last tag with `git log`.
2. Group them into Added, Changed and Fixed.
3. Write one plain sentence per change.
```

Run **Chatroom: Refresh Connections** and it appears in the **Tools** tab. Putting it in `.agents/skills` makes it native to Codex, Copilot and Gemini at once.

Call it directly as a command, where the CLI offers skills as commands:

```text
@Claude /release-notes
```

Or just describe the task, and the agent picks the skill.

To stop one agent using a skill, see [Turning tools off](Turning-tools-off).

## MCP servers

Each CLI keeps the MCP servers from its own configuration. On top of those, `chatroom.sharedMcpServers` gives servers to every native agent, in Claude's `.mcp.json` format. Set it in your **user** settings; a workspace can't add servers.

```json
{
  "chatroom.sharedMcpServers": {
    "docs": {
      "command": "npx",
      "args": ["-y", "@acme/docs-mcp"],
      "env": { "DOCS_TOKEN": "..." }
    },
    "tickets": {
      "type": "http",
      "url": "https://mcp.example.com/tickets",
      "headers": { "Authorization": "Bearer ..." }
    }
  }
}
```

| Field | Type | Notes |
| --- | --- | --- |
| `command` | string | A server started as a process |
| `args` | array of strings | Optional |
| `env` | object | Optional |
| `url` | string | An HTTP server, `http://` or `https://` |
| `headers` | object | Optional, for HTTP servers |

Rules:

- A name can use letters, numbers, `_`, `.` and `-`, up to 64 characters.
- Names starting with `chatroom` are reserved.
- For Codex, a name containing a dot can't be expressed in its config, so that server is skipped.

An agent picks up changes the next time its CLI starts. Press **Refresh** on its card to see them.

### See what an agent has

The **Tools** tab lists each agent's servers with a status dot and tool count. For Codex:

```text
@Codex /mcp
```

### Turn servers off

- One server, for one agent: click it in the **Tools** tab. See [Turning tools off](Turning-tools-off).
- All of an agent's own servers: clear **Advanced > Use my MCP servers** in its settings. Room tools keep working. For Copilot, this turns off its built-in servers.

## Room tools

Every native agent also gets Chatroom's own tools for documents, OCR, search, worktrees and the sandbox. See [Room tools](Room-tools).

## See also

- [Turning tools off](Turning-tools-off)
- [Room tools](Room-tools)
- [Settings](Settings)
