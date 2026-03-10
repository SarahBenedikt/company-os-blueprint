# Company OS Blueprint

> **Stop losing knowledge when people leave.**
> Turn your team's conversations into structured, AI-queryable documentation — automatically.

A lightweight, open-source framework for remote-first product teams between **10 and 50 people**. Too big for tribal knowledge, too small for an enterprise wiki team.

---

## The Problem

| Pain Point | What Happens Without This |
|---|---|
| **Documentation Debt** | Everyone knows SOPs should exist. Nobody has time to write them. |
| **The "Dave" Risk** | Vital process knowledge lives in one person's head — until they leave. |
| **Stale Docs** | Manuals are written once, then drift silently out of date. |
| **AI Hallucinations** | When your team asks ChatGPT about internal processes, it guesses. |

---

## How It Works

Drop a raw transcript or meeting note into the inbox. Your AI assistant does the rest.

```mermaid
flowchart LR
    A["📄 Raw Input\ntranscript · meeting note · Slack thread"]
    B["inbox/pending/"]
    C["🤖 AI Agent\nprocess-inbox prompt"]
    D["operations/manual/\n✅ Updated SOP"]
    E["inbox/review/\n🔍 Needs Human Input"]
    F["💬 Team queries AI\nGrounded, accurate answers"]

    A --> B --> C
    C -- "clear" --> D
    C -- "ambiguous" --> E
    D --> F
```

**The result:** your process knowledge compounds over time instead of decaying.

---

## See It In Action

This repo includes a fully worked example using **Stackwise** — a fictional 22-person remote SaaS team.

Browse the example to see:
- [`foundation/`](foundation/) — Strategy, objectives, and operating principles for Stackwise
- [`operations/manual/`](operations/manual/) — A complete, real-world SOP with metadata
- [`inbox/`](inbox/) — A raw transcript alongside its processed output
- [`ai/prompts/`](ai/prompts/) — The prompts that power the whole system

---

## What's Inside

```
company_manual_blueprint/
│
├── foundation/          # The "Why" — strategy, goals, culture
├── operations/
│   └── manual/          # The "How" — step-by-step SOPs
├── catalogs/            # The "Where" — navigation index across all docs
├── ai/
│   ├── onboarding.md    # How an AI agent should read this repo
│   └── prompts/         # Ready-to-use prompts: process, audit, persona
├── inbox/
│   ├── pending/         # Drop raw input here
│   ├── processed/       # AI-integrated content lives here
│   └── review/          # Flagged for human review
└── team-profiles/       # Per-person context for AI-assisted status checks
```

---

## Operating Modes

| You are a… | Start here | What you do |
|---|---|---|
| **General User** | [`catalogs/index.md`](catalogs/index.md) | Find SOPs, drop updates into `inbox/pending/` |
| **AI Agent** | [`ai/onboarding.md`](ai/onboarding.md) | Process inbox, answer questions, audit docs |
| **Admin / Owner** | [`foundation/strategy.md`](foundation/strategy.md) | Set direction, review flagged items, update objectives |

---

## Get Started

1. **Fork** this repo
2. **Fill in** `foundation/` with your company's strategy and objectives
3. **Drop** your first transcript or meeting note into `inbox/pending/`
4. **Ask your AI assistant:** *"Process the inbox using the process-inbox prompt"*
5. **Review** the drafted updates and merge what's accurate

> The Stackwise example files are clearly marked. Replace them with your own content as you go.
