Attach PDFs, Word files, images or text, and every agent can read and search them. Reading scans and building the search index happen on your machine with local models.

## Attach a document

Click **+** in the composer, or **Attach documents** in the **Tools** tab, and choose files. Each one appears as a chip showing its progress: reading, OCR of each page, indexing, then ready.

Then just ask:

```text
Using the attached spec, list what the parser doesn't do yet. Cite the pages.
```

## Set up the local models

Without them, text PDFs and text files still work, using keyword search. To read scanned pages and images, and to search by meaning:

```powershell
ollama pull glm-ocr
ollama pull embeddinggemma
```

Chatroom picks installed models automatically, preferring a vision model with `ocr` in its name and an embedding model. To choose others, use **Tools > Local specialists**. It never downloads models itself, and cloud models are excluded.

<img src="images/documents.png" width="420" alt="The Tools tab with shared skills, room tools and the room's documents">

## Supported files

| Type | Handled by |
| --- | --- |
| PDF | Text layer; a page with no text is treated as a scan and read with OCR |
| Images (PNG, JPEG, WebP) | OCR |
| Word (`.docx`) | Unzipped and converted to paragraphs |
| Text (`.txt`, `.md`, `.csv`, `.json`, `.html`, `.xml`, `.yaml`, `.yml`, `.log`) | Read as it is |

| Limit | Value |
| --- | --- |
| Size of one document | 40 MB |
| Scanned pages read per PDF | 40 |

## How it works

1. **Extract.** PDFs are read from their text layer. For a scanned page, its largest embedded image is converted to PNG and read by the OCR model.
2. **Chunk.** Text is split into overlapping passages of about 1,600 characters. PDF passages never cross pages, so results can cite the page.
3. **Embed.** Passages are embedded with the local model. Without one, search falls back to keyword scoring.
4. **Use.** For every new message, Chatroom retrieves the most relevant passages once and gives them to every agent.

Native agents can also look up more with room tools:

| Tool | What it does |
| --- | --- |
| `search_documents` | Searches attached documents by meaning, with page numbers |
| `read_document` | Reads a workspace PDF, Word file or image and attaches it to the room |

See [Room tools](Room-tools).

## What stays local

- OCR and embeddings run on your machine through Ollama.
- Extracted text and embeddings are cached in this workspace's VS Code storage, so the same file is never processed twice.

> **Important:** The relevant passages are sent to every agent with each message, and each agent's CLI sends them to its own service. Don't attach anything you wouldn't share with those services.

## Remove a document

Click **x** on its chip, or in **Tools > Room documents**. It stops being used in this chat.

## When Ollama isn't running

Documents fall back to keyword search, and scanned pages can't be read until it starts. Chatroom checks again before your next message, at most every 30 seconds, so starting Ollama needs no refresh.

## See also

- [Setting up agents](Setting-up-agents#ollama)
- [Room tools](Room-tools)
- [Data and privacy](Data-and-privacy)
