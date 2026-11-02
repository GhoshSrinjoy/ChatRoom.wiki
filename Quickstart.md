Install Chatroom, connect an agent, and get a first answer in about five minutes.

## Before you start

You need:

- VS Code 1.106 or newer.
- A local folder you trust. Chatroom doesn't run in untrusted or virtual workspaces.
- At least one signed-in agent. Claude Code or Codex through their VS Code extensions is the quickest start; see [Setting up agents](Setting-up-agents) for the others.

## 1. Install the extension

1. Download `chatroom-<version>.vsix` from the [latest release](https://github.com/GhoshSrinjoy/ChatRoom/releases/latest).
2. Install it from a terminal:

   ```powershell
   code --install-extension chatroom-<version>.vsix
   ```

   Or open the Command Palette and run **Extensions: Install from VSIX...**.
3. Run **Developer: Reload Window**.

To build it yourself instead, see [Installation](Installation#from-source).

## 2. Open the room

1. Open a folder.
2. Run **Chatroom: Open Room** from the Command Palette. The room opens in the right Secondary Side Bar.

Chatroom looks for the installed CLIs. Each one you have appears as a pill in the team strip above the conversation. A new room starts with Codex, Claude and Copilot; an agent that can't run says why and is skipped.

<img src="images/sidebar.png" width="340" alt="The room in the side bar: pills for each agent, a plan in progress and the composer">

## 3. Send a message

Type in the box at the bottom and press **Enter**. **Shift+Enter** starts a new line.

```text
Look through this repository, then explain its architecture and suggest next steps.
```

The message goes to the room in its current mode. A new room uses **Team** mode: the lead reads your message and either answers or brings in teammates. A star on a pill marks the lead.

To send to just one agent, mention it:

```text
@Claude what does src/engine.ts do?
```

## 4. Approve what agents want to do

Agents start in **Ask** mode. When one wants to edit a file or run a command, an approval card appears in the room with the exact command or diff.

<img src="images/approvals.png" width="340" alt="Approval cards for a command and a file edit, with Allow, Allow for session and Deny">

- **Allow** allows this one request.
- **Allow for session** allows this kind of request for the rest of the CLI session.
- **Deny** refuses it, and the agent is told.

A request nobody answers is denied after 5 minutes. See [Permissions and approvals](Permissions-and-approvals).

## 5. Stop or pause

While agents work, the send button becomes **Stop**, and **Pause** and **Stop** appear above the composer.

- **Stop** interrupts every agent.
- **Pause** holds the run so you can resume it.
- To stop one agent only, turn its pill off in its settings.

## Try these next

Ask the team to split a review:

```text
Review this workspace for reliability issues. Split the review by area, read the relevant files, and challenge each other's findings.
```

Attach a document with **+** in the composer, then ask about it:

```text
Summarize the attached spec and list anything the code doesn't do yet.
```

Add Gemini, or a second model from the same CLI, with **+** in the team strip. See [Setting up agents](Setting-up-agents#adding-and-removing-agents).

Type `/` to browse commands. See [Commands](Commands).

## Next steps

- [The room](The-room): everything on the screen.
- [Talking to agents](Talking-to-agents): mentions, commands and open files.
- [Collaboration modes](Collaboration-modes): Team, Relay, Parallel and Custom team.
- [Permissions and approvals](Permissions-and-approvals): what agents may do without asking.
