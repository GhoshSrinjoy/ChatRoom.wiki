How to start, switch, delete and export chats. A chat is one room: its messages, its agents and their settings.

## Start a chat

Click **+** beside the room title, run `/new`, or run **Chatroom: New Room**. The first message you send becomes its title.

Chatroom keeps your 20 most recent chats per workspace. Starting a new chat beyond that drops the oldest one.

## Switch chats

Click the room title and pick a chat. The arrow keys move through the list, **Enter** opens a chat, and **Esc** closes the list.

<img src="images/chats.png" width="360" alt="The chat list open under the room title, with a trash icon beside each chat and one chat asking to confirm its delete">

Switching stops the CLI processes of the chat you leave. Their sessions resume when you come back. You can't switch or delete during a run; press **Stop** first.

## Delete a chat

Click the trash icon beside a chat.

- **A chat with messages** asks first, because deleting can't be undone. Choose **Delete** or **Cancel**.
- **An empty chat** is deleted at once.

If you delete the chat you have open, the next one opens. If it was your last, a fresh one takes its place.

### What deleting does

| Item | What happens |
| --- | --- |
| Messages and agent settings in Chatroom | Deleted |
| The chat's running CLIs | Stopped |
| Worktree changes you haven't applied | Kept on a `chatroom/orphaned/<room>-<date>` branch, and the room tells you the name |
| The chat's worktrees | Removed |
| A sandbox run or document job in progress | Cancelled |
| Each CLI's own session files | Kept, because they belong to that CLI |
| Text and embeddings of attached documents | Kept in the local cache, which other chats share |

## Export a chat

Click the download icon, run `/export`, or run **Chatroom: Export Conversation**. Chatroom asks where to save, then writes a Markdown file with the messages, plans, step results, approvals and sandbox runs.

```markdown
# Review the subprocess handling for reliability issues

## You

Review the subprocess handling for reliability issues.

## Claude

Codex audits how turns are stopped...
- **s1** Codex: Read src/process.ts and list every way... — complete
- **s4** Claude: Verify the hang paths... _(after s1, s2, s3)_ — complete

## Codex · step s1

> Read src/process.ts and list every way...

Two hang paths.
```

## Forget without deleting

To keep a chat's messages but make the agents start over, use `/clear`:

```text
/clear
@Claude /clear
```

Agents start new sessions and forget the earlier messages. See [Models, effort and sessions](Models-effort-and-sessions#start-over).

## See also

- [Data and privacy](Data-and-privacy): where chats are stored.
- [Worktrees](Worktrees): what happens to unapplied changes.
