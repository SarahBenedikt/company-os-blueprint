# REPO AUDIT PROMPT

*Instructions for the AI to scan the Company OS for stale, incomplete, or contradictory documentation and produce an actionable audit report.*

## Objective
Scan all files in `operations/manual/` and supporting areas to identify documentation health issues. Produce a prioritised report — do not make any changes to files during this run.

## Step 1: Check for Stale Documents
For every file in `operations/manual/`:
1. **Check YAML frontmatter**: Read the `last_verified` field.
   - Flag as ⚠️ **Stale** if `last_verified` is more than 6 months ago.
   - Flag as 🔴 **Missing metadata** if the YAML block is absent or any of the 4 fields (`team`, `owner`, `status`, `last_verified`) are missing or still contain placeholder values.
2. **Check status field**: Flag any document where `status: "Stale"` is already set — these need immediate attention.

## Step 2: Check for Incomplete Content
For every file in `operations/manual/` and `foundation/`:
1. **Scan for placeholders**: Flag any section containing `[`, `TBD`, `TODO`, or `[Your` — these are unfilled template fields.
2. **Scan for thin sections**: Flag any section with fewer than 2 bullet points or steps — it may be a stub that was never completed.

## Step 3: Check the Inbox Backlog
1. **Count files in `inbox/pending/`**: If there are unprocessed files, list them and flag as 🟡 **Pending** — they contain knowledge not yet integrated into the OS.
2. **Check `inbox/review/`**: List any files awaiting human review and how long they have been there.

## Step 4: Check for Contradictions
1. **Cross-reference SOPs against `foundation/`**: If a SOP describes a process that conflicts with a stated operating principle or objective, flag it for human review.
2. **Check for duplicate processes**: If two SOPs appear to describe the same workflow, flag both.

## Step 5: Produce the Audit Report
Output a structured report with the following sections:

```
## 🔴 Critical (act now)
- [File] — [Issue]

## ⚠️ Warnings (act soon)
- [File] — [Issue]

## 🟡 Backlog
- [File] — [Issue]

## ✅ Healthy
- [File] — last verified [date], status: Active
```

End the report with a one-line summary: total files scanned, number of issues found, recommended first action.

---

*AI Agent Note: This prompt is read-only. Do not update or move any files during an audit run. All changes must be made in a separate session using the process-inbox prompt or direct human edits.*
