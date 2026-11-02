A tour of the screen: what each part is and what it does.

<img src="images/sidebar.png" width="360" alt="The room in the side bar with the team strip, a plan in progress and the composer chips">

## Top bar

| Control | What it does |
| --- | --- |
| Refresh icon | Finds the CLIs and their tools, skills and models again |
| Arrow icon | Opens the room in an editor tab |
| Sliders icon | Opens **Models and defaults**, your saved teams, and VS Code settings |
| Room title | Opens your [chats](Chats): switch, or delete with the trash icon |
| **+** beside the title | Starts a new chat |
| Grid icon | Opens the inspector: **Usage**, **Tools** and **Activity** |
| Download icon | Exports the chat as Markdown |

## Team strip

One pill per agent, showing its name, model and status. A star marks the lead, a branch icon means it's working in its own [worktree](Worktrees), and a dimmed pill means it's being skipped and says why.

| Control | What it does |
| --- | --- |
| Click a pill | Opens that [agent's settings](Setting-up-agents#an-agents-settings) |
| **+** | [Adds an agent](Setting-up-agents#adding-and-removing-agents) |
| Sliders icon | Opens **Room setup**: who takes part, who leads, the mode, model routing, worktrees and the sandbox |

## Conversation

Messages from you, the agents and the room appear here in order.

| Item | What it is |
| --- | --- |
| Plan card | The lead's steps, grouped into stages, with live status |
| Step label | Which step a message answers, and what it builds on |
| Thinking and activity | What the agent read, ran and edited, collapsed under its message |
| Approval card | A request waiting for you; see [Permissions and approvals](Permissions-and-approvals) |
| Changes card | Combined work from worktrees; see [Worktrees](Worktrees) |
| Sandbox card | A run and its result; see [Sandbox](Sandbox) |
| Notice line | Something the room did, such as skipping an agent |

## Composer

<img src="images/commands.png" width="360" alt="The slash command menu above the composer, with the open file as a context chip">

### Above the text box

- **Open file chip:** the file you have open, and your selection, go along with your message. Click it to open the file, click the eye to stop sharing for this room, or click **x** to skip it for now.
- **Document chips:** attached documents and their progress.

### Buttons and chips

| Control | What it does |
| --- | --- |
| **+** | Attaches documents |
| **@** | Starts a mention |
| **/** | Opens the command menu |
| **Team** chip | How agents work together, which team, and who leads |
| **Loop** chip | Repeats the work; see [Loops](Loops) |
| **Permissions** chip | Sets the level for every agent |
| **Effort** chip | Sets reasoning effort per agent |
| ✦ | Thinks harder on this message only |
| ⚡ | **Ultra** on this message only: agents run their own sub-agents, which can use many times more tokens |
| Context ring | How full each agent's session is |
| Send | Sends; becomes **Stop** during a run |

### Keys

| Key | What it does |
| --- | --- |
| **Enter** | Sends |
| **Shift+Enter** | New line |
| **@** | Opens the mention menu |
| **/** at the start of a message | Opens the command menu |
| **Up**, **Down**, **Enter** in a menu | Picks an item |
| **Esc** | Closes a menu, popover or dialog |

## Inspector

Click the grid icon. It has three tabs.

| Tab | What's in it |
| --- | --- |
| **Usage** | Tokens per agent, cached re-reads, reported cost, and limits; see [Usage and limits](Usage-and-limits) |
| **Tools** | Each agent's tools, skills, MCP servers and commands, plus worktrees, sandbox, shared skills, documents, local models and connections |
| **Activity** | A running log of what the room did; look here first when something goes wrong |

## Side bar or editor tab

The room opens in the right Secondary Side Bar. **Chatroom: Open in Editor** opens the same room in an editor tab, which suits long plans and diffs. Both show the same chat.

The room follows your VS Code theme, font and colors.

## See also

- [Talking to agents](Talking-to-agents)
- [Chats](Chats)
- [Commands](Commands)
