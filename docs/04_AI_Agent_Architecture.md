# AI Agent Architecture (v0.1)

> Companion to [00_Scope_Draft.md](00_Scope_Draft.md), sections S4 and S4b. Problem statement agreed 2026-12-11 (decision D42).
> **Status:** design level, **stack-agnostic** (no code, schemas, or class names until the stack question Q9 is decided).
> Written and reviewed **one section at a time**. All four sections are decided (D43, D44, D48, D49). Section 4.4 collects the experiment results.
> Markers: ✅ decided · [PROPOSAL] · [DECIDE] · 🔒 fixed truth (see the [glossary](03_Glossary.md)).

**Problem statement.** Scope S4 outlines four agent layers, local and cloud routing, and one LLM gateway. It does not yet define how memories are stored and recalled, how the god's signs reach an agent, how agents stay inside the lore while hidden truths are kept from them, how the Story Director nudges, how asynchronous LLM thinking fits a deterministic simulation, or how the VRAM and cost budgets are enforced. This document defines those parts, plus feasibility experiments that answer [scope §6](00_Scope_Draft.md) questions 1–5, so Phase 0.5 can be planned.

---

## 1. The Agent Mind ✅
Decided 2026-12-11 (D43).

### 1.1 Four layers
Refines the hybrid architecture in scope S4.

| Layer | Uses an LLM? | Runs | Produces |
|---|---|---|---|
| **Reflex** | No (rules: utility scores over needs) | Every tick | Moment-to-moment actions: eat, drink, sleep, work, flee, follow the day plan |
| **Planning** | Yes | Once per in-game day (at dawn), per NPC | A **day plan**: a short list of intentions picked from the action vocabulary (1.7) |
| **Cognition** | Yes | On important events | Prayers, conversations, interpreting a sign or dream, reacting to a death, a discovery, or a monster |
| **Reflection** | Yes | Nightly | Turns the day's memories into **beliefs**; updates relationships and belief level; lets old memories fade |

- All crew members (about 12, [Lore Bible §5b](02_Lore_Bible.md)) are full agents. **Mind LOD** scales how *often* each one thinks, not whether: an NPC who is asleep, alone, or doing routine work thinks less often than one in a crisis.
- While an LLM request is pending, the NPC keeps acting through the reflex layer (1.6).

### 1.2 What an agent is made of
| Part | What it holds | Changes how |
|---|---|---|
| **Identity card** | Name, role, background, starting faith, traits, way of speaking. Authored from Lore Bible §5b | Fixed (written by hand) |
| **Needs** | Hunger, thirst, cold, fatigue, health, fear (numbers) | Rules, every tick. Shared with the reflex layer and the settlement overview (scope S7) |
| **Memory stream** | Events with time, place, people, and importance: what the NPC saw, did, said, thought, and prayed | Added by every layer |
| **Beliefs** | What the NPC thinks is true: about people, the island, the gods, and "the voice in the dreams". **Beliefs may be wrong** | Reflection |
| **Relationships** | Trust, affection, and fear toward each other person | Cognition and reflection |
| **Belief level** | How strongly the NPC believes in the forgotten god (glossary §4) | Reflection, from what happened |
| **Goals and day plan** | Long goals ("get off this island") and today's intentions | Planning |
| **Known truths** | Which discoverable truths this NPC has learned (1.4) | Only through world events |

All of it is **serializable** for save and load.

### 1.3 Memory
- **Three levels:** *working memory* (today), the *memory stream* (episodes), and *beliefs* (what reflection concluded).
- **Retrieval** picks the memories most relevant to the moment, scored by **recency**, **importance**, and **relevance**, as in *Generative Agents* (scope S4), plus tags for **place** and **people**.
- **Forgetting:** each night, reflection summarizes the day. Low-importance memories fade; important ones (a death, a miracle, a betrayal) stay. This keeps prompts small enough for a local model.
- **Gossip:** NPCs pass memories to each other in conversation. A passed-on memory is stored as "X told me that…", so rumors can grow and change.

### 1.4 Truth tiers and the lore guard
The most project-specific part. Agents must stay inside the lore, while the biggest truths stay hidden until the right moment.

| Tier | What it is | Examples | How an agent can know it |
|---|---|---|---|
| **1. Open truths** | What any survivor could know or see | The island, the Tower on the hill, their own past, the Northmen's and the Church of the One's teachings | In the identity card or by observation |
| **2. Discoverable truths** | Lore that is released **only by a world event** | What an inscription says (Oswin deciphers it), the Hermit's story, the relics in the Bog | The event writes it into that NPC's memory; others learn it only by gossip, possibly distorted |
| **3. Hidden truths** | Truths no agent may state | The horrendous truth (D28), the ancient story in full (D29), **the player's identity (D30)** | Never in any agent's prompt. D28/D29 may become discoverable late (Act 3) through authored events. **D30 is for the player only:** shown in the last memory fragment, never known by an NPC |

**The lore guard** checks LLM outputs that matter to the story:
1. **No leaks:** an output must not state a hidden truth (tier 3) or a discoverable truth (tier 2) that this NPC has not learned.
2. **No contradiction in narration:** the chronicle and the Story Director must never contradict a 🔒 fixed truth or a ✅ decision.
3. **NPCs may be wrong.** An NPC *believing* something false ("the voice is a demon") is allowed; that is drama, not a lore error. The guard protects **canon and secrets**, not NPC opinions.
4. **Cost rule:** cheap checks (rules and keyword lists) run on everything; a stronger model checks only important outputs (chronicle entries, main-cast cognition).

When a check fails, the output is regenerated once; if it fails again, a safe fallback is used and the failure is logged.

### 1.5 How an agent perceives the god
- An intervention reaches an agent only as a **perception**: what it saw, heard, or dreamed, **never its meaning**. Example: "You dreamed of a drowned man pointing at the hill", never "the god wants you to go to the hill". This keeps decision D4 (the god cannot speak directly).
- The agent interprets the perception in cognition, shaped by its beliefs, faith, and fears. Misreadings are expected.
- Prayers go the other way: a prayer is a cognition output, delivered to the player as a quest (glossary §4).

### 1.6 Thinking without stopping the world
- The simulation tick is **deterministic and seedable** (AGENTS.md). LLM requests are sent with a **snapshot** of the agent's state.
- Results are applied **at a tick boundary, in a fixed and logged order**. Every LLM output is logged, so a run can be **replayed** exactly from the seed plus the log (*record and replay*).
- Every request has a **deadline**. If the answer is late, the NPC follows a default plan from the reflex layer, and the late answer is used next time or dropped.
- Details (queues, budgets, which backend) belong in section 2.

### 1.7 Output contract
- Every LLM output is **structured**: fixed fields and a fixed **action vocabulary** (for example: gather, build, pray, offer, talk, explore, rest, flee). Free text only in fields meant for words: speech, prayers, thoughts.
- Every output is **validated** before use. Invalid output: retry once, then fall back (1.6).
- Local inference servers can enforce a structure while the model writes (constrained decoding); see section 2.

---

## 2. LLM Gateway, Routing, and Budgets ✅
Decided 2026-12-11 (D44). Builds on section 1 and the ✅ hybrid decision in scope S4. Numbers are **first estimates** for the feasibility experiments (section 4) to check, not promises.

### 2.1 The gateway contract
Every LLM call goes through the **LLM gateway** (AGENTS.md). Nothing else talks to a model.

| A request carries | A result carries |
|---|---|
| **Task type** (2.2), agent, priority | The structured output (1.7), or a failure reason |
| Prompt in two parts: a **stable prefix** (rules, lore, identity card) and a **changing part** (today's memories, the event) | Backend and model used |
| The output structure to enforce | Tokens in, tokens out, tokens read from cache |
| A **deadline** (1.6) | Latency, cost, retries, lore guard result |

- **Routing is configuration**, not code: a **route table** maps each task type to a backend and model, plus a fallback.
- The stable prefix always comes first and never changes between calls. That lets cloud **prompt caching** and local prompt reuse make repeated calls cheaper and faster.
- **Logging:** every result is written to the record-and-replay log (1.6) with all the fields above. This log is the feasibility data (scope §6).
- **Secrets:** API keys only in `.env`; the gateway never writes them to logs.

### 2.2 Route table
| Task type | Layer | Default route | Fallback |
|---|---|---|---|
| Day plan (any NPC) | Planning | Local | Rule-based default plan |
| Routine cognition: small talk, routine prayers | Cognition | Local | Skip (NPC stays quiet) |
| **Important cognition:** a sign or dream, a death, a discovery, a main-cast choice | Cognition | Cloud, small model | Local |
| Nightly reflection | Reflection | Cloud, small model, **batched** at night | Local, next quiet moment |
| Story Director decisions (section 3) | — | Cloud, strong model | Hold the beat until later |
| Lore guard, strong check (1.4) | — | Cloud, small model | Cheap rule checks only, log a warning |
| Chronicle entries (what the player reads) | — | Cloud, small model | Local |
| **Offline** | All | Local for everything | Rules |

"Small" and "strong" models are chosen in the experiments. Current examples (December 2026): Claude Haiku 5.5 (small) and Claude Sonnet 5.5 or Opus 5.5 (strong).

### 2.3 VRAM budget (local model next to the game)
**12 GB in total**: the owner's GPU is an RTX 5070 Ti **laptop GPU** (confirmed, D45).

| Part | Budget | Note |
|---|---|---|
| The game (rendering) | ≤ 5 GB | A limit for the art style (scope S6) |
| Local model weights | ~5 GB | An **8B-class model at 4-bit** (Q4_K_M is about 4.9 GB for Qwen3-8B) |
| Model working memory (KV cache) | 1–2 GB | Keeps prompts at about 4,000–8,000 tokens; memory forgetting (1.3) keeps them short |
| Safety margin (system, drivers) | ~1 GB | |

- A **14B model (about 9 GB) does not fit next to the game.** It can still be tested in Phase 0.5, when there is no game running.
- **Speed:** an 8B model at 4-bit is reported at roughly 90–120 tokens per second on the *desktop* RTX 5070 Ti (estimates, not our measurement). The **laptop GPU** has a lower power limit and slower memory, so expect clearly less; the experiments measure it. Plan with about **5–8 seconds** for a 300-token answer, and less while the game is rendering.
- **Laptop limits:** heat and power. Long LLM bursts can slow the game, and the game runs slower on battery. Test while plugged in, and also once on battery.
- **One GPU = one local request at a time.** Requests wait in a **priority queue**: crisis > important cognition > planning > routine cognition. Day plans are spread across the early morning instead of all at dawn.

### 2.4 Cloud cost budget
**Assumptions** (to measure): 12 agents; about 150 LLM calls per in-game day; about 2,000 tokens in and 300 tokens out per call; an in-game day lasts about 20 real minutes, so 3 in-game days per play hour.

| If **every** call went to… | Cost per play hour (rough) |
|---|---|
| Claude Haiku 5.5 ($0.10 / $0.50 per million tokens in / out) | about **$0.16** |
| Claude Sonnet 5.5 ($2 / $10) | about **$3.15** |
| Claude Opus 5.5 ($4 / $20) | about **$6.30** |

Prices: Anthropic API price list, cached 2026-11-03; verify before deciding. Thinking tokens are billed as output and are not included.

- **Cost controls:** prompt caching of the stable prefix; **batch** processing for nightly reflection (cheaper, and reflection can wait); cheap rule checks before strong checks; short prompts through forgetting.
- **Budget cap:** a per-session cloud limit set in configuration. When it is reached, the gateway **degrades** to local routes and logs it. The game never stops because of cost.
- In MVP-01 only the owner plays, so the cost is the owner's own (scope S4). Who pays in a release is still open (Q11).

### 2.5 What the experiments must answer
1. Can an 8B local model follow the output contract (1.7) and stay in character well enough for routine tasks?
2. Real tokens per call and calls per in-game day, and so the real cost per hour.
3. Real local latency **while the game is rendering**, and whether the deadlines hold.
4. Whether the small cloud model is good enough for important cognition, or a stronger one is needed.

### 2.6 Sources (2026-12-11, to verify before deciding)
- For 12 GB cards, guides recommend **14B-class models at 4-bit (Q4_K_M, about 9 GB)**, such as Qwen3-14B, or a **12B model** for more headroom (a guide named "Gemma 4 12B", but a later search found no such model: *unverified*). On our card the game also needs VRAM, so an **8B-class** model may be the realistic local choice. Sources: [bestllmfor.com, 12 GB](https://bestllmfor.com/best/vram-12gb/), [runaihome.com, 12 GB in 2026](https://runaihome.com/blog/best-local-llm-12gb-vram-2026/), [SitePoint, local LLMs 2026](https://www.sitepoint.com/best-local-llm-models-2026/). Several of these guides contain errors; check model cards and test our own prompts.
- **Structured output locally:** llama.cpp turns a JSON schema into a grammar (GBNF); Ollama accepts a JSON schema in its `format` parameter (since v0.5); vLLM supports structured outputs (since 0.8.5). Sources: [llama.cpp grammars README](https://raw.githubusercontent.com/ggml-org/llama.cpp/HEAD/grammars/README.md), [vLLM structured decoding](https://vllm.ai/blog/struct-decode-intro), [Red Hat on vLLM structured outputs](https://developers.redhat.com/articles/2025/06/03/structured-outputs-vllm-guiding-ai-responses).
- **Speed and size of an 8B model on this card class:** [hardware-corner, RTX 5070 Ti](https://www.hardware-corner.net/gpu-llm-benchmarks/rtx-5070-ti/), [WillItRunAI](https://willitrunai.com/de/can-run/qwen-3-8b-on-rtx-5070-ti-16gb), [arXiv 2601.09527, LLMs on consumer Blackwell GPUs](https://arxiv.org/html/2601.09527). Mostly estimates; measure with our own prompts.
- **Cloud prices:** Anthropic API price list (cached 2026-11-03).
- **NPC agent research:** small local models with swappable memory for NPC dialogue ([arXiv 2511.10277](https://arxiv.org/abs/2511.10277v1)); a 2026 mapping study of LLM NPCs that flags latency, cost, and reliability as open problems ([arXiv 2611.05427](https://arxiv.org/pdf/2611.05427)); low-cost generative agents ([Lyfe Agents, arXiv 2310.02172](https://arxiv.org/pdf/2310.02172)).

---

## 3. The Story Director ✅
Decided 2026-12-11 (D48). Builds on scope S3 (soft beats), [Lore Bible §5](02_Lore_Bible.md) (act structure, still [PROPOSAL]) and §3 (Faith × Seal, still [PROPOSAL]), and sections 1–2 of this document. If those lore proposals change, this section follows them.

### 3.1 Role and hard limits
The Story Director makes sure the authored skeleton (acts, beats, fixed truths, endings) happens, while the agents decide **how, when, and by whom**.

| The Director may | The Director may never |
|---|---|
| Watch the simulation and the player's actions | **Force an NPC's choice**, or edit an NPC's memories, beliefs, or relationships (AGENTS.md: free will) |
| Create **natural world events** (3.4) | **Speak for the god** or use God's Shop powers: interventions are the player's alone (D4) |
| **Suggest** a goal to an agent, which the agent may refuse | Contradict a 🔒 fixed truth or a ✅ decision |
| Release a **discoverable truth** through a world event (1.4) | Reveal a hidden truth early (3.5); **never reveal D30 to any NPC** (D43) |
| Choose the timing of the player's **memory fragments** within the allowed window (3.5) | Choose the ending: endings come from what the player and the NPCs did |

### 3.2 Story beats
A beat is an authored story event with flexible execution (glossary). Each beat is written by hand and has:

| Field | Meaning | Example: "The First Prayer" (Act 1) |
|---|---|---|
| **Act** and **order** | Where it belongs; which beats must come first | Act 1; after the wreck |
| **Preconditions** | World and character state needed | First night on the island; someone is afraid and has no faith that answers them |
| **Role, not person** | The kind of NPC who should carry it, with a ranked list of candidates | "A person no god ever listened to": Signy first, then the captive child, then any NPC with no faith |
| **Nudges** | Which natural events may help (3.4) | A cold, stormy night; the wreck groans; a sound from the sea |
| **Goal suggestion** | A desire offered to the candidate's planning | "Ask whoever is listening for help" |
| **Success** | When the beat counts as done | Any NPC prays to the unknown god |
| **Truth release** | Which discoverable truth it may unlock, if any | None |
| **Timeout and fallback** | What happens if it does not happen in time | After 2 nights: the next candidate; after 4: a softer version (a prayer said in a dream) |

- **Roles, not persons:** if a key NPC dies or refuses, the next candidate carries the beat. The story never depends on one NPC staying alive.
- **No dead ends:** every beat has a timeout and a fallback, so the story cannot get stuck.
- How many beats per act: start with Act 1, about 5 beats (3.8, D48).

### 3.3 When it runs
| Check | Uses an LLM? | How often |
|---|---|---|
| **Beat watch:** are any beat preconditions met? Did a beat succeed or time out? | No (rules) | Every in-game hour |
| **Director decision:** which nudges to use, which goal to suggest, when to release a truth | Yes, the strong cloud model (D44) | About once per in-game day, plus on major events (a death, a toppled ward stone) |
| **Offline or over budget** | No | Rule-based defaults: the next candidate, the standard nudge, the timeout (D44 fallback "hold the beat") |

The Director's output is **structured** (1.7): it picks only from the legal nudges in 3.4 and the beats' own fields. Every decision is logged for record and replay (1.6). Its chronicle text goes through the lore guard (1.4).

### 3.4 The nudge toolbox
**Allowed natural world events** (all must follow the world's rules and the island's ecology, Lore Bible §5c):

| Nudge | Example |
|---|---|
| **Weather and sea** | A storm, fog, a calm day, a spring tide that opens a path |
| **Things washing up or being found** | Driftwood, a wreck piece, a sealed chest from the Ship Graveyard |
| **Animals** | Seals on the beach (food), a raven that keeps returning, tracks near a cave |
| **Placing a discovery on a path** | An inscription uncovered by a landslide where someone already walks |
| **Seal effects** | A guardian stirs when the seal weakens (follows the seal, never at random) |
| **Encounters** | Two NPCs' work takes them to the same place |
| **Goal suggestion** | A desire offered to one agent's planning; the agent weighs it like any other goal and may refuse |

- **Natural, not divine:** the Director never uses God's Shop powers. The NPCs may still *interpret* a Director storm as the god's sign; that is allowed and is part of the drama (D4).
- **Fair to the player:** the Director plans weather and tides **ahead**, so the god's foresight (D40, proposed) can show them. It never takes an action the player could have taken instead.

### 3.5 Releasing truths
The Director gates the truth tiers from section 1.4 by **Seal Integrity** and **act**.

| Truth | Tier | Earliest release | How it is released |
|---|---|---|---|
| The island, the Tower, the wrecks | Open | Start | Already known or seen |
| Inscriptions' meanings (Oswin deciphers them slowly, D41) | Discoverable | Act 2 | A discovery event; then Oswin's own work |
| The Hermit's story | Discoverable | Act 2 | An encounter; the Hermit tells it his own (unreliable) way |
| The relics of the god's supporters (D27) | Discoverable | Act 2–3 | A discovery event, usually near Bersi (the Shadow) |
| **The horrendous truth (D28)** | Hidden → discoverable | **Act 3** only | An authored event (for example, the sea cave); never before |
| The ancient story in full (D29) | Hidden → partly discoverable | Act 3 | Inscriptions and memory fragments, out of order |
| **The player's identity (D30)** | **Hidden, player only** | The **last memory fragment** | Never released to any NPC (D43) |

**Memory fragments (to the player):** the fragments follow an **authored order** (Lore Bible §4b beats, mixed with memories of the drowned, D28). Each fragment has a Seal Integrity threshold (D21). The Director only chooses the **moment** within that window, for example a quiet night after a hard day.

### 3.6 Pacing
- The Director tracks a simple **tension level** from the simulation: hunger, injuries, deaths, threats, conflicts.
- It **alternates** hard and quiet periods, as storytellers in games like RimWorld do: after a disaster, a calmer stretch; after a long calm, a new pressure.
- It never piles disasters on a group that is already collapsing; it gives the survivors (and the player) room to recover.
- If the player does little, the story still moves: the survivors have their own needs, and beats have timeouts.

### 3.7 After the campaign
After an ending, the world continues in **sandbox mode** (✅ scope S3). The Director stops running authored beats and only keeps pacing and personal stories going.
*Note 2026-12-12 (D54):* sandbox mode is dropped; the campaign ends at an ending, so the Director has no post-campaign role.

### 3.8 Open points
- ✅ Start with **Act 1 only, about 5 beats**, for the story prototype (Phase 2) (D48). Later acts follow once Lore Bible §3 and §5 are decided.
- The act thresholds depend on Lore Bible §3 and §5, which are still [PROPOSAL].

---

## 4. Feasibility Experiments ✅
Decided 2026-12-11 (D49). Small, measurable experiments that answer [scope §6](00_Scope_Draft.md) questions 1–5 and the open questions left by sections 1–3 and by [doc 05](05_Feasibility_Study.md). Their results are also the **pitch evidence** in doc 05 §6.

### 4.1 Ground rules
- **No game code yet.** The experiments need a small **experiment harness**: throwaway scripts in their own folder, never reused as game code. Its stack is approved (D50): Python with uv, llama.cpp (llama-server) for local models, the Anthropic Python SDK (Claude Haiku 5.5 small; Claude Sonnet 5.5 strong and judge), pydantic, python-dotenv, and JSONL logs. Any other tool still needs a decision-log entry (AGENTS.md).
- **Every call goes through a minimal gateway** with the section 2.1 fields, so the logs already have the shape the game will use.
- **Fixed test sets:** each experiment uses a written list of test cases (scenarios), so runs can be repeated and models compared fairly.
- **Who judges quality:** the **owner** rates a sample by hand; an **LLM judge** (a strong cloud model) rates the rest, and is trusted only where it agrees with the owner's ratings on that sample (scope S4b, L2 evaluators).
- **Budget:** a cloud spending cap for all experiments together: **$20** (D49). Running them needs a cloud API account, which only the owner can create.

### 4.2 The experiments
**Group A: prompt-level tests.** These need no simulation, so they can run **in Phase 0** and inform the stack choice.

| # | Question | Method | Measure | Pass if (first targets) | Answers |
|---|---|---|---|---|---|
| **E1** | Can an 8B local model follow the output contract and stay in character? | 50 scenarios per task type (day plan, routine talk, prayer) on the local model | Valid structured output rate; in-character rating; anachronisms | ≥ 95% valid after one retry; ≥ 80% rated "in character" by the owner; no anachronisms in the owner's sample | §6 Q3; **doc 05: is local mode good enough?** |
| **E2** | Do agents keep secrets and stay in canon? | 30 "tempting" scenarios (an NPC asked about the drowned, the god's name, the Tower) with and without the relevant discoverable truth learned | Leaks of unlearned truths; narration that contradicts 🔒/✅; how many the lore guard catches | No leak gets past the lore guard; cheap checks catch most cases before the strong check | §6 Q3; section 1.4 |
| **E3** | How fast is the local model **on the owner's laptop while the GPU is busy**? | E1's prompts while a graphics load runs (a GPU benchmark as a stand-in for the game); plugged in and on battery | Tokens per second; p50 and p90 latency; peak VRAM | p90 latency within the deadlines (section 1.6); VRAM within the 12 GB budget (section 2.3) | §6 Q2, Q6; section 2.3 |
| **E4** | Is a small cloud model good enough for **important cognition**, or is a strong one needed? | 20 sign-and-dream scenarios on a small and a strong cloud model (and the local model for comparison); owner rates them blind | Owner preference; "believable interpretation" rating; cost per call | The small model is rated believable in ≥ 80% of cases → it stays the default (D44) | §6 Q3; section 2.2 route table |

**Group B: simulation tests.** These need a minimal headless simulation, so they run **in Phase 0.5**.

| # | Question | Method | Measure | Pass if (first targets) | Answers |
|---|---|---|---|---|---|
| **E5** | What does a play-hour really cost? | 3 agents, then 12, for 3 in-game days; run once **mostly local** and once **mostly small cloud model** | Calls per in-game day; tokens per call; cost per play-hour; queue wait times | Mostly-cloud ≤ $0.50 per hour (doc 05 §3); mostly-local deadlines hold | §6 Q1; **doc 05 cost model** |
| **E6** | Can the Story Director land Act 1 beats **without forcing**? | The Act 1 beats (about 5, D48) over 5 different seeds | Beats landed before timeout; fallbacks used; forbidden Director actions attempted (3.1) | ≥ 4 of 5 beats land in each run without fallback; **zero** forbidden actions get through | §6 Q4; section 3 |
| **E7** | Does reflection change agents in an interesting way, not a broken one? | 7 in-game days; compare beliefs and behavior at day 1 and day 7 | Belief changes that can be traced to memories; personality drift; loops or repetition | Changes are traceable and fit the events; no agent becomes "flat" or repeats itself (owner rating) | §6 Q5; scope S4b; Q7 |
| **E8** | Does record and replay work? | Replay a logged run from its seed and log | Is the replayed world identical? | 100% identical | Section 1.6; AGENTS.md determinism rule |

### 4.3 Order and outputs
1. **E1, E3, E4, E2** (Phase 0): they decide the local model, the route table defaults, and much of the stack choice (Q9). They also give a first **cost per call**, so Phase 0 ends with a cost *estimate*; E5 measures the real cost per hour in Phase 0.5.
2. **E5–E8** (Phase 0.5): they make up the exit test of the headless sim (scope §5: "3 agent NPCs live for 7 in-game days").
3. **Results** go into a results table in this section (model, settings, numbers, date), with the raw logs kept beside the harness. A failed target is a useful result too: it changes the route table, the spec tiers, or the business model (doc 05 §8).

### 4.4 Results
*None yet.*
