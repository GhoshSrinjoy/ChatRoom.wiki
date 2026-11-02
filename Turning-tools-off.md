Stop one agent using a tool, a skill, an MCP server or a command, without touching your CLI's settings.

## Turn something off

1. Click the grid icon beside the room title, then **Tools**.
2. Find the agent's card.
3. Click an item. It's struck through, and the label counts it, such as `Tools (30 · 2 off)`.

Click it again to turn it back on.

<img src="images/tool-switches.png" width="360" alt="Claude's card in the Tools tab with tools, a skill, an MCP server and commands struck through, and the commands list open">

**+N more** opens the rest of a long list, and **Show fewer** closes it.

A change applies from the agent's next turn. Its CLI restarts if it has to, and its session continues.

Turned-off items are saved with that agent in that room. A new room starts with everything on. Nothing is written to your CLI settings files.

## What each CLI can turn off

| Item | Claude Code | Codex | Copilot CLI | Gemini CLI |
| --- | --- | --- | --- | --- |
| Tool | Yes | Most; see [Codex](#codex-built-in-tools) | Yes | Yes |
| Tool by typed name | Yes | No | Yes | Yes |
| One skill | Yes | Yes | Yes, from CLI 1.0.92 | Yes |
| MCP server | Yes | Yes | Yes | Yes |
| Command | Chatroom stops offering and forwarding it | Same | Same | Same |

An item that can't be turned off has no button. A tool like that is dimmed.

## Where the tool lists come from

| CLI | Its list |
| --- | --- |
| Claude Code | It reports its tools after the first turn |
| Codex, Copilot CLI, Gemini CLI | They don't report their built-in tools, so Chatroom reads them, once per CLI version |

<img src="images/gemini-tools.png" width="360" alt="Gemini's card in the Tools tab with its tools listed, two of them turned off, and one skill turned off">

To read a list, Chatroom starts the CLI once in the background, in an empty folder with an empty home and no logins, against a local stand-in for its model service. It takes the list from the CLI's first request, then stops it. A local proxy refuses anything else the CLI tries to reach, so nothing leaves your machine, no tokens are used and no window opens. It takes a second or two.

If a read fails, the reason is in **Activity** and you can still type names. **Refresh connections** tries again; otherwise it's tried again an hour later. See [How each CLI runs](How-each-CLI-runs#how-tool-lists-are-read).

## Turn off a tool by name

Some tools aren't in those lists, such as those from Copilot or Gemini extensions, or Claude Code's before its first turn. For Claude Code, Copilot and Gemini, you can type a name under **Tools**.

| CLI | Example names |
| --- | --- |
| Claude Code | `Bash`, `Edit`, `Write`, `WebFetch`, `WebSearch`, `Task`, `mcp__docs__search` |
| Copilot CLI | `powershell`, `view`, `create`, `edit`, `grep`, `glob`, `web_fetch`, `task`, `skill` |
| Gemini CLI | `run_shell_command`, `write_file`, `replace`, `read_file`, `grep_search`, `glob`, `web_fetch`, `google_web_search`, `invoke_agent` |

These names come from the CLI versions tested and can change, and the lists show what your version really has. On other systems a tool may have another name; Copilot's shell tool is `powershell` on Windows, for example. A name the CLI doesn't know does nothing.

## Common recipes

**Keep an agent from running commands:**

```text
Claude Code:  Bash            (and PowerShell on Windows)
Codex:        exec_command    (write_stdin goes off with it)
Copilot:      powershell
Gemini:       run_shell_command
```

Or use the **Plan** level, which keeps it read-only; see [Permissions and approvals](Permissions-and-approvals).

**Keep an agent off the web.** In its settings, set **Advanced > Web search** to **Off**. For Claude Code that removes `WebSearch` and `WebFetch`; for Gemini, `google_web_search` and `web_fetch`; for Codex, its web search.

**Turn off all of Copilot's skills.** Click the `skill` tool on its card.

**Turn off all MCP servers or skills.** In the agent's settings, under **Advanced**, clear **Use my MCP servers** or **Use skills and slash commands**. An option a CLI doesn't support is greyed out.

## Skills and commands together

- Turning a skill off under **Skills** also takes the slash command of the same name out of the `/` menu.
- Clicking a skill's command under **Commands** turns off the skill too, because otherwise the model could still use it.
- Clicking any other command only stops Chatroom offering and forwarding it.

A command that's off is refused, and the message says where to turn it back on:

```text
/review is turned off for Claude. Turn it back on in the Tools tab.
```

## Codex built-in tools

| Tools | Its switch |
| --- | --- |
| `exec_command`, `write_stdin` | `features.shell_tool`; they go off together |
| `view_image` | `features.view_image` |
| `create_goal`, `get_goal`, `update_goal` | `features.goals`; they go off together |
| `clock.sleep` | `features.sleep_tool` |
| `web_search` | `web_search` |

Codex accepts a key it doesn't know without complaint, so a renamed switch would look off while the tool stayed on. To prevent that, a read runs the CLI a second time with every switch on, and a tool only gets a button if it really goes away.

The rest have no switch and are dimmed, such as `apply_patch`, `exec`, `wait`, `request_user_input` and `collaboration.*`. To control edits, use the **Plan** or **Ask** level. What you see depends on the agent's model, because each one is offered different tools.

## What happens underneath

Each CLI's own switches do the work. You don't need to set these yourself.

### Claude Code

One `--disallowedTools` list, plus a per-process setting that hides a skill from the model:

```text
claude ... --disallowedTools "WebFetch,mcp__docs,Skill(skill:security-review)" \
           --settings "{\"skillOverrides\":{\"security-review\":\"off\"}}"
```

An MCP server's tools are removed from the model, though the server may still start.

### Codex

Per-thread config overrides. A changed override resumes the thread with it:

```json
{
  "features.shell_tool": false,
  "mcp_servers.docs.enabled": false,
  "mcp_servers.pathview.disabled_tools": ["run_model"],
  "skills.config": [{ "name": "pdf", "enabled": false }],
  "features.apps": false
}
```

`features.apps` turns off the built-in connectors server, which is switched as a whole. A server name containing a dot, a space or a quote can't be written in these overrides, so it can't be turned off this way.

### Copilot CLI

Flags, and servers Chatroom passes are left out of the session:

```text
copilot --acp ... --excluded-tools=web_fetch --disable-mcp-server=docs
```

For one skill, it adds `--plugin-dir` with a small generated plugin. Its hook refuses the skill for this one process:

```json
{
  "version": 1,
  "hooks": {
    "preToolUse": [{
      "type": "command",
      "matcher": "^skill$",
      "timeoutSec": 15,
      "powershell": "$env:ELECTRON_RUN_AS_NODE='1'; & '<VS Code>' '<refuse-skills.cjs>'",
      "bash": "ELECTRON_RUN_AS_NODE=1 '<VS Code>' '<refuse-skills.cjs>'"
    }]
  }
}
```

- **Why a hook.** The CLI's own `copilot skill disable` is global, and sessions over the protocol Chatroom uses ignore it.
- **What it costs.** Only skill calls start the hook, so other tools aren't held up. It runs with VS Code's own runtime, so Node.js doesn't need to be installed.
- **The model still sees the skill.** The CLI keeps listing it, so Chatroom tells the agent not to use it, and a call is refused.
- **If it can't start.** The CLI refuses every skill, and nothing else.

### Gemini CLI

A small policy file, passed with `--policy`. Denied tools are removed from what the model sees:

```toml
[[rule]]
toolName = "web_fetch"
decision = "deny"
priority = 999
denyMessage = "The user turned this off in Chatroom."

[[rule]]
mcpName = "docs"
toolName = "*"
decision = "deny"
priority = 999
denyMessage = "The user turned this off in Chatroom."

[[rule]]
toolName = "activate_skill"
argsPattern = "\"name\":\"pdf\""
decision = "deny"
priority = 999
denyMessage = "The user turned this off in Chatroom."
```

A policy rule can't reach a server whose name has a space or is very long, so such a server is left out of an `--allowed-mcp-server-names` list instead. That list also stops servers Chatroom can't name, such as ones from Gemini extensions.

## See also

- [Skills and MCP servers](Skills-and-MCP-servers)
- [Permissions and approvals](Permissions-and-approvals)
- [How each CLI runs](How-each-CLI-runs)
