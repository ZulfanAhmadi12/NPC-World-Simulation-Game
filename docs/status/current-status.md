# Current Status

> Last updated: 2026-12-11
> Keep this file short. Remove closed items. No session diary.

## Phase
**Phase 0: pre-production / feasibility.** Documentation only. No code, engine, or stack chosen yet.

## Done
- Scope draft: [00_Scope_Draft.md](../00_Scope_Draft.md) (vision, USPs, island MVP, core loop, S1–S10, phases)
- Visual style catalog: [01_Visual_Style_Options.md](../01_Visual_Style_Options.md)
- Lore bible v0.1: [02_Lore_Bible.md](../02_Lore_Bible.md) (the seal, remnants, Faith × Seal, act draft)
- Glossary: [03_Glossary.md](../03_Glossary.md)
- Agent instructions: [AGENTS.md](../../AGENTS.md), [CLAUDE.md](../../CLAUDE.md), and the status files (updated 2026-12-11: Claude Code only)
- Workflow: git repo (branch `develop`) and [.claude/workflow.md](../../.claude/workflow.md) (decisions D18–D20)

## In progress
- Visual style: new shortlist rank 1 [PROPOSAL] "grounded atmospheric 3D" (D23), to be confirmed by a look test in the vertical slice
- Lore bible: [PROPOSAL] monsters and the God's Flesh (§5d, D37) and why the mainland never reaches the island (D38), waiting for confirmation (Q22, Q23)
- Experiments: harness stack approved (D50); [plan 001](../plans/001-experiment-harness.md) (Group A harness, tier A) in **QA**, paused: Q6, Q7 (battery) and the cloud scenarios Q5, Q16 need the owner (answers P2–P5: D53)
- AI: agent architecture section 1, the agent mind, decided (doc 04, D43); section 2, gateway and budgets, decided (D44); section 3, the Story Director, decided (D48); section 4, feasibility experiments, decided (D49); GPU confirmed as a 12 GB laptop GPU (D45)
- Business: feasibility study decided (doc 05, D47: local first, cloud optional; funding by stage); Q30 (country and company status) still open
- Gameplay: [PROPOSAL] survival, settlement, and planning (scope §2, S7; D40), waiting for confirmation (Q24)
- Lore bible: player identity (§4c, D30), shipwreck crew (§5b, D32) and island (§5c, D33–D35, D39, D41) decided 2026-12-11
- Lore bible: core lore decided 2026-12-11 (sealer = the god's own worshippers 🔒 L6; amnesia D21; god of the sea D22; it demanded too much D24; the worshippers split D25; the First Questioner D26, D27; the horrendous truth D28; the ancient story D29; tone, third god and motive confirmed D2, D1a, D15; the name erased by the sealing priests D31)
- Story: [PROPOSAL] ending design (scope §1b, 2026-12-12): the Last Tide, doctrines named by sea authority, power stored in people, bonds, sacred dialect; open decisions Q33–Q38. Sandbox dropped (D54); building order D55

## Next actions
1. Consider splitting the lore bible into Lore / World / Story docs (glossary definitions).
2. AI agent architecture ([04_AI_Agent_Architecture.md](../04_AI_Agent_Architecture.md)): all sections decided. Harness stack approved (D50). Next: implement plan 001 in an Opus implementer session (tier A); then plan 002, the full Group A runs. Owner: install llama.cpp, create an Anthropic account and key. Also fix Consistency watch C5 and C6.
3. Feasibility study ([05_Feasibility_Study.md](../05_Feasibility_Study.md)): owner answers Q30 (country and company status) to match funding programs. The section 4 experiments in doc 04 must also measure **local quality** and **cost per player-hour**: the business model depends on them.

## Needs manual verification
None.

## Notes (durable lessons)
- When the owner asks "what do you think?", criticize honestly, refine, or recommend dropping the idea.
- The owner prefers plain English, with terms defined in the glossary before they are used.
- The owner wants a clear recommendation with every set of options.
