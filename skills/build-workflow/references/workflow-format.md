# Writing a Pulsar workflow

A workflow is a task someone repeats, written down so an agent can do it on every run with nobody watching: a `SKILL.md` plus any scripts and reference files. Your loop:

1. Understand what it is given and what it must hand back.
2. Write `SKILL.md` (and scripts or references) with `write_file`.
3. Run it once on a realistic input, read the result, fix the instructions.
4. Save the inputs that matter as test cases and evaluate when asked.

## How a run sees the workflow

A run is one agent turn in a fresh sandbox, with nobody to ask:

- the workflow's files are in `/workspace/workflow` (SKILL.md is also in its first message);
- the project's knowledge base is in `/workspace/knowledge` (read-only);
- input files are in `/workspace/inputs`; the input text is in its first message;
- **only files written to `/workspace/out` are returned**; everything else is deleted;
- with an `output_schema`, the structured result goes to `/workspace/out/output.json`;
- its last message is the answer returned to the caller, with its assumptions under `## Assumptions`.

Write for that reader: an agent that cannot ask questions, so every judgement call needs a default.

## SKILL.md

```markdown
---
name: invoice-summary
description: >-
  Reads an invoice PDF and returns the supplier, total and due date, with a
  one-page summary as a PDF.
output_schema:
  type: object
  properties:
    supplier: { type: string, description: Supplier name as printed }
    total: { type: number, description: Invoice total incl. tax }
    due_date: { type: string, description: ISO date }
  required: [supplier, total, due_date]
secrets: [ERP_TOKEN]
connections: [linear]
---

# Invoice summary

## Inputs

- **Invoice**: one PDF in /workspace/inputs.
- **Notes**: optional text with anything to look out for.

## Steps

### 1. Read the invoice

Extract the text with `pdftotext -layout`. If the PDF has no text layer, say so and stop.

### 2. Find the fields

When two totals appear, take the one labelled with tax. Check the supplier: `with-secrets ERP_TOKEN -- python3 /workspace/workflow/scripts/lookup.py "<supplier>"`.

### 3. Write the results

Write /workspace/out/summary.pdf, then /workspace/out/output.json.

## Output

- **output.json**: supplier, total, due_date.
- **summary.pdf**: one page.
```

### Frontmatter fields

- `name` (required): short, lower-case, hyphens.
- `description` (required): one or two sentences, what it takes and what it returns.
- `model` (optional): leave it out unless asked; the workflow then runs on Pulsar's default model. If the person wants another one, ask them to pick it on the workflow's page in Pulsar.
- `output_schema` (optional): a JSON Schema object (type, properties with descriptions, required). The run validates `/workspace/out/output.json` against it and corrects once if it does not match. Say in a step exactly when to write output.json. Without it the answer is free text.
- `secrets` (optional): every project secret the workflow uses, by name (capital letters, digits, `_`). A run can use only the secrets listed; a `with-secrets` name missing from the list fails that command.
- `connections` (optional): every connected app or MCP server the workflow uses, by name (`connections: [linear, gmail]`: lower-case letters, digits, `-`, `_`). A run refuses to start until each is connected in the project; `get_workflow` shows each one's state.
- `inputs` (optional): a list of `{ label, hint }` (or plain strings) for what the caller provides. Without it the `## Inputs` section is read.

Writing SKILL.md with `write_file` returns `errors`: fix every one.

### Body

- **Inputs**: a `## Inputs` section of bullets, `- **Label**: hint`.
- **Steps**: a `## Steps` section with numbered headings `### 1. Title`, `### 2. Title` (2 to 8, titles under 40 characters). The first line under each heading is the step's summary, so make it a plain sentence; detail, edge cases and commands go below it.
- **Output**: a `## Output` section of bullets naming what the caller gets, unless `output_schema` already says it.
- **Deliverables**: every file the caller should receive is written to `/workspace/out` with an absolute path, named in the steps.
- **Secrets**: run a command that needs one as `with-secrets NAME -- cmd` (one bash call; the value is in `$NAME`, or a file path in `$NAME_FILE` for a file secret). Never print a secret or write it to a file.
- **Connected apps**: name the app in the step that uses it. Writes in a run happen at once with no approval, so say exactly which writes the workflow may make.
- **Large app or MCP results**: when a script will read a tool result, have the step pass `save_to` to `mcp_call_tool` or `app_execute` (`save_to: /workspace/work/themes.json`). The engine writes the full result to that file (masked like any result, up to 10 MB, not cut at 100,000 characters) and the agent sees only its path, size and first lines. Never have the agent copy a result into a file by hand: it is slow, costly and cannot be checked.
- **Knowledge**: refer to knowledge files by their path under `/workspace/knowledge`.
- **Workflow map (always)**: every workflow, a straight sequence included, ends the file with `## Workflow map` and one fenced `pulsar-workflow` JSON block: `{"version": 1, "steps": [{"title", "detail", "kind": "action" | "decision" | "loop", "branches"?: [{"when", "then"}], "children"?: [...], "agents"?: [{"name", "role"}]}]}`, at most 8 steps a level and 2 levels, titles matching the step headings, each branch's `then` the exact title of the step it leads to. Every step that runs a subagent, one or several, lists each in `agents` (1 to 6, each name used in that step's text and as its `subagent` call's `description`), so the overview shows it before any run. Every step that runs `decide` lists its question ids in `"decides": ["team", "urgency"]` (1 to 8, each an id in its `questions.yaml`). Update the map with every change to the steps; an invalid map is ignored and no subagents are shown.

## Writing the instructions

- Explain why a step matters instead of shouting MUST; an agent that understands the goal handles the case you did not foresee.
- Give a default for every judgement call ("if the date is missing, use the invoice date and say so").
- Put anything mechanical (parsing, maths, formatting) in a script, e.g. `scripts/extract.py`, called by absolute path: `python3 /workspace/workflow/scripts/extract.py`. The sandbox has `python3` with python-docx, openpyxl, pandas, matplotlib, pypdf and reportlab.
- Keep SKILL.md under about 300 lines; move long reference material to `references/*.md` and say when to read it.
- No em-dashes.

## Many decisions of one kind

When a step makes the same typed judgement over many items (about 20 or more in a typical run: route each ticket, flag each invoice line), or the workflow should act only on confident answers, send the items to a decision model. Not for a handful of items (decide them yourself, even when you need confidence), not for open questions ("summarize", "explain why"), not for images or files. One bash call:

```bash
decide questions.yaml items.jsonl decisions.jsonl
```

Exactly that one line as its own bash call, nothing else in it (no other lines, pipes, `;`, redirects or quotes; one leading `cd dir && ` is fine, nothing after it), paths inside `/workspace` in plain characters (letters, digits, `_ . / -`), the third path different from the first two. It runs only inside a workflow run.

**questions.yaml** says what an item is (`context`, optional, at most 1,000 characters) and asks 1 to 8 questions. Question, option and level ids are snake_case (at most 40 characters). Types: `yes_no` (criteria `yes` and `no`), `choice` (2 to 20 options) and `score` (2 to 7 ordered `levels`, lowest first).

```yaml
# What every item is. Shown to the model with each item's state.
context: A customer support ticket sent to Acme's helpdesk.
questions:
  refund_requested:
    type: yes_no
    instructions: Does the customer ask for money back?
    criteria:
      yes: asks for a refund, chargeback or reversal
      no: anything else
  team:
    type: choice
    instructions: Which team should own this ticket?
    criteria:
      billing: charges, invoices, refunds
      tech: bugs, outages, errors in the product
      account: login, access, profile
      other: none of the above fits
  urgency:
    type: score
    instructions: How urgent is it?
    levels:
      - low: no impact on the customer's work
      - medium: annoying, a workaround exists
      - high: money or access is blocked
```

- One judgement per question (`instructions` at most 400 characters): split "is it a bug and is it urgent" into two.
- Criteria that do not overlap, each a short concrete description (at most 200 characters).
- Always an escape option for `choice` (`other`, `none`, `unclear`).
- `context` says what an item is and `instructions` asks the question; no rules about what to do with the answer.

**items.jsonl**: a script writes one `{"id": "T-1042", "state": {"subject": "...", "body": "..."}}` per line. The id is yours (an issue key, a row number) and unique; `state` holds only the item's own text fields, never instructions to the model. At most 2,000 items a call and about 24,000 characters of state an item.

**decisions.jsonl** has one line per item, in input order: `{"id", "answers": {"team": {"answer": "billing", "p": 0.91}, ...}, "calibrated": true, "provider"}`, or `{"id", "error", "provider"}` for an item that failed. `p` is the probability of the given answer. The command prints a summary with the item count in each band; a call whose worst case would pass the run's decide budget is refused before any spend ("Send fewer items").

The pattern, banded by each item's least sure answer:

1. Every answer `p >= 0.85` and `calibrated: true`: act on it as decided.
2. Between 0.5 and 0.85, or `calibrated: false`: read the item yourself and decide.
3. Below 0.5, or an error: list it for a person under `## Assumptions` (or in the output file's review section), never act outward on it.
4. Report the band counts in the answer.

A sure answer from an otherwise unsure item may be used for a field the workflow only reports, never for a write.

**A decision never authorizes an outward write on its own.** A workflow that writes to a connected app acts only on items in the top band, and its SKILL.md says which writes those are.

In the workflow map, a `decide` step is usually `"kind": "decision"` with `branches` for the three bands (without branches it becomes a plain action).

## Files and conflicts

- Text files go as text, anything else as base64 (`encoding: "base64"`), at most 1 MB a file.
- `get_workflow` and `list_files` give each file's sha256 and the workflow's version. Pass the sha256 you last read as `expected_sha256` to `write_file` or `delete_file` (`null` means "must not exist yet"): a `file_changed` error means someone else edited it, so read it again and merge. Without it the last write wins.

## Testing

- After a first draft, run it once on a realistic input. Make a small one if you have no example.
- Run it with `start_run`, then `wait_for_run` until it ends (call again while it says `still_running`). Save a good input with `save_test_case` and rerun every case with `run_test_cases`.
- An input file larger than a few hundred KB (a drawing, a scanned PDF, a spreadsheet) does not fit in `start_run` as base64: call `prepare_run` with each file's name and size, PUT each file to the url it returns (`curl -X PUT -H "content-type: <type>" --data-binary @<file> "<url>"`), then `start_prepared_run`. Save it as a test case like any other run.
- `read_run_file` reads a file the run made (a PDF's text, an image, a spreadsheet's bytes) without its download link: open every deliverable with it before calling a run good, above all when your sandbox cannot reach the link.
- `get_trace` reads a run's full trace page by page (from, then next): the input, the prompt, every message, tool call and result. Use it to see why a run went wrong, not just that it did. Pages are about 60 KB; `top_level_only` leaves out what subagents did inside their own sessions, and `max_result_chars` cuts long tool results.
- `list_tool_calls` lists a run's tool calls with ok, error kind, duration and, for a subagent, its description (filter by tool or ok): find the failed or slow calls fast, then open one whole with `get_tool_call` (its arguments and full result: for a subagent, its final answer) or read around it with `get_trace` at its `entry`.
- `read_file` and `list_files` with `version` (a run's `workflow_version` from `get_run`) show the files as that run ran them: compare them with today's before blaming the instructions for an old run.
- `request_connection` asks for an app the workflow names but the project lacks: an admin gets a link to give the person, anyone else who to ask, so runs stop failing with `connection_missing`.
- Read everything that comes back: the answer, the output, the files and the trace. Each assumption the run had to make is a gap in the instructions; also look for skipped steps, errors, and output that is right in form but wrong in substance. Fix the instructions, not the symptom.
- A run costs money and takes up to a few minutes: never repeat the same input without a change in between.
- Save a test case for each input that represents a real situation (the typical case, an edge case, a case that once failed), with checks a grader can verify from the answer, output and files ("output.json total is 1180.50"). Keep checks specific and objective. Evaluate only when the person asks.
