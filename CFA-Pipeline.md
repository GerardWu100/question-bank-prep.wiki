The app works with any bank in the [Question Format](Question-Format). Its author's own bank is CFA Level II, built from study-material PDFs in three AI-assisted steps. This page explains that pipeline, so you can reuse it for another exam.

## Where things live

The pipeline runs in a separate, **private** `cfa` repository. All study text stays there: the PDFs, the converted notes, the extracted questions. This repository is public and holds only the app, the checking tools and the prompts. Never copy question text or study material into it.

| Location | Holds | Repository |
|---|---|---|
| `materials/` | Original PDFs (never changed) | `cfa` |
| `md_materials/` | The PDFs as Markdown notes, mirroring `materials/`, one folder per PDF with its images | `cfa` |
| `question_bank/<NN-topic>/<source>.md` | Extracted banks: one file per source per topic, images in `assets/` | `cfa` |
| `notes/CFA_Level_II_Curriculum.md` | The 51 learning modules (LM) used as chapters | `cfa` |
| `.agents/skills/cfa-question-bank/` | Step 2 skill: `SKILL.md`, `template.md` (output layout), `sources.md` (topic and source codes, extraction log) | `cfa` |
| `.agents/skills/cfa-question-review/` | Step 3 skill: `SKILL.md`, `review-log.md` (removals, AI keys, unresolved questions) | `cfa` |
| `docs/prompts/*.md` | The prompt to send for each step | this one |
| `scripts/check-bank.ts`, `scripts/find-duplicates.ts` | Tools the skills call | this one |

A **skill** here is a folder of instructions (`SKILL.md` plus reference files) that an AI coding agent loads when the prompt names it. The prompts are short because the skills hold the rules.

The ten topic folders are `01-quantitative-methods` through `10-ethics`. The app turns the folder into the **topic** and the file name into the **source** on the Practice page.

```mermaid
flowchart LR
    PDF["materials/*.pdf"] -->|"1. pdf-to-markdown"| MD["md_materials/*.md"]
    MD -->|"2. cfa-question-bank skill"| QB["question_bank/NN-topic/source.md"]
    QB -->|"3. cfa-question-review skill"| QB
    QB -->|"mount /question_bank, sync on open"| App["Question Bank Prep"]
    MD -->|"mount /materials, read-only"| App
```

## Step 1: PDF to Markdown

Prompt: [docs/prompts/pdf-to-markdown.md](https://github.com/GerardWu100/question-bank-prep/blob/main/docs/prompts/pdf-to-markdown.md). This step is finished; the prompt stays for reference and new PDFs.

- Convert every page faithfully: same content, order, wording, values and units, with slide clutter removed and non-English text translated.
- Keep every exercise and supplied answer. Never invent answers; flag apparent source errors and unreadable parts instead.
- Math as LaTeX in dollar delimiters, checked against the rendered page, not just the extracted text. Literal currency written as `\$100`.
- Tables as Markdown tables, diagrams as Mermaid or text diagrams. Screenshot only pictures that cannot be written as text.
- One PDF at a time: finish, verify, commit and push, then the next.

The output is also the app's reading folder, so these notes appear on the Materials page and the tutor can search them.

## Step 2: extract questions

Prompt: [docs/prompts/extract-questions.md](https://github.com/GerardWu100/question-bank-prep/blob/main/docs/prompts/extract-questions.md). One job is one source and one topic:

```text
Use the cfa-question-bank skill. Extract <source>, topic <NN Topic>, into question_bank/<NN-topic>/<source-file>.md. Run every check in the skill, update sources.md, report the counts and any skill gaps, then commit and push.
```

The skill adds CFA naming on top of the app's format:

| Heading | Use |
|---|---|
| `# CFA L2 · <NN> <Topic> · <Source name>` | File title, once |
| `# Chapter LM<NN> <LM title>` | One per learning module that has questions, in LM order |
| `## Case <TOPIC>-<SRC>-C<NN> <name>` | Item-set passage; its exhibits come before its first question |
| `### Question <TOPIC>-<SRC>-C<NN>-<n>` | Question in a case |
| `## Question <TOPIC>-<SRC>-<id>` | Standalone question |

Main rules:

- **Copy word for word.** No rewording, summarizing or correcting. For a regular source, the agent writes a small transform script instead of retyping, because a script cannot misquote.
- Normalize choices to `A. text`, and delete markers such as `[Correct]` that would leak the key.
- **No key in the source:** leave out the `Answer` heading and write `> Key not given in source.` Step 2 never solves questions.
- Multiple choice with two or more options only; other exercises are counted as skipped.
- Each solution ends with a `*Source: <source>, <location>.*` line for tracing; the app hides it while you practise.
- Inside one source, keep one copy of a repeated question. Across sources, keep both; step 3 removes them.

Checks before commit: `check-bank` shows 0 errors, and every missing-key warning matches a question that truly has no key; extracted plus skipped equals the count expected from the source; every key matches the source key; a few random questions are read against the source; no `[Correct]` markers remain. The run adds a row to the extraction log in `sources.md`.

## Step 3: review, dedupe and missing keys

Prompt: [docs/prompts/review-questions.md](https://github.com/GerardWu100/question-bank-prep/blob/main/docs/prompts/review-questions.md):

```text
Use the cfa-question-review skill on question_bank/<NN-topic>/ (or the whole question_bank/). Dedupe first, then write missing answers using md_materials as reference. Do not edit md_materials. Run every check in the skill, update review-log.md, report the counts, then commit and push.
```

**Part A, dedupe.**

1. `find-duplicates` lists candidate groups within a topic (threshold 0.9; the skill also tries 0.85 once to catch renamed case sets). See [Development](Development#find-duplicates) for how it scores.
2. The agent reads each group. The same question with different numbers, names or small wording changes is a duplicate. The same stem testing a different concept, or a question that is one step of a longer one, is not.
3. Keep any one copy, preferring one with a source key and a solution. A case is removed only as a whole, when more than half of its questions copy one other case and its unique questions are tested elsewhere.
4. Every removal goes into `review-log.md` with the source's own ID, because step 2 must reapply the log after any re-extraction.

**Part B, missing keys.**

1. For each missing-key warning, the agent solves the question from the passage and `md_materials`, and computes any number with Python.
2. It checks the answer a second, independent way. If the two disagree, no key is written and the question is logged as unresolved.
3. A key is written under `Answer (AI)`, with a worked solution and the reference used. See [Question Format](Question-Format#the-answer-ai-marker) for what the app does with the marker.
4. Source keys are never changed. A suspected source error gets one line, `> **Possible source error (AI):** …`, in the solution.

Finish checks: `check-bank` shows 0 errors; every remaining missing-key warning is logged as unresolved; the count of `Answer (AI)` headings equals the AI keys logged.

## How the bank reaches the app

The app reads `question_bank/` as its bank folder (`/question_bank` in Docker, `MATERIAL_ROOT` otherwise) and `md_materials/` as its reading folder (`/materials`, `READING_ROOT`). It syncs the bank folder every time a library opens, so a pushed and pulled change shows up on the next page load. No manual import is needed.

Re-extracting or editing a file keeps your progress: questions are matched by a fingerprint of their passage, stem and choices, so fixing a key or a solution keeps your answer and re-grades it. See [Architecture](Architecture#re-import-and-question-identity).
