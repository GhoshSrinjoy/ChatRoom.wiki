Exactly how Chatroom finds, starts and talks to each CLI. You don't need this to use Chatroom; it helps with debugging and with checking what an agent is allowed to do.

## Overview

| | Claude Code | Codex | Copilot CLI | Gemini CLI |
| --- | --- | --- | --- | --- |
| Protocol | Stream-JSON over stdio | JSON-RPC app server | Agent Client Protocol | Agent Client Protocol |
| Processes | One per agent per room | One per window | One per agent per room | One per agent per room |
| Sessions | Session id, `--resume` | Thread id, `thread/resume` | `session/load` | `session/load` |
| Room tools | In-process MCP | Dynamic tools | HTTP MCP on loopback | HTTP MCP on loopback |
| Minimum version | None enforced | None enforced | None enforced | 0.38 |

Chatroom never starts a CLI through a shell. npm shims are resolved to the real executable or JavaScript file.

## How a CLI is found

| CLI | Order |
| --- | --- |
| Claude Code | `chatroom.claudePath` if changed; otherwise the `anthropic.claude-code` extension's runtime, then `claude` on `PATH` |
| Codex | `chatroom.codexPath` if changed; otherwise the `openai.chatgpt` extension's runtime, then `codex` on `PATH` |
| Copilot CLI | `chatroom.copilotPath` if changed; otherwise `copilot` on `PATH`. On Windows, also npm's global folder, then the WinGet link |
| Gemini CLI | `chatroom.geminiPath` if changed; otherwise `gemini` on `PATH`. On Windows, also npm's global folder |

Results are cached for 3 minutes. **Refresh connections** checks again.

## The environment

Variables from a parent agent or debugger are removed, so a Chatroom started from inside another agent doesn't confuse the CLIs. They include `CLAUDECODE`, the `CLAUDE_CODE_*` session variables, `AI_AGENT`, `TRACEPARENT`, `NODE_OPTIONS` and `DEBUG`.

| CLI | Set by Chatroom |
| --- | --- |
| All | `NO_COLOR=1` |
| Claude Code | `CLAUDE_CODE_ENTRYPOINT=sdk-ts` |
| Codex | `RUST_LOG=warn`, unless you set it |
| Copilot CLI | `COPILOT_AUTO_UPDATE=false`; `GH_TOKEN` and `GITHUB_TOKEN` removed unless `chatroom.copilotUseEnvToken` is on |
| Gemini CLI | `GEMINI_CLI_NO_RELAUNCH=true`, `GEMINI_CLI_TRUST_WORKSPACE=true`, `NO_BROWSER=true`, so a CLI in the background never opens a sign-in page |

## Claude Code

```text
claude -p --input-format stream-json --output-format stream-json --verbose
  --include-partial-messages --permission-prompt-tool stdio
  --permission-mode <mode> --thinking-display summarized
  --session-id <id>        (or --resume <id>)
```

| Option in Chatroom | Adds |
| --- | --- |
| Full access | `--allow-dangerously-skip-permissions` |
| Model | `--model <model>` |
| Effort | `--effort <level>` |
| Thinking off | `--thinking disabled` |
| Shared skills | `--plugin-dir <generated plugin>`, `--add-dir <index folder>` |
| Extra folders | `--add-dir <folder>` |
| Shared MCP servers | `--mcp-config <json>` |
| Use my MCP servers off | `--strict-mcp-config` |
| Use project settings off | `--setting-sources user` |
| Use skills off | `--disable-slash-commands` |
| Web search off, or items turned off | `--disallowedTools <list>` |
| A skill turned off | `--settings {"skillOverrides":{...}}` |
| Custom agent | `--agent <name>` |

| Level | `--permission-mode` |
| --- | --- |
| Plan | `plan` |
| Ask | `default` |
| Auto-edit | `acceptEdits` |
| Full access | `bypassPermissions` |

A change to a start-up option restarts the process at the next turn, and the session continues.

## Codex

```text
codex app-server
```

One server runs per window, and each agent has a thread on it. The turn's options go in `thread/start` or `thread/resume`:

| Level | `approvalPolicy` | Sandbox |
| --- | --- | --- |
| Plan | `never` | `read-only`, with the plan collaboration mode |
| Ask | `on-request` | `read-only` |
| Auto-edit | `on-request` | `workspace-write`, with extra folders writable and no network |
| Full access | `never` | `danger-full-access` |

Thread config overrides:

| Option in Chatroom | Override |
| --- | --- |
| Always | `project_doc_fallback_filenames: ["CLAUDE.md"]` |
| Summary | `model_reasoning_summary` |
| Web search | `web_search: "live"` or `"disabled"` |
| Use project settings off | `project_doc_max_bytes: 0` |
| Shared MCP servers | `mcp_servers.<name>` |
| An MCP server turned off | `mcp_servers.<name>.enabled: false` |
| One tool of a server turned off | `mcp_servers.<server>.disabled_tools` |
| Built-in connectors turned off | `features.apps: false` |
| A built-in tool turned off | `features.shell_tool`, `features.view_image`, `features.goals`, `features.sleep_tool` or `features.multi_agent`: `false`; or `web_search: "disabled"` |
| A skill turned off | `skills.config` |
| Use my MCP servers off | `enabled: false` for each server in your `config.toml`, and `features.apps: false` |

An agent with several items turned off sends something like this:

```json
{
  "model_reasoning_summary": "auto",
  "web_search": "disabled",
  "project_doc_fallback_filenames": ["CLAUDE.md"],
  "mcp_servers.docs.enabled": false,
  "mcp_servers.tickets.disabled_tools": ["close_ticket"],
  "skills.config": [{ "name": "pdf", "enabled": false }]
}
```

A changed override makes the thread resume with it at the next turn. Room messages are added with `thread/inject_items`, and room tools arrive as `dynamicTools`. `CLAUDE.md` is read as a fallback project file, so a repository's instructions reach Codex too.

## Copilot CLI

```text
copilot --acp --no-auto-update --no-color --log-level warning
```

| Option in Chatroom | Adds |
| --- | --- |
| Shared skills | `--add-dir <generated folder>`, `--add-dir <index folder>` |
| Extra folders | `--add-dir <folder>` |
| Use project settings off | `--no-custom-instructions` |
| Use my MCP servers off | `--disable-builtin-mcps` |
| A tool turned off | `--excluded-tools=<name>` |
| An MCP server turned off | `--disable-mcp-server=<name>`, and left out of the session |
| A skill turned off, or a command with a skill's name (CLI 1.0.92 or newer) | `--plugin-dir <generated plugin>` |
| Full access, when the session has no allow-all option | `--allow-all` |

The model, mode, effort and custom agent are set on the session with `session/set_config_option`, `session/set_model` and `session/set_mode`.

If the Copilot CLI isn't installed, Copilot runs through VS Code's chat models instead, with Chatroom's read-only tools. Choose in the agent's settings under **Copilot runtime**: **Automatic**, **Copilot CLI** or **VS Code chat model**.

## Gemini CLI

```text
gemini --acp --policy <policy file>
```

| Option in Chatroom | Adds |
| --- | --- |
| Shared skills | `--include-directories <index folder>` and each skill's folder |
| Extra folders | `--include-directories <folder>` |
| Use my MCP servers off | `--allowed-mcp-server-names chatroom` |
| A server no rule can reach, turned off | `--allowed-mcp-server-names <every other server>` |
| A tool turned off | A deny rule in the policy file |
| An MCP server turned off | A deny rule with its `mcpName` and `toolName = "*"` |
| Web search off | Deny rules for `google_web_search` and `web_fetch` |
| Use skills off | A deny rule for `activate_skill` |

The model is set with `session/set_model` and the level with `session/set_mode`:

| Level | Mode |
| --- | --- |
| Plan | `plan`, or `default` if the CLI has plan mode off |
| Ask | `default` |
| Auto-edit | `autoEdit` |
| Full access | `yolo` |

The policy file lets room tools run without a card, and carries what you turned off. Its name comes from its content, so agents with the same rules share one file:

```toml
# Written by Chatroom for one run of the Gemini CLI.

[[rule]]
mcpName = "chatroom"
toolName = "search_documents"
decision = "allow"
priority = 900
```

See [Gemini CLI](Gemini-CLI) for how sign-in works.

## Ollama

Ollama isn't a CLI agent. Chatroom calls `chatroom.ollamaUrl` over HTTP, on loopback only, and runs a read-only tool loop itself. Each turn sends the recent conversation, up to `chatroom.contextTokens`.

## How tool lists are read

Codex, Copilot and Gemini report no list of their built-in tools, but each sends one with its model requests. So Chatroom reads it once per CLI version (and per model for Codex), in the background, and remembers it.

| Step | What happens |
| --- | --- |
| 1 | Create an empty folder and an empty home in the system's temp folder |
| 2 | Start a stand-in for the model service and a proxy that refuses everything, both on `127.0.0.1` |
| 3 | Start the CLI there, with `HOME`, `USERPROFILE` and its own home variable (`CODEX_HOME`, `COPILOT_HOME`, `GEMINI_CLI_HOME`) pointing at the empty home |
| 4 | Remove every login and key from its environment, and every proxy setting |
| 5 | Send "Hello" and take the tool names from the first request that has them |
| 6 | Stop the CLI and delete both folders |

A Gemini read also selects the API key sign-in with a placeholder key, turns off telemetry, and sets `NO_BROWSER`. A Codex read runs twice, the second time with every switch on, to see which tools they really remove.

The CLIs do try to reach out while starting, for update checks and telemetry: `play.googleapis.com`, `api.individual.githubcopilot.com`, `chatgpt.com` and `github.com` in the versions tested. The proxy refuses all of it, and the system's connection table showed no direct connections.

## Stopping

| Event | What happens |
| --- | --- |
| **Stop** | Sends each CLI's own interrupt. After 5 seconds, the turn ends anyway and the CLI's process is killed. Codex's shared server keeps running |
| No activity for `chatroom.turnTimeoutSeconds` | The turn stops. Waiting for you doesn't count |
| Idle for `chatroom.idleSessionMinutes` | The process stops; the session resumes on the next turn |
| Switching chats | The previous chat's processes stop; their sessions resume later |
| Closing VS Code | All processes stop |

On macOS and Linux, a stop reaches the CLI's whole process group. On Windows, it uses `taskkill /T`.

## See also

- [Agent protocol](Agent-protocol)
- [Permissions and approvals](Permissions-and-approvals)
- [Adding a CLI](Adding-a-CLI)
