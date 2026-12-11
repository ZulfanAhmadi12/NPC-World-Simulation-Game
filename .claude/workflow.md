# Workflow config — NPC World Simulation

Project config for the Dev-Nika-Workflow plugin. Every Dev-Nika-Workflow skill reads this file first. Keep the section headings as they are; the skills look them up by name. Write "none" for a section that does not apply instead of deleting it.

> **Phase note:** the project is in Phase 0 (documentation only, no stack chosen). Code-phase sections say "none until stack is chosen". Revisit them when the stack decision is recorded in `docs/status/decision-log.md`.
## Project

- Name: NPC World Simulation
- One-line description: Single-player god simulation on a Viking-Age-inspired island; the player is a sealed Forgotten God, and every survivor is an LLM-driven AI agent. Built and played by the owner (solo developer).
- Main checkout path: C:/Zulfan Ahmadi/Code Project/NPCWorld_Simulation
- Instruction files sessions must also read: AGENTS.md (CLAUDE.md only imports it)

## Languages

- Docs (plans, reviews, decision records, status files): English (plain, clear; owner is a non-native speaker — decision D16)
- Chat with the user: English (plain, simple)
- User-facing UI copy: English (in-game text; n/a until code)
- Technical identifiers (tables, columns, types, endpoints): English
- Glossary of locked domain terms: docs/03_Glossary.md

## Branches

- Integration branch: develop
- Main branch: main (created at the first milestone merge)
- Worktree dir: .claude/worktrees/
- Branch pattern for implementer: claude/plan-NNN-slug
- Branch pattern for reviewer: claude/review-NNN-rK
- Docs-only paths (a branch touching only these may be fast-forwarded by a session): docs/**, AGENTS.md, CLAUDE.md, .claude/workflow.md
- Build/merge notes: none

## Docs locations

- Plans dir: docs/plans/
- Reviews dir: docs/reviews/
- Plan template: plugin default
- Review template: plugin default
- Decision record (ADR) index: docs/status/decision-log.md (canonical registry of all decisions)
- Decision record dir and naming: none (decisions are rows in the decision log; a long record, if ever needed, goes in docs/status/decisions/DNN-slug.md)
- Requirements (PRD) location: docs/00_Scope_Draft.md (scope, S1–S10) and docs/02_Lore_Bible.md (story canon)
- Contract files the implementer must not edit: docs/status/decision-log.md, docs/02_Lore_Bible.md (🔒 fixed truths), docs/03_Glossary.md, docs/00_Scope_Draft.md
- Feature catalog: none until code
- Current status: docs/status/current-status.md
- Lessons learned: docs/status/LESSONS_LEARNED.md (created when coding starts; until then the Notes section of current-status.md)
- Other docs the implementer may update: none
- Docs map / reading routes: AGENTS.md ("Repository Map" and "Reading routes by task")

## Converted documents

- Storage: next to the original, same name with .md
- Converter: pandoc for DOCX; pdftotext for text PDFs (markitdown is not installed)
- Install note: markitdown optional — "uv tool install markitdown"

## Risk tier A

A plan is tier A if it touches any of these. Everything else is tier B (or C for typo/one-file/docs fixes).

- Lore canon: anything that adds, changes or could contradict a 🔒 fixed truth or a ✅ decision
- The LLM gateway, API keys, .env handling, and LLM cost/token logging
- Simulation determinism (seeded tick), agent memory serialization, save/load format
- Choosing or adding an engine, language, framework, dependency or external service

## Models

| Tier | Planner | Implementer | Reviewer |
|---|---|---|---|
| A | Opus | Opus | Opus, with security-review + code-review where code exists |
| B | Opus | Sonnet; Opus for large or integration-heavy plans | Opus, short review |
| C | — | Sonnet | not required |

## Commands

none until stack is chosen (Phase 0 is documentation only).

Exception: the **experiment harness** stack is approved (D50: Python with uv, llama.cpp, Anthropic Python SDK, pydantic, python-dotenv). The game stack is still not chosen. Harness commands (plan 001; run from the repository root):

- Setup: `uv sync --directory experiments`
- Unit tests: `uv run --directory experiments python -m unittest discover -s tests`
- Mock smoke run (no server, no account, no cost): `uv run --directory experiments python -m runners.e1 --backend mock --limit 3` (same for `runners.e2`, `runners.e3`, `runners.e4`)
- Summary report: `uv run --directory experiments python -m runners.report`
- Harness gate order: unit tests → mock smoke run. Real-backend runs need the owner (llama-server running; `ant auth login` or a key in `.env`).

Gate order for implementer and QA: none until stack is chosen. For docs plans: every changed link resolves; glossary terms used; markers (✅ [PROPOSAL] [DECIDE] 🔒) unchanged without owner approval.

## Test isolation

none until stack is chosen.

## E2E environment

none until stack is chosen. When it exists, the E2E slot queue is recorded in docs/status/current-status.md, section "E2E slot".

## Browser and manual QA

- Browser for E2E: none until stack is chosen
- Known browser limits: none
- Steps that always need the user (mark "Needs manual verification", never "Passed"): any judgement on story, tone, lore or "fun"; anything that marks ✅ or 🔒
- Where the shared Needs manual verification list lives: docs/status/current-status.md, section "Needs manual verification"

## Demo setup runbook

none until stack is chosen.

## Non-negotiable rules

Summarized from AGENTS.md. If they ever differ, AGENTS.md wins.

1. The owner is the only decision maker. Nothing becomes ✅ or 🔒 without the owner's explicit approval in chat, recorded in the decision log.
2. Never contradict a 🔒 fixed truth. New canon goes in as [PROPOSAL].
3. One source of truth: follow the conflict order in AGENTS.md; never create a parallel doc when one exists.
4. Use glossary terms only; new terms go into the glossary in the same change.
5. Game design guardrails in AGENTS.md (god cannot speak directly; Faith Points only from prayers and offerings; prayers are quests; NPCs have free will; MVP = island only).
6. Once code exists: every LLM call goes through the single LLM gateway; LLM thinking never blocks the sim tick; the sim is deterministic and seedable; every LLM call logs tokens, latency, model and cost.
7. No API keys, tokens or credentials anywhere except a git-ignored .env.

## Forbidden actions

- Never scaffold code, pick an engine or add a dependency before the owner approves a stack and it is in the decision log.
- Never delete or overwrite the owner's own writing or ideas without asking.
- Never copy copyrighted text, characters, names, art or plots from reference works.
- Never depict real religions directly (use the fictional analogs).
- Never read .env (any except .env.example).
- Never commit, push, publish or take an external action unless the owner asks.

## Secret paths

- .env (all except .env.example)

## Area-specific reading

| Area | Read first |
|---|---|
| Lore, story, characters | docs/02_Lore_Bible.md + glossary §2, §5 + scope §1b, S3 |
| Gameplay, God's Shop | scope §1b, §2, §3 (S3, S3b, S5, S7) + lore bible §3 |
| AI agents, LLM, technical | scope S4, S4b, S8, §6 + glossary §6 |
| Visuals, art | docs/01_Visual_Style_Options.md + scope S6 |
| Security-sensitive (tier A) | decision-log.md + open-questions.md; lore bible 🔒 table |

## Review checklist additions

- No ✅ or 🔒 added or changed without a matching owner approval in the decision log.
- New lore, names or terms are marked [PROPOSAL] and new terms exist in the glossary.
- Every option list ends with a recommendation and its reason.
- Plain English; no idioms or undefined jargon.
- current-status.md, decision-log.md and open-questions.md reflect the change.

## Supporting skills

- Extra skills to propose: superpowers:brainstorming — planner — before a new design or lore area; anthropic-skills:deep-research — planner — engine/model/tool comparisons (fast-changing facts need cited sources)
- Skills never to use in this project: none

## External implementer

none (Claude Code sessions only — decision D18).
