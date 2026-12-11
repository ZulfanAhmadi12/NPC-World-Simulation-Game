# Open Questions

> Every open [DECIDE] item in the project, with where it lives.
> When the owner decides one, record it in [decision-log.md](decision-log.md), update the source doc, and **remove it from this list**.

## Consistency watch
Clashes between documents that are found but not yet fixed (see the Consistency System in [AGENTS.md](../../AGENTS.md)). Remove an item once it is fixed.

| ID | Clash | Where | Suggested fix |
|---|---|---|---|
| C5 | Scope §5, Phase 1 says "1 small **village**", from the old setting. The MVP is the island (D12) | [Scope §5](../00_Scope_Draft.md) | Reword Phase 1 to the island and the crew (about 12 agents) |
| C6 | Scope §5, Phase 0 exit says "engine chosen", but D9 and Q8 say "decide the engine **after** the headless sim" (Phase 0.5) | [Scope §5](../00_Scope_Draft.md), decision D9 | Move "engine chosen" to the Phase 0.5 exit, or decide the engine in Phase 0. Recommendation: move it (the headless sim needs no engine) |

## Lore and story
| ID | Question | Recommendation | Source |
|---|---|---|---|
| Q22 | Confirm the monsters and the God's Flesh (option A), and design the island monsters: what they look like and how often they arrive | Yes; keep them rare. Design after the island is polished | [Lore Bible §5d](../02_Lore_Bible.md), decision D37 |
| Q23 | **When did the Land of Monsters form?** | Generations ago: old enough that the empty coast is normal and half-legend, recent enough that the Empire still remembers or hides the crime | [Lore Bible §5d](../02_Lore_Bible.md), decisions D37, D38 |
| Q24 | Confirm survival, settlement, and planning (D40), including **"the god sees more of those who believe"**, which limits the NPC inspector for non-believers | Yes: it makes each new believer someone the player can finally understand | [Scope §2, S7](../00_Scope_Draft.md), decision D40 |

## AI and technical
| ID | Question | Recommendation | Source |
|---|---|---|---|
| Q7 | Confirm the definition of "self-improving" (L1 in-world + L2 offline system) | Yes | [Scope S4b](../00_Scope_Draft.md), decision D7 |
| Q8 | **Engine** | Godot; decide after the headless sim. Note: art style rank 1 (D23) favors Unreal; weigh both together | [Scope S8](../00_Scope_Draft.md), decision D9 |
| Q9 | Language and stack for the **headless sim** (Phase 0.5). The experiment harness stack is decided (D50) | After Group A experiments, together with the engine (Q8) | [Scope §5](../00_Scope_Draft.md), [04 AI Agent Architecture §4.1](../04_AI_Agent_Architecture.md) |
| Q28 | **Length of an in-game day** in real minutes (cost and pacing assume about 20) | Later (game design) | [04 AI Agent Architecture §2.4](../04_AI_Agent_Architecture.md) |

## Visuals
| ID | Question | Recommendation | Source |
|---|---|---|---|
| Q10 | **Art style** (pick 1–2 to mock up in the vertical slice) | Grounded atmospheric 3D (Manor Lords × Total War mood), confirmed by a look test; fallback low-poly stylized 3D; + 2D portraits | [01 Visual Options §D](../01_Visual_Style_Options.md), decision D23 |

## Later (not needed for MVP-01)
| ID | Question | Source |
|---|---|---|
| Q11 | Platform (Steam only?) and exact pricing at release; cloud mode as subscription or credits. Delivery model decided (D47) | [Scope S9](../00_Scope_Draft.md), [05 Feasibility Study §2](../05_Feasibility_Study.md) |
| Q30 | Your country and company status (registered or planned), to match grants, funds, and credit programs. The answer can stay out of the docs | [05 Feasibility Study §6](../05_Feasibility_Study.md) |
| Q21 | **Mainland cultures** introduced through wreck goods, including **the Empire**, its secret sect, and the Land of Monsters: fictional analog names, kingdoms, and trade (for the next major version) | [Lore Bible §5c, §5d](../02_Lore_Bible.md), decisions D34, D37 |
