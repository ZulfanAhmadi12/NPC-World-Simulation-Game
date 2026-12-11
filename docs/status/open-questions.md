# Open Questions

> Every open [DECIDE] item in the project, with where it lives.
> When the owner decides one, record it in [decision-log.md](decision-log.md), update the source doc, and **remove it from this list**.

## Consistency watch
Clashes between documents that are found but not yet fixed (see the Consistency System in [AGENTS.md](../../AGENTS.md)). Remove an item once it is fixed.

| ID | Clash | Where | Suggested fix |
|---|---|---|---|
| C1 | Scope S2 says "✅ Decided: … one coastal valley village in a southern kingdom, where Norse raiders arrive in Act 1". This contradicts **D12** (✅: the MVP is one mythical island) | [Scope S2](../00_Scope_Draft.md) | Mark the village as the **mainland** setting for the next major version, not the MVP start |
| C2 | The glossary's "Main cast" example lists the old village archetypes (Skeptic Priest, Heir, Warrior, Outsider) instead of the island crew | [Glossary §2](../03_Glossary.md) | Update the example after the crew is confirmed (Q19) |
| C3 | Scope S3's "Starting ensemble of main characters" table was written for the village setting | [Scope S3](../00_Scope_Draft.md) | Add a note pointing to the island crew ([Lore Bible §5b](../02_Lore_Bible.md)); keep the table for the mainland version |

## Lore and story
| ID | Question | Recommendation | Source |
|---|---|---|---|
| Q18 | Confirm the player's identity: the player is the First Questioner's soul inside the god, and the player's choices decide whether the god becomes evil | Yes | [Lore Bible §4c](../02_Lore_Bible.md), decision D30 |
| Q19 | Confirm the shipwreck crew (main cast, names, faiths, supporting crew) | Yes; review after the island geography, since places shape roles | [Lore Bible §5b](../02_Lore_Bible.md), decision D32 |
| Q20 | Confirm the island (places, the Tower, the Underneath, the Ship Graveyard, working names, late autumn wreck). Still rough: polish first | Yes, after polishing; confirm together with the crew (Q19) | [Lore Bible §5c](../02_Lore_Bible.md), decisions D33, D34 |
| Q22 | Confirm the monsters and the God's Flesh (option A), and design the island monsters: what they look like and how often they arrive | Yes; keep them rare. Design after the island is polished | [Lore Bible §5d](../02_Lore_Bible.md), decision D37 |
| Q23 | **When did the Land of Monsters form?** | Generations ago: old enough that the empty coast is normal and half-legend, recent enough that the Empire still remembers or hides the crime | [Lore Bible §5d](../02_Lore_Bible.md), decisions D37, D38 |

## AI and technical
| ID | Question | Recommendation | Source |
|---|---|---|---|
| Q7 | Confirm the definition of "self-improving" (L1 in-world + L2 offline system) | Yes | [Scope S4b](../00_Scope_Draft.md), decision D7 |
| Q8 | **Engine** | Godot; decide after the headless sim. Note: art style rank 1 (D23) favors Unreal; weigh both together | [Scope S8](../00_Scope_Draft.md), decision D9 |
| Q9 | Language and stack for the headless sim (Phase 0.5) | Not yet discussed | [Scope §5](../00_Scope_Draft.md) |

## Visuals
| ID | Question | Recommendation | Source |
|---|---|---|---|
| Q10 | **Art style** (pick 1–2 to mock up in the vertical slice) | Grounded atmospheric 3D (Manor Lords × Total War mood), confirmed by a look test; fallback low-poly stylized 3D; + 2D portraits | [01 Visual Options §D](../01_Visual_Style_Options.md), decision D23 |

## Later (not needed for MVP-01)
| ID | Question | Source |
|---|---|---|
| Q11 | Platform, pricing, and who pays for cloud LLM tokens at release | [Scope S9](../00_Scope_Draft.md) |
| Q21 | **Mainland cultures** introduced through wreck goods, including **the Empire**, its secret sect, and the Land of Monsters: fictional analog names, kingdoms, and trade (for the next major version) | [Lore Bible §5c, §5d](../02_Lore_Bible.md), decisions D34, D37 |
