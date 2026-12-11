# Decision Log

> **Canonical registry of all project decisions.** If another doc disagrees with a ✅ entry here, this log wins (except for 🔒 fixed truths in the lore bible, which come first).
> Status: ✅ Decided · Proposed (not yet approved) · Superseded (replaced; see the "Replaced by" column).
> Append new decisions at the end of the right table. Never delete rows; mark them Superseded instead.

## Project and Design Decisions
| ID | Decision | Status | Date | Source | Replaced by |
|---|---|---|---|---|---|
| D1 | The player is a **Forgotten God**, an old god whose name was erased and who is **sealed on the island** | ✅ | 2026-10-14 | [Lore Bible §1](../02_Lore_Bible.md) | |
| D1a | The god is a "third god" between the Northmen's gods and the Church of the One | ✅ | 2026-12-11 | [Scope S1](../00_Scope_Draft.md) | |
| D2 | Tone: "grim but humane" (Vinland Saga-like) | ✅ | 2026-12-11 | [Scope S1](../00_Scope_Draft.md) | |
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
| D15 | Why the god wants escape: the god is bound to the island, and escaping faith frees it | ✅ | 2026-12-11 | [Scope §1b](../00_Scope_Draft.md) | |
| D16 | Documentation language: plain English | ✅ | 2026-10-14 | [AGENTS.md](../../AGENTS.md) | |
| D17 | `AGENTS.md` is the single agent-instruction file; `CLAUDE.md` only imports it | ✅ | 2026-10-14 | [AGENTS.md](../../AGENTS.md) | |
| D18 | All work is done in **Claude Code only**; no Codex or other agents | ✅ | 2026-12-11 | [AGENTS.md](../../AGENTS.md) | |
| D19 | Adopt the **Dev-Nika-Workflow** (team lead/planner, implementer, reviewer, QA sessions); config in `.claude/workflow.md`; git with integration branch `develop` and stable branch `main`; plans in `docs/plans/`, reviews in `docs/reviews/` | ✅ | 2026-12-11 | [workflow.md](../../.claude/workflow.md) | |
| D20 | Risk tier A = lore canon / 🔒 truths, LLM gateway and secrets, sim determinism and saves, stack and dependencies. Models: Opus for planner and reviewer, Sonnet for tier B implementer (Opus for tier A) | ✅ | 2026-12-11 | [workflow.md](../../.claude/workflow.md) § Risk tier A, § Models | |
| D21 | The god has **amnesia**; memories return in fragments as the seal weakens | ✅ | 2026-12-11 | [Lore Bible §1, §4](../02_Lore_Bible.md) | |
| D22 | The god is a god of **the sea** (the sea, storms, and the drowned) | ✅ | 2026-12-11 | [Lore Bible §1](../02_Lore_Bible.md) | |
| D23 | Art style shortlist: (1) **grounded atmospheric 3D** (Manor Lords × Total War mood), confirmed by a look test in the vertical slice; (2) low-poly stylized 3D; (3) top-down pixel; all with 2D portraits | Proposed | 2026-12-11 | [01 Visual Options §D](../01_Visual_Style_Options.md) | |
| D24 | The worshippers came to fear the god because it **demanded too much** (sacrifices, the drowned) | ✅ | 2026-12-11 | [Lore Bible §1](../02_Lore_Bible.md) | |
| D25 | The ancient worshippers **split in two**: one group believed the god's demands were right, the other believed they were wrong. The opposition began with **a single person who started to question** | ✅ | 2026-12-11 | [Lore Bible §1](../02_Lore_Bible.md) | |
| D26 | **The First Questioner** was a priest of the god who carried out the drownings, and is the central character of the ancient story | ✅ | 2026-12-11 | [Lore Bible §1](../02_Lore_Bible.md) | |
| D27 | The First Questioner's view won over the priesthood **slowly and at great cost**, through a hard struggle full of unexpected events, during which they discovered a horrendous truth. Those priests sealed the god; the supporters were defeated or scattered, and their objects can become relics | ✅ | 2026-12-11 | [Lore Bible §1](../02_Lore_Bible.md) | |
| D28 | **The horrendous truth:** the drowned were never set free; the god keeps their souls as part of itself (its strength and voice). The god's returning memories are partly theirs, and the last fragment is the First Questioner's, who died in the sealing and became part of the god | ✅ | 2026-12-11 | [Lore Bible §1, §4](../02_Lore_Bible.md) | |
| D29 | **The ancient story** of the First Questioner in 7 beats: the drowning, doubt in secret, the chosen (by their parent, the high priest, out of real faith), the descent (the truth), the breaking (the parent dies defending the god), the last drowning (they knowingly give themselves to the sea and the god), aftermath (inscriptions and hidden relics) | ✅ | 2026-12-11 | [Lore Bible §4b](../02_Lore_Bible.md) | |
| D30 | **The player is the First Questioner**, whose soul became the god's new mind; the old god was cruel and hungry (not canonically evil); the player's choices (what the god accepts and asks for) decide the god's nature | ✅ | 2026-12-11 | [Lore Bible §4c](../02_Lore_Bible.md) | |
| D31 | **The sealing priests erased the god's name** in their warnings, so that no one could pray to it again (prayer gives the god power, 🔒 L3) | ✅ | 2026-12-11 | [Lore Bible §1](../02_Lore_Bible.md) | |
| D32 | **The shipwreck crew** (about 12): main cast Signy (First Believer), Ulfar (Captain), Kolbeinn (Steersman), Eyvind (Young Raider), Brother Oswin (Monk), Aelfwyn (Hostage), Bersi (the Shadow, relic cult), the Hermit (name forgotten); plus about 4 supporting crew | ✅ | 2026-12-11 | [Lore Bible §5b](../02_Lore_Bible.md) | |
| D33 | **The island:** a cold North Atlantic-style island about a day's walk around, with 9 places (Wreck Shore, Moor, Bog, Old Wood, Bird Cliffs, Ruined Settlement, Sea Cave, the Watch, the Warden's Waters); working names only; the wreck happens in late autumn | ✅ | 2026-12-11 | [Lore Bible §5c](../02_Lore_Bible.md) | |
| D34 | **Island update:** the Tower (beacon-temple, later the seal's spine) on the Watch; the Underneath in four layers down to the Deep; the god's fog of war and other "feels bigger" rules; ships wreck because the god's hunger pulls them in and the seal stops them leaving; the Ship Graveyard with wreck goods; treasure gives Faith Points only as offerings; wrecks cannot replace the Old Wood; mainland hooks only | ✅ | 2026-12-11 | [Lore Bible §5c](../02_Lore_Bible.md) | |
| D35 | **Ward stone positions:** Moor Ring (3 × 5%), Bog Stone (10%), Cliff Stone (10%), Settlement Stone (15%), Wood Stone (15%), Crown Stone on the Tower (25%), Sea Warden last 10%; start area outside every null zone | ✅ | 2026-12-11 | [Lore Bible §5c](../02_Lore_Bible.md) | |
| D36 | **Consistency system:** a consistency check on every recorded change, a "Consistency watch" list in open-questions.md, and glossary sections refined in dependency order (Island Lore → God Mechanics → Game Design → Story and World → AI and Technical) | ✅ | 2026-12-11 | [AGENTS.md](../../AGENTS.md) | |
| D37 | **Monsters and the God's Flesh (option A):** fleeing supporters carried a piece of the god's body off the island before the seal was complete; a secret sect in an Empire used it to make an army, turning a coastal region into the Land of Monsters; the monsters carry the god's hunger and wash up on the island (no one sends them); rare non-agent entities on the island, distinct from guardians; the Land of Monsters is the next major version's first goal | Proposed | 2026-12-11 | [Lore Bible §5d](../02_Lore_Bible.md) | |
| D38 | **Why the mainland never reaches the island:** (1) none return, because the Sea Warden lets no ship leave; (2) the facing mainland coast is the abandoned Land of Monsters, so no one sets out from there. Only ships blown off course still arrive | Proposed | 2026-12-11 | [Lore Bible §5d](../02_Lore_Bible.md) | |
| D39 | **Island polish:** fresh water (the Springs: a safe stream and the ancients' well); scarce food with the Skerry and no large game; monsters wash up on the Ship Graveyard reefs; the Sea Cave wording (the god's presence is felt but it cannot act there); first-draft travel times; tides follow the moon, and only spring tides open the way to the Deep | ✅ | 2026-12-11 | [Lore Bible §5c](../02_Lore_Bible.md) | |
| D40 | **Survival, settlement, and planning:** NPCs build their own settlement in four stages (survive, settle, escape works, faith) from island materials; the player sees needs through a settlement overview, the NPC inspector, and the prayer feed; the god sees more of those who believe; the player plans with foresight and scheduled interventions, never orders | Proposed | 2026-12-11 | [Scope §2, S7](../00_Scope_Draft.md) | |
| D41 | **Crew and island review:** (R1) Brother Oswin deciphers the ancient script slowly; the god's memory fragments often show the player an inscription's meaning first; (R2) the Hermit's crew's failed escape boat lies in the Ship Graveyard; (R3) a wreck with Aelfwyn's family sign is a *possible* Story Director event, not canon | ✅ | 2026-12-11 | [Lore Bible §5b](../02_Lore_Bible.md) | |
| D42 | The AI agent architecture is defined in a new doc, `docs/04_AI_Agent_Architecture.md`: design level, **stack-agnostic** until Q9, researched first, reviewed one section at a time (agent mind → gateway and budgets → Story Director → feasibility experiments) | ✅ | 2026-12-11 | [04 AI Agent Architecture](../04_AI_Agent_Architecture.md) | |
| D43 | **The agent mind:** four layers (reflex, planning, cognition, reflection); agent parts (identity card, needs, memory stream, beliefs, relationships, belief level, goals, known truths); memory with retrieval, forgetting, and gossip; **truth tiers** (open, discoverable, hidden; D30 is player-only) and the lore guard; the god reaches agents only as perceptions; deterministic ticks with record and replay; structured outputs with an action vocabulary | ✅ | 2026-12-11 | [04 AI Agent Architecture §1](../04_AI_Agent_Architecture.md) | |

## Lore Decisions (🔒 fixed truths)
| ID | Fixed truth | Status | Date | Source |
|---|---|---|---|---|
| L1 | Long ago, the god was sealed on the island by a sealer | ✅ 🔒 | 2026-10-14 | [Lore Bible §1](../02_Lore_Bible.md) |
| L2 | The seal has grown much weaker, but it is not broken | ✅ 🔒 | 2026-10-14 | [Lore Bible §1](../02_Lore_Bible.md) |
| L3 | The survivors' arrival and prayers give the god a tiny amount of divine power, enough to interfere **only on the island** | ✅ 🔒 | 2026-10-14 | [Lore Bible §1](../02_Lore_Bible.md) |
| L4 | The sealer left things behind on the island to keep the god sealed, and they still remain | ✅ 🔒 | 2026-10-14 | [Lore Bible §1](../02_Lore_Bible.md) |
| L5 | The seal unravels while the people struggle to survive on the island | ✅ 🔒 | 2026-10-14 | [Lore Bible §1](../02_Lore_Bible.md) |
| L6 | The sealer was **the god's own ancient worshippers**: they loved the god, then came to fear it, and their priests sealed it with their own lives | ✅ 🔒 | 2026-12-11 | [Lore Bible §1, §4](../02_Lore_Bible.md) |
