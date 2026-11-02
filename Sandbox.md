Run a command or a script in a throwaway Docker container, for isolated test runs, trying out code, or security checks.

**Every run asks you first.** The card shows why the run is needed, the exact command or code, the image, the profile, whether it has network, and its limits. Nothing runs until you press **Allow**, whoever asked and whatever their permission level, Full access included.

<img src="images/sandbox.png" width="340" alt="A sandbox approval card, a run card with 12 passed tests, a Run in sandbox button on a Python code block, and a pending approval for that code">

## Requirements

Docker Desktop (Windows, macOS) or Docker Engine (Linux). If Docker isn't running, the room offers **Start Docker Desktop**. Check the status with:

```text
/sandbox status
```

## Run something yourself

```text
/sandbox ls -la
/sandbox python print("hello from the sandbox")
/sandbox python -m pytest -q tests/test_parser.py
/sandbox node test.js
/sandbox bash echo "$HOME"
```

A code block works too:

````text
/sandbox python
```python
import sys
print(sys.version)
```
````

Any bash, Python or JavaScript block in a reply also has a **Run in sandbox** button, which asks you too.

### Options

Put options before the command:

| Option | What it does |
| --- | --- |
| `--network` | Gives the run network access |
| `--security` | Uses the Security profile |
| `--no-files` | Runs in an empty `/work`, for code that needs no files |
| `--timeout <seconds>` | Sets the time limit, up to 1800 |

```text
/sandbox --network --timeout 300 python -m pip install -q requests
/sandbox --security --no-files python print(1 + 1)
```

### Which image runs

| You write | Runs as | Image |
| --- | --- | --- |
| `/sandbox ls -la` | A shell command | Debian slim |
| `/sandbox python <code>` | A Python script | Python 3.12 |
| `/sandbox python -m pytest` or `/sandbox python app.py` | A command, because flags or a script file follow the interpreter | Python 3.12 |
| `/sandbox node <code>` | A Node.js script | Node.js 22 |
| `/sandbox node test.js` | A command | Node.js 22 |
| `/sandbox bash <code>` | A bash script | Debian slim |

> **Note:** A plain command runs in the Debian image, which has no Node.js or Python. `/sandbox npm test` won't find `npm`. Start the command with `node` or `python`, or ask an agent, which can pick the image with `language`. To change an image, see [below](#settings).

## Ask an agent to use it

Agents have the `sandbox_run` [room tool](Room-tools#sandbox_run). Just ask:

```text
Change the tokenizer to keep comments, and check the parser tests still pass. Run the tests in the sandbox.
```

The agent sends a request like this, and you see it on a card:

```json
{
  "command": "python -m pytest -q tests/test_parser.py",
  "language": "python",
  "purpose": "Run the parser tests after the tokenizer change",
  "outputs": ["reports/*.xml"]
}
```

## What a run gets

- **A copy of the folder** at `/work`: the agent's folder (its worktree when it has one) or your workspace. In a git repository, only tracked and untracked files are copied, never ignored files. In any other folder, `node_modules`, `.git`, `dist`, `build`, `.venv` and `target` are skipped. Credentials such as `.env*`, `.ssh` and keys are never copied. Your real folder is never mounted, so a run can't change it.
- **No network**, unless the request asks and you allow it on the card.
- **Limits:** CPUs, memory with no swap, 512 processes, and a time limit after which the container is killed.
- **Lockdown:** all capabilities dropped, privilege escalation blocked, read-only system files, and a 256 MB `/tmp`.

| Profile | What it adds |
| --- | --- |
| **Test** (default) | A writable copy |
| **Security** | An unprivileged user and a read-only copy, for code you don't trust |

## Results

A card in the room shows the exit code, duration, output and the files the run created or changed. Every agent receives the result, so the team can act on it.

- Output is kept as a tail, up to 16,000 characters per stream.
- Up to 50 changed files are listed, with text for files the request named under 64 KB.
- **Cancel** stops a run, and **Run again** repeats it, asking you again.

## Turn it off

```text
/sandbox off
/sandbox on
```

That's for one room; **Room setup** and the **Tools** tab have a switch too. To turn it off everywhere:

```json
{ "chatroom.sandbox.enabled": false }
```

When it's off, nothing calls Docker and the run buttons are hidden.

## Settings

```json
{
  "chatroom.sandbox.images": {
    "bash": "debian:bookworm-slim",
    "python": "python:3.12-slim",
    "node": "node:22-bookworm-slim"
  },
  "chatroom.sandbox.cpus": 2,
  "chatroom.sandbox.memoryMb": 2048,
  "chatroom.sandbox.timeoutSeconds": 120,
  "chatroom.sandbox.maxCopyMb": 200
}
```

A missing image is downloaded the first time it's used.

## What it protects, and what it doesn't

| Protects | Doesn't protect |
| --- | --- |
| Your files: the run works on a copy | Code you allow with network on can send whatever is in the copy to the internet. Credentials are never copied, but your source code is |
| Your machine's processes, settings and other agents | A container shares the Docker VM's kernel. It isn't a microVM; for truly hostile code, use a dedicated VM |
| Runaway code: time, CPU, memory and process limits | The images are public Docker images, so you trust their publishers |

**Costs:** Docker Desktop's VM memory while it runs, about 50 to 150 MB per image on first use, the time to copy large folders, and about a second to start each run.

## See also

- [Room tools](Room-tools#sandbox_run)
- [Commands](Commands#sandbox)
- [Permissions and approvals](Permissions-and-approvals)
