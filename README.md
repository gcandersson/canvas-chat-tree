# canvas-chat-tree

An infinite canvas where every AI chat exchange is a node, and any node can be branched.

![A canvas with folders in the sidebar, one conversation split into colour-coded branches, and a PDF, a link, an image and sticky notes attached to it](docs/canvas-overview.png)

## Why

Linear chat gets messy when you think in branches. You ask a question, get an answer, and want to explore two follow-ups without one polluting the other. In a normal chat you either scroll up and lose your place, or open a new chat and lose the context.

canvas-chat-tree lays the conversation out as a tree on a canvas. Each exchange (your prompt plus the AI's reply) is a card. You can continue from any card or branch from it, and the AI only ever sees the path from the root to the card it is answering, never the sibling branches.

You can also bring your own material: files, notes and links sit on the canvas as bubbles, and you decide which part of the conversation may use each one.

![Light theme: the active path highlighted while branching from a node](docs/canvas-branch.png)

The screenshots show a demo canvas with invented content, invented files and an invented transcript served by a local stand-in for a source.

## Features

**Conversations**

- Every exchange is a node card; **Continue** adds a follow-up below, **Branch** starts a new direction beside it
- The AI answers using only the path to that node, so branches never leak into each other
- Replies stream in word by word, with Markdown (bold, headings, lists, code), sanitised
- A reload or a second tab mid-reply keeps the text written so far; a failed reply shows the error and a Retry button
- **Expand** opens a reader panel with the full prompt and reply, a Copy button, and Continue and Branch

**Your own material**

- **File bubbles:** PDF, PNG, JPG, WEBP, GIF, TXT, MD, CSV and DOCX, up to 10 MB each. Add them with **+ File** or drag them onto the canvas; dropping onto a card attaches the file to it. Click a bubble to open it in the reader panel
- **Link bubbles:** **+ Link** or paste a web address. The server fetches the page and keeps its readable text, with Refresh
- **Sticky notes:** free on the canvas or attached to a card, in five colours
- **Quick capture:** paste onto the canvas. Text becomes a sticky, a web address a link bubble, an image an image bubble, at the pointer and attached to the selected card
- **Source bubbles** (optional): point a bubble at a transcript in an external app, the source. The transcript stays there; see [Sources](#sources-optional)
- **Context mode** on every bubble: **Off**, **This branch** (the card it is attached to and everything below it) or **Whole canvas**
- **Context chips** on each card show what that node can see
- **What this node sees** in the reader panel lists every item, where it comes from, whether the AI gets it and, if not, why. It also shows what a finished reply actually used
- **Canvas instructions:** free text the AI gets with every prompt on that canvas

![The reader panel with "What this node sees": a link and a PDF from the branch, an image and a note from the whole canvas](docs/canvas-context.png)

![A source bubble in its large size with a search marked in the transcript, next to a medium one with its summary and hits](docs/canvas-source.png)

**Canvas**

- Two-finger scroll or mouse wheel pans; pinch or Ctrl/Cmd + wheel zooms towards the cursor; fit to screen
- Each branch family gets its own accent colour on card borders and edges
- Click a card's header to highlight the active path back to the root; everything else dims
- Collapse a node to hide its descendants (remembered per canvas in your browser)
- A minimap in the corner; click or drag in it to move
- Drag cards by their header; **Tidy** rearranges everything into a clean tree, with Undo
- Dark and light themes; follows your system until you choose

**Finding and organising**

- **Search** (Cmd/Ctrl+K): prompts, replies, notes, file names and text (including Word and PDF), link titles and page text, on this canvas or all of them. Choosing a result jumps to it, opening collapsed branches and switching canvas if needed
- **Folders** in a collapsible sidebar; drag a canvas onto a folder or use its menu. Deleting a folder moves its canvases to Unfiled
- Click a canvas title to rename it
- Optional password protection (HTTP Basic Auth)

## Live demo

There is no public demo. The author's own instance is password-protected, because every prompt spends API credits. To try it, run it locally or deploy your own copy; both take a few minutes.

## Tech stack

- Node.js (22 or newer) + Express
- Postgres, via the `pg` driver
- Anthropic API, via `@anthropic-ai/sdk`, streamed to the page over Server-Sent Events
- Sources are read with Node's built-in `fetch`; no extra dependency
- Uploads with `multer`; text from Word files with `mammoth` and from PDFs with `unpdf`; PDF page counts with `pdf-lib`; readable page text with `jsdom` and `@mozilla/readability`
- Frontend: a single HTML file ([public/index.html](public/index.html)) using Preact + htm and micromark from esm.sh, with no build step

The schema (seven tables: `canvases`, `nodes`, `stickies`, `files`, `links`, `folders` and `source_bubbles`) is created automatically when the server starts. Schema changes are additive only. Uploaded files are stored in Postgres; each canvas shows how much it stores and warns above 200 MB.

## How the AI's context is built

For every prompt, the AI gets, in this order:

1. A short base system prompt.
2. The canvas instructions, if any.
3. Everything set to **Whole canvas**, placed at the start of the conversation, before the first prompt.
4. The path: each ancestor's prompt and reply from the root down, ending with the new prompt. Each node on the path carries the items attached to it with **This branch**, placed just before that node's prompt.

Items attached to a sibling branch are never loaded. Attaching something to a node that already has a reply does not change that reply; it applies to new prompts from that node and below.

PDFs are sent as documents and images as images. Notes, text files, Word text and link text are sent as labelled text (`[Note]`, `[File: name]`, `[Link: title]`). A source's transcript is sent as `[Source: title]` text, fetched from the source when the prompt is sent.

**Budget per prompt:** 40,000 characters of text, 3 PDFs (100 pages each), 5 images, and 20 MB of PDFs and images together. When there is more, the items closest to the node win and whole-canvas items go last. Whatever does not fit is left out whole, never cut short, and "What this node sees" names it with the reason.

**Sources have their own allowance:** up to 300,000 characters per source, outside the 40,000-character text budget, and 600,000 characters for all sources in one prompt. A longer transcript is left out whole. If the source cannot be reached, the reply is still written and says that the source could not be used.

Items 1 to 3 are marked for prompt caching, and so is each source: whole-canvas sources go first in the whole-canvas material, and a source attached to a branch gets its own cache point (the two largest, when a path has more).

## Sources (optional)

A source is an external app that serves transcripts over a small read-only API. With a source configured, **+ Source** lists its items; choosing one places a source bubble on the canvas.

- **What is stored here:** the item's id and title, plus the bubble's position, attached node and context mode. Nothing else.
- **What is not stored:** the transcript, the summary, the date and the length. They are fetched from the source when a bubble needs them, kept in the server's memory for 10 minutes and never written to the database.
- **Three sizes:** collapsed (title, date, length), medium (summary, and a search inside the item with timestamps) and large (the whole transcript, scrollable, with every hit marked). The size is remembered in your browser.
- **In AI context** a source bubble works like a file: Off, This branch or Whole canvas.
- **If the source is down** the bubble shows why, with Retry, and replies say the source could not be used.

Configure it with two variables. Without `SOURCE_URL` the feature is hidden completely.

| Variable | What it is |
| --- | --- |
| `SOURCE_URL` | The base address of the source's API, for example `https://example.com/api/source` |
| `SOURCE_TOKEN` | Sent as `Authorization: Bearer <token>`, from the server only. It never reaches the browser |

The source must answer these GET requests with JSON:

| Request | Response |
| --- | --- |
| `{SOURCE_URL}/books` | `{ "books": [ { "id", "title", "created_at", "duration_seconds", "status" } ] }`, newest first. Only items with status `ready` are used |
| `{SOURCE_URL}/books/:id` | The same fields plus `summary` (string or null) and `transcript`: one string, one line per segment, like `[12:34] Speaker: text` |
| `{SOURCE_URL}/books/:id/search?q=` | `{ "matches": [ { "segment_index", "timestamp", "start_time", "end_time", "speaker", "text" } ] }`, with `start_time` in seconds |

One adapter in [server.js](server.js) (`adaptSourceItem` and `adaptSourceMatch`) maps this API to the app's own item shape. To connect a source with a different API, change the adapter; nothing else knows the source's paths or field names.

## Safety notes

- Uploaded files are never served as HTML. The type comes from the server's own table, browsers are told not to guess another one, and only PDFs and images are shown inline; everything else downloads.
- A file's content is checked against its ending, so a renamed `.exe` is refused.
- Link fetching accepts only http and https and refuses addresses that point to the server itself, private networks or cloud metadata, on every redirect and on the addresses the connection is actually made to. Limits: 3 redirects, 10 seconds, 2 MB, and only `text/html` and `text/plain`. Scripts on a fetched page are never run.
- The source token is used only for requests from the server to the source. Redirects from the source are never followed, so the token cannot be carried to another address, and the source's own error text is never passed on to the browser.

## Run locally

You need Node.js 22 or newer, a Postgres database and an Anthropic API key.

```bash
npm install
```

Set the environment variables listed in `.env.example`:

| Variable | What it is |
| --- | --- |
| `DATABASE_URL` | Postgres connection string |
| `ANTHROPIC_API_KEY` | Your Anthropic API key |
| `APP_PASSWORD` | Optional. When set, everything except `/api/health` requires HTTP Basic Auth (any username, this password) |
| `ASK_MODEL` | Optional. Model used for replies. Defaults to `claude-sonnet-5-5` |
| `PORT` | Optional. Defaults to `8080` |
| `SOURCE_URL`, `SOURCE_TOKEN` | Optional. See [Sources](#sources-optional) |

The server reads them from the process environment (it does not load a `.env` file by itself). Then:

```bash
npm start
```

Open http://localhost:8080. `GET /api/health` returns `{ "ok": true, "db": true, "model": "...", "source": false }` when the database is reachable; `source` says whether a source is configured.

## Deploy on Railway

1. Create a Railway project with a Postgres service and an empty service for the app.
2. On the app service, set `DATABASE_URL` (reference the Postgres service), `ANTHROPIC_API_KEY`, `APP_PASSWORD` and optionally `ASK_MODEL`.
3. From the repo folder, run `railway link` and choose the project and the app service, then `railway up`.
4. Generate a public domain for the app service and open `/api/health` on it. The server listens on `PORT`.

Railway picks the Node version from `engines` in `package.json` (22 or newer). Set `APP_PASSWORD` before sharing the URL with anyone: without it, anybody who finds the page can spend your API credits.

## API

**Canvases and folders**

| Method and path | What it does |
| --- | --- |
| `GET /api/health` | `{ ok, db, model, source }`. Always open, even with a password set |
| `GET /api/canvases` | List canvases with `node_count`, `file_bytes` and `folder_id`, newest first |
| `POST /api/canvases` | Create a canvas. Body: `{ title?, folder_id? }` |
| `GET /api/canvases/:id` | `{ canvas, nodes, stickies, files, links, sources }`. Files and links are metadata only, never bytes or full text; sources are id and title only |
| `PATCH /api/canvases/:id` | Body: any of `title`, `instructions`, `folder_id` (null = Unfiled) |
| `PATCH /api/canvases/:id/positions` | Save many node positions at once. Body: `{ positions: [{ id, x, y }] }` |
| `GET /api/folders` | List folders |
| `POST /api/folders` | Create a folder. Body: `{ name }` |
| `PATCH /api/folders/:id` | Body: any of `name`, `position` |
| `DELETE /api/folders/:id` | Delete a folder; its canvases become unfiled |
| `GET /api/search?q=&canvas_id=` | Search (at least 2 characters, at most 50 results). Without `canvas_id`, every canvas |

**Nodes**

| Method and path | What it does |
| --- | --- |
| `POST /api/canvases/:id/nodes` | Create a node. Body: `{ parent_id, prompt, x, y }`. Returns it as `pending`, then answers in the background |
| `GET /api/nodes/:id` | One node, including the partial reply while it is being written and `context_used` once it is done |
| `GET /api/nodes/:id/stream` | Server-Sent Events for a node being answered: `snapshot`, `delta`, then `done` or `failed` |
| `GET /api/nodes/:id/context` | What this node sees: every context item, included or left out with the reason |
| `PATCH /api/nodes/:id` | Save a position. Body: `{ x, y }` |
| `POST /api/nodes/:id/retry` | Ask the AI again for a node in `error` |

**Bubbles**

| Method and path | What it does |
| --- | --- |
| `POST /api/canvases/:id/stickies` | Create a sticky. Body: `{ node_id?, x, y, color?, content? }` |
| `PATCH /api/stickies/:id` | Body: any of `content`, `color`, `x`, `y`, `node_id`, `context_mode` |
| `DELETE /api/stickies/:id` | Delete a sticky |
| `POST /api/canvases/:id/files` | Upload one file (multipart: `file`, plus `name`, `x`, `y`, `node_id`). Max 10 MB |
| `GET /api/files/:id` | File metadata |
| `GET /api/files/:id/content` | The file's bytes. `?download=1` always downloads |
| `GET /api/files/:id/text` | The file's extracted text. `?limit=N` for the first N characters |
| `PATCH /api/files/:id` | Body: any of `x`, `y`, `node_id`, `context_mode`, `name` |
| `DELETE /api/files/:id` | Delete a file |
| `POST /api/canvases/:id/links` | Save a link. Body: `{ url, x?, y?, node_id? }`. Returns it as `processing`, then fetches the page |
| `GET /api/links/:id` | Link metadata |
| `GET /api/links/:id/text` | The page's readable text |
| `POST /api/links/:id/refresh` | Fetch the page again |
| `PATCH /api/links/:id` | Body: any of `x`, `y`, `node_id`, `context_mode` |
| `DELETE /api/links/:id` | Delete a link |
| `GET /api/source/items` | Every ready item in the source: `{ items: [{ id, title, date, duration_seconds }] }` |
| `POST /api/canvases/:id/sources` | Place a source bubble. Body: `{ source_item_id, x?, y?, node_id? }`. The title is taken from the source |
| `GET /api/sources/:id` | The bubble's row |
| `GET /api/sources/:id/meta` | Title, date and length, live |
| `GET /api/sources/:id/summary` | The same plus the summary |
| `GET /api/sources/:id/transcript` | The same plus the transcript as segments (`start`, `speaker`, `text`) |
| `GET /api/sources/:id/search?q=` | Search inside the item, done by the source: `{ hits: [{ index, start, speaker, text }] }` |
| `PATCH /api/sources/:id` | Body: any of `x`, `y`, `node_id`, `context_mode` |
| `DELETE /api/sources/:id` | Remove the bubble; the item stays in the source |

The source routes exist only when `SOURCE_URL` is set; otherwise they answer 404. A source that fails answers 502 with a short reason.

`context_mode` is `off`, `branch` (needs `node_id`) or `canvas`. For a bubble attached to a node, `x` and `y` are the offset from that node's top-left corner.

## Roadmap

Planned next:

- Web search tool
- Model picker and answer style (prose or concise)
- Connectors to your own tools (MCP)
- Audio and video files
- OCR for scanned PDFs, beyond what the model reads natively
- Sharing canvases with other people
- Canvas export
- Version history of files

Also open: richer Markdown (tables, syntax highlighting), deleting nodes and canvases, reordering folders, dictation, importing ChatGPT history.

## Licence

MIT. © 2026 Gustav Andersson. See [LICENSE](LICENSE).
