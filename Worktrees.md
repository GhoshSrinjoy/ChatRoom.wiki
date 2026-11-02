Give an agent its own git worktree and branch, so agents editing at the same time can't overwrite each other, and nothing reaches your files until you say so.

Worktrees are optional and off by default. They need the folder to be a git repository.

## Turn them on

| Mode | Who gets a worktree |
| --- | --- |
| **Off** (default) | Nobody. Agents share your folder, protected by approvals and one editor at a time |
| **Auto** | Agents that edit without asking (Auto-edit or Full access), when another agent could edit at the same time (Parallel, Team or a custom team). Relay and mentions run one agent at a time, so they stay in your folder |
| **Always** | Every agent that can edit |
| **Per agent** | **Work in its own worktree** in the agent's settings |

Set the mode in **Room setup**, the **Team** chip, or with a command:

```text
/worktrees auto
/worktrees always
/worktrees off
/worktrees status
```

For every room:

```json
{ "chatroom.worktrees": "auto" }
```

An agent in Full access can also turn this on for itself with the `isolate_workspace` [room tool](Room-tools).

## How it works

1. **Starting point.** The first isolated turn snapshots your folder, including uncommitted and untracked files, without touching your files or git index. Every worktree starts from that snapshot.
2. **Own branch.** Each isolated agent works in `chatroom/<room>/<agent>`, in a folder under VS Code's storage, outside your repository. Its CLI runs there, so its session restarts once, with the room history.
3. **Checkpoints.** After every turn, its work is committed to its branch, so each turn has a diff and nothing is lost if VS Code closes.
4. **Combining.** After every stage (custom team), before the lead's final answer (Team), after every round (Parallel) and at the end of each message, Chatroom merges the branches. If two agents changed the same lines, the agent whose branch conflicts gets one merge turn to resolve it. If that fails, you decide.
5. **Your decision.** A **Changes** card shows every file and its line counts.

<img src="images/changes.png" width="340" alt="Two agents with branch icons on their pills, and the Changes card with four files, Review diff, Apply to my folder, Keep as branch and Discard">

| Button | Command | What it does |
| --- | --- | --- |
| **Review diff** | | Opens the combined diff |
| **Apply to my folder** | `/worktrees apply` | Writes the changes into your files without committing or staging them, and keeps edits you made meanwhile. Parts that clash with your edits are skipped and listed |
| **Keep as branch** | `/worktrees keep [name]` | Saves the result as `chatroom/kept/<name>` |
| **Discard** | `/worktrees discard` | Deletes it |

Afterwards, the worktrees and branches are removed. To apply clean results automatically:

```json
{ "chatroom.worktreeAutoApply": true }
```

## Dependencies and ignored files

A worktree is a checkout of the tracked files. Ignored files aren't there, so dependencies need attention:

```json
{
  "chatroom.worktreeCopy": [".env"],
  "chatroom.worktreeLinks": ["node_modules", ".venv"]
}
```

| Setting | What it does |
| --- | --- |
| `chatroom.worktreeCopy` | Copies these ignored files into each new worktree |
| `chatroom.worktreeLinks` | Links these folders into each worktree. They're shared by every agent, so an install in one affects all |

Paths are relative to the repository. Absolute paths and `..` are refused.

## Costs and benefits

| Benefit | Cost |
| --- | --- |
| Parallel edits can never overwrite each other | Each worktree is a full checkout: disk space, and a few seconds on large repositories |
| One review decision instead of a card per edit | Dependencies must be installed per worktree or linked |
| A checkpoint per turn: diffs, undo and an audit trail | Agents don't see each other's files until the room combines them |
| Undo is cheap: discard, or keep a branch and decide later | Merge turns on conflicts, and dev servers that each need their own port |

## Good to know

- **Your git hooks** don't run on Chatroom's checkpoints and merges. Applying writes plain changes into your folder, so your hooks run when you commit.
- **Linked folders are unlinked before removal.** On Windows, removing a worktree could otherwise follow a link and delete the shared folder's contents.
- **Leftovers.** Worktrees of rooms that no longer exist are swept on startup, or with **Clean up old worktrees** in the **Tools** tab, or `/worktrees cleanup`. A leftover holding unapplied work is kept as `chatroom/orphaned/<room>-<date>`.
- **Codex** trusts the project folder in `~/.codex/config.toml`, as it does when used directly. Entries for Chatroom's own worktree folders are removed during cleanup.
- **Windows path limit.** Git refuses worktrees whose internal path under `.git\worktrees` exceeds about 220 characters. Chatroom logs it, and that agent works in your folder.

## Example

Two agents add a feature at the same time, and you review one combined result:

```text
/worktrees always
/mode parallel
Add a CSV export to the report page, with tests. Codex writes the exporter, Claude writes the tests.
```

When they finish, the **Changes** card appears. Click **Review diff**, then **Apply to my folder**.

## See also

- [Permissions and approvals](Permissions-and-approvals#who-edits-when)
- [Commands](Commands#worktrees)
- [Settings](Settings#worktrees)
