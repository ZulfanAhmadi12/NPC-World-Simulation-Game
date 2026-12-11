# Feasibility Study: Playing and Funding the Game (v0.1)

> Companion to [00_Scope_Draft.md](00_Scope_Draft.md) §6 (feasibility questions) and S9 (platform and business), and to [04_AI_Agent_Architecture.md](04_AI_Agent_Architecture.md) §2 (gateway and budgets). Problem statement agreed 2026-12-11 (decision D46).
> **Status:** recommendations **accepted by the owner 2026-12-11 (D47 ✅)**: delivery model D, the spec tiers, and funding by stage. All numbers stay **estimates** until the experiments (doc 04 §4) measure them. MVP-01 stays the owner's personal play (✅ D10); this document plans the **release path**.
> Research dated 2026-12-11. Prices, store rules, and programs change; re-check before deciding or pitching.
> Written to be **reusable for a pitch** later (investors, publishers, grant programs).

**Problem statement.** The design assumes one player: the owner, on a 12 GB laptop GPU (D45). Nothing yet explains how a paying player would run the game: where the AI runs, what it costs per player-hour and who pays, what PC is needed, whether it works offline, and what stores require for games that generate AI content during play. There is also no evidence an investor could check. This document answers scope §6 from the **end player's side** and maps the **funding paths** that fit each stage.

---

## 1. Summary ✅
- **The game is feasible to deliver**, but **not with unlimited cloud AI inside a one-time price.** A rough cloud cost is about **$0.50 per player-hour** (section 3), so a 50-hour player would cost about $25 in AI alone.
- **Recommended model: "local first, cloud optional".** The game ships with **local mode** (the AI runs on the player's own GPU, free to run, works offline) and offers an optional **cloud mode** for better quality and for weaker PCs, paid by subscription or credit packs. This matches the architecture we already designed: the route table and the offline fallback (doc 04 §2.2).
- **The biggest unknown is local quality:** can a small model on a player's GPU make the island feel alive? The feasibility experiments (doc 04 §4) must answer that first, because the whole business model depends on it.
- **Funding:** at the current stage (documents only), the realistic sources are **your own time and money, AI/cloud credit programs, and small grants**. Publishers and investors almost always need a **playable demo** and measured data. Section 6 maps what each stage needs.

---

## 2. How a Player Runs the AI ✅

| Option | How it works | Cost to us | What the player needs | Strengths | Weaknesses |
|---|---|---|---|---|---|
| **A. Local only** | The AI runs on the player's GPU | None per player | A GPU with about **12 GB VRAM** or more for an 8B model next to the game (doc 04 §2.3) | No running cost; works offline; private | Excludes players with 8 GB cards; lower quality; heavy on laptops |
| **B. Cloud only (we pay)** | Our servers call a cloud LLM | About **$0.50 per player-hour**, forever | Internet | Best quality; runs on weak PCs | Cost grows with every hour played; needs internet; the game dies if we stop paying |
| **C. Bring your own key** | The player enters their own API key | None | An API account and technical skill | No cost to us | Most players won't do it; support problems |
| **D. Local first, cloud optional** *(recommended)* | Local mode is the base; cloud mode is a paid extra | Only for players who pay for cloud | 12 GB GPU **or** a cloud subscription | Fair: heavy players pay for heavy use; offline still works | Two modes to test and balance |

**Recommendation: D**, because:
- It is the only option where **our cost cannot run away**: cloud use is always paid for by the player who uses it.
- It reuses what doc 04 already designs: the route table switches between local and cloud by configuration, and offline mode is already the local fallback.
- It reaches the most players: those with strong GPUs play free of running costs; those without can use cloud mode.

**Variant to consider:** a few **included cloud hours** with the purchase (for example, the first 5–10 hours), so every new player sees the best quality first.

---

## 3. Cost per Player ✅
Based on doc 04 §2.4 (12 agents, about 150 LLM calls per in-game day, 3 in-game days per hour). **Estimates; the experiments measure the real numbers.**

| Part | Model class | Rough cost per player-hour |
|---|---|---|
| Agents: plans, important moments, reflection, lore checks, chronicle | Small cloud model (e.g., Claude Haiku 5.5) | about $0.16 |
| Story Director (about 10 decisions per in-game day) | Strong cloud model (e.g., Claude Sonnet 5.5) | about $0.33 |
| **Cloud mode total** | | **about $0.50** |
| **Local mode** | Player's GPU | **$0 to us** |

| Hours a player plays | Cloud cost to us (cloud mode) |
|---|---|
| 10 hours | about $5 |
| 50 hours | about $25 |
| 100 hours | about $50 |

- **Not included yet:** thinking tokens, retries, and server costs. **Savings not included yet:** prompt caching and batching (doc 04 §2.4), which can cut this a lot.
- **Business meaning:** a one-time price of about $20–30 cannot cover open-ended cloud play. Cloud mode must be paid separately, or capped.

---

## 4. Player Hardware ✅
- **Local mode needs about 12 GB VRAM** (an 8B model at 4-bit plus the game, doc 04 §2.3). Smaller models (about 2–4B) could fit 8 GB cards at lower quality; shipped examples use models this small (a 2B model in PUBG Ally; a 4B model in NVIDIA's first on-device demo).
- **Many players don't have that.** The Steam hardware survey swings month to month: in mid-2026, 16 GB cards were the most common (about 26%), and about half of players had more than 8 GB; one report for November 2026 puts 8 GB back on top at about 35%. **Verify on Valve's survey page before pitching.**
- **Meaning:** local-only would exclude a large share of players, so **cloud mode matters for reach**, not only for quality.
- The game's own graphics share the same GPU. Shipped examples report that the game already uses most of the VRAM, so the AI gets what is left. This is why the art style must stay light (scope S6, doc 04 §2.3).

**Proposed spec tiers (to confirm by measurement):**

| Tier | GPU | Mode |
|---|---|---|
| Recommended | 12 GB VRAM or more | Local mode, full quality |
| Minimum (local) | 8 GB VRAM | Local mode with a smaller model, or cloud mode |
| Any PC that runs the game | Any | Cloud mode only |

---

## 5. Store Rules, Safety, and Privacy ✅
**Steam (rules updated January 2026):**
- Developers must **disclose AI-generated content that players see**, in two kinds: *pre-generated* (made before release) and **live-generated** (made while playing). This game is live-generated.
- For live-generated content, developers must describe their **guardrails**: how they stop the AI from generating illegal content.
- Players can **report** illegal content from live-generated games through Steam.
- One secondary source says live-generated adult sexual content is banned outright; not relevant to this game, but verify in Valve's own documentation.

**What we already have that counts as guardrails:**
- The **lore guard** (doc 04 §1.4) and the **output contract** with a fixed action vocabulary (doc 04 §1.7): NPCs can only choose real actions, and story-relevant text is checked.
- The **record-and-replay log** (doc 04 §1.6): a reported output can be found and checked.

**Still to add (later, not MVP-01):** a content filter for harmful text (violence is part of a grim Viking setting, so the filter must allow the tone, D2, but stop real-world harm), an in-game report button, and an age rating decision.

**Privacy:** in cloud mode, the game sends **game state only** (NPC memories, events), never the player's personal data. Players must be told that cloud mode sends data to an AI provider.

---

## 6. Funding Paths by Stage ✅
Your goals of finding investors and building proper AI infrastructure fit into stages. Each stage unlocks the next by producing evidence.

| Stage | What exists | Realistic funding | Evidence that unlocks the next stage |
|---|---|---|---|
| **Now: Phase 0** | Documents | **Self-funding**; **AI and cloud credit programs**; small grants | Doc 04 + this doc |
| **Phase 0.5: headless sim** | 3 agents living 7 in-game days, with logs | Credit programs (stronger application); small grants | **Measured cost per player-hour**, latency, a readable chronicle |
| **Phase 1–2: prototypes** | A watchable island with the Story Director | Grants and game funds (country-specific); possibly crowdfunding | A recorded demo video; play-test feedback; wishlists |
| **Phase 3: vertical slice** | A polished hour of play | **Publishers, game funds, investors** | A playable demo, a pitch deck, the cost model, a production plan |

**AI and cloud credit programs (non-dilutive: you keep ownership).** Terms differ between sources and change often; check each official page.

| Program | What it offers (reported) | Notes |
|---|---|---|
| NVIDIA Inception | Free, no equity; partner cloud credits, hardware discounts, training | Open to startups at any stage |
| AWS Activate | Founders tier: about $1,000–5,000 credits for self-funded startups; more with a VC or accelerator | Credits work for Amazon Bedrock (hosted models) |
| Google for Startups Cloud (AI) | Up to about $350,000 Cloud credits | Reported to exclude third-party models |
| Microsoft for Startups | Up to about $150,000 credits (one source) | |
| Anthropic startup programs | API credits; reports conflict on whether the main program is open (Dec 2026); larger credits through partner VCs | Credits work only on the Claude API directly |

Most programs ask for a **registered company** and a **product description**; some need a VC or accelerator referral for the larger amounts. Grants and game funds are often **country-specific** (for example, the UK Games Fund).

**What investors and publishers will ask (and where our answer comes from):**

| Question | Our answer comes from |
|---|---|
| What makes it different? | Scope USPs; prayers are quests; the hidden truths (lore bible) |
| Can the AI work, and what does it cost per player? | Feasibility experiments (doc 04 §4) → section 3 of this doc |
| Can a solo developer finish it? | Phase plan (scope §5), the art pipeline (doc 01), the workflow |
| Who will buy it? | Comparable games (section 7), wishlists, demo feedback |

---

## 7. Comparable Games and Lessons ✅
| Game | What it does | Lesson for us |
|---|---|---|
| **Hex Judge** (2026) | Witch-trial interrogation powered by a **packaged local LLM**; $5.99 | A small, focused game can ship local AI today |
| **Where Winds Meet** | Major wuxia RPG with AI chatbot NPCs; the chatbots divided players | Be upfront about AI; keep it serving the game, not a gimmick |
| **AI Roguelite** | Older AI RPG; very positive reviews | An audience exists for AI-driven play |
| **Life of an NPC** | AI NPC life sim; mixed reviews | Unpredictable NPCs frustrate players; structure matters (our action vocabulary and Story Director) |
| **Mars Directive** (2026) | Free game with LLM-driven characters | Free demos are a common way to show AI games |
| AI RPG platforms | Charge by **credits per turn** or a **flat subscription** | Players already accept paying for cloud AI separately |

No source gave sales numbers for this category. Shipped on-device examples (PUBG Ally with a 2B model; NVIDIA ACE now supporting Qwen3-8B on-device) show the industry moving toward local AI in games.

---

## 8. Risks ✅
| Risk | Effect | How we reduce it |
|---|---|---|
| Local models are too weak to make NPCs feel alive | Local mode disappoints; business model D fails | Test first (doc 04 §4); fall back to cloud-heavy with credits |
| Cloud prices change | Cloud mode cost changes | The route table switches models by configuration |
| Players dislike "AI games" | Lower sales | Present AI as the core mechanic (prayers are quests), not a feature; be upfront |
| Store rules tighten | Release delays | Guardrails and logs designed in from the start |
| Solo scope | Never finished | MVP scope is the island only (scope §4); phases with exit criteria |

---

## 9. Open Decisions
- ✅ Delivery model: **D, local first, cloud optional** (D47). Still open: the exact price, and cloud mode as subscription vs. credits (Q11).
- **[DECIDE]** Your country and whether you have or plan a registered company. This decides which grants, funds, and credit programs you can apply to (Q30). Your answer can stay out of the docs.

---

## 10. Sources (2026-12-11)
**Store rules:** [PC Gamer, Steam AI disclosure update](https://www.pcgamer.com/software/ai/steam-updates-ai-disclosure-form-to-specify-that-its-focused-on-ai-generated-content-that-is-consumed-by-players-not-efficiency-tools-used-behind-the-scenes/) · [VGC, Valve rewrote the AI disclosure rules](https://www.videogameschronicle.com/news/valve-has-significantly-rewritten-steams-rules-for-how-developers-much-disclose-ai-use) · [GamingOnLinux](https://gamingonlinux.com/2026/01/valve-tweak-steam-ai-disclosure-form-for-developers-to-clarify-its-for-content-consumed-by-players) · [Notebookcheck](https://www.notebookcheck.net/Steam-updates-AI-disclosure-form-requiring-developers-to-report-visible-and-in-game-AI-but-not-background-tools.1206103.0.html)

**Player hardware:** [PCGamesN, Steam survey July 2026](https://www.pcgamesn.com/steam/hardware-survey-july-2026-gpus) · [Tom's Hardware, 16 GB most popular](https://www.tomshardware.com/pc-components/16gb-gpus-and-8-core-cpus-officially-become-the-most-popular-configs-on-steam-latest-hardware-survey-shows-modern-gamings-growing-hunger-for-more-resources) · [PCGuide, August 2026](https://www.pcguide.com/news/16gb-vram-continues-to-grow-in-latest-steam-survey-widening-the-gap-to-12gb-and-8gb-graphics-card-owners/) · [Wccftech, 8 GB and 12 GB jump](https://wccftech.com/steam-records-a-big-jump-in-8-gb-and-12-gb-gpu-share/) · [PC Gamer, survey VRAM reporting fix](https://www.pcgamer.com/hardware/valve-owns-up-to-inaccurate-steam-hardware-survey-findings-saying-vram-on-some-graphics-cards-was-not-reported-correctly)

**On-device AI in games:** [NVIDIA, first on-device SLM](https://blogs.nvidia.com/blog/ai-decoded-gamescom-ace-nemotron-instruct) · [NVIDIA ACE adds Qwen3 SLM](https://developer.nvidia.com/blog/nvidia-ace-adds-open-source-qwen3-slm-for-on-device-deployment-in-pc-games) · [AWS, SLM AI companions (PUBG Ally)](https://aws.amazon.com/blogs/gametech/revolutionizing-games-with-small-language-model-ai-companions) · [Arm, LLM on mobile CPU](https://developer.arm.com/community/arm-community-blogs/b/mobile-graphics-and-gaming-blog/posts/space-bartender-using-llms-in-unreal-nne-on-mobile-cpu) · [Qualcomm, Snapdragon Game AI SDK](https://www.qualcomm.com/developer/blog/2026/03/snapdragon-game-ai-sdk-launch-on-device-ai-in-gaming) · [Inworld, edge and on-device AI](https://inworld.ai/blog/transforming-gaming-experiences-with-edge-and-on-device-ai)

**Comparable games and pricing:** [Game Developer, Hex Judge](https://www.gamedeveloper.com/press-release/hex-judge-a-witch-trial-interrogation-game-powered-by-a-local-llm-launches-july-16-on-steam) · [PCGamesN, Where Winds Meet reception](https://www.pcgamesn.com/where-winds-meet/reception-ai-chatbots) · [Steam, AI Roguelite](https://store.steampowered.com/app/1889620) · [Arcanum, what an AI RPG costs](https://arcanumrpgs.com/blog/ai-rpg-cost/)

**Funding:** [fin.ai, AI credits for startups 2026](https://fin.ai/learn/ai-credits-for-startups) · [aibusiness.vc, AI startup credits 2026](https://aibusiness.vc/startups/ai-startup-credits-aws-google-microsoft-openai-anthropic-2026) · [Google for Startups, AI](https://cloud.google.com/startup/ai?hl=en) · [AWS Activate](https://aws.amazon.com/cloudstart/) · [Fungies, indie game funding 2026](https://fungies.io/indie-game-funding/) · [GamineAI, funding landscape 2026](https://gamineai.com/blog/2026-indie-game-funding-landscape-grants-publishers-crowdfunding) · [FirstLook, game funds](https://firstlook.gg/blog/9-game-funds-investing-in-indie-games) · [GamesBeat, alternative financing](https://gamesbeat.com/beyond-venture-capital-alternative-financing-for-game-developers-gamesbeat-next-2026/)

**Cloud prices:** Anthropic API price list (cached 2026-11-03), via doc 04 §2.4.
