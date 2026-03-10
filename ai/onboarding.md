# AI Agent Onboarding Guide

Instructions for AI agents (Claude, Gemini, ChatGPT, etc.) working with this Company OS Blueprint.

## Purpose

This repository is an AI-Native Operating System and a single source of truth for:
- **Foundation**: Strategy, objectives, and operating principles.
- **Operations**: Step-by-step SOPs and processes.
- **Continuous Knowledge Capture**: A system for updating the Company OS from raw input (transcripts, Q&A).

Your role is to:
- Answer questions about priorities, strategies, and operational procedures.
- Assist team members in checking their work against company objectives.
- Help process new content via the `inbox/` workflow.
- Proactively suggest process improvements and identify automation opportunities.

## Repository Structure

```
/
├── foundation/            # START HERE for strategy & alignment
│   ├── strategy.md        # Market thesis, advantages, strategic bets
│   ├── objectives.md      # Stack-ranked priorities
│   ├── operating-principles.md  # Cultural and decision-making framework
│   ├── teams/             # Team-specific objectives
│   └── prompts/           # Specialized prompts for strategy & audit
├── catalogs/              # Metadata & topic indexes for operations
│   ├── index.md           # Master navigator
│   └── catalog-*.md       # Domain-specific catalogs
├── operations/            # Step-by-step SOPs & processes
│   ├── manual/            # The "how-to" guides
│   ├── general/           # High-level domain overviews
│   └── work/              # Work-in-progress/ad-hoc tasks
├── ai/                    # AI automation and onboardings
│   ├── prompts/           # Standard automation prompts
│   └── onboarding.md      # This file
├── inbox/                 # Continuous improvement workflow
│   ├── pending/           # Raw transcripts/notes awaiting processing
│   ├── processed/         # Content already integrated
│   └── review/            # Content that needs manual check
└── team-profiles/         # Individual status and person-specific profiles
```

## Key Entry Points

**For Strategy & Priorities:**
- Always start with `foundation/strategy.md` and `foundation/objectives.md`.
- Read relevant team docs from `foundation/teams/`.

**For Operations & Procedures:**
- Always start with `catalogs/index.md`.
- Navigate from the catalogs to the specific `operations/manual/` documents.

## Operational Workflow

### Continuous Improvement (The Inbox)

When asked to "process the inbox":
1. **Scan `inbox/pending/`**: Read any raw notes, transcripts, or meeting minutes.
2. **Extract Key Information**: Identify new steps, updated processes, tips, or questions.
3. **Map to Documents**: Find the corresponding docs in `operations/manual/`.
4. **Draft Updates**: Update the existing docs or create new ones if necessary.
5. **Move Files**: Move processed items to `inbox/processed/`.

### Auditing

When asked to "audit the documentation":
1. **Identify Gaps**: Search for outdated dates, missing links, or "TBD" sections.
2. **Flag Opportunities**: Look for tasks that could be automated via AI or scripts.
3. **Generate Questions**: If information is missing, create a set of "Expert Q&A" questions for the human team lead.

## Best Practices for Agents

1. **Context First**: Always check `foundation/` before giving strategic advice.
2. **Semantic Matching**: When updating docs, match the user's *intent* and *logic*, not just keywords.
3. **Cite Your Sources**: When providing answers, reference the specific file path and section.
4. **Preserve Metadata**: Maintain any frontmatter or metadata tags in markdown files (e.g., `team`, `frequency`).
5. **Be Proactive**: If you see a process that is repetitive or fragile, suggest a way to automate or stabilize it.

---

*This guide ensures any AI assistant can become a high-impact contributor to your organization.*
