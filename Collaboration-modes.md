Chatroom has four ways for agents to work together. The mode decides what happens to a message that doesn't mention anyone.

| Mode | How it works | Good for |
| --- | --- | --- |
| **Team** (default) | A lead answers or splits the work; teammates work in parallel; the lead writes the final answer | Most work |
| **Relay** | Agents reply in turn, each building on the replies before it | Refining one answer step by step |
| **Parallel** | Agents answer the same snapshot at the same time; the next round sees every reply | Independent opinions |
| **Custom team** | Your own stages, in order | Repeatable pipelines; see [Custom teams](Custom-teams) |

## Choose a mode

Use the **Team** chip in the composer, **Room setup**, or a command:

```text
/mode team
/mode relay
/mode parallel
/mode custom
```

<img src="images/team-popover.png" width="340" alt="The Team chip popover with the modes, your team and the lead">

To change the mode for new rooms:

```json
{ "chatroom.executionMode": "orchestrated" }
```

| Setting value | Mode |
| --- | --- |
| `orchestrated` | Team |
| `sequential` | Relay |
| `parallel` | Parallel |
| `pipeline` | Custom team, using your first saved team or template |

You can't change the mode during a run, and `/mode custom` needs a [team](Custom-teams) to be set up first. A message that mentions agents goes only to them, whatever the mode.

## Team

1. The lead reads your message.
2. If it can answer well alone, it does, and the run ends.
3. Otherwise it brings in teammates, in one of two ways.
4. When they finish, the lead writes the final answer, crediting who found what.

**Simple split.** The lead ends its reply with one line per teammate, and they work in parallel:

```text
This touches the parser and its tests, so I'll split it.

@Codex fix the tokenizer so it keeps comments.
@Copilot add a test for a comment at the end of a file.
```

**A plan with dependencies.** When some steps need others first, the lead ends with a step plan. Chatroom draws it as a plan card:

```text
<chatroom-plan>{"steps":[
  {"id":"s1","agent":"Codex","task":"List every way a stopped CLI could keep a turn waiting.","after":[]},
  {"id":"s2","agent":"Copilot","task":"List the cancellation cases the tests don't cover.","after":[]},
  {"id":"s3","agent":"Claude","task":"Verify s1 and propose fixes that close the gaps from s2.","after":["s1","s2"]}
]}</chatroom-plan>
```

A step starts when every step in `after` is done. It receives only the outputs it builds on, so agents don't all repeat the same work. A plan has at most 8 steps. See [Agent protocol](Agent-protocol#step-plans) for the format.

<img src="images/final-answer.png" width="760" alt="The lead's final answer after the team's steps">

### Choose the lead

```text
/lead Claude
```

Or use the **Team** chip, **Room setup**, or **Make Claude the lead** in an agent's settings. Without a choice, the first enabled agent leads.

### More than one wave

With `/loop N`, the lead may delegate again, up to N waves. See [Loops](Loops#rounds).

### When someone can't run

A lead that can't run hands the message to the next agent. A step for an agent that can't run goes to another agent. The room posts a notice and carries on. See [Troubleshooting](Troubleshooting#an-agent-is-skipped).

## Relay

Agents reply one at a time in the team strip's order, and each sees the replies before it. It's useful when each answer should improve the last:

```text
/mode relay
Draft release notes for the changes on this branch. Each of you, improve the previous draft.
```

## Parallel

Every agent answers the same snapshot at the same time, so they can't copy each other. The next round sees all the replies:

```text
/mode parallel
/loop 2
Should this service use a queue or a cron job? Give your own view first, then respond to the others.
```

## How many run at once

At most 3 agents or steps run at a time by default. Change it in the **Usage** tab, or set it for new rooms (1 to 4):

```json
{ "chatroom.maxParallelAgents": 3 }
```

Agents that edit without asking (Auto-edit or Full access) still edit one at a time, unless each has its own [worktree](Worktrees). Plan and Ask agents keep running in parallel.

## See also

- [Custom teams](Custom-teams)
- [Loops](Loops)
- [Agent protocol](Agent-protocol)
