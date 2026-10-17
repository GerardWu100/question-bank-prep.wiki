How to run the code from a checkout, test it, use the bank tools, and publish the image. For what the parts do, read [Architecture](Architecture) first.

## Run from a checkout

You need Node.js 24 or newer and npm. `better-sqlite3` downloads a prebuilt binary when one matches your platform; otherwise it compiles, which needs a C++ toolchain. Install `ripgrep` (`rg`) too: the tutor's `rg` tool and its tests call the real program.

```bash
git clone https://github.com/GerardWu100/question-bank-prep.git
cd question-bank-prep
npm ci
cp .env.example .env    # optional: password, data folder, bank and notes folders
npm run build
npm start
```

Open `http://127.0.0.1:3000`. Data goes to `app-data/` (ignored by Git) unless `STUDY_DATA_DIR` says otherwise. The variables are listed in [Docker and Operations](Docker-and-Operations#without-docker).

For work on the page, run the server and the Vite dev server in two terminals:

```bash
npm run dev       # API on 127.0.0.1:3000
npm run dev:web   # page on 127.0.0.1:5173, hot reload
```

Vite forwards `/api` to port 3000 and keeps the browser's `Host` header, so the server's Origin-equals-Host check still passes. The server has no watch mode; restart `npm run dev` after server changes.

## npm scripts

| Script | Does |
|---|---|
| `npm start`, `npm run dev` | Run the server with `tsx` (no build step for the server) |
| `npm run dev:web` | Vite dev server for the page |
| `npm run build` | Build the page into `apps/web/dist` |
| `npm run typecheck` | `tsc --noEmit` over the whole workspace |
| `npm test` | Vitest unit tests (`tests/*.test.ts`) |
| `npm run test:e2e` | Playwright browser tests (`tests/e2e/`) |
| `npm run backup -- backup\|restore <source> <destination>` | Checked snapshot and restore; see [Docker and Operations](Docker-and-Operations#back-up) |
| `npm run check-bank -- <files or folders>` | Parse banks with the app's parser |
| `npm run find-duplicates -- <bank-folder>` | List likely duplicate questions |

`npx tsx scripts/benchmark.ts [count]` imports a synthetic bank (10,000 questions in 100 files by default) and measures indexed search. On the author's Mac the import took 7.5 s, search p95 was 3.5 ms and peak memory about 409 MiB. These are synthetic numbers, not a promise for other banks or machines.

## Tests

| File | Covers |
|---|---|
| `question-format.test.ts` | Parses every file in `examples/`; parser edge cases (cases, solutions, answer spellings, extra labels, setext titles); re-import identity |
| `server.test.ts` | Saved answers, cursor and revisions survive a reopen; sure/unsure grading; retries; stale writes; key correction; carrying the latest answer into new sets; stale previews |
| `material-files.test.ts` | Bank-folder path rules: traversal and symlinks refused, outside edits preserved, interrupted saves listed |
| `material-routes.test.ts` | Folder sync: imports, skips unchanged bytes, follows edits and removals; local save with a stale-bytes check |
| `reading-routes.test.ts` | Notes folder served read-only with escapes refused; notes search finds lines with every word and names their section |
| `ai-calculator.test.ts` | Calculator limits and isolation; no API-key use; cancel, interruption and partial replies; reasoning summary and thinking level; hint-mode withholding; tool scoping |
| `recovery.test.ts` | Snapshot and restore of every record kind; corrupt backups refused |
| `markdown-dollars.test.ts` | Math rendering: escaped dollars, `$$` fence repairs, aligned equations, `\( \)` and `\[ \]` |
| `server-focus.test.ts` | Focus synthesis evidence rules (server routes only) |
| `e2e/study.spec.ts` | In Chromium: import, answer, correct, flag, resume a set; a phone-sized screen keeps everything inside the viewport |

Tests use synthetic material and `examples/`, never a real bank. The AI tests inject a fake provider; the normal app never invents AI replies. Playwright starts both servers itself with a fresh data folder in `/tmp`.

The reproducible Linux check is the Dockerfile's `test` target. It runs the type check, unit tests, build and browser tests on Node 24:

```bash
docker build --target test -t question-bank-prep-test .
docker run --rm question-bank-prep-test
```

## CI workflows

| Workflow | Runs on | Does |
|---|---|---|
| `.github/workflows/tests.yml` | Every push to `main`, every pull request, and when called by the image workflow | Node 24, installs ripgrep, `npm ci`, typecheck, unit tests, build, Chromium browser tests |
| `.github/workflows/publish-image.yml` | Pushes to `main` that change image inputs (`Dockerfile`, `.dockerignore`, `package*.json`, `tsconfig.json`, `apps/`, `packages/`, the workflow), `v*.*.*` tags, or the manual Run button | Runs the tests first, then builds the `app` target for amd64 and arm64 and pushes to GHCR |

A commit whose tests fail never becomes an image. Docs, tests and examples do not enter the image, so changing them does not rebuild it. Tags pushed are listed in [Docker and Operations](Docker-and-Operations#pinning-a-version). To publish a release:

```bash
git tag v1.0.0 && git push origin v1.0.0
```

## `check-bank`

Runs `parseQuestions` on bank files outside the app, for a person or an AI extraction loop.

```bash
npm run check-bank -- question_bank/01-quantitative-methods/qbank-2025.md question_bank/
```

- Folders are searched recursively for `.md`; files named `README.md` are skipped.
- One summary line per file: questions, keyed (how many by AI), with solution, chapters, cases. Then every issue as `ERROR line N: …` or `WARNING line N: …`, and a total.
- Besides the importer's own issues, it warns about duplicate question titles within one file (titles are the question IDs) and questions outside any chapter.
- Exit status: 0 with no errors, 1 when any file has an error, 2 for a usage mistake. A loop can stop on a non-zero exit.

It uses the default labels `A`–`E`; a bank with other labels needs the same setting in the app.

## `find-duplicates`

Lists likely duplicate questions for a person or an AI to judge. It changes nothing.

```bash
npm run find-duplicates -- question_bank/05-equity --threshold 0.9 --out /tmp/duplicates.md
```

How it decides:

1. Parse every file with the app's parser. Topic is the first folder under the given folder; only questions of the same topic are compared, and never two questions of the same case.
2. Normalize the stem plus choices: lower case, LaTeX commands and Markdown symbols removed, whitespace collapsed.
3. When either question has a case passage, the two passages must pass the same similarity threshold first: one stem over different exhibit data is a different question.
4. Label the match:

| Kind | Rule |
|---|---|
| `same text` | Normalized text identical |
| `numbers differ` | Identical once every number is replaced by `#` |
| `similar 0.93` | Jaccard similarity of the word sets (numbers masked) at or above the threshold; both questions need at least 8 distinct words |

Jaccard similarity of word sets $A$ and $B$ is $|A \cap B| / |A \cup B|$: 0 means no shared words, 1 means the same set. For example, two 10-word stems sharing 9 words have $9 / 11 \approx 0.82$, below the default 0.9.

5. Join matches into groups (if A matches B and B matches C, one group A, B, C).

The report is Markdown: one table per group with question title, `file:line`, key (marked `(AI)` when AI wrote it), whether a solution exists, and the start of the stem. Write it outside the bank folder, because the app imports every `.md` there.

## Project notes

| File | Read it for |
|---|---|
| `GUIDE_ROOT.md` | Design reasons, state rules, open issues and verification limits |
| `ops/RECOVERY.md` | Backup, restore and interrupted-save recovery |
| `docs/reference/local-validation.md` | What was verified natively and in Docker, and what was not |
| `docs/user/question-format.md` | The bank format, kept in step with the parser by the tests |
