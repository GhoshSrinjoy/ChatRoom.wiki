Every command you can type in the composer. Type `/` to browse them, or `/help` for the list in the room.

## Room commands

These control Chatroom itself.

| Command | What it does | Takes `@Agent` |
| --- | --- | --- |
| `/help` | Lists the room commands | |
| `/new` | Opens a new chat | |
| `/export` | Saves the chat as Markdown | |
| `/stop` | Stops all running agents | |
| `/clear` | Starts fresh native sessions; agents forget earlier messages | Yes |
| `/compact [instructions]` | Summarizes each agent's native session to free context | Yes |
| `/status` | Shows sessions, models, effort, permissions and context use | Yes |
| `/model [model]` | Sets the mentioned agent's model, or shows it if you leave the model out | Required |
| `/effort <level>` | Sets reasoning effort for the mentioned agents, or all | Yes |
| `/permissions plan\|ask\|auto\|full` | Sets what agents may do without asking | Yes |
| `/mode team\|relay\|parallel\|custom` | Chooses how agents collaborate | |
| `/lead <agent>` | Chooses the lead and switches to Team mode | |
| `/team ...` | Sets up your own team | |
| `/loop ...` | Repeats the room's work | |
| `/worktrees ...` | Gives agents their own git worktrees | |
| `/sandbox ...` | Runs something in a throwaway container | |

`@Agent` limits a command to that agent:

```text
/clear
@Codex /clear
/compact
@Claude /compact keep the parser decisions
/status
@Claude /status
```

## Models, effort and permissions

```text
@Claude /model opus
@Claude /model
/effort high
@Codex /effort low
/effort default
/permissions plan
/permissions ask
/permissions auto
/permissions full
@Codex /permissions auto
```

`/permissions full` needs `chatroom.allowFullAccess` in your user settings, and asks you to confirm. See [Models, effort and sessions](Models-effort-and-sessions) and [Permissions and approvals](Permissions-and-approvals).

## Modes and leads

```text
/mode team
/mode relay
/mode parallel
/mode custom
/lead Claude
```

See [Collaboration modes](Collaboration-modes).

## Team

| Form | What it does |
| --- | --- |
| `/team` | Shows this room's team, your saved teams and the templates |
| `/team <Stage: agents > Stage: agents>` | Uses this team in this room |
| `/team <name>` | Uses a saved team or a template |
| `/team save <name>` | Saves this room's team |
| `/team delete <name>` | Deletes a saved team (`remove` also works) |
| `/team edit` | Opens the team builder |
| `/team off` | Goes back to Team mode |

```text
/team Lead: Claude > Draft: Codex > Review: Claude, Copilot > Test: Codex (write and run the tests)
/team save Ship it
/team Ship it
/team Build and test
/team edit
/team delete Ship it
/team off
```

See [Custom teams](Custom-teams).

## Loop

| Form | What it does |
| --- | --- |
| `/loop` | Shows the current loop |
| `/loop <N>` or `/loop rounds <N>` | Runs N rounds, 1 to 50 |
| `/loop consensus [max N]` | Until every agent ends with `[AGREE]` |
| `/loop done [max N]` | Until the lead ends with `[DONE]` |
| `/loop every <duration> [max N] [prompt]` | On a timer, 1 minute to 24 hours |
| `/loop off` or `/loop once` | One pass |

```text
/loop 3
/loop rounds 3
/loop consensus max 5
/loop done max 10
/loop every 10m check the deploy and report anything failing
/loop every 1h30m max 4
/loop off
```

See [Loops](Loops).

## Worktrees

| Form | What it does |
| --- | --- |
| `/worktrees` or `/worktrees status` | Shows the mode and who is isolated |
| `/worktrees off\|auto\|always` | Sets the mode for this room |
| `/worktrees apply` | Writes the combined changes into your folder |
| `/worktrees keep [name]` | Saves them as `chatroom/kept/<name>` |
| `/worktrees discard` | Deletes them |
| `/worktrees cleanup` | Removes worktrees left over from rooms that no longer exist |

```text
/worktrees auto
/worktrees status
/worktrees apply
/worktrees keep csv-export
/worktrees discard
/worktrees cleanup
```

See [Worktrees](Worktrees).

## Sandbox

| Form | What it does |
| --- | --- |
| `/sandbox` or `/sandbox status` | Shows the sandbox and Docker status |
| `/sandbox on\|off` | Turns it on or off for this room |
| `/sandbox <command>` | Runs a shell command |
| `/sandbox python\|node\|bash <code>` | Runs a script |

Options go before the command: `--network`, `--security`, `--no-files`, `--timeout <seconds>`.

After `python`, `node` or `bash`, flags or a script file make it a command run in that language's image, such as `python -m pytest` or `node test.js`. Anything else is code. You can also paste a fenced code block, and its language picks the image.

```text
/sandbox status
/sandbox ls -la
/sandbox python print("hello")
/sandbox python -m pytest -q
/sandbox --network --timeout 300 python -m pip install -q requests
/sandbox --security --no-files node console.log(process.version)
/sandbox off
```

Every run asks you first. See [Sandbox](Sandbox).

## Native commands

These belong to an agent's CLI and go to it:

```text
@Claude /review
@Claude /security-review
@Codex /goal ship the parser
@Codex /mcp
@Copilot /fleet refactor the parser and its tests
@Gemini /memory show
```

What you see depends on your CLI versions, skills and plugins. Type `@Name /` to browse one agent's commands. A skill is usually a command too.

| Situation | What happens |
| --- | --- |
| Only one agent has the command | You can leave out the mention |
| Several agents have it | Chatroom asks you to mention one |
| The command is turned off | It's refused; see [Turning tools off](Turning-tools-off) |
| The agent has no session yet | It says there's nothing to act on |

Commands that would break a headless CLI aren't offered:

| CLI | Not offered |
| --- | --- |
| Claude Code | `exit`, `quit`, `login`, `logout`, `doctor`, `vim`, `theme`, `config`, `terminal-setup`, `statusline`, `keybindings`, `ide`, `install-github-app`, `upgrade`, `feedback`, `bug`, `mobile`, `voice`, `tui`, `teleport`, `remote-control`, `desktop`, `session`, `background`, `restart`, `resume`, `rewind`, `export`, `copy`, `color`, `focus`, `heapdump`, `debug`, `passes`, `radio`, `stickers`, `help`, `add-dir`, `cd`, `login-*` |
| Copilot CLI | `login`, `logout`, `exit`, `theme`, `vim`, `terminal-setup`, `statusline`, `footer`, `update`, `changelog`, `feedback`, `diagnose`, `app`, `ide`, `voice`, `remote`, `restart`, `keep-alive`, `user`, `settings`, `experimental`, `collect-debug-logs`, `copy`, `share`, `resume`, `cwd`, `cd`, `add-dir`, `list-dirs`, `allow-all`, `yolo`, `new`, `help`, `version`, `session` |
| Gemini CLI | `help` |

## Send a message that starts with a slash

Double the slash. The first one is removed:

```text
//etc/hosts is the file I meant
```

## See also

- [Talking to agents](Talking-to-agents)
- [The room](The-room#keys)
