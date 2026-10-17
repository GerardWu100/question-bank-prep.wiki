## Component boundaries

```mermaid
flowchart LR
    Web["apps/web (React)"] -->|"JSON over /api"| App["apps/server/src/app.ts"]
    App --> Store["store.ts (SQLite)"]
    App --> AI["ai-routes.ts"]
    App --> Focus["focus-routes.ts"]
    Index["index.ts (startup)"] --> App
    Index --> Material["material-routes.ts"]
    Index --> Reading["reading-routes.ts"]
    Material --> Files["material-files.ts"]
    Material --> Store
    Store --> Domain["packages/domain (parser, grading)"]
    AI --> Store
    AI --> Reading
    AI --> Runtime["apps/ai-runtime"]
    AI --> Calc["apps/calculator"]
    Scripts["scripts/check-bank, find-duplicates"] --> Domain
```

Each part has one job:

- `packages/domain/src/index.ts` parses Markdown into questions and grades answers. It has no database and no HTTP, so the command-line checks run the exact parser the app uses.
- `apps/server/src/store.ts` owns the database, the record shapes, and the shared write rules (versions, retries, search index).
- `apps/server/src/app.ts` builds the Fastify app: sign-in, request checks, and the practice, set, import, note and settings routes.
- `material-routes.ts` and `material-files.ts` read the bank folder (`MATERIAL_ROOT`). The folder is never written by sync.
- `reading-routes.ts` serves the study-notes folder (`READING_ROOT`) read-only, and holds the tutor's notes tools.
- `ai-routes.ts` owns chats, runs (one tutor reply in progress) and the tutor tools. See [AI Tutor](AI-Tutor).
- `index.ts` reads `.env`, refuses to listen beyond this computer without a password, registers everything and serves the built page.

## Workspace layout

| Path | Holds |
|---|---|
| `apps/server/src/` | Fastify server: `index.ts` startup, `app.ts` core routes, `store.ts` database, route files per area |
| `apps/web/src/` | `main.tsx` (all pages), `Markdown.tsx` (math, Mermaid, images), `api.ts`, `style.css` |
| `apps/ai-runtime/` | Subscription adapter over the pinned `@earendil-works/pi-ai` package |
| `apps/calculator/` | Pyodide worker supervisor (`index.ts`) and worker (`worker.mjs`) |
| `packages/domain/src/` | Parser and grading |
| `scripts/` | `check-bank.ts`, `find-duplicates.ts`, `backup.ts`, `benchmark.ts` |
| `examples/` | Small banks the tests parse; they double as format examples |
| `docs/user/`, `docs/prompts/` | Format guide; prompts for the CFA pipeline |
| `ops/RECOVERY.md` | Backup, restore and save-recovery runbook |
| `tests/`, `tests/e2e/` | Vitest unit tests; Playwright browser tests |

It is one npm workspace. Only `apps/web` has its own `package.json`; the server runs TypeScript directly through `tsx`, so there is no server build step.

## The Store and its SQLite records

One database file, `study.sqlite`, in `STUDY_DATA_DIR`. It runs in WAL mode (write-ahead log, so reads do not block a write) with a 5-second busy timeout.

| Table | Holds |
|---|---|
| `libraries` | One row per library: name, settings JSON (choice labels, tutor model, thinking level), `archived`, `version`, `sequence` (answer counter), `generation` (import counter) |
| `records` | Every other object as JSON, keyed by `id`, `library_id` and `kind` |
| `operations` | Retry receipts: operation ID, request hash, stored response |
| `search_index` | FTS5 full-text index over question text and notes |
| `schema_version` | Currently `1`; restore refuses any other value |

A library is a separate study space. The page uses the first library and offers "Create library" when there is none.

### Record kinds

| Kind | One record is | Notes |
|---|---|---|
| `file` | An imported Markdown source: path, full content, hash, `type` (`questions` or `note`), `local` (from the bank folder), `active` | Removed files stay, with `active: false` |
| `fileRevision` | An immutable copy of a file, id `<fileId>:<version>` | Tutor citations resolve these |
| `question` | One parsed question plus `topic`, `source`, `position`, `contentVersion`, `state` (latest overall answer) and `annotation` (flag) | Removed questions stay inactive as history |
| `questionRevision` | An immutable copy, id `<questionId>:<contentVersion>` | Written only when content changed |
| `import` | An import preview: parsed files, issues, identity proposals, and `committed` once done | A preview commits once; a retry gets the first result |
| `set` | A frozen practice set: `questionIds`, `filters`, `cursor`, and one item per question with that set's own answer | |
| `note` / `noteRevision` | A Notes-page note or a saved tutor reply (`provenance` `human-saved` or `ai`) and its revisions | |
| `chat` | One conversation with its messages | See [AI Tutor](AI-Tutor) |
| `run` | One tutor reply in progress or finished: status, model, sources, tool summaries | |
| `focus` / `focusRun` | Review items and AI synthesis runs | Server routes only; the page no longer shows Focus |

Versioned objects use JSON records instead of fully normalized tables. That keeps the schema small; the cost is that the overview and set views read whole lists of records. GUIDE_ROOT.md lists this as a possible limit for very large libraries.

### Write rules

Routes call these `Store` methods instead of writing SQL themselves:

| Method | Rule |
|---|---|
| `sql()` | Caches prepared statements; imports run the same statements thousands of times |
| `operation()`, `idempotent()`, `mutation()` | Run a write in one transaction. With an `operationId`, a retried request returns the first response; the same ID with different content is refused (`OPERATION_REUSED`). `idempotent()` requires the ID, `mutation()` makes it optional |
| `put()` / `putIndexed()` | `put()` stores a record. `putIndexed()` also refreshes its search entry; use it for any write that changes searchable text or `active` |
| `saveNote()` | Saves a note and its `<id>:<version>` revision |
| `deactivateFile()` | Marks a file and its questions inactive |
| `presentQuestion()` | The only place that removes the key and solution before a question leaves the server. Its `revealed` flag is also what decides tutor hint mode |

Most writes also carry an `expectedVersion` (or `expectedHash` for files and notes). A mismatch returns `409 VERSION_CONFLICT` with the current value, so a stale browser tab cannot overwrite newer work.

The search index holds question titles, case passages, stems and choices, but never keys or solutions. It also holds note files and Notes-page notes.

## The parser

`parseQuestions(content, path, labels)` in `packages/domain`:

1. Parses the Markdown into a syntax tree (remark, with GitHub tables and math). Only top-level headings count, so a heading inside a fenced code block cannot start a question.
2. Walks the headings in order. `Chapter …` sets the chapter and ends any case. `Case …` or `Vignette …` starts a passage that runs to its first `Question` heading, so exhibits under deeper headings stay in it. The case ends at the next heading of the same or shallower depth.
3. For each `Question …` heading, takes everything up to the next heading at its depth or shallower. Inside it, `Choices`, `Answer` (with or without `(AI)`) and `Solution` mark the sections. The stem is the text before the first of them.
4. Reads choices with a pattern built from the library's choice labels (default `A`–`E`), and the key from the first non-empty line under `Answer`.
5. Takes text as slices of the original source, which keeps math, tables and multi-line choices exactly as written.
6. Computes a fingerprint: a SHA-256 hash of the case passage, stem and choices with whitespace collapsed. Keys and solutions are left out, so fixing a key does not make a "new" question.

| Issue | Severity | Effect |
|---|---|---|
| Fewer than two choices, or a repeated label | error | Blocks the import |
| A letter one past the last label (for example `F.` with `A`–`E`) | error | Blocks the import; it is never merged into `E` |
| No `Question` headings in the file | error | Blocks it; import the file as a note instead |
| Missing or ambiguous key | warning | Imports; the question is ungradable |

### Re-import and question identity

When a file changes, each incoming question must either continue an old question (keeping its answers) or start a new one:

- **Automatic:** exactly one active question in the same file has the same fingerprint. Among several, the only one that also has the same title, chapter and case title.
- **Same heading, new content:** the preview raises a warning and an identity proposal. In a manual import the page asks; in folder sync, and whenever the question is left unanswered, it becomes a new question and the old one stays as removed-source history.
- A question keeps its `contentVersion`, and no revision is written, unless its fingerprint, key, `answerByAI` flag, solution, title, chapter or case title changed.
- A mapping whose choices changed is refused (`INCOMPATIBLE_CHOICES`): the saved letter would mean something else.
- A key change re-grades saved answers. Confidence is recalculated, but the answer's recency does not change.
- Old questions no incoming question claimed become inactive.

## Sets and answer memory

Every question has one **overall state**: the latest answer from any set. Every set item has its **own answer** too. Grading is one function:

```text
grade(selection, key, confidence):
  no key                      -> ungradable
  no selection                -> unanswered
  selection != key            -> wrong
  confidence == "unsure"      -> unsure
  otherwise                   -> correct
```

Sure/unsure is kept only for correct answers; a wrong answer clears it.

- **Answering** writes both the overall state and the set item in one transaction, increments the library's answer counter once, and stores a retry receipt.
- **Reading** a question in a set: if the set has no answer for it but the question was answered elsewhere, the set shows that latest answer and its solution. `presentSet` does the same for the coloured number strip (`itemStatuses`).
- **Building** a set: `POST /sets/preview` returns the count and `POST /sets` freezes the IDs. `Store.select` is the only filter, so the count shown always matches the set created. Filters: statuses, flagged, topic, chapter, source, a list of sources (the Practice toggles), and a text query. Orders: `source` (file path, then position), `older` (least recently answered first) and `shuffle` (seeded; a case's questions stay together, in source order).
- The page reuses an existing set whose filters and size match, so Start/Continue on a chapter reopens the same set where you left off.
- **Misclicked** re-saves the key as a sure answer, so a slip does not land in Mistakes.

Topic and source come from the file path inside the bank folder: topic is the first folder (`01-quantitative-methods`), source is the file name without `.md` (`qbank-2025`). A file at the top of the folder has an empty topic.

## Folder sync

With `MATERIAL_ROOT` set, the page calls `POST /imports/root-sync` each time a library opens; Settings → Sync folder now calls it on demand.

```mermaid
flowchart TD
    A["Refresh topic/source labels from paths"] --> B["Scan folder: every *.md, sorted"]
    B --> C{"Same files, same hashes?"}
    C -- "yes" --> D["Done: changed = false"]
    C -- "no" --> E["Preview all files"]
    E --> F{"Any errors?"}
    F -- "yes" --> G["Change nothing; return the issues"]
    F -- "no" --> H["Commit, accepting warnings"]
    H --> I["Deactivate local files no longer in the folder"]
```

- The scan skips dot-files and symlinks, follows subfolders, and refuses files over 5 MB.
- Every `.md` file in the folder is imported as a question bank. Keep notes and README files elsewhere, or the sync stops with "No Question headings found".
- One bad file blocks the whole sync; the page shows each error with file and line.
- Sync reads the folder only. A separate local-save route (`PUT /files/:id/local-save`) can write a bank file with a journal for crash recovery, but the page no longer has an editor; `ops/RECOVERY.md` covers the journal.
- Without `MATERIAL_ROOT`, the Materials page offers a manual upload with a preview, warnings to accept, and identity choices.

## Reading folder

`READING_ROOT` is a folder of Markdown study notes. Nothing writes to it, and it is never imported.

- `GET /api/reading` lists every `.md` file (dot-files and symlinks skipped). `GET /api/reading/file?path=…` returns one Markdown file or a PNG, JPEG, GIF or WebP image up to 20 MB.
- Paths are resolved inside the folder; `..`, absolute paths and any symlink on the way are refused. SVG is refused because it can carry scripts.
- The page splits a long file at `#` and `##` headings into sections of at least 150 lines, with Previous/Next, and remembers your place per browser.
- Relative image links resolve against the file's folder. ```` ```mermaid ```` blocks render with Mermaid in strict mode.
- `Markdown.tsx` repairs common `$$` slips from converted notes and keeps an escaped `\$` as a literal dollar. KaTeX is pinned to the version `rehype-katex` uses (0.16.47); a mismatch makes subscripts render at full size.
- Each section has its own tutor chat. See [AI Tutor](AI-Tutor).

## Request checks

Hooks in `app.ts` apply to every `/api/` request, in this order:

1. **Host check:** without a password, only `localhost`, `127.0.0.1` and `::1` are accepted as the `Host`. This stops a web page on another site from reaching the app through a renamed host (DNS rebinding).
2. **Origin check:** a write (anything but GET, HEAD, OPTIONS) whose `Origin` is a different host, or that the browser marks `cross-site`, is refused.
3. **Sign-in:** with `STUDY_PASSWORD` set, every route except those marked `config.public` needs the session cookie.
4. **Archived library:** writes to an archived library are refused, except routes marked `config.allowWhenArchived` (settings, so you can unarchive).
5. **Field types:** the body must be a JSON object, and known text fields must be strings.

Sessions live in memory for 24 hours and end on restart. Sign-in is limited to 10 tries a minute; all routes share a limit of 300 requests a minute. The body limit is 12 MB.

## Routes

`<lib>` stands for `/api/libraries/:libraryId`.

| Route | Does |
|---|---|
| `GET /api/health` | Liveness check (public) |
| `GET`, `POST`, `DELETE /api/session` | Sign-in state, sign in, sign out (public) |
| `GET`, `POST /api/libraries` | List, create |
| `GET`, `PATCH <lib>/settings` | Name, archived, choice labels, tutor model, thinking level |
| `GET <lib>/overview` | Status counts, topic/source/chapter catalog with progress, set summaries |
| `GET <lib>/questions/:id` | One question, hidden key until answered (`?setId=` for set state) |
| `POST <lib>/questions/:id/answer` | Save an answer |
| `PATCH <lib>/questions/:id/annotation` | Flag or unflag |
| `POST <lib>/sets/preview`, `POST <lib>/sets`, `GET <lib>/sets` | Count, create, list |
| `GET`, `PATCH <lib>/sets/:id` | Read a set, move its cursor |
| `POST <lib>/imports/preview`, `POST <lib>/imports/:id/commit` | Manual import |
| `GET /api/material-root` | Is a bank folder configured |
| `POST <lib>/imports/root-sync` | Folder sync |
| `POST <lib>/imports/root-preview`, `POST <lib>/imports/:id/root-commit` | Two-step folder import with identity choices |
| `GET <lib>/files`, `GET`, `PUT`, `DELETE <lib>/files/:id` | Sources; `?revision` reads a revision |
| `PUT <lib>/files/:id/local-save` | Write a bank-folder file with a journal (no page uses it) |
| `GET /api/material-recovery`, `POST <lib>/material-recovery/:id` | List and resolve interrupted saves |
| `GET <lib>/search?q=` | Full-text search |
| `GET`, `POST <lib>/notes`, `PUT <lib>/notes/:id` | Notes |
| `GET /api/reading`, `GET /api/reading/file` | Study-notes folder |
| `GET /api/models` | Codex account models and their thinking levels |
| `GET`, `POST <lib>/chats`, `GET <lib>/chats/:id` | Conversations (`?setId=` filters hint messages) |
| `POST <lib>/chats/:id/messages` | Send a message; starts a run |
| `GET <lib>/runs/:id`, `POST <lib>/runs/:id/cancel` | Poll or stop a reply |
| `GET <lib>/chats/:chatId/messages/:messageId/sources/:sourceId` | Open a cited source revision |
| `POST <lib>/chats/:chatId/messages/:messageId/save-note` | Save a reply as an AI note |
| `GET <lib>/focus`, `POST <lib>/focus/refresh`, `POST <lib>/focus/synthesize`, `PATCH <lib>/focus/:id` | Focus items (no page uses them) |
| `GET <lib>/export` | All records of a library as JSON (`study-library-v1`) |

Anything outside `/api/` serves the built page from `apps/web/dist`, falling back to `index.html` so links like `#/practice/<setId>` work. A missing `/api/` or `/assets/` file is a 404, so an old tab fails clearly. The page keeps its view in the URL hash and adds a browser history entry per view change.
