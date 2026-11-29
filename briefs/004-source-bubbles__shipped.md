# Brief 004 — canvas-chat-tree v0.4: Source bubbles

## Goal
Let me bring transcripts from an external app onto a canvas without copying them into this app. A source is an external app that serves transcripts over a small read-only API. I pick an item from the source, it becomes a source bubble on the canvas, and I control which part of the conversation may use it, exactly like a file. The transcript itself always stays in the source: this app stores only which item the bubble points to.

## Core rules
- Generic. No product names in code, README, brief or screenshots. The source is whatever app answers at SOURCE_URL.
- Configured with two environment variables: SOURCE_URL and SOURCE_TOKEN. With no SOURCE_URL the feature is hidden completely: no button, and the source routes answer 404.
- The token is sent only from the server to the source. It never reaches the browser, in any response, error message or log line.
- A source bubble stores only the source item id and the title (plus what every bubble stores: canvas, position, attached node, context mode). Never the transcript, the summary, the date or the length. Those are fetched live.
- Fetched transcripts are cached in server memory for 10 minutes only. Nothing fetched from the source is written to the database.
- If the source cannot be reached, nothing fails hard: the bubble shows a clear error with Retry, and an AI reply that should have used the source says the source could not be reached.

## The source API (what the external app serves)
The source app is live and is not changed for this brief; this app's client matches it. All requests are GET, with the header `Authorization: Bearer <SOURCE_TOKEN>`. All responses are JSON. SOURCE_URL is the base address that the paths below are added to, with or without a trailing slash.

| Request | Response |
| --- | --- |
| `GET {SOURCE_URL}/books` | `{ "books": [ { "id", "title", "created_at", "duration_seconds", "status" } ] }`, newest first |
| `GET {SOURCE_URL}/books/:id` | The same fields plus `summary` (string or null) and `transcript`: one plain-text string, one line per segment, like `[12:34] Speaker: text` |
| `GET {SOURCE_URL}/books/:id/search?q=TEXT` | `{ "matches": [ { "segment_index", "timestamp", "start_time", "end_time", "speaker", "text" } ] }` |

- Only items whose `status` is `ready` are listed or can be placed.
- There is no search across items. The picker's box filters the list by title in the browser. Search inside one item uses `/books/:id/search`.
- One adapter in the server maps this API to an internal item shape (`id`, `title`, `date`, `duration_seconds`, `summary`, `segments` of `start`, `speaker`, `text`). Nothing outside the adapter knows the source's paths or field names, so the rest of the code stays generic.
- "Length" on a bubble is the duration when the source gives one, otherwise the number of characters.

## Design rules
- Same look as file and link bubbles in both themes, with its own type icon.
- Progress feedback everywhere: loading states with elapsed time, clear errors with Retry.
- Additive, idempotent schema changes only. Never drop or rename anything.
- Test data must be invented. Tests run against a small fake source with made-up transcripts; never against a real one.

## Known pitfalls to design around from the start
1. Token leakage: never follow redirects from the source (a redirect would carry the token to another host). Never include SOURCE_URL's credentials, the token or raw upstream error bodies in what the browser gets; give a short reason instead ("The source did not answer in time").
2. The source address is chosen by whoever runs the server, so it may be on a private network; the link bubble's address checks do not apply to it. The item id comes from the browser, so it is length-checked and URL-encoded before it goes into a path.
3. Limits on every source request: 15-second timeout, at most 5 MB of response, JSON only.
4. Payload size: GET /api/canvases/:id returns source bubble rows only (id and title), never transcript text. Transcripts load on demand.
5. Budget: a source in context has its own budget of 300,000 characters per source, outside the normal 40,000-character text budget. A longer transcript is left out whole, with the reason shown, never cut short. All sources in one prompt together may hold at most 600,000 characters, to stay inside the model's limits; a source over that total is left out the same way.
6. Prompt caching: source text is large and stable, so every source block sits in a cached position: canvas-scoped sources with the other whole-canvas material at the start of the first user message; branch-scoped sources in their node's user message with a cache breakpoint. The API allows four breakpoints per request; when there are more candidates, the largest blocks get them.
7. A source that fails while a reply is being prepared must not fail the reply. The AI is told, in place of the transcript, that this source could not be reached, and "What this node sees" shows it as left out with that reason.
8. Memory: the cache is bounded (10 minutes per entry, and a cap on total size, oldest dropped first).

## Units

### Unit 1 — Connect a source and place source bubbles
- Server: read SOURCE_URL and SOURCE_TOKEN. A small source client (list and get in this unit, search inside an item in Unit 2) behind one adapter, following pitfalls 1 to 3 and 8, with the 10-minute memory cache.
- `GET /api/health` and the page learn only whether a source is configured (true or false).
- New table source_bubbles: id uuid pk, canvas_id uuid fk on delete cascade, source_item_id text, title text, x real, y real, node_id uuid null fk nodes on delete set null, context_mode text default 'off', created_at, updated_at.
- API: `GET /api/source/items` (every ready item), `POST /api/canvases/:id/sources` (body: source_item_id, x, y, node_id; the server checks the item exists and takes the title from the source), `GET /api/sources/:id`, `GET /api/sources/:id/meta` (live title, date, length), `PATCH /api/sources/:id` (x, y, node_id, context_mode), `DELETE /api/sources/:id`.
- "+ Source" in the top bar, shown only when a source is configured. It opens a picker listing the items (title, date, length) with a box that filters by title; choosing one creates a source bubble at the middle of the view, attached to the selected card if there is one.
- Source bubble, collapsed size: type icon, title, date and length (fetched live; a loading state, and an error with Retry when the source cannot be reached). Drag to move, delete with an in-bubble confirm. Attached bubbles follow their card and Tidy carries them along, like files.
Verify: with no SOURCE_URL there is no "+ Source" button and /api/source/items answers 404; with a source configured the picker lists its ready items, typing part of a title narrows them, choosing one places a bubble showing title, date and length; reload and it persists; the database row holds only the item id and title; the token appears in no browser response; stop the source and the bubble shows an error with Retry.

### Unit 2 — Three sizes
- A size control on the bubble: collapsed, medium, large. The size is remembered per bubble in the browser.
- Medium: the summary, plus a search box that searches inside this transcript and lists the hits with their timestamps.
- Large: the full transcript, scrollable inside the bubble, with timestamps and speakers, and the same search box highlighting every hit, with a count and next/previous. Medium asks the source for its hits; large marks every place the typed text occurs in the transcript it has loaded. Choosing a hit in medium opens large at that place.
- API: `GET /api/sources/:id/summary` (for medium, no transcript text), `GET /api/sources/:id/transcript` (summary and segments, from the cache or live) and `GET /api/sources/:id/search?q=` (passed to the source's search inside that item; hits with timestamps).
- Scrolling inside a bubble scrolls the transcript, not the canvas. The other sizes never load the transcript until they are opened.
Verify: switch between the three sizes; medium shows the summary and finds a phrase with timestamps; large scrolls the whole transcript and highlights hits; reload keeps the size; the canvas payload still contains no transcript text.

### Unit 3 — The AI uses sources
- The source bubble gets the same context control (Off, This branch, Whole canvas), attach handle and bubble menu as files; it appears in context chips and in the Context panel's two sections.
- Context assembly: for each source in context the server fetches the transcript (cache or live) and sends it as text labelled `[Source: title]`, following pitfalls 5, 6 and 7.
- "What this node sees" lists sources with scope and whether each was included or left out and why (too long, source unreachable). `context_used` records the sources a reply used.
Verify (invented data): attach a source to branch A with "This branch", ask in a new child of A about something only the transcript says and get it right; ask the same in sibling branch B and it does not know; set a source to "Whole canvas" and ask from any branch; stop the source and ask again: the reply arrives and says the source could not be reached; a second prompt on the same path reads the transcript from the prompt cache (cache read tokens in the server log).

### Unit 4 — README, screenshots and close
- README: what a source is, the source API table, the two variables, the 10-minute cache and what is and is not stored. `.env.example` gets both variables.
- Screenshots retaken on an invented demo canvas with an invented transcript from a fake source.
- Regression pass in both themes, then rename this brief to __shipped.

## New ubiquitous language
Source: an external app that serves transcripts to this app over a small read-only API.
Source bubble: a bubble that points to one item in the source; it stores only the item's id and title, never the transcript.
