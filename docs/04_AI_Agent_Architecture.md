# AI Agent Architecture (v0.1)

> Companion to [00_Scope_Draft.md](00_Scope_Draft.md), sections S4 and S4b. Problem statement agreed 2026-12-11 (decision D42).
> **Status:** design level, **stack-agnostic** (no code, schemas, or class names until the stack question Q9 is decided).
> Written and reviewed **one section at a time**. Section 1 is decided; section 2 is drafted; sections 3–4 are placeholders.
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

## 2. LLM Gateway, Routing, and Budgets [PROPOSAL]
Drafted 2026-12-11 (D44, proposed; open question Q26). Builds on section 1 and the ✅ hybrid decision in scope S4. Numbers are **first estimates** for the feasibility experiments (section 4) to check, not promises.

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
- For 12 GB cards, guides recommend **14B-class models at 4-bit (Q4_K_M, about 9 GB)**, such as Qwen3-14B, or a **12B model** such as Gemma 4 12B for more headroom. On our card the game also needs VRAM, so an **8B-class** model may be the realistic local choice. Sources: [bestllmfor.com, 12 GB](https://bestllmfor.com/best/vram-12gb/), [runaihome.com, 12 GB in 2026](https://runaihome.com/blog/best-local-llm-12gb-vram-2026/), [SitePoint, local LLMs 2026](https://www.sitepoint.com/best-local-llm-models-2026/). Several of these guides contain errors; check model cards and test our own prompts.
- **Structured output locally:** llama.cpp turns a JSON schema into a grammar (GBNF); Ollama accepts a JSON schema in its `format` parameter (since v0.5); vLLM supports structured outputs (since 0.8.5). Sources: [llama.cpp grammars README](https://raw.githubusercontent.com/ggml-org/llama.cpp/HEAD/grammars/README.md), [vLLM structured decoding](https://vllm.ai/blog/struct-decode-intro), [Red Hat on vLLM structured outputs](https://developers.redhat.com/articles/2025/06/03/structured-outputs-vllm-guiding-ai-responses).
- **Speed and size of an 8B model on this card class:** [hardware-corner, RTX 5070 Ti](https://www.hardware-corner.net/gpu-llm-benchmarks/rtx-5070-ti/), [WillItRunAI](https://willitrunai.com/de/can-run/qwen-3-8b-on-rtx-5070-ti-16gb), [arXiv 2601.09527, LLMs on consumer Blackwell GPUs](https://arxiv.org/html/2601.09527). Mostly estimates; measure with our own prompts.
- **Cloud prices:** Anthropic API price list (cached 2026-11-03).
- **NPC agent research:** small local models with swappable memory for NPC dialogue ([arXiv 2511.10277](https://arxiv.org/abs/2511.10277v1)); a 2026 mapping study of LLM NPCs that flags latency, cost, and reliability as open problems ([arXiv 2611.05427](https://arxiv.org/pdf/2611.05427)); low-cost generative agents ([Lyfe Agents, arXiv 2310.02172](https://arxiv.org/pdf/2310.02172)).

---

## 3. The Story Director
*To be drafted.* Will cover: watching the simulation, story beats with preconditions (scope S3), nudges (events, goals, encounters) that never force a choice, the release of discoverable and hidden truths (1.4), and the memory fragments (Lore Bible D28, D30).

---

## 4. Feasibility Experiments
*To be drafted.* Small experiments that answer [scope §6](00_Scope_Draft.md) questions 1–5 (cost, latency, quality, story control, self-improvement) before the stack is chosen.
