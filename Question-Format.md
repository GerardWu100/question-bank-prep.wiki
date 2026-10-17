The full guide is [docs/user/question-format.md](https://github.com/GerardWu100/question-bank-prep/blob/main/docs/user/question-format.md), with working examples in [examples/](https://github.com/GerardWu100/question-bank-prep/tree/main/examples). The tests parse every example file, so the guide fails the build when it drifts from the parser. This page is the short version.

## One question

```markdown
# Chapter 1 Time Value of Money

## Question 1
What is the future value of \$1,000 at 5% for two years?

### Choices
A. \$1,100.00
B. \$1,102.50
C. \$1,105.00

### Answer
B

### Solution
$FV = 1000 \times 1.05^2 = 1102.50$.
```

| Heading (not case-sensitive) | Meaning |
|---|---|
| `Chapter …` | Chapter for the questions after it; ends any open case |
| `Case …` or `Vignette …` | Shared passage for the deeper `Question` headings below it |
| `Question <id>` | Starts a question; `<id>` is any text |
| `Choices` or `Choice` | The options, one per line: `A. text`, `A) text` or `A: text` |
| `Answer`, `Answer key`, `Correct answer` | The key: the first non-empty line names one label |
| `Answer (AI)` and the same three with ` (AI)` | A key written by AI (see below) |
| `Solution` or `Explanation` | Shown after you answer |

Rules that cause most mistakes:

- `Choices`, `Answer` and `Solution` sit **one level deeper** than their `Question`.
- Case questions sit one level deeper than the case heading. A heading at the case's own level ends the case.
- Labels default to `A`–`E`. Set Settings → Choice labels **before** importing a bank that uses other labels.
- `A or B` and `A, C` are not keys. A question without a usable key imports with a warning and is ungradable.
- Escape a literal dollar as `\$`; `$…$` and `$$…$$` are math.
- In the bank folder, every `.md` file is read as a bank. Keep notes and README files elsewhere.

Check files before the app sees them:

```sh
npm run check-bank -- path/to/bank.md path/to/folder
```

It runs the same parser, adds two warnings the importer does not (duplicate question titles in one file, questions outside a chapter), skips `README.md`, and exits with status 1 on any error. See [Development](Development#check-bank).

## The `Answer (AI)` marker

Some sources give no key. Step 3 of the [CFA Pipeline](CFA-Pipeline) has an AI solve those questions and write the key under `Answer (AI)` instead of `Answer`:

```markdown
#### Answer (AI)

B

#### Solution

<worked explanation>
```

What the app does with it:

| Where | Behaviour |
|---|---|
| Grading | Same as any key |
| Stored question | `answerByAI: true` |
| Practice page | Not shown. Hovering the "Answer: B" line shows "AI-written answer, not from the source" |
| Re-import | `answerByAI` counts as content, so a source key replacing an AI key (or the reverse) makes a new question revision |
| `check-bank` | Prints `N keyed (M by AI)` per file |
| `find-duplicates` | Shows the key as `B (AI)` in the report |

The parser sets `answerByAI` only when the heading ends in `(AI)` **and** a usable key was found. The marker is the heading alone; nothing in the visible text needs to say "AI".

One more display rule: a bank solution's last line of the form `*Source: …*` is for tracing the question back to its source. The practice page hides that line.
