# NPC World Simulation: Scope Draft (v0.1)

> Status: **Draft for discussion.** This document sets the scope that the feasibility study will test.
> After the study, each scope area (S1–S10) becomes its own requirements document.
> Terms are defined in [03_Glossary.md](03_Glossary.md).
> Items marked **[DECIDE]** need your decision. Items marked **[PROPOSAL]** are my suggestions; accept, change, or reject them.

---

## 1. Vision

**One-line pitch:** You are a newly worshipped god watching over a medieval world. Every villager is living their own story. You can only act through the faith they give you, and every miracle has a price.

### Design pillars (the rules every feature must follow)
1. **Watch first, act second.** Most of the fun comes from watching NPC lives. Intervening should be rare, costly, and meaningful.
2. **Every NPC is a protagonist.** Every NPC has a name, memories, goals, and relationships. The player can inspect them at any time.
3. **Faith is the only currency.** The player gets power only from NPC prayers and offerings. If belief drops, the god gets weaker.
4. **Interventions have consequences.** NPCs interpret miracles in their own way. They might misread them, fight over them, or build religions around them.
5. **The story is guided, not forced.** A main storyline exists, but the people in it are autonomous agents. The story bends around their choices and yours.

### Unique selling points [PROPOSAL, under discussion]
What already exists: god games (Black & White, WorldBox), colony sims (RimWorld), and LLM-agent NPC experiments (Stanford Smallville, Altera's Project Sid, inZOI's Smart Zoi, Suck Up!). **None of them combine all of the following:**
1. **Prayers are the quest system.** Every quest is a real prayer, generated from an NPC's actual situation ("Heal my son's fever," "Punish the man who stole my catch"). Answering, ignoring, or twisting a prayer is the gameplay. No quest is pre-written.
2. **The religion is written by them.** You can't speak, only send signs. NPCs interpret your actions, form rituals, and write scripture. Rival sects split off from each other. The player watches their own mythology form, often wrongly.
3. **A living story.** An AI Story Director builds the plot from what actually happened. It works inside a fixed, authored skeleton (lore truths, themes, possible endings) so the story stays coherent.
4. **A survival game where you are not the survivor.** You are the god of the people who are trying to survive.

---

## 1b. MVP Setting: The Mythical Island ✅ DECIDED
To limit scope, the MVP campaign takes place on **one mythical island** instead of a kingdom. "Prayers are quests" is adopted as the core mechanic.

- **Premise:** A Norse longship is blown off course by a storm (like the voyage to Vinland). It carries raiders, captive thralls, a captured monk of the Church of the One, and a Saxon noble hostage. It wrecks on an island that is on no map.
- **The island is the Forgotten God's prison or domain.** You were sealed there long ago. The survivors' desperate prayers wake you.
- **Built-in conflict:** Different faiths and classes (masters and slaves, raiders and captives) must survive together.
- **Survival creates prayer:** Hunger, cold, disease, beasts, and island spirits give natural reasons to pray.
- **Small cast (8–15 people), so every NPC can be a full LLM agent.** This fits the 12 GB GPU and cloud budget.
### Player goal ✅ DECIDED
> **Get at least one believing survivor off the island to spread your faith.**

**✅ Decided (D15, 2026-12-11): Why the god wants this (lore tie):** The god is bound to the island. A believer who leaves carries a spark of the god's power with them. **Faith leaving the island is the god's only way out of the prison.** That gives the god a selfish motive alongside a caring one, which creates moral tension.

**[PROPOSAL] Win and loss conditions:**
| Outcome | Condition |
|---|---|
| **Loss** | Everyone dies, **or** only non-believers escape (the faith dies with the island) |
| **Win** | At least one survivor with belief above a threshold leaves the island alive |
| **Win quality (ending variants)** | Graded by (1) how many believers escape, (2) how strong their belief is, (3) **what doctrine they carry**, shaped by how you acted |

**[PROPOSAL] Doctrine endings.** The *kind* of faith that reaches the mainland depends on your play:
- **Gospel of Mercy:** You mostly healed, protected, and answered prayers kindly.
- **Cult of Fear:** You ruled through wrath, curses, and punishment.
- **Heresy / misread faith:** Your signs were badly misinterpreted, and they spread something you never meant.
- **Prophet's faith:** One charismatic believer escaped, and the faith is about *them* more than you.
- Each ending hands off to the post-MVP mainland campaign (no sandbox, D54), where the doctrine shapes how the world reacts.

**[PROPOSAL] Ending design (2026-12-12).** Drafted with the owner in chat; not yet approved. If approved, it replaces the doctrine list above (Mercy, Fear, Heresy, Prophet's faith); "misread" and "prophet" become modifiers. Open decisions are Q33–Q38 in [open-questions.md](status/open-questions.md).

*Principle:* **the ending is the sum of the campaign.** What the player built over the whole game (strong believers, bonds, faith) is what faces the Sea Warden. Nothing is decided by one choice at the end.

**1. The Last Tide** (working name, Q33). Facing the Sea Warden **always consumes all of the god's power, win or lose**: it is the price of breaking the outermost layer of the seal (Lore Bible §5c, the last 10%).
- The player does not choose *whether* to spend, only **how**: **Revive** a believer who fell in this battle, **Descent** (the avatar body, S3b), shield the ship, calm the storm.
- The battle runs in **phases with choices**. The NPCs act with free will: one panics, one sacrifices themselves for another. The same power can end differently.
- The Sea Warden is as strong as the great powers of the mainland. This sets the power scale for the next version. Its strength is **never shown as a number**, only through omens: wrecked boats, the hermit's stories, the size of the storm.
- **Why the next version starts weak:** the god pours out everything, and only a spark of it leaves with the survivors (D15). Tides return: the god regrows from that spark.

**2. Three forces face the Warden:**
| Force | Built by |
|---|---|
| **The god's power** | Faith Points (the pool is capped by Seal Integrity) and the miracles unlocked |
| **The believers' strength** | Skills, tools, the ship's quality |
| **The strength of their faith** | Devotion: miracles on true believers cost less and work better. **Fear-based faith breaks under pressure** |

**3. Two ending layers:**
- **Who survives:** how many believers escape, from the three forces and the player's choices in the Last Tide.
- **What faith they carry:** a **doctrine** with two modifiers: **fidelity** (carried true, or misread) and **centre** (the god, or the prophet). The doctrine is read from the **ledger of the god's acts** (section 6).

**4. Doctrines, named after the part of the sea's authority the believers worship** (D22). Names describe authority, not morality ("evil" is not a canon fact, Lore Bible §4c), and each can be practised gently or harshly. The list is Q34.
| Doctrine | The god's authority they worship | Built mostly by |
|---|---|---|
| **The Deep** | The sea that takes its due: tribute and sacrifice | Accepting sacrifice-style offerings |
| **The Storm** | The sea's force and judgement | Punishing, cursing, striking wrongdoers |
| **The Tide** | Rhythm, give and return, kept oaths | Trading miracles for vows, and keeping the god's word |
| **The Drowned** | Keeper of the dead: no one lost at sea is gone | Teaching dreams, honouring the dead, Revive |
| **The Current** | The sea that tests sailors and makes them strong | Sending trials that believers accept (section 5) |
| **The Horizon** | What lies beyond: seeking and questioning, even questioning gods | Restraint: refusing worship and power, truthful signs. Its believers also question the god. **Risk:** the hardest doctrine to make fun (low power, high freedom); keep it rare and hidden, and design its next-version play before promising it |

**5. Supporting systems** (each to be labelled MVP or later, D55; Q36):
- **Power is stored in people.** The god grows believers; it does not hoard Faith Points. FP spent on growth walks into the final battle. **Unanswered prayers cost faith**, so sitting on FP has a price.
- **NPC growth:** about 4 rule-based **skill lines** (combat, survival and support, crafting, seafaring), perhaps a fifth, **Seer** (reading signs). Growth comes from doing things, from blessings, and from **teaching dreams**: the god passes on skills of the drowned sailors and shipwrights inside it (D21, D28). The island gives almost nothing, so growth is hard.
- **Bonds:** the existing trust, affection and fear values (doc 04 §1) get effects. Bonded comrades fight better side by side and panic less; hostile pairs abandon each other. Bonds are **earned**: the crew starts divided (owner and thralls, Northmen and the Church of the One, Bersi).
- **Communication improves, but never becomes plain speech** (D4 unchanged): wider **reach** (a chosen believer, time and place), richer **signs** (dream scenes, shared dreams), a **sacred dialect** (believers remember what past signs meant, so devoted believers read known signs well while new messages stay ambiguous), and **divination** (believers invent yes/no rituals the god can answer). Whether a local model can keep a sacred dialect must be tested (Q38).
- **Trials (the Current):** signalled in advance; a believer can sense and accept them. Accepted trials give more growth; forced ones damage faith. They cause injury, exhaustion and setbacks that heal, not death.
- **Death is rare and meaningful:** it comes from big story moments or from clearly overdoing it, not from routine play.
- **Revive:** only in the final battle, only for someone who fell in it, at great cost. The revived person comes back changed: they carry something of the drowned (D28). Rules in Q37.
- **The prophet** (Act 2): the believer with the highest faith who passes a story beat can be anointed (God's Shop, "chosen prophet"). The prophet receives **clearer dreams**, never the god's words, and passes them on as tasks, with free will to soften, refuse or add their own wishes. Rules in Q37.

**6. The ledger of the god's acts.** Every intervention is logged and tagged (gift, punishment, sacrifice accepted, oath kept, trial sent, and so on). The doctrine, fidelity and centre are read from this ledger. The Story Director and the chronicle use the same ledger (doc 04 §3).

**7. Risks this design answers:**
| Risk | Answer |
|---|---|
| Hoarding Faith Points for the end | The FP pool is capped by the seal; power is stored in people; unanswered prayers cost faith |
| Cruelty as the best strategy | Sacrifice kills or breaks the people who must fight; fear-based faith breaks in the final battle |
| The ending as a maths check | Warden strength shown only through omens; phases with choices; NPCs act with free will |
| Revive cheapens death | Final battle only, great cost, the revived come back changed |
| Too many systems to build | Design all, label MVP or later, build the core loop first (D55) |

**Design implications (to define in requirements):**
- **Escape is a progression path:** gather resources, learn shipbuilding or navigation, cooperate, and survive the sea.
- **The island resists escape:** storms, a sea beast, and whatever force sealed the god (the main antagonist).
- **Free will conflicts with the goal:** Some survivors may want to stay, may not believe, or may sabotage the escape. The god must persuade only through signs and interventions.
- **Who escapes matters:** Saving the strongest believer, the most capable sailor, or the most loved person are different strategic choices.

- **Other outcomes inside the story:** Survivors may also try to settle the island and found a new people, may die, or may uncover why the god was sealed. These must be reconciled with the player goal above.
- **Expansion path:** The mainland (Viking Age Europe) becomes the post-MVP campaign (no sandbox, D54). The island is Act 1 of the larger game.
- **References:** Lost (TV), Lord of the Flies, Robinson Crusoe, The Terror, Hell's Paradise (Jigokuraku); games: Frostpunk (society survival + laws), RimWorld, Don't Starve, The Forest, Valheim.

---

## 2. Core Gameplay Loop

```
NPCs live (needs, work, relationships, goals)
        │
        ▼
NPCs face hardship / gratitude / fear ──► they PRAY or make OFFERINGS
        │                                         │
        │                                         ▼
        │                               Player earns FAITH POINTS
        │                                         │
        │                                         ▼
        │                             Player spends in GOD'S SHOP
        │                          (miracle, blessing, curse, vision…)
        │                                         │
        ▼                                         ▼
NPCs perceive the intervention ◄──────── World state changes
        │
        ▼
NPCs remember, interpret, gossip ──► belief grows/shrinks/splits ──► (loop)
```

**[PROPOSAL] Faith economy has two layers:**
- **Faith Points (FP):** spendable currency earned from prayers and offerings.
- **Belief level** (per NPC and per settlement): how strongly people believe. Higher belief means more frequent prayers and better FP income. Ignoring prayers or doing harmful miracles can lower belief.

**[PROPOSAL] God's Shop categories (detailed later):**
| Category | Examples | Notes |
|---|---|---|
| Nature | Rain, good harvest, calm storm, drought | Indirect, low cost |
| Blessings | Heal one NPC, fertility, courage, luck | Targets one NPC |
| Communication | Dream/vision, omen, sign in the sky | **Key feature:** the only way to "talk" to NPCs, and the NPC agent interprets the message in its own way |
| Wrath | Lightning, plague, curse | Raises fear and can raise belief, but has a moral and story cost |
| Divine rules | Commandments, sacred sites, chosen prophet | Long-term and expensive |
| **Incarnation** *(late game)* | Possess an animal (raven, wolf, stag) or, at highest cost, a human; or take on an avatar body | Very expensive. The player directly controls a creature for a limited time. See S3b. |

**✅ Decided (D4):** The god communicates **only through ambiguous signs and dreams** (later also possession; see S3b). NPCs misreading a sign creates drama, and it is a natural fit for LLM agents.

**[PROPOSAL] Survival, settlement, and planning** (owner's idea, 2026-12-11; D40, proposed; open question Q24)

*NPCs build their own settlement.* The planning layer decides what to build from real needs; the rule-based layer does the work. Everything uses island materials (driftwood, turf, stone, peat, a little timber).

| Stage | Examples | Driven by |
|---|---|---|
| **Survive** (Act 1) | Fire pit, driftwood lean-tos, the upturned wreck hull as a shelter, a salvage pile | Cold, rain, the first night |
| **Settle** (Acts 1–2) | Turf-and-stone house, peat stack, fish-drying racks, smokehouse, storage pit | Winter coming, food spoiling |
| **Escape works** (Acts 2–4) | Bloomery to smelt bog iron, boat shed by the Old Wood stream, rope and sail work | The plan to leave |
| **Faith** (any act) | A cairn, altar, or shrine where offerings are made. **Where it is built, and by whom, is the NPCs' choice** | Belief, gratitude, fear |

*Where* they settle is also emergent: the Wreck Shore, the upper caves, the Springs, or the tempting Ruined Settlement ([Lore Bible §5c](02_Lore_Bible.md)).

*The player plans to help, without giving orders* (the god cannot speak directly, D4):
- **Foresight:** as a sea god, the player senses what is coming: weather, storms, the first snow, spring tides (for example, "storm in 2 days, food for 5").
- **Scheduled interventions:** the player queues interventions ahead (a dream tonight pointing to the Springs, calm sea tomorrow for fishing, seals led closer to the Skerry). Each costs Faith Points when it fires.
- **Plans can fail:** NPCs may misread the sign. That is part of the drama.

*Phase 0.5 fit:* needs, stocks, and buildings run as text and on the debug map. "Can LLM agents plan a shelter before winter?" is useful feasibility data.

---

## 3. Scope Areas

### S1. Lore
**Questions to answer:** Who is the god? Why is the god weak? Why does faith matter? Are there other gods?

**[PROPOSAL] Three lore directions to choose from:**

| Option | Premise | Strength |
|---|---|---|
| **A. The Forgotten God** | You are an old god whose name was erased. A desperate village prays to "whoever is listening," and you wake up. | A natural tutorial: you start with one believer. Ties into a mystery storyline about why you were forgotten. |
| **B. The Newborn God** | Gods are born from collective belief. The villagers' shared hope created you. | A strong theme: you exist because they believe in you. If they stop believing, you die. |
| **C. Rival Pantheon** | Several gods compete for worshippers through the same faith economy. An established church serves a rival (AI) god. | Built-in conflict and a clear antagonist. Adds an AI-god system, so scope is larger. |

My recommendation: **A + elements of C later.** Start with the Forgotten God. Introduce an established rival church as a story antagonist (no AI god player in the early phases).

**✅ Setting decided:** A fictional world heavily inspired by the **European Viking Age (~late 8th–11th century)**: the chaotic period when Norse raiders first reached the Christian kingdoms (references: *Vinland Saga*, *Vikings* with Ragnar Lothbrok).

**How the Forgotten God fits this setting** (the core, a third and older god, is ✅ D1a, 2026-12-11; the details below are [PROPOSAL]):
- Two living faiths collide: the **Northmen's old gods** (raiders) and the **Church of the One** (a fictional analog of the Christian church in the southern kingdoms).
- **The player is a third, older god.** Both faiths have buried or absorbed this god (an old pre-Norse, pre-Church land spirit of the valley). Chaos, fear, and war make people desperate enough to pray to *anyone*, and that wakes you.
- The main mystery (the Outsider's arc): who erased your name, and why? Both rival faiths may have a reason to keep it buried.
- Using fictional analogs instead of real religions keeps creative freedom and avoids depicting real faiths directly.
- *Note 2026-12-11:* the god is a god of **the sea** (D22), so "land spirit of the valley" above no longer applies. The god was sealed by its own worshippers (🔒 L6), and the sealing priests erased its name (D31), so "both rival faiths" erasing it no longer applies.

**Deliverable for this scope:** Lore bible (cosmology, history timeline, religion, the god's identity, tone). **In progress:** [02_Lore_Bible.md](02_Lore_Bible.md) (the seal, the sealer's remnants, Faith × Seal progression).

**✅ Decided (D2, 2026-12-11):** Tone: **"Grim but humane"**, like *Vinland Saga*. The world is brutal and violent, but the story asks whether people can choose something better, and the player's god is part of that question.

---

### S2. World Building
**[PROPOSAL] Start small and expand:**
- **Phase scale 1:** One valley, one village (~20–40 NPCs), with forest, river, fields, and a mine.
- **Phase scale 2:** 2–3 settlements plus a castle or keep, trade routes, and political tension.
- **Phase scale 3:** A region with a kingdom, rival church, and wars.

**Systems the world needs (to be scoped individually):**
- Geography and map (handmade first, procedural later?)
- Time: day/night, seasons, years, aging, birth and death
- Economy: jobs, production, trade, scarcity
- Social structure: families, classes (serf, craftsman, noble, clergy), factions
- Religion: the player's emerging faith vs. existing institutions
- Culture: names, customs, festivals, superstitions

**✅ Decided:** Fictional, heavily inspired by Viking Age Europe. Suggested starting map: one coastal valley village in a southern kingdom (Anglo-Saxon or Frankish analog), where Norse raiders arrive in Act 1.

*Note 2026-12-11 (fixes Consistency watch C1):* the ✅ part of this decision is the setting (D3). The **MVP starts on the mythical island** (D12, section 1b), not in a village. The valley village above, and "Phase scale 1" in the list above, describe the **mainland** setting for the next major version.

---

### S3. Narrative: Main Storyline and Emergent Stories
This is the hardest design problem. **Autonomous agents and a scripted plot pull in opposite directions.** If NPCs truly decide for themselves, they will not follow a script.

**[PROPOSAL] Solution: a "Story Director" with soft beats**
- The main storyline is a set of **story beats** (key events), not fixed scenes.
- Each beat has **preconditions** (world state, character state) and **goals that are injected** into key characters' agents. For example, the Heir now wants to claim the throne.
  - *Note 2026-12-11:* decided in [doc 04 §3](04_AI_Agent_Architecture.md) (D48) as **goal suggestions** that the agent weighs and may refuse; beats name **roles, not persons**, and have timeout fallbacks.
- Agents pursue those goals in their own way. The Director watches, nudges (events, encounters), and adapts with branches or fallbacks if a key character dies or refuses.
- Similar approaches: RimWorld's storyteller AI, Left 4 Dead's AI Director, drama managers in interactive fiction research (Façade).

**Two story layers:**
| Layer | Who | Authored? |
|---|---|---|
| Main storyline | 4–6 key characters | Authored beats, flexible execution |
| Personal stories | Every other NPC | Fully emergent (from goals, needs, relationships) |

*Note 2026-12-11 (fixes Consistency watch C3):* this table was written for the village setting. The **island crew** for the MVP is decided in [Lore Bible §5b](02_Lore_Bible.md). Keep this table as a starting point for the **mainland** cast in the next major version.

**[PROPOSAL] Starting ensemble of main characters (each with a role in the plot):**
| Role | Archetype | Narrative function |
|---|---|---|
| **The First Believer** | A peasant girl or widow who prays first | Your link to the world; possible prophet |
| **The Skeptic Priest** | Priest of the established church | Antagonist or eventual convert; represents institutional faith |
| **The Heir** | Disinherited noble's son or daughter | Political plot; could become a holy king or a tyrant |
| **The Warrior** | Veteran soldier or knight | Brings conflict and crusade or protection |
| **The Outsider** | Traveling merchant, scholar, or witch | Carries the lore mystery (why the god was forgotten) |
| **The Shadow** *(later)* | Leader of a heretical cult that worships *you* wrongly | Shows how your miracles get twisted |

**Deliverables:** Story outline (acts and beats), character sheets, branching map, endings.

**✅ Decided:** Story campaign with endings. After the campaign finishes, the same world continues in **sandbox mode** (post-game).
*Note 2026-12-12 (D54):* the sandbox part is dropped. The campaign ends at an ending; players replay for different endings, and later content comes as the next version.

### S3b. Divine Incarnation and Possession (late-game feature)
- **Animal possession:** Control a raven (scout, deliver signs), a wolf (protect or hunt), or a stag (lead hunters). Fits the Norse theme (Odin's ravens).
  *Note 2026-12-11 (D52):* the Northmen's gods get **fictional analog names**, not the real Norse names, so the raven idea stays but "Odin" will be replaced by the analog god's name once it is decided.
- **Human possession:** Highest cost. The NPC's agent is suspended. Afterwards, the NPC has a **memory gap**, and the agent must interpret it ("I was touched by a god" or "I was cursed"). Witnesses react, gossip, and may call it witchcraft.
- **Avatar:** The god walks in a mortal body (endgame).
- **Scope impact:** Needs a direct-control gameplay mode (movement, camera, interaction). That is a second game mode, so it is **planned for after the vertical slice**, not for MVP.

---

### S4. NPC AI Agents (key technical risk)
**Goal:** Each NPC has its own agent. Start with a few NPCs. The agents should be self-improving.

**Detailed design:** [04_AI_Agent_Architecture.md](04_AI_Agent_Architecture.md) (in progress). This section stays the short summary.

**[PROPOSAL] Hybrid architecture.** A pure LLM for every action is too slow and expensive.

| Layer | Tech | Runs | Handles |
|---|---|---|---|
| **Reflex / Action** | Utility AI or GOAP / behavior trees | Every tick, locally, cheap | Walking, eating, working, sleeping, fleeing |
| **Planning** | LLM | ~1x per in-game day per NPC | Daily plan, goal choice, reacting to big events |
| **Cognition** | LLM | On event | Dialogue, prayers, interpreting miracles and dreams |
| **Reflection** | LLM | Nightly or weekly | Summarizes memories into beliefs, updates personality and strategies |

Reference architecture: *Generative Agents* (Park et al., Stanford 2023) with memory stream, retrieval, reflection, and planning.

**What "self-improving" should mean (needs a precise definition):**
| Meaning | Feasibility | Recommendation |
|---|---|---|
| Agent learns from its memories and changes beliefs or behavior (reflection, skill and strategy library, as in *Voyager*) | ✅ Feasible now | **Use this** |
| Agent rewrites its own prompts or plans based on outcomes | ⚠️ Feasible, needs guardrails | Phase 2+ |
| Model weights are fine-tuned on NPC experience | ❌ Not feasible per player at runtime | Out of scope |

**Feasibility questions for the study:**
- LLM hosting: **cloud API** (best quality, costs money per player, needs internet) vs **local model** (free per player, needs a good GPU, lower quality) vs a hybrid.
- Cost model: tokens per NPC per in-game day × NPC count × play hours.
- Latency: can the game keep running while agents "think"? (Yes, with async thinking. NPCs keep doing routine actions.)
- Consistency: keeping NPCs in character and inside the lore (no anachronisms).
- Save/load: agent memory must persist and be serializable.
- How many full-LLM NPCs can run at once? Others could be "lightweight" NPCs that are only promoted to full agents when relevant (**LOD for minds**).

**✅ Decided: both (hybrid), built for MVP-01 = personal play only.**

**Hardware:** RTX 5070 Ti **laptop GPU**, 12 GB VRAM (confirmed 2026-12-11, D45).
- Local: an **8–14B-class model, 4-bit quantized**, served by llama.cpp, Ollama, or vLLM. Fits in roughly 6–10 GB.
- ⚠️ **VRAM contention:** the game's rendering and the LLM share the same 12 GB. This favors a lightweight art style (see S6) and a smaller local model.
- **[PROPOSAL] Routing:**

| Task | Where |
|---|---|
| Routine thoughts, small talk, prayers of background NPCs | Local model |
| Main-character cognition, reflection, Story Director, dream interpretation | Cloud API (higher quality) |
| Fallback when offline | Local model for everything (lower quality) |

*Note 2026-12-11:* refined by the ✅ route table in [doc 04 §2.2](04_AI_Agent_Architecture.md) (D44). Since all crew members are full agents (D43), routing now depends on **what is happening** (routine vs. important), not on which NPC is thinking.

- A single **LLM gateway** interface in code means the backend can be switched per task by config.
- Cost is only your own play time in MVP-01, so it is easy to measure, which feeds the feasibility study.

### S4b. Two Levels of "Self-Improvement" (informed by Stanford CS329A)
| Level | What improves | When | Techniques |
|---|---|---|---|
| **L1: In-world (NPC grows)** | An NPC's beliefs, skills, relationships, and strategies | At runtime, during play | Memory stream, reflection, skill or strategy library (Generative Agents, Voyager, MemGPT-style memory tiers) |
| **L2: System (the AI framework improves)** | Prompts, agent workflows, the local model itself | At development time, offline | Evaluators or verifiers that score NPC believability and lore consistency; automated prompt and workflow search; LoRA fine-tuning of the local model on curated best NPC outputs (STaR-style self-training) |

Design rule for L1: NPCs should **grow and change**, not become *optimal*. A perfectly efficient farmer is boring. Flaws, biases, and mistakes are features.

---

### S5. Non-Agent Entities (World Objects and Ecology)
No LLM. Simple, rule-based, and cheap.

*Note 2026-12-11 (fixes Consistency watch C4):* the examples in this table are **generic** and fit the mainland. The **island** has no large game (except the guardian beast), no farm animals, and no crops at the start; its ecology is in [Lore Bible §5c](02_Lore_Bible.md) (decided, D39). The behaviors in the table (deplete, regrow, populations that can go extinct) still apply.
| Type | Examples | Behavior |
|---|---|---|
| Resources | Trees, stone, ore, herbs, water | Deplete when harvested, regrow over time (trees regrow, ore does not or does slowly) |
| Crops | Wheat, barley, vegetables | Planted → growth stages by season → harvest; affected by weather and your miracles |
| Animals (wild) | Deer, boar, rabbits, wolves | Simple state machine (wander, flee, hunt); population spawns and reproduces; predator–prey balance |
| Animals (domestic) | Chickens, sheep, cows, horses | Owned, bred, produce goods |
| Items | Food, tools, goods, offerings | Inventory and economy objects |

**[PROPOSAL]** Use **ecological spawning** (populations that reproduce and can go extinct when overhunted) instead of fixed spawn points. That fits "similar to real life" and creates natural hardship, which leads to prayer.

---

### S6. Visuals and Art Direction
God-view games need a camera that sees many NPCs at once and still shows individual emotion.

| Option | Look | Pros | Cons | References |
|---|---|---|---|---|
| **2D top-down pixel art** | Cozy and readable | Cheapest to produce, many asset packs, easy for a small team | Less "epic god" feeling | Stardew Valley, RimWorld-ish |
| **2D isometric** | Classic sim | Depth, strong god-view feel | Art cost is higher (directional sprites) | Age of Empires II, Banished |
| **Low-poly 3D** | Clean and stylized | Free camera zoom and rotation, scalable | Animation and rigging cost | Townscaper, Going Medieval, Kingdoms and Castles |
| **Stylized 3D (JRPG or anime)** | Expressive characters | Strong character identity, which matters for the main cast | Highest art cost | Dragon Quest XI, Ni no Kuni |

**Character style options:** chibi or JRPG (big heads, expressive, readable from far away) vs cartoonish (Western, exaggerated) vs semi-realistic.

**Full option catalog with game references:** see [01_Visual_Style_Options.md](01_Visual_Style_Options.md).

**Constraints:** solo developer who can't draw, 12 GB VRAM shared with the LLM, Viking Age setting.

**[PROPOSAL]** Shortlist for a later mock-up (updated 2026-12-11; details in [01_Visual_Style_Options.md §D](01_Visual_Style_Options.md)):
1. **Grounded atmospheric 3D** (Manor Lords, Total War mood): realistic lighting and terrain, simplified people seen from above, painted portraits and UI. Confirm with a **look test** in the vertical slice.
2. **Low-poly stylized 3D** (Northgard, Bad North, Valheim mood) using ready-made asset packs.
3. **Top-down pixel art** (WorldBox, Stardew Valley, Songs of Syx) using ready-made sprite packs.
In all cases, use **2D illustrated portraits** for the main cast in dialogue and the NPC inspector.

For MVP-01: **placeholder or debug visuals only.** Art style should not block the AI and simulation feasibility test.

**[DECIDE]** Art style (pick 1–2 to mock up in the vertical slice).

---

### S7. Player Experience and UI
- God camera: zoom from world view down to an individual NPC.
- **NPC inspector:** see an NPC's thoughts, memories, relationships, goals, and prayers. This is your main window into the agent AI, so it is a core feature.
- Prayer feed: incoming prayers and offerings as a feed or notifications.
- **[PROPOSAL] Settlement overview** (D40): shared stocks and needs at a glance: days of food left, fuel, water, shelter, warmth, health, morale.
- **[PROPOSAL] The god sees more of those who believe** (D40): believers' thoughts and fears are open to the god; non-believers show only outward needs (hunger, cold, wounds); nothing is visible inside null zones. *If adopted, this limits the NPC inspector above for non-believers* (open question Q24).
- **[PROPOSAL] Foresight panel and intervention queue** (D40): coming weather, seasons, and tides; interventions scheduled ahead.
- God's Shop UI.
- Chronicle or history log: an auto-written "holy book" of what happened (LLM-generated).
- Time controls: pause, 1x, fast forward.

### S8. Technology Stack (to evaluate in feasibility)
- **Engine:** Godot (free, light, good for 2D and stylized 3D) vs Unity (mature, big asset store) vs Unreal (overkill unless you want high-end 3D).
- **Agent runtime:** inside the engine, or as a separate local service (for example a Python sidecar) the game talks to.
- **LLM:** see S4.
- **Data:** save format for world plus agent memory (SQLite or JSON), and a vector store for memory retrieval.

### S9. Platform and Business
**✅ Decided (D10):** MVP-01 is for the owner's personal play only.
**Feasibility study:** [05_Feasibility_Study.md](05_Feasibility_Study.md) (delivery model decided: **local first, cloud optional**, D47).
**Later (Q11):** PC (Steam) only? Offline required? Free, paid, or other? If you use a cloud LLM, who pays for tokens (built into the price, subscription, or bring your own API key)?

### S10. Production
**✅ Decided (D11):** Solo developer (programmer, planner, and writer; no art skills). No fixed timeline.

---

## 4. Explicitly OUT of Scope (for now)
- Multiplayer or online features
- Incarnation, possession, and direct control (planned for after the vertical slice, see S3b)
- Fine-tuning model weights at runtime
- Large world with hundreds of full-LLM agents
- Fully procedural world generation (handmade map first)
- Voice acting or LLM voice synthesis

---

## 5. Proposed Development Phases
**✅ Building order (D55, 2026-12-12):** design every system on paper, label each **MVP** or **later**, and build the core loop (watching agents, answering prayers) first. This is a building order, not a time limit.


| Phase | Name | Goal | Exit criteria |
|---|---|---|---|
| **0** | Feasibility study | Prove the risky parts work | Answers on LLM cost (an estimate; measured in 0.5), latency, and quality; agent architecture chosen (doc 04, ✅); experiment harness stack chosen (D50) |
| **0.5** | Headless sim (MVP-01a) | Simulation + agents with **no graphics**: text log and a simple 2D debug map. Uses your programming strength and avoids learning a game engine too early. | 3 agent NPCs live for 7 in-game days; prayers → FP → 1 miracle; readable chronicle log; experiments E5–E8 run (doc 04 §4); **engine and game stack chosen** (Q8, Q9) |
| **1** | Tech prototype ("Ant farm", MVP-01b) | **The island** with the shipwreck crew (about 12 full agents, Lore Bible §5b, D32, D43), needs and jobs, resources regrow, NPCs pray → FP → **3 shop items** (rain, heal, dream) | Watching for 30 minutes is interesting; a dream gets interpreted believably |
| **2** | Story prototype | Story Director + 3 main characters + Act 1 beats; self-reflection memory | Act 1 completes in different ways across 3 playthroughs |
| **3** | Vertical slice | Final art style, UI, NPC inspector, chronicle, 20–40 NPCs, polished 1 hour | Playable demo you could show publicly |
| **4** | Content production | Full main story, more settlements, full shop, balance | Feature and content complete |
| **5** | Alpha / beta / release | Testing, optimization, Steam page | Shipped |

---

## 6. Feasibility Study: Key Questions to Answer
*Note 2026-12-11:* questions 1–5 are turned into experiments E1–E8 in [doc 04 §4](04_AI_Agent_Architecture.md); the player and business side is in [doc 05](05_Feasibility_Study.md).

1. **AI cost:** How much does one hour of play cost per player at N agents (cloud) / what GPU is needed (local)?
2. **AI latency:** Can agent cognition run asynchronously without breaking the simulation?
3. **AI quality:** Do agents stay in character, stay in the lore, and produce interesting behavior?
4. **Story control:** Can a Story Director reliably steer autonomous agents through beats?
5. **Self-improvement:** Does reflection measurably change agent behavior over time in an interesting (not degenerate) way?
6. **Performance:** How many NPCs (full and lightweight) at target FPS?
7. **Production:** Can the chosen art style be produced with the available team and budget?
8. **Market:** Comparable games (Black & White, Godus, RimWorld, WorldBox, Dwarf Fortress, recent LLM-agent games) and what makes this one different.

---

## 7. Decisions and Open Questions
Decisions and open questions are no longer tracked here, so this doc can't drift from the canonical lists:
- All decisions (D1, D2, …): [status/decision-log.md](status/decision-log.md)
- All open questions: [status/open-questions.md](status/open-questions.md)
