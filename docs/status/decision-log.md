# Decision Log

> **Canonical registry of all project decisions.** If another doc disagrees with a ✅ entry here, this log wins (except for 🔒 fixed truths in the lore bible, which come first).
> Status: ✅ Decided · Proposed (not yet approved) · Superseded (replaced; see the "Replaced by" column).
> Append new decisions at the end of the right table. Never delete rows; mark them Superseded instead.

## Project and Design Decisions
| ID | Decision | Status | Date | Source | Replaced by |
|---|---|---|---|---|---|
| D1 | The player is a **Forgotten God**, an old god whose name was erased and who is **sealed on the island** | ✅ | 2026-10-14 | [Lore Bible §1](../02_Lore_Bible.md) | |
| D1a | The god is a "third god" between the Northmen's gods and the Church of the One | Proposed | 2026-10-13 | [Scope S1](../00_Scope_Draft.md) | |
| D2 | Tone: "grim but humane" (Vinland Saga-like) | Proposed | 2026-10-13 | [Scope S1](../00_Scope_Draft.md) | |
| D3 | Setting: fictional world, heavily inspired by **Viking Age Europe** | ✅ | 2026-10-13 | [Scope S1, S2](../00_Scope_Draft.md) | |
| D4 | The god communicates only through **ambiguous signs and dreams**; incarnation and possession come later at high cost | ✅ | 2026-10-13 | [Scope §2, S3b](../00_Scope_Draft.md) | |
| D5 | **Story campaign with endings**, then **sandbox** post-game | ✅ | 2026-10-13 | [Scope S3](../00_Scope_Draft.md) | |
| D6 | LLM hosting: **hybrid** local (12 GB GPU) + cloud, behind one LLM gateway | ✅ | 2026-10-13 | [Scope S4](../00_Scope_Draft.md) | |
| D7 | "Self-improving" means L1 in-world reflection + L2 offline system improvement | Proposed | 2026-10-13 | [Scope S4b](../00_Scope_Draft.md) | |
| D8 | Art style shortlist: low-poly stylized 3D vs. top-down pixel, with 2D portraits | Superseded | 2026-10-13 | [01 Visual Options §D](../01_Visual_Style_Options.md) | D23 |
| D9 | Engine: Godot recommended; decide after the headless sim | Proposed | 2026-10-13 | [Scope S8](../00_Scope_Draft.md) | |
| D10 | **MVP-01 is for personal play only.** Release and business model decided later | ✅ | 2026-10-13 | [Scope S9](../00_Scope_Draft.md) | |
| D11 | Team: **solo** programmer, planner, and writer; no art skills; no fixed timeline | ✅ | 2026-10-13 | [Scope S10](../00_Scope_Draft.md) | |
| D12 | MVP setting: **one mythical island**, Viking shipwreck survivors | ✅ | 2026-10-13 | [Scope §1b](../00_Scope_Draft.md) | |
| D13 | Core mechanic: **prayers are quests** | ✅ | 2026-10-13 | [Scope §1b, §1](../00_Scope_Draft.md) | |
| D14 | Player goal: **at least one believing survivor escapes** the island to spread the faith | ✅ | 2026-10-13 | [Scope §1b](../00_Scope_Draft.md) | |
| D15 | Why the god wants escape: the god is bound to the island, and escaping faith frees it | Proposed | 2026-10-13 | [Scope §1b](../00_Scope_Draft.md) | |
| D16 | Documentation language: plain English | ✅ | 2026-10-14 | [AGENTS.md](../../AGENTS.md) | |
| D17 | `AGENTS.md` is the single agent-instruction file; `CLAUDE.md` only imports it | ✅ | 2026-10-14 | [AGENTS.md](../../AGENTS.md) | |
| D18 | All work is done in **Claude Code only**; no Codex or other agents | ✅ | 2026-12-11 | [AGENTS.md](../../AGENTS.md) | |
| D19 | Adopt the **Dev-Nika-Workflow** (team lead/planner, implementer, reviewer, QA sessions); config in `.claude/workflow.md`; git with integration branch `develop` and stable branch `main`; plans in `docs/plans/`, reviews in `docs/reviews/` | ✅ | 2026-12-11 | [workflow.md](../../.claude/workflow.md) | |
| D20 | Risk tier A = lore canon / 🔒 truths, LLM gateway and secrets, sim determinism and saves, stack and dependencies. Models: Opus for planner and reviewer, Sonnet for tier B implementer (Opus for tier A) | ✅ | 2026-12-11 | [workflow.md](../../.claude/workflow.md) § Risk tier A, § Models | |
| D21 | The god has **amnesia**; memories return in fragments as the seal weakens | ✅ | 2026-12-11 | [Lore Bible §1, §4](../02_Lore_Bible.md) | |
| D22 | The god is a god of **the sea** (the sea, storms, and the drowned) | ✅ | 2026-12-11 | [Lore Bible §1](../02_Lore_Bible.md) | |
| D23 | Art style shortlist: (1) **grounded atmospheric 3D** (Manor Lords × Total War mood), confirmed by a look test in the vertical slice; (2) low-poly stylized 3D; (3) top-down pixel; all with 2D portraits | Proposed | 2026-12-11 | [01 Visual Options §D](../01_Visual_Style_Options.md) | |

## Lore Decisions (🔒 fixed truths)
| ID | Fixed truth | Status | Date | Source |
|---|---|---|---|---|
| L1 | Long ago, the god was sealed on the island by a sealer | ✅ 🔒 | 2026-10-14 | [Lore Bible §1](../02_Lore_Bible.md) |
| L2 | The seal has grown much weaker, but it is not broken | ✅ 🔒 | 2026-10-14 | [Lore Bible §1](../02_Lore_Bible.md) |
| L3 | The survivors' arrival and prayers give the god a tiny amount of divine power, enough to interfere **only on the island** | ✅ 🔒 | 2026-10-14 | [Lore Bible §1](../02_Lore_Bible.md) |
| L4 | The sealer left things behind on the island to keep the god sealed, and they still remain | ✅ 🔒 | 2026-10-14 | [Lore Bible §1](../02_Lore_Bible.md) |
| L5 | The seal unravels while the people struggle to survive on the island | ✅ 🔒 | 2026-10-14 | [Lore Bible §1](../02_Lore_Bible.md) |
| L6 | The sealer was **the god's own ancient worshippers**: they loved the god, then came to fear it, and their priests sealed it with their own lives | ✅ 🔒 | 2026-12-11 | [Lore Bible §1, §4](../02_Lore_Bible.md) |
