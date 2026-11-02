Tools Chatroom gives every native agent, on top of the CLI's own. An agent uses them when it needs to; you can also ask for one by name.

```text
@Claude use semantic_search to find where we retry failed requests.
```

## How agents reach them

| CLI | How it's offered | How the tool appears |
| --- | --- | --- |
| Claude Code | An in-process MCP server | `mcp__chatroom__search_documents` |
| Codex | Dynamic tools on the thread | `search_documents` |
| Copilot CLI | A loopback HTTP MCP server | The `chatroom` server |
| Gemini CLI | A loopback HTTP MCP server | `mcp_chatroom_search_documents` |

The HTTP server listens on `127.0.0.1` only, with a separate bearer token per agent. Tool output is capped at 24,000 characters.

Chat-model agents (Ollama, Copilot through VS Code models) get a different set of read-only tools; see [below](#tools-for-chat-model-agents).

## Which ones ask first

| Tool | Asks you? |
| --- | --- |
| `search_documents`, `read_document`, `semantic_search`, `ollama_ocr` | No: they read only |
| `sandbox_run` | Always, with Chatroom's own card, at every permission level |
| `isolate_workspace` | Only available in Full access |

## search_documents

Searches the documents attached to the room by meaning, and returns the most relevant passages with page numbers. Without an embedding model, it uses keyword search.

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `query` | string | Yes | What to look for |

```json
{ "query": "what must happen when a turn is stopped" }
```

## read_document

Reads a PDF, Word (`.docx`) or image file from the workspace as text, using local OCR for scans and images. It also attaches the file to the room, so every agent can search it. For plain text files, agents use their own tools.

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `path` | string | Yes | Workspace-relative path |

```json
{ "path": "docs/process-design.pdf" }
```

## semantic_search

Finds relevant workspace code or text snippets with the local embedding model.

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `query` | string | Yes | What to look for |
| `glob` | string | No | Limits the search to matching files |

```json
{ "query": "retry with backoff", "glob": "src/**/*.ts" }
```

## ollama_ocr

Extracts text from a workspace image with the local vision model.

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `path` | string | Yes | Workspace-relative path |

```json
{ "path": "docs/whiteboard.png" }
```

## isolate_workspace

Moves the agent into its own git [worktree](Worktrees) from its next turn. Its changes reach your folder only after review. It's available only in Full access, and only in a git repository. It takes no parameters.

```json
{}
```

## sandbox_run

Runs a shell command or a script in a throwaway Docker container on a copy of the agent's folder, after you approve it on a card. See [Sandbox](Sandbox).

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `command` | string | One of these | A shell command, run with `sh -lc` in `/work` |
| `code` | string | One of these | A script to run instead; set `language` |
| `language` | `bash`, `python`, `node` | With `code` | The script's language. It also picks the image: Debian slim, Python 3.12 or Node.js 22 |
| `profile` | `test`, `security` | No | `test` (default): a writable copy. `security`: a non-root user and a read-only copy |
| `network` | boolean | No | Asks for network access. Default `false` |
| `timeoutSeconds` | integer, 1 to 1800 | No | Time limit; the default is your setting, 120 seconds |
| `outputs` | array of strings, up to 20 | No | Globs relative to `/work` of files whose text to return, under 64 KB each |
| `purpose` | string | No | One line telling you why the run is needed |
| `copyFiles` | boolean | No | `false` runs in an empty `/work`. Default `true` |

Run the tests with the right image:

```json
{
  "command": "npm test",
  "language": "node",
  "network": true,
  "purpose": "Install dependencies and run the unit tests"
}
```

Try a script with no files:

```json
{
  "code": "import sys\nprint(sys.version)",
  "language": "python",
  "copyFiles": false
}
```

Check code you don't trust, and bring back a report:

```json
{
  "command": "python scan.py --out reports/result.json",
  "language": "python",
  "profile": "security",
  "outputs": ["reports/*.json"],
  "purpose": "Scan the vendored code without letting it change anything"
}
```

The agent gets the exit code, the tails of the output, and the files the run created or changed. A denied run comes back as a refusal the agent can act on.

## Tools for chat-model agents

Agents without native tools can read through these. Choose which ones an agent has in its settings.

| Tool | What it does | On by default |
| --- | --- | --- |
| `list_files` | Finds files in the workspace | Yes |
| `read_file` | Reads files; PDFs, Word files and images are converted to text | Yes |
| `search_files` | Finds exact text across files | Yes |
| `search_documents` | Finds passages in attached documents | Yes |
| `ollama_ocr` | Reads images with a local vision model | No |
| `semantic_search` | Finds relevant code with local embeddings | No |

## Turn a room tool off

For one agent, click its `chatroom` server or a `mcp__chatroom__...` tool in the **Tools** tab, where its CLI lists them. See [Turning tools off](Turning-tools-off). The sandbox has its own switch: `/sandbox off`.

## See also

- [Sandbox](Sandbox)
- [Documents and OCR](Documents-and-OCR)
- [Worktrees](Worktrees)
