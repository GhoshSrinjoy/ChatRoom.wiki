See what each agent uses, and set limits so a run can't use more than you want.

## See usage

Click the grid icon beside the room title, then **Usage**.

<img src="images/usage.png" width="340" alt="The Usage tab with tokens by agent">

| Figure | What it means |
| --- | --- |
| Tokens used | The chat's total, split into new tokens and cached re-reads |
| Input and output | Per agent |
| Cache read | Tokens re-read from the CLI's cache, usually much cheaper |
| Requests | Model requests |
| Provider reported | Cost, when the CLI reports it |
| Context | How full the agent's session is |
| Account quota | Rate-limit windows, when the CLI reports them |

`~` marks an estimate.

| CLI | What it reports |
| --- | --- |
| Claude Code | Tokens and cost |
| Codex | Token totals per turn and rate-limit windows |
| Copilot CLI | Usage, when its CLI provides it |
| Gemini CLI | Tokens per turn |
| Ollama and VS Code chat models | Estimates or local counts |

Cost is a client-reported estimate, not a bill.

## Limit tokens per message

An optional safety stop, off by default. In **Usage > Conversation limits**, choose **Token limit per message**.

It counts new tokens (input minus cached re-reads, plus output) from when you send a message or press **Resume**. When it's reached, the room pauses, and **Resume** continues.

## Limit a loop

Loops have their own caps for runs, minutes and new tokens. See [Loops](Loops#caps).

## Limit parallel work

**Usage > Parallel agent limit** sets how many agents or steps run at once, from 1 to 4. Fewer at once uses tokens more slowly.

## Limit a turn

A turn stops after 300 seconds without any activity. Time waiting for your approval doesn't count.

```json
{ "chatroom.turnTimeoutSeconds": 300 }
```

## Reduce what agents use

| Do this | Why it helps |
| --- | --- |
| Mention one agent instead of the whole room | Only it runs |
| Turn off agents you don't need in this chat | Fewer turns |
| Use Team mode for simple questions | The lead can answer alone |
| Use a Drafting model for first passes | See [presets](Models-effort-and-sessions#presets) |
| `/compact` a long session | Frees context |
| Avoid ⚡ Ultra unless you need it | It can use many times more tokens |

Native sessions keep their own history, so Chatroom sends each agent only the messages it hasn't seen. Once a session exists, the size of the room's history doesn't add to every turn.

## See also

- [Models, effort and sessions](Models-effort-and-sessions)
- [Loops](Loops)
