How to choose models and effort, and how agents keep their sessions.

## Set an agent's model

Click its pill and choose **Model**, or use a command:

```text
@Claude /model opus
@Codex /model <model-id>
@Claude /model
```

The last form shows the current model. If a model isn't known, the message lists the ones that are. **Automatic / client default** uses whatever the CLI would use by itself.

Models come from each CLI. Claude Code and Codex report theirs at startup; Copilot and Gemini report theirs once the agent connects. Until then, `/model` says they aren't loaded yet. Click **Refresh** in the agent's settings to check.

## Presets

A room has one of three model routings: **Planning**, **Drafting** or **Review**. Switching applies that routing's model to every agent in the room. Set them in **Models and defaults** (the sliders icon at the top), or in settings:

```json
{
  "chatroom.modelDefaults": {
    "planning": { "claude": "opus", "codex": "gpt-5", "gemini": "gemini-2.5-pro" },
    "drafting": { "claude": "haiku", "codex": "gpt-5-mini" },
    "review": { "claude": "sonnet", "ollama": "llama3.2" }
  },
  "chatroom.defaultPreset": "planning"
}
```

The IDs above are examples; use the ones your CLI lists. An empty value lets Chatroom choose from the CLI's list. A [custom team](Custom-teams) stage can use its own routing too.

## Set effort

Use the **Effort** chip, the agent's settings, or a command:

```text
/effort high
@Codex /effort low
/effort default
```

Levels depend on the CLI and model. Those you may see are None, Minimal, Low, Medium, High, Extra high, Max and Ultra. An effort the new model doesn't support falls back to the CLI's default. Gemini has no effort levels.

For one message, use ✦ or ⚡; see [Talking to agents](Talking-to-agents#think-harder-and-ultra).

| Option | Agent settings | CLI |
| --- | --- | --- |
| Extended thinking | On or off | Claude Code |
| Reasoning summary | Auto, Concise, Detailed or None | Codex |
| Always use Ultra (session) | On or off, when the model supports it | Claude Code, Codex |

## Sessions

Each native agent keeps its own session with its CLI, and it persists with the chat. Because the CLI remembers its own replies, each turn sends only the room messages it hasn't seen.

| Situation | What happens |
| --- | --- |
| A window reload | The session resumes on the next turn |
| You switch chats, or an agent sits idle for 20 minutes | Its process stops; the session resumes on the next turn |
| A session can't be resumed | A new one starts with a bounded copy of the room history, and the room says so |
| An agent moves into a worktree | Its session restarts once, with the room history |

Change the idle time:

```json
{ "chatroom.idleSessionMinutes": 20 }
```

And the budget of room history a new session receives:

```json
{ "chatroom.contextTokens": 12000 }
```

### Continue a session in a terminal

In the agent's settings, **Copy resume command** gives you:

| CLI | Command |
| --- | --- |
| Claude Code | `claude --resume <id>` |
| Codex | `codex resume <id>` |
| Copilot CLI | `copilot --resume <id>` |
| Gemini CLI | `gemini --resume <id>` |

### See how full a session is

The ring in the composer shows the fullest session; hover or click it for each agent. `/status` lists everything:

```text
/status
```

```text
Claude · Claude Code 2.1.314 · sonnet · effort default · Ask · session 16032f18 · context 14%
Codex · Codex CLI 0.164.0 · default · effort default · Ask · session 019a2b1c · context 31%
```

### Free up context

```text
/compact
@Claude /compact focus on the parser work
```

This asks each native CLI to summarize its session. Gemini has no compact command over its protocol; it compresses its own session when it fills up.

### Start over

```text
/clear
@Codex /clear
```

The agents start new sessions and forget earlier messages. **New session** in an agent's settings does the same for that agent.

## See also

- [Usage and limits](Usage-and-limits)
- [How each CLI runs](How-each-CLI-runs)
