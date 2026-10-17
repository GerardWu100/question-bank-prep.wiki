The tutor is optional. Practice, grading and notes work with no AI at all; an account problem disables only the tutor.

## Subscription adapter

The app uses your existing ChatGPT subscription through the login that the Codex app keeps. It never uses an API key, and has no billing fallback.

`apps/ai-runtime/index.ts` (`SubscriptionProvider`) reads two files from `CODEX_HOME` (default `~/.codex`; `/codex` in the image) on each request:

| File | Used for | Refused when |
|---|---|---|
| `auth.json` | The ChatGPT access token | `auth_mode` is not `chatgpt`, the token is missing, or it expires within a minute |
| `models_cache.json` | The account's model catalog | Missing, or `fetched_at` is more than 24 hours old |

The app reads these files only. It does not copy them, refresh the token or write anything back. **Codex stays the only owner of the login**: when the token expires or the catalog goes stale, open Codex, and the tutor works again. Two programs refreshing one rotating login would sign each other out, which is why the app never refreshes it.

The transport is the pinned `@earendil-works/pi-ai` 1.2.0 package, called directly through its `openai-codex-responses` stream so that none of its own credential lookup or refresh runs. Tokens never reach the browser, the database or error messages.

## Models and the thinking level

`GET /api/models` lists every model in the Codex catalog that is not marked hidden, in Codex's order. A model is enabled only when the pinned adapter can also call it.

The model and its **Thinking** level (reasoning effort) are library settings, chosen once on Settings → AI model. The chat box has no model picker.

| Setting | Stored in | Default |
|---|---|---|
| Model | `library.settings.model` | `gpt-6.1-sol` |
| Thinking level | `library.settings.effort` | The model's Codex default |

The levels offered for a model are the ones Codex lists for it, limited to those the adapter can send: `none`, `minimal`, `low`, `medium`, `high`, `xhigh`, `max`. Every request sends a level: the library's choice when the model supports it, otherwise the model's default. A chosen model that is unavailable fails the reply with a clear message; no other model is substituted.

## Places, modes and context

There are three places to talk to the tutor. Each sends a different context with your message.

| Place | Chat saved per | Context sent |
|---|---|---|
| Under a practice question | Question (one chat per question) | The question: title, stem, choices, case passage, topic, chapter, source. After you answer, also the key, the solution, your answer and your result |
| Under a Materials section (Ask AI about this section) | Section of one notes file | That section's text, up to 40,000 characters |
| Ask AI page | Conversation | None beyond the conversation |

All chats also send up to the last 12 completed messages, each cut to 4,000 characters. History lists every conversation.

Two one-click buttons send a ready-made request: **Hint** before you answer, **Explain** after you answer and under each section.

### Hint mode

A chat under a question is in **hint mode** until you answer that question. The switch is the same `revealed` flag that hides the key from the practice page, so the two cannot disagree. In a set, a question counts as answered when that set has an answer, or when the question was answered anywhere else.

| In hint mode the tutor | Detail |
|---|---|
| Gets no key, solution or result | The question context leaves them out |
| Is told not to reveal the answer | One hint at a time |
| Has no study-notes tools | The notes include solved question banks |
| Has no `get_my_results` or `get_my_chats` | Those hold solved answers |
| Sees only this set's hint messages | Earlier full-mode replies under the question are not sent, nor shown |
| Cites a question without its solution | The source route returns content only for a hint reply |

`search_materials` still works in hint mode, but returns only active questions, without keys, and no notes.

This filtering controls what the app sends. It does not stop a capable model from solving a visible question by itself.

After you answer, the chat shows all its messages again.

## Tools

Tools let the model fetch data during a reply. All are read-only and scoped to the library or the notes folder.

| Tool | Modes | Does |
|---|---|---|
| `search_materials` | all | Full-text search of this library; up to 8 results |
| `read_material` | all | Read one returned source by ID |
| `calculate` | all | Run short Python in the Pyodide worker |
| `search_study_notes` | full, with `READING_ROOT` | Lines that contain every query word (case ignored), with file, line number and nearest heading; up to 20 hits, 240-character snippets |
| `list_files` | full, with `READING_ROOT` | Notes files with line counts, like `ls`/`find`; optional folder and glob (`*`, `**`, `?`); up to 200 files |
| `read_file` | full, with `READING_ROOT` | Numbered lines of one notes file from a 1-based offset; default 80, at most 200 lines |
| `rg` | full, with `READING_ROOT` | Ripgrep in the notes folder (rules below) |
| `get_my_results` | full | Up to 20 of your answered questions, with keys and your answers |
| `get_my_chats` | full | Up to 5 saved chats, the last 4 completed messages of each |

### `rg` limits

There is no general shell. `rg` exists because Codex models already know it well.

- Runs `rg --no-config --no-follow <args>` with no shell, the notes folder as the working directory, and only `PATH` in the environment.
- Refuses `--pre…`, `--config…`, `--ignore-file…`, `--search-zip`, any short-flag group containing `z` (those run decompressors or other programs), absolute paths and any `..` path part.
- At most 20 arguments of 300 characters; a 10-second timeout; output cut to 20,000 characters (`truncated: true` says so). Exit code 1 (no matches) is a normal answer.
- Needs `rg` installed. The image and CI install it.

### Other bounds

| Bound | Value |
|---|---|
| Your message | 20,000 characters |
| Whole prompt | 80,000 characters |
| Reply | 100,000 characters |
| Tool rounds per reply | 6 |
| Tool calls per round | 8 |
| One tool result | 24,000 characters of JSON |
| Request timeout | 120 seconds |
| Replies at once | 1 for the whole app (`AI_BUSY` otherwise) |

The calculator allows 32 KiB of code, 64 KiB of inputs, 32 output names, 64 KiB of output, 30 seconds to start and 5 seconds to run, one job at a time. Only the `math`, `statistics`, `decimal` and `fractions` modules can be imported. It is practical local containment, **not an operating-system sandbox**; do not expose the app to untrusted users.

## Runs, streaming and interruption

Sending a message saves your message and an empty assistant message, then starts a **run**. The page polls `GET /runs/:id` every half second while it streams; there is no server-sent-events route. Partial text is saved about every 200 ms.

A reply is `completed` only when the provider ends with a normal stop. Otherwise it is kept as `failed`, `cancelled` (Stop button) or `interrupted` (stream ended early). A restart marks every unfinished run `interrupted` and keeps its partial text.

## Reasoning summaries

When a thinking level is sent, the adapter asks for a detailed reasoning summary. The provider returns summaries, not raw reasoning. The summary is saved on the reply as `reasoning`, and the page shows it as a folded **Reasoning** line above the reply. Short reasoning may produce no summary, and then there is no line.

## Sources and the `Source:` line

Two different things carry the word "source":

1. **Source handles.** Each reply stores the sources it was given: the current question, plus every question, note file or note returned by `search_materials` or `read_material`, each with its version. `GET …/sources/:sourceId` opens the exact revision the model saw. A handle proves what was supplied, not that the model's claim about it is right. The page shows no chip for the question you are on.
2. **The `Source:` line.** The system prompt asks the model to end with one line, `Source: …`, naming the notes file and section or the library sources it used. Under a practice question it leaves the line out when it used only that question. Elsewhere it writes `Source: general CFA knowledge` when no notes were used.

The system prompt also asks for math as `$…$` and `$$…$$` and money as `\$45`. The page converts `\( \)` and `\[ \]` anyway, because models often use them.

## Saving replies

A completed reply can be saved as an AI note (`provenance: ai`, with model and sources). AI notes appear on the Notes page. The tutor itself cannot write anything: every save is a separate action you take.
