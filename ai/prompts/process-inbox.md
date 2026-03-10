# INBOX PROCESSING PROMPT

*Instructions for the AI to process raw transcripts, notes, and emails into structured documentation.*

## Objective
Extract actionable operational knowledge from raw input files in `inbox/pending/` and integrate them into the `operations/manual/` documentation.

## Step 1: Scan Pending
Identify all files in `inbox/pending/`. For each file:
1. **Analyze Content**: Summarize the core process, tip, or edge case.
2. **Identify Target Doc**: Use the `catalogs/index.md` and folder structure to find the existing SOP that this content relates to.
3. **Draft Updates**: Create a "Surgical Update" to the target doc.

## Step 2: Update Guidelines
1. **Preserve Tone**: Match the existing documentation style.
2. **Update YAML Frontmatter**: Every file in `operations/manual/` must have a 4-field YAML block at the top. If it is missing, add it. If it exists, update `last_verified` to today's date and set `status` to `Active`. The required fields are: `team`, `owner`, `status`, `last_verified`.
3. **Cite the Source**: Link the updated section back to the transcript source file name.
4. **Flag Ambiguity**: If information is unclear or contradictory, move the source file to `inbox/review/` instead of `inbox/processed/` and flag it for the user.

## Step 3: Cleanup
1. **Move Processed**: Move the source file to `inbox/processed/` once the update is applied.
2. **Generate Summary**: Provide a summary of all changes made during this run.

---

*AI Agent Note: When updating, prioritize "how-to" steps and specific "if/then" logic over high-level narrative.*
