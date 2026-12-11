# AGENTS.md: NPC World Simulation

Permanent instructions for every Claude Code session working in this repository. All work is done in Claude Code; there is no other agent.
This file is an **index and a set of guardrails** for the project, not a copy of the project docs. Read it at the start of every session, then read only the documents your task needs.
**How work moves between sessions** (roles, plans, branches, review, QA, models) is defined in [.claude/workflow.md](.claude/workflow.md) and the Dev-Nika-Workflow plugin. This file does not repeat it.

---

## Project Overview

**NPC World Simulation** is a single-player god simulation set in a fictional world inspired by the **Viking Age**. The player is a **Forgotten God** sealed on a mythical island. They watch shipwrecked survivors live their lives, and every survivor is driven by an LLM-based **AI agent**. The god can only act through **Faith Points** earned from the survivors' prayers and offerings, spent in the **God's Shop**. **Prayers are quests.** The player's goal is to get at least one believing survivor off the island to spread the faith.

| Fact | Value |
|---|---|
| Current phase | **Phase 0: pre-production / feasibility.** Documentation only. **No code, no engine, no stack chosen yet.** |
| First playable target | **MVP-01**: the island, played only by the owner (not released) |
| Owner | Solo developer: programmer, planner, and writer. **Cannot draw.** New to game development |
| Hardware | RTX 5070 Ti **laptop GPU**, **12 GB VRAM** (shared between the game and any local LLM) |
| Version control | git; integration branch `develop`, stable branch `main` (see [.claude/workflow.md](.claude/workflow.md)) |
| Language | All docs in **plain, clear English**. The owner is a non-native speaker, so avoid idioms and dense jargon. Define new terms in the glossary |

---

## Roles: Who Decides

- **The owner is the creative director and the only decision maker.** Agents **propose**. They never decide.
- Never change a **[DECIDE]** or **[PROPOSAL]** item into ✅, and never add a 🔒 fixed truth, unless the owner explicitly approves it in chat.
- When the owner approves something, record it in [docs/status/decision-log.md](docs/status/decision-log.md) with the date, and update the source doc.
- When you are unsure whether the owner approved something, treat it as **not approved** and ask.
- Give a clear **recommendation** with each set of options. Don't just list choices.
- Sessions work in roles (team lead/planner, implementer, reviewer, QA). The roles and their limits are in [.claude/workflow.md](.claude/workflow.md). A role session never decides for the owner either.

---

## Repository Map

Use progressive disclosure: read [docs/status/current-status.md](docs/status/current-status.md) first, then only the documents your task needs.

| Location | Responsibility | Read when |
|---|---|---|
| `AGENTS.md` | This file: rules and index | Every session |
| `CLAUDE.md` | Pointer to this file for Claude Code | Never edit content there; edit `AGENTS.md` |
| [.claude/workflow.md](.claude/workflow.md) | Workflow config: roles, branches, risk tiers, models, gates | Before any planning, implementing, review, or QA work |
| `docs/plans/` | Work plans (`NNN-slug.md`), one per piece of work | When working on a plan |
| `docs/reviews/` | Review files written by reviewer sessions | When reviewing or fixing review findings |
| [docs/status/current-status.md](docs/status/current-status.md) | Current phase, recent work, next actions | **Every session, first** |
| [docs/status/decision-log.md](docs/status/decision-log.md) | **Canonical registry** of all decisions | Before proposing anything; when a decision is made |
| [docs/status/open-questions.md](docs/status/open-questions.md) | Every open [DECIDE] item and where it lives, plus the **Consistency watch** (known clashes) | Before assuming anything undecided |
| [docs/03_Glossary.md](docs/03_Glossary.md) | Definitions of all project terms | Whenever you use or introduce a term |
| [docs/00_Scope_Draft.md](docs/00_Scope_Draft.md) | Vision, USPs, island MVP, core loop, scope areas S1–S10, phases, feasibility questions | Gameplay, scope, phases, AI/tech planning |
| [docs/01_Visual_Style_Options.md](docs/01_Visual_Style_Options.md) | Art style catalog, references, AI art pipeline | Visual or art tasks |
| [docs/02_Lore_Bible.md](docs/02_Lore_Bible.md) | The seal, remnants, Faith × Seal progression, sealer options, act structure | Lore, story, world, characters |
| [docs/04_AI_Agent_Architecture.md](docs/04_AI_Agent_Architecture.md) | Agent mind, truth tiers and lore guard, LLM gateway and budgets, Story Director, feasibility experiments | AI agents, LLM, technical |
| [docs/05_Feasibility_Study.md](docs/05_Feasibility_Study.md) | How players run the AI, cost per player, hardware, store rules, funding paths, comparable games | Business, release, funding, pitching |

### Reading routes by task
| Task type | Read |
|---|---|
| Lore, story, characters | `02_Lore_Bible.md` + glossary sections 2 and 5 + scope section 1b and S3 |
| Gameplay, mechanics, God's Shop | Scope sections 1b, 2, 3 (S3, S3b, S5, S7) + lore bible section 3 |
| AI agents, LLM, technical | `04_AI_Agent_Architecture.md` + scope S4, S4b, S8 + section 6 (feasibility questions) + glossary section 6 |
| Visuals, art | `01_Visual_Style_Options.md` + scope S6 |
| Phases, planning, requirements | Scope sections 4, 5, 6 + `current-status.md` |
| Business, release, funding | `05_Feasibility_Study.md` + scope S9 + `04_AI_Agent_Architecture.md` §2 |
| Any decision | `decision-log.md` + `open-questions.md` |

Don't read every document for a small task. Large docs (the scope draft) should be read **by section**.

---

## Source of Truth and Conflict Order

Do not create a second source of truth. If documents seem to conflict, use this order:

1. **🔒 Fixed truths** in the lore bible. They are never contradicted, not by docs, not by agents, and not by the in-game AI.
2. **✅ entries in [decision-log.md](docs/status/decision-log.md).** A newer ✅ entry overrides an older one, and superseded entries no longer apply.
3. The body text of the scope draft and the lore bible.
4. **[PROPOSAL]** text, which is a suggestion and not binding.
5. Chat history, memory, and assumptions. **Never authoritative.** If it matters, it must be written into a doc.

The [glossary](docs/03_Glossary.md) governs the meaning of terms in every document.
If a conflict is not resolved by this order, **stop and ask the owner.** Do not choose based on assumptions.

---

## Consistency System

The game is defined one piece at a time, so a new definition can quietly clash with an older one. These guards prevent that (decision D36).

1. **Consistency check on every change.** Before recording any decision, proposal, or term, search all docs for the terms, places, characters, and decisions it touches. Check them against the 🔒 fixed truths, the ✅ decisions, and the glossary. End every report to the owner with a **"Consistency check"** line: "no clashes", or a list of clashes.
2. **Consistency watch.** A clash that is found but not fixed right away goes into the **"Consistency watch"** section of [open-questions.md](docs/status/open-questions.md) (IDs C1, C2, …). Never leave a known clash unrecorded. Remove an item once it is fixed.
3. **Define terms in dependency order.** Refine the glossary sections from the foundation up: **Island Lore → God Mechanics → Game Design → Story and World → AI and Technical.** A later section builds on terms that are already settled. If a later definition needs an earlier one changed, raise it with the owner instead of changing it silently.

---

## Documentation Conventions

- File names: `NN_Title.md` in `docs/` (next free number), with a version line like `(v0.1)` in the title. Status files live in `docs/status/`.
- Use the markers exactly as defined in the glossary: ✅ decided · **[PROPOSAL]** · **[DECIDE]** · 🔒 fixed truth.
- Use **glossary terms only.** If you need a new term, add it to the glossary first.
- Use relative Markdown links between docs. When you rename or move a file, fix every link to it.
- Prefer tables for comparisons and options. Keep prose short.
- **Edit in place.** Update the existing doc rather than creating a parallel one. Create a new doc only when no existing doc fits.
- Preserve the owner's own writing and ideas. Rephrase only for clarity, and never remove their content without asking.
- Every option list ends with a recommendation and the reason for it.
- For fast-changing facts (AI models, tools, prices, engine versions), verify with a web search and cite sources. Don't rely on memory.

---

## Creative and Lore Rules

- **Never contradict a 🔒 fixed truth.**
- **Don't invent canon silently.** New lore, characters, or names go in as **[PROPOSAL]** until the owner approves them.
- Use **fictional analogs** of real cultures and religions: the **Northmen** (Norse), the **Church of the One** (Christianity-inspired). Don't depict real religions directly. Treat all faiths with respect, even when the story is critical of them.
- Keep **Viking Age plausibility**: no anachronistic technology, ideas, or language in setting content.
- *Vinland Saga*, *Vikings*, Total War, and the other references are **inspiration only.** Never copy copyrighted text, characters, names, or plots.
- Tone: **"grim but humane"** (decided, D2).
- Every NPC is the protagonist of their own life. Avoid flat "quest giver" characters.

---

## Game Design Guardrails

These follow from the design pillars and decisions. A proposal that breaks one must say so explicitly.

- **The god cannot speak directly.** It communicates only through ambiguous signs, dreams, omens, and (late game) possession.
- **Faith Points come only from prayers and offerings.**
- **Prayers are quests.** Quests come from NPCs' real situations, not from a pre-written list.
- **NPCs have free will.** The Story Director *nudges* (events, goals, encounters). It never forces an NPC's choice.
- **Two progressions:** Faith Points (currency) × Seal Integrity (cap and unlocks).
- **Player goal:** at least one believing survivor escapes the island.
- **The main story has an authored skeleton** (acts, fixed truths, endings). The AI fills in how and when.
- **MVP scope = the island only.** Respect the out-of-scope list in scope section 4: no multiplayer, no runtime fine-tuning, no procedural world, no possession or direct control before the vertical slice, no hundreds of full-LLM agents.

---

## Planned Architecture Rules

> **Status: planned.** These apply once code starts. The stack (engine, language) is not chosen yet. Do not scaffold code until the owner approves a stack and it is recorded in the decision log.

- **Hybrid agent layers:** reflex/action (rule-based, every tick) → planning (LLM, about once per in-game day) → cognition (LLM, on events) → reflection (LLM, nightly). See scope S4.
- **Every LLM call goes through one LLM gateway.** No direct provider calls elsewhere. The backend (local or cloud) is chosen per task by configuration.
- **Local LLM VRAM budget:** the local model must fit **alongside** the running game in 12 GB (planned: 8–14B class, 4-bit quantized).
- **LLM thinking is asynchronous.** It never blocks the simulation tick. NPCs continue routine actions while waiting.
- **The simulation is deterministic and seedable** (same seed + same inputs = same world), except for LLM outputs, which are logged.
- **Agent memory is serializable** for save and load.
- **Non-agent entities** (resources, crops, animals, items) are rule-based and **never call an LLM**.
- **Lore-consistency guard:** LLM outputs that matter to the story are checked against the 🔒 fixed truths.
- **Measure everything:** log tokens, latency, model, and cost for every LLM call. This is feasibility data.
- **Secrets:** API keys only in `.env` (never committed, never logged, never in docs). Provide a `.env.example`.
- **Headless simulation first** (Phase 0.5), before any engine work.
- **No new engine, language, framework, dependency, or service** without a decision-log entry.

---

## Agent Capabilities

Before working:

- Check which tools this Claude Code session actually has: file read and edit, search, shell, web search, browser, image generation, subagents.
- Don't claim you can't do something before checking. Don't invent tools, network access, credentials, or permissions you weren't given.
- **Subagents:** the repository is small, so read files directly. Use subagents only for broad multi-file searches or independent research, and only when the owner allows it.
- **Web research:** use it for AI models, game engines, tools, prices, and reference games. Cite sources with links.
- Destructive actions, commits, pushes, publishing, and any external writes need the owner's explicit request.

---

## Working Process

### Before
1. Read `AGENTS.md` (this file) and [current-status.md](docs/status/current-status.md).
2. Read the docs for your task using the **reading routes** above. Read large docs by section.
3. Check [decision-log.md](docs/status/decision-log.md) and [open-questions.md](docs/status/open-questions.md) so you don't contradict a decision or assume an open one.
4. State any assumption that affects scope, lore, or design. If the task requires an open decision, ask first.

### During
1. Make the smallest change that fully solves the task.
2. Preserve the owner's text and existing structure. Don't touch unrelated sections.
3. Mark everything new as **[PROPOSAL]** unless the owner has approved it.
4. Use glossary terms. Add new terms to the glossary in the same change.
5. Keep the scope tight. Note out-of-scope ideas in the open questions or as a suggestion; don't build them.

### After
1. Update [current-status.md](docs/status/current-status.md): what changed, the next actions. **Remove** closed items; don't write a session diary.
2. If a decision was made: add it to [decision-log.md](docs/status/decision-log.md), update the source doc's marker, and remove it from [open-questions.md](docs/status/open-questions.md).
3. If new [DECIDE] items appeared: add them to `open-questions.md`.
4. Check that every link you added or changed points to an existing file.
5. Run the **consistency check** (see Consistency System). Add any unfixed clash to the Consistency watch.
6. Report to the owner: what changed (with file links), what is still undecided, the consistency check result, and your recommended next step.

### Code phase (placeholder)
To be defined when the stack is chosen: tests, lint, verification gates, and the LLM cost and latency checks. They will go in [.claude/workflow.md](.claude/workflow.md) § Commands.

---

## Commands

**Experiment harness only** (D50): see [.claude/workflow.md](.claude/workflow.md) § Commands. The game itself has no commands yet; Phase 0 is still documentation plus throwaway experiments.
When the stack is decided, add setup, run, test, and lint commands to [.claude/workflow.md](.claude/workflow.md) § Commands, with ports and environment variables.

---

## Definition of Done

A task is done only when:

- The owner's request is satisfied, **without unrequested changes**.
- Nothing contradicts a 🔒 fixed truth or a ✅ decision, and the consistency check was run and reported.
- Glossary terms are used, and new terms are in the glossary.
- New ideas are marked [PROPOSAL]. Nothing is marked ✅ or 🔒 without the owner's approval.
- `current-status.md`, `decision-log.md`, and `open-questions.md` reflect reality.
- All links are valid.
- Open decisions are surfaced to the owner, not silently assumed.
- *(Code phase, later:)* tests, lint, and build pass; LLM calls go through the gateway; no secrets in the diff.

---

## Restrictions

- Don't make decisions on the owner's behalf, and don't mark anything ✅ or 🔒 without approval.
- Don't delete or overwrite the owner's writing or ideas.
- Don't scaffold code, pick an engine, or add dependencies before the owner approves a stack.
- Don't push, publish, or take any external or destructive action unless asked. Commit only as [.claude/workflow.md](.claude/workflow.md) allows (within a plan the owner started, or when the owner asks). Never merge a code branch; the owner does that.
- Don't put API keys, tokens, or credentials in any file except a git-ignored `.env`.
- Don't copy copyrighted material (text, characters, art) from reference works.
- Don't create a new document when an existing one fits.
- Don't let the in-game AI (once built) override 🔒 fixed truths.

---

## Engineering Memory

`docs/status/LESSONS_LEARNED.md` will be created when coding starts. It will be a curated log of failures, fixes, and guardrails, not a session diary.
Until then, durable lessons go in the **Notes** section of [current-status.md](docs/status/current-status.md).
