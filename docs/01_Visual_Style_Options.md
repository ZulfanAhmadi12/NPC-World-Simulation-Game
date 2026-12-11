# Visual Style Options (v0.1)

> Companion to [00_Scope_Draft.md](00_Scope_Draft.md), section S6.
> Look up each reference game's trailer or screenshots. Write down which ones you *feel* drawn to, because that reaction matters more than the scores.

**Scoring constraints:** solo developer · can't draw · 12 GB VRAM shared with a local LLM · god's-eye camera · Viking Age setting.
Score: ★ = poor fit, ★★★ = great fit.

---

## A. World / Environment Styles

### 2D styles
| # | Style | Reference games | Solo, no art skill | VRAM-light | God-view fit | Notes |
|---|---|---|---|---|---|---|
| A1 | **Text / ASCII / UI-first** | Dwarf Fortress (classic), Caves of Qud | ★★★ | ★★★ | ★★ | Not a final style, but the ideal **MVP-01 debug view** |
| A2 | **Micro pixel (tiny sprites)** | WorldBox, Songs of Syx, Dwarf Fortress (Steam) | ★★★ | ★★★ | ★★★ | WorldBox is a pixel god sim, the closest genre match. Hundreds of NPCs readable on screen |
| A3 | **Top-down pixel art (16–32 px)** | Stardew Valley, Eastward, Sun Haven | ★★★ (asset packs) | ★★★ | ★★ | Cozy and charming. Huge asset ecosystem. Can feel too cute for a grim tone |
| A4 | **Top-down simple illustrated** | RimWorld, Prison Architect | ★★★ | ★★★ | ★★★ | Very cheap art (characters are simple heads and bodies). The colony-sim standard |
| A5 | **Side-view pixel** | Kingdom Two Crowns (Norse Lands DLC), Terraria | ★★ | ★★★ | ★ | Beautiful Viking mood, but a side view fights the god's-eye camera |
| A6 | **Isometric 2D (pre-rendered or pixel)** | Age of Empires II, Stronghold Crusader, Caesar III, Project Zomboid | ★★ | ★★★ | ★★★ | Classic medieval-sim look. Characters need 4–8 directional sprites, so art cost is higher |
| A7 | **Hand-drawn 2D illustrated** | The Banner Saga (Viking!), Darkest Dungeon, Don't Starve, Reus (2D god game) | ★ | ★★★ | ★★ | Gorgeous and *very* on-theme (Banner Saga), but needs a real illustrator |
| A8 | **HD-2D (pixel sprites in a 3D world)** | Octopath Traveler, Triangle Strategy, Ragnarok Online (older take) | ★★ | ★★ | ★★ | JRPG feel with tilt-shift, depth of field, and lighting. Tricky to make look right |

### 3D styles
| # | Style | Reference games | Solo, no art skill | VRAM-light | God-view fit | Notes |
|---|---|---|---|---|---|---|
| B1 | **Low-poly flat-shaded** | Bad North (Viking!), Kingdoms and Castles, Townsmen | ★★★ (free/cheap packs) | ★★★ | ★★★ | Clean and readable. Many CC0 assets. Bad North shows it can feel grim |
| B2 | **Low-poly + modern lighting** | Valheim (Viking!), Sable (cel-variant) | ★★ | ★★ | ★★ | Low-poly models with fog, volumetric light, and post-processing make a moody, atmospheric look |
| B3 | **Stylized 3D (hand-painted textures)** | Northgard (Viking!), Against the Storm, Warcraft III | ★★ | ★★ | ★★★ | **Closest existing match** to "Viking god-view colony game." Asset packs exist |
| B4 | **Voxel / blocky** | Going Medieval, Teardown, Minecraft | ★★★ | ★★ | ★★ | Easy to make yourself (MagicaVoxel). Buildable terrain. Can look generic |
| B5 | **Diorama / miniature (tilt-shift)** | Tiny Glade, Townscaper, Godus, Black & White | ★★ | ★★ | ★★★ | Feels like a god looking at a living toy world. Very fitting for the "god" fantasy |
| B6 | **Toon / cel-shaded** | Dragon Quest XI, Ni no Kuni, Sea of Thieves, Zelda: Breath of the Wild | ★ | ★★ | ★★ | Expressive JRPG and anime look. Character models need custom work |
| B7 | **Realistic 3D** | Manor Lords, Assassin's Creed Valhalla (Viking England), Mount & Blade II: Bannerlord, Hellblade | ★ | ★ | ★★ | Matches the *Vikings* TV show look. Not feasible solo, and too heavy for shared VRAM |
| B8 | **Total War style (realistic mass-scale 3D + campaign map)** | Total War Saga: Thrones of Britannia (Viking Age Britain, 878 AD!), Total War: Attila, Medieval II | ★ | ★ | ★★★ | AAA (built by a team of hundreds). Thousands of animated soldiers would compete with the LLM for VRAM. **Borrowable parts:** (1) the *campaign map* look (painted terrain + miniature tokens) for the region/kingdom view, (2) a dramatic zoom from map to ground. |
| B9 | **Painted strategy map** | Crusader Kings III, Thrones of Britannia's campaign map, Old World | ★★ | ★★★ | ★★★ | A good **macro layer** on top of any village style. Parchment or painted map with figures. Works for the regional scale (Phase scale 2–3) |

### God-game genre references (camera and interaction ideas)
Black & White (1–2), Populous: The Beginning, From Dust, Godus, Reus, WorldBox, The Universim, Spore (creature stage).

---

## B. Character Styles
| # | Style | Proportions | Reference | Fit for grim Viking tone | Notes |
|---|---|---|---|---|---|
| C1 | **Tiny/minimal figures** | Barely visible people | WorldBox, Bad North, Songs of Syx | ★★ | Personality shows only through the UI and inspector. Cheapest |
| C2 | **Chibi (2–3 heads tall)** | Big head, small body | Ragnarok Online, Octopath, Dragon Quest (early), Kingdoms and Castles | ★★ | Readable from far away. Contrast with a dark story can be powerful (cute look, cruel world) |
| C3 | **JRPG / anime proportions** | 5–7 heads, expressive | Ni no Kuni, Tales of, Dragon Quest XI; Vinland Saga anime itself | ★★★ | Matches your *Vinland Saga* inspiration. Costly in 3D, but great for portraits |
| C4 | **Western cartoon** | Exaggerated shapes | Northgard, Fable, Warcraft III, Don't Starve | ★★ | Stylized and sturdy. Easy to read at god-view zoom |
| C5 | **Rotoscoped / classic animation** | Realistic, drawn | The Banner Saga | ★★★ | Beautiful but illustrator-only |
| C6 | **Semi-realistic** | Real proportions | Manor Lords, Bannerlord, Vikings (TV) | ★★★ | Out of reach solo |

**[PROPOSAL] Split the problem:** the world view uses small or simple characters (C1, C2, or C4). **Portraits** for main characters, dialogue, and the NPC inspector use C3 (Vinland Saga-like anime). The player sees the drama through the portraits, and the map only has to be readable.

---

## C. Asset Sources for a Non-Artist (to verify licenses before use)
| Style | Sources |
|---|---|
| Low-poly 3D | Kenney (CC0), Quaternius (CC0), KayKit, Synty "POLYGON" packs (paid; a Viking-themed pack exists) |
| Pixel | itch.io packs, Mana Seed (character generator), Kenney pixel packs |
| Voxel | MagicaVoxel (make your own; easy for programmers) |
| Portraits | Commission an artist, or AI-generated (fine for personal MVP-01. Before any public release, check licensing and Steam's AI-content disclosure rules) |
| Animation | Mixamo (free 3D humanoid animations) |

---

## C2. AI-Assisted Art Pipeline (for a non-artist)
| Need | Tools | Notes |
|---|---|---|
| Concept art, mood boards | ChatGPT (GPT image), Midjourney, Gemini image, FLUX | Fast exploration of styles before committing |
| Character portraits (consistent) | Local **Stable Diffusion XL / FLUX** in ComfyUI on the 5070 Ti + a **custom LoRA** trained on your approved designs; or reference-image features in cloud tools | Consistency across many portraits is the hard part, and a LoRA solves it |
| Pixel sprites and animations | PixelLab, Retro Diffusion, or AI drafts cleaned up in Aseprite | AI pixel art usually needs manual cleanup |
| 3D models | Image-to-3D: Meshy, Tripo, Rodin, Hunyuan3D (open source) → cleanup in Blender → rig with Mixamo | Good for props and buildings. Characters often need retopology |
| Procedural or code-generated art | **Claude** writing Blender Python scripts, shaders, SVG, and procedural generators (terrain, buildings, low-poly props) | Claude can't paint images, but it is strong at "art through code," which suits a programmer |
| In-game generated images *(idea)* | Illustrate dreams and visions, or the "holy book" chronicle, at runtime | Fits the theme. Use the cloud to avoid VRAM contention with the LLM |

**Caveats:** Style drift and inconsistency; messy 3D topology; fully AI-generated output may not be copyrightable (US); **Steam requires disclosure of AI-generated content**; check each tool's license terms; avoid prompting with living artists' or studios' names (e.g., "Vinland Saga style") for anything released publicly.

---

## D. Shortlist Recommendation
**[PROPOSAL] (2026-12-11, owner's taste: Manor Lords, Total War: Three Kingdoms, Total War: Shogun 2).** The new rank 1 is **Grounded atmospheric 3D**. The previous rank 1 moves to rank 2.

| Rank | Combination | Why |
|---|---|---|
| 1 | **Grounded atmospheric 3D:** realistic lighting, fog, and terrain (CC0 photoscanned textures) + simplified semi-realistic people seen from the god-view camera + painted portraits and a painted or carved Norse-style UI. Later: a **B9 painted campaign map** for the island overview | Closest to the owner's taste (Manor Lords × Total War). The feel comes mostly from lighting, terrain, and color grading, which are engine work and suit a programmer. At god-view height, people only need to read clearly, not be detailed. Manor Lords' published recommended GPU is about 6 GB VRAM class. **Risks:** more VRAM than options 2–3, and it pulls the engine choice toward Unreal (see open question Q8) |
| 2 | **B1/B3 low-poly stylized 3D + C4/C2 characters + C3 anime portraits** (Northgard × Bad North mood) | Strong Viking fit, god-view friendly, asset packs exist, light on VRAM |
| 3 | **A2/A3 pixel top-down + C2 chibi + C3 portraits** (WorldBox × Stardew) | Cheapest and most beginner-friendly. Many NPCs on screen. Lowest VRAM |
| 4 | **B5 diorama** on top of option 2 (tilt-shift and depth of field in post-processing) | Adds the "god looking at a toy world" feeling almost for free |

**[PROPOSAL] How to confirm rank 1:** a **look test** in the vertical slice phase: one small coastal scene with a few figures, fog, and sunset light, rendered **while the local LLM is running**. It answers two questions at once: does it look good, and does it fit in 12 GB VRAM? If it fails, fall back to rank 2.

**MVP-01:** A1 (text log + simple 2D debug map). Decide the art style during the vertical slice phase.
