Question Bank Prep is a small self-hosted study app for one person. It reads multiple-choice question banks written in Markdown, grades your answers, remembers them across practice sets, shows your study notes, and has an optional AI tutor that uses your existing ChatGPT subscription through Codex.

This wiki is for people who want to know how it works, change it, or run it in an unusual way. To install and use it, the [README](https://github.com/GerardWu100/question-bank-prep#readme) is enough.

## What it does

- Reads question banks from plain Markdown files. Headings mark chapters, cases (shared passages) and questions. See [Question Format](Question-Format).
- Syncs a folder of bank files every time a library opens, so editing a file and reloading the page is enough. Progress survives edits, because questions are matched by content.
- Grades each answer as correct, unsure (correct but you marked it unsure), wrong, unanswered or ungradable (the bank gives no key).
- Builds practice sets per chapter, plus sets of your mistakes, your unsure answers and your flagged questions. A set keeps its membership and order after answers change.
- Remembers your latest answer to every question across all sets, so a new set never looks blank for a question you answered elsewhere.
- Shows a read-only folder of study notes (Markdown with math, tables, images and Mermaid diagrams) on the Materials page.
- Offers an AI tutor under each question, under each notes section, and on its own page. Before you answer it gives hints only; after you answer it explains, and it can search your study notes to cite the file and section.
- Keeps free-form notes and saved tutor replies on the Notes page.
- Stores everything in one SQLite database, with a checked backup and restore command.

## Main parts

- `apps/server/`: the Fastify web server. `store.ts` owns the database and the write rules; the route files own the HTTP interface.
- `packages/domain/`: the Markdown parser and the grading rules. The server and the command-line checks share it.
- `apps/web/`: the React page, built with Vite.
- `apps/ai-runtime/`: the adapter that talks to ChatGPT through the Codex login, read-only.
- `apps/calculator/`: a disposable Python (Pyodide) worker the tutor uses for arithmetic.
- `scripts/`: `check-bank`, `find-duplicates`, `backup`, and a synthetic benchmark.

## Project shape

```mermaid
flowchart TD
    Bank["Bank folder (*.md)"] -->|"sync on open"| Parser["Parser (packages/domain)"]
    Parser --> Store["Store: SQLite study.sqlite"]
    Notes["Study-notes folder (*.md)"] -->|"read-only"| Reader["Materials page"]
    Store --> Web["Web page: Practice, Notes, History, Settings"]
    Reader --> Web
    Web -->|"Ask AI"| Tutor["Tutor routes"]
    Tutor --> Adapter["Subscription adapter"]
    Adapter -->|"Codex login, read-only"| ChatGPT["ChatGPT"]
    Tutor -->|"tools"| Store
    Tutor -->|"tools, not in hint mode"| Notes
    Tutor -->|"calculate"| Calc["Pyodide worker"]
```

## Pages

| Page | Read it to |
|---|---|
| [Architecture](Architecture) | See the parts, the database records, the parser, sets and answer memory, folder sync, and every route |
| [Question Format](Question-Format) | Find the bank syntax and the `Answer (AI)` marker |
| [AI Tutor](AI-Tutor) | Understand the subscription adapter, models, what context each chat gets, hint mode, and the tools |
| [Docker and Operations](Docker-and-Operations) | Run the image, choose mounts, set the password and user ID, back up, restore, and update |
| [CFA Pipeline](CFA-Pipeline) | Follow how the CFA Level II bank is made from PDFs in three steps |
| [Development](Development) | Run from a checkout, test, use the bank tools, and publish images |
