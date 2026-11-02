Set up your own stages that run in order, such as Lead → Drafting → Review → Testing. Each stage has one or more agents, and each stage sees the work of the stages before it.

## Set one up in one line

```text
/team Lead: Claude > Draft: Codex > Review: Claude, Copilot > Test: Codex (write and run the tests)
```

This uses the team in the current room straight away and switches the room to **Custom team** mode.

| Part | Syntax | Example |
| --- | --- | --- |
| Stage | `Name: agents` | `Review: Claude, Gemini` |
| Between stages | `>`, `->`, `→`, `\|`, `;` or a new line | `Lead: Claude > Draft: Codex` |
| Several agents | `,`, `+`, `&` or `and` | `Claude and Gemini` |
| A task | `(...)` at the end of a stage | `Test: Codex (write and run the tests)` |
| Lead stage | Name it `Lead`, `Leads`, `Leader` or `Leaders` | `Leads: Claude` |

Agents are matched by display name, or by client name when exactly one enabled agent uses that client. A name with spaces needs no quotes here: `Review: Claude Deep`.

## Save and reuse it

```text
/team save Ship it
/team Ship it
/team
/team edit
/team delete Ship it
/team off
```

| Command | What it does |
| --- | --- |
| `/team` | Shows this room's team, your saved teams and the templates |
| `/team save <name>` | Saves this room's team |
| `/team <name>` | Uses a saved team or a template |
| `/team edit` | Opens the team builder |
| `/team delete <name>` | Deletes a saved team (`remove` also works) |
| `/team off` | Goes back to Team mode |

## Use the team builder

Open it with `/team edit`, **Team chip > Edit team...**, **Room setup**, or **Models and defaults**.

<img src="images/team.png" width="760" alt="The team builder with three stages: Leads, Drafting and Review">

Each stage has:

| Field | What it does |
| --- | --- |
| Name | Shown on the stage's messages |
| Lead | The stage sets up the work for the stages after it, or answers directly |
| Agents | Who works in this stage |
| Run | **Together** (parallel) or **One after another** (relay), when it has several agents |
| Models | Each agent's own, or the Planning, Drafting or Review routing |
| Task | An optional short instruction |

**The lead writes the final answer** adds a last turn after the final stage. **Use in this room** applies the team, and **Save to my teams** keeps it for every room.

## How a run goes

1. Stages run in order, and only one stage runs at a time.
2. Agents in a stage work together or in turn, as you set it.
3. Each stage sees what the earlier stages produced, so a later stage works on the files an earlier one changed.
4. A **lead stage** sets up the work. If it can answer by itself, it answers and ends with `[DONE]`, and the run stops there.
5. If the team has a final answer, the first lead writes it.

The status line shows progress, for example `Custom team · stage 2/3: Drafting`.

### When a stage's agents can't run

A stage whose agents can't run is taken by the lead, or the next available agent, and that agent is told it's standing in. The room posts one notice and continues:

<img src="images/team-run.png" width="340" alt="A custom team run where Codex is out of usage and Claude takes its stage">

## Save a team in settings

Saved teams live in `chatroom.teams`, so you can edit them directly and share them. In `settings.json`:

```json
{
  "chatroom.teams": [
    {
      "name": "Ship it",
      "wrapUp": true,
      "stages": [
        { "name": "Leads", "agents": ["Claude"], "lead": true },
        { "name": "Coding", "agents": ["Codex", "Copilot"], "run": "parallel", "preset": "drafting" },
        { "name": "Testing", "agents": ["Gemini"], "task": "Write and run tests for the change" },
        { "name": "Review", "agents": ["Claude"], "run": "relay", "preset": "review" }
      ]
    }
  ]
}
```

| Field | Type | Default | Notes |
| --- | --- | --- | --- |
| `name` | string | | Required; up to 40 characters |
| `wrapUp` | boolean | `true` if any stage leads | The first lead writes the final answer |
| `stages` | array | | Up to 8 |
| `stages[].name` | string | `Stage N` | Up to 40 characters |
| `stages[].agents` | array of strings | | Up to 8 per stage; a stage with none is dropped |
| `stages[].run` | `parallel` or `relay` | `parallel` | |
| `stages[].lead` | boolean | `true` if the name starts with Lead | |
| `stages[].task` | string | | Up to 500 characters |
| `stages[].preset` | `planning`, `drafting` or `review` | Each agent's own model | See [Models](Models-effort-and-sessions#presets) |

## Templates

These ship with Chatroom. A saved team with the same name replaces the template.

| Template | Stages | Final answer |
| --- | --- | --- |
| Lead, draft, review | Leads (Claude) → Drafting (Codex) → Review (Claude, Copilot) | Yes |
| Build and test | Leads (Claude) → Coding (Codex) → Testing (Copilot) → Review (Claude) | Yes |
| Draft and review | Drafting (Codex) → Review (Claude) | No |

```text
/team Build and test
```

## Examples

A cheap draft and a careful review:

```text
/team Draft: Claude Fast > Review: Claude Deep (check it against the code)
```

Two independent reviews, then a decision:

```text
/team Review: Codex, Gemini (review for bugs) > Decide: Claude (say which findings are real)
```

A build pipeline that tests in isolation:

```text
/team Lead: Claude > Code: Codex > Test: Copilot (run the tests with sandbox_run) > Review: Claude
```

## See also

- [Collaboration modes](Collaboration-modes)
- [Loops](Loops): repeat a team until it's done.
- [Worktrees](Worktrees): agents in the same stage editing at the same time.
