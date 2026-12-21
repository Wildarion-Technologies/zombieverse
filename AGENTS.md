# AGENTS.md — ZOMBIEVERSE

This file gives AI assistants full context on the **ZOMBIEVERSE** project, its design principles, technical architecture, current phase, and rules of engagement. Read this entire file before planning, designing, or writing any code.

---

## 1. Project Identity

- **Working Title:** ZOMBIEVERSE *(check trademark & store-name availability before launch)*
- **Tagline:** *The Garden That Fights Back*
- **Genre:** First-person VR Action + Survival + Strategy + Ecosystem Simulation
- **Target Platform (Initial):** Meta Quest standalone *(later PC VR via Steam)*
- **Engine & Language:** Unity 6 (C#)
- **Distribution Targets (in order):**
  1. **Meta Horizon Store** (primary commercial storefront; subject to developer org verification & regional eligibility — resolve early)
  2. **SideQuest** (early testing, community discovery, sideloaded builds)
  3. **Steam** (later PC VR release with wishlists)
  4. **itch.io** (demos, experimental builds, early feedback)
- **Mindset:** Approach this as a **real commercial VR game**, not a small experiment. Focus on three core goals:
  1. **Distinctive gameplay** beyond ordinary zombie wave shooters.
  2. **Polished VR product** (smooth standalone performance, strong stylized visuals, comfort, replayability).
  3. **Sustainable downloads** (recognizable brand, community, gameplay videos, strong storefront presence).

---

## 2. Current Phase & Workflow Rules

**Current Phase:** `Phase 0 Locked → Ready for Phase 1 (Unity 6 Setup & Greybox Prototype)`

> **CRITICAL WORKFLOW RULE FOR AI AGENTS:** Follow the locked design docs in `01-design/` and decisions in `05-tracking/decisions.md`. Do **not** invent extra chapters, cloud backends, or paid assets during MVP — keep every milestone laser-focused on the 10-minute playable **Quest 2** slice.
>
> Order of execution:
> 1. **Phase 0 (Done / Locked Drafts):** `01-design/` + `05-tracking/decisions.md` + concept panels in `02-art-and-audio/references/`.
> 2. **Phase 1 (Next):** Initialize Unity 6 inside `03-game/` on **Windows PC** using `03-game/UNITY-SETUP-CHECKLIST.md`.
> 3. **Phase 2–3:** Build VR rig → Seed Blaster → 360° zombies → physical plants → `Frozen Lightning` & `Storm Bloom` hybrids → Adaptive AI → `The Root-Crusher` boss.
> 4. **Phase 4:** Optimize for locked `72 Hz` on Quest 2 → SideQuest & itch.io free community demo/release.

### General Agent Guidelines
- Keep **MVP first**: Build one great 10-minute VR experience before building 20 levels.
- Keep **core gameplay offline-first**: Local saves initially; no mandatory cloud backend, cloud AI, or internet connection for core play.
- Keep **adaptive AI lightweight and local**: Track simple gameplay telemetry (most-used weapon, attack direction, preferred plants, accuracy, repeated tactics) to adjust enemy behaviors — do **not** require cloud LLMs or paid AI APIs.
- Keep **asset licensing & originality clean**: **ZERO look-alike IP** (no PvZ smiling cartoon sunflowers, no brown-coat/flowerpot zombies, no rectangular grid yard). Every shipped 3D model, texture, animation, and audio clip must be original work (or clean non-branded CC0/commercial packs) logged in `02-art-and-audio/license-log.md`. Concept images in `02-art-and-audio/references/` are **internal reference only** — never shipped raw inside the game or store page.
- Do **not** invent unspecified user preferences (e.g., final headset model, exact pricing, final story endings, trademarked names). Flag open decisions clearly.

---

## 3. Confirmed Production Setup *(Locked 2026-12-21)*

| Decision | Confirmed Choice |
|---|---|
| Target Headset | **Meta Quest 2** (`72 Hz` standalone baseline) |
| Development Computers | **Windows PC (good GPU & storage)** primary Unity 6 / Quest Link + **Mac mini** (docs, Blender, marketing) |
| Team Structure | **Solo + AI Developer** |
| Budget Tier | **Free tools first (`$0` start)** — Unity Personal, Blender, Mixamo, Audacity, CC0/free assets |
| Primary Goal (Now) | **Free community game** (build players, feedback & Discord first; optional monetization later) |
| MVP Plants & Hybrids | **Option A:** `Sunflower` + `Ice Flower` + `Electric Vine` → **`Frozen Lightning`** + **`Storm Bloom`** |
| Guide Mascot & Tone | **`Flicker`** (tiny golden firefly-bud for Waves 1–2) · **Balanced Adventure** tone |
| Meta Horizon Eligibility | Earlier dashboard flagged regional availability issue — verify early; **SideQuest + itch.io** are primary immediate launchpads |

*Note: Full decision history lives in `05-tracking/decisions.md`. Meta requires developer organization verification before publishing to the Meta Horizon Store.*

---

## 4. The Five Unique Gameplay Systems

These five systems define ZOMBIEVERSE's identity:

| System | Core Responsibility |
|---|---|
| **Living Garden** | Plants grow, evolve, and interact with the arena and each other. |
| **Adaptive Zombies** | Enemies observe repeated player habits and adapt behaviors locally. |
| **Hybrid Plants** | Combine two base plant species to fuse new tactical abilities. |
| **360° Combat** | Threats surround the player from all directions in first-person VR. |
| **Dynamic World** | The garden visually and mechanically transforms based on player decisions. |

---

## 5. Game Flow, Modes & MVP Scope

### Locked Dream Loop (v3 — Proper Start-to-Exit Game)
`Bedroom_Hub` (Menu, Sleep pillow, Alarm clock Exit, Windowsill flower trophies) → **Day** (Plant & bloom empty house yard) → **Dusk** (Dream shifts electric purple, draw Seed Blaster) → **Night** (First-person PvZ VR defense: guard the **House Door**, shoot, plant, fuse, outsmart adaptive zombies, beat **The Root-Crusher**) → **Dawn Bloom** → **Wake Up in sunny Bedroom** (Score, flower trophy, Replay / Peaceful Garden / Exit).

### Full Vision Modes
1. **Dream Nights (Story Progression)** — Night 1 (Empty Yard, `MVP`), Night 2 (Glasshouse), Night 3 (Stormy Porch).
2. **Endless Survival** — Escalating infinite waves for high scores and mastery.
3. **Peaceful Garden Mode** — Sunny daytime dream with zero zombies — plant, bloom & experiment.
4. **Boss Challenge** — Set-piece encounters combining VR shooting, movement, and strategic plant fusion.

### First Playable Version (MVP) — Strict Scope
| Component | MVP Scope |
|---|---|
| Environments | 1 tiny `Bedroom_Hub` + 1 `GardenArena` (house porch + empty yard → blooms!) |
| Weapons | 1 primary physical VR gun (`Seed Blaster`) |
| Zombies | 3 types (`Normal`, `Runner`, `Plant Destroyer`) + adaptive modifier |
| Plants | 3 base types (`Sunflower`, `Ice Flower`, `Electric Vine`) |
| Hybrid Plants | 2 predefined combinations (`Frozen Lightning`, `Storm Bloom`) |
| Phases & Waves | Peaceful Day planting → Dusk → 5 Night waves ending with **The Root-Crusher** |
| Lose / Win / Exit | Player HP or **House Door HP** = 0 (`Nightmare` wake-up); Beat boss = `Dawn Bloom` wake-up + windowsill flower; clean `EXIT` |
| VR Interaction | Pillow sleep, controller shooting, physical seed planting, pat `Flicker` |
| Progression | Local offline save (score, flower trophy, unlocks) |

**MVP Success Criteria:**
- Starts and completes a full 5-wave session without crashing.
- Player can shoot enemies in any 360° direction.
- Plants can be physically placed, grow, and execute their abilities.
- Zombies attack both the player and defensive plants.
- Performance remains stable and comfortable on the target Quest headset.
- Controls are self-evident without constant text prompts.

---

## 6. Plants, Hybrids & Zombie Systems

### Initial Plant Roster (6 Species)
| Plant | Core Ability |
|---|---|
| **Sunflower** | Generates energy (planting/fusion resource) |
| **Ice Flower** | Slows zombies |
| **Electric Vine** | Chains electric damage across nearby zombies |
| **Fire Bloom** | Shoots fireballs |
| **Shield Root** | Creates protective physical/energy barriers |
| **Healing Mushroom** | Restores player health |

### Initial Hybrid Combinations (Predefined First, Expand Later)
- **Ice Flower + Electric Vine** = **Frozen Lightning**
- **Fire Bloom + Sunflower** = **Solar Flame**
- **Shield Root + Healing Mushroom** = **Regeneration Barrier**

### Zombie Archetypes
1. **Normal Zombie** — Approaches the player steadily.
2. **Runner** — Fast rusher applying time pressure.
3. **Sneaker** — Uses cover / hides behind objects before closing in.
4. **Plant Destroyer** — Prioritizes breaking the player's defensive plants.
5. **Adaptive Zombie** — Selects counter-behaviors based on player telemetry.
6. **Boss Zombie** — Giant multi-phase encounter requiring shooting, movement, and plant strategy.

### Local Adaptive AI Inputs
Track lightweight per-run/per-wave counters:
- Most-used weapon
- Most-used attack direction (360° sectors)
- Preferred defensive plants / hybrids
- Player accuracy
- Frequently repeated tactics

---

## 7. Brand & Art Direction

- **Visual Style:** Colorful, stylized 3D fantasy (distinctive identity + better performance on standalone Quest than photorealism).
- **Primary Color Palette:** Deep Green, Electric Purple, Orange.
- **Core Identity:** A unique Plant Guardian defending a living sanctuary against evolving garden zombies.
- **Asset Sourcing Tools:**
  - [Blender](https://www.blender.org/) — Create/edit 3D models
  - [Unity Asset Store](https://assetstore.unity.com/) — Environments, VFX, assets
  - [Mixamo](https://www.mixamo.com/) — Character animations
  - [Sketchfab](https://sketchfab.com/) — 3D models
  - [Fab](https://www.fab.com/) — 3D assets & environments

---

## 8. Technical Architecture

### Tech Stack
- **Unity 6** + **C#**
- **OpenXR** for cross-headset VR support
- **Meta XR SDK** for Quest-specific features
- **XR Interaction Toolkit** where appropriate
- **ScriptableObjects** for plant, zombie, hybrid recipe, wave, and weapon configs
- **Object Pooling** for projectiles, zombies, particles, and dropped resources
- **Local Save System** for progression (offline-first; cloud leaderboards/accounts only post-MVP)

### Project Root & Unity Project Structure
```text
zombieverse/
├── README.md                      # Project home & overview
├── AGENTS.md                      # AI context & rules
├── CONTRIBUTING.md                # Tagging, license & commit conventions
├── .gitignore                     # Unity 6, Blender, Quest builds, OS ignores
├── .github/ISSUE_TEMPLATE/        # Bug, design idea & milestone task templates
├── 01-design/                     # Story, storyboard, gameplay, plants/zombies, arena/UI
├── 02-art-and-audio/              # Art direction refs, Blender source files, license log
├── 03-game/                       # Unity 6 project (created after Phase 0 design lock)
│   ├── Assets/
│   │   ├── Art/
│   │   │   ├── Characters/
│   │   │   ├── Zombies/
│   │   │   ├── Plants/
│   │   │   ├── Weapons/
│   │   │   └── Environment/
│   │   ├── Animations/
│   │   ├── Audio/
│   │   ├── Materials/
│   │   ├── Prefabs/
│   │   ├── Scenes/
│   │   │   ├── MainMenu
│   │   │   ├── Tutorial
│   │   │   ├── GardenArena
│   │   │   └── BossArena
│   │   ├── Scripts/
│   │   │   ├── Player/
│   │   │   ├── Weapons/
│   │   │   ├── Zombies/
│   │   │   ├── Plants/
│   │   │   ├── AI/
│   │   │   ├── Waves/
│   │   │   ├── Progression/
│   │   │   └── UI/
│   │   ├── UI/
│   │   └── Settings/
│   └── ProjectSettings/
├── 04-marketing/                  # Brand identity, video content ideas, store checklists
└── 05-tracking/                   # 24-week roadmap, decisions log, playtest notes
```

### Core C# Systems Map
| Script | Responsibility |
|---|---|
| `VRPlayerController` | Player rig and headset tracking |
| `VRWeaponController` | Shooting, trigger input, haptics, recoil |
| `ProjectileController` | Pooled projectile movement and hit detection |
| `ZombieAIController` | Individual enemy state machine and behaviors |
| `ZombieAdaptationManager` | Tracks player habits and picks counter-behaviors |
| `ZombieSpawner` | 360° directional spawning around the garden |
| `PlantPlacementController` | Physical seed grabbing and planting in VR |
| `PlantGrowthController` | Growth stages, visuals, and active abilities |
| `PlantFusionManager` | Detects pairs and executes hybrid plant recipes |
| `WaveDirector` | Wave pacing, composition, and escalation |
| `BossController` | Multi-phase boss mechanics and weak points |
| `GardenEvolutionManager` | Visual/mechanical world changes over time |
| `SaveManager` | Local offline progression and settings storage |

---

## 9. Roadmap & Milestones

### 24-Week Target Schedule *(solo primary dev + licensed assets)*
- **Weeks 1–2:** Pre-production (GDD, story, storyboard, competitor research, concept art, architecture)
- **Weeks 3–4:** VR foundation (Unity 6, OpenXR, headset/controller tracking, basic garden)
- **Weeks 5–6:** Shooting system (gun, trigger, raycast/projectiles, hit detection, VFX)
- **Weeks 7–9:** Zombie system (models, animations, health, AI, 360° spawning)
- **Weeks 10–12:** Plant system (seed planting, growth, attacks, energy collection)
- **Weeks 13–15:** Evolution system (hybrid plants, adaptive zombie behaviors, upgrades)
- **Weeks 16–18:** Complete gameplay (waves, boss fight, levels, score, progression)
- **Weeks 19–20:** Visual polish (spatial audio, VFX, environment, diegetic UI/menus, tutorials)
- **Weeks 21–22:** Testing (performance, thermals, comfort, bugs, 20–50 external testers)
- **Weeks 23–24:** Launch prep (trailer, store page, screenshots, submission, marketing)

### 17 Production Milestones
1. [ ] Finalize game concept and original mechanics
2. [ ] Research competitors and name availability
3. [ ] Confirm headset and development computer
4. [ ] Set up Unity 6 project
5. [ ] Configure OpenXR and Meta Quest
6. [ ] Build VR player and controller tracking
7. [ ] Create first shooting prototype
8. [ ] Create first zombie and 360° spawner
9. [ ] Implement plant planting and growth
10. [ ] Build adaptive enemy behavior
11. [ ] Implement plant hybrid system
12. [ ] Create first complete survival level (MVP)
13. [ ] Optimize and test on headset
14. [ ] Recruit beta testers (20–50 target)
15. [ ] Prepare trailer, website, and store assets
16. [ ] Submit and launch
17. [ ] Continue updates and community growth

---

## 10. Quality, Testing & Compliance Checklist

Before any public release, verify:
- Controller tracking & head tracking
- Shooting accuracy, feel, and haptic feedback
- 360° zombie spawning and navigation (no stuck/clipping enemies)
- Seed planting placement & plant fusion clarity
- Save/load persistence and crash recovery
- Spatial audio cues (essential for attacks from behind)
- Performance, frame rate stability, and headset thermals
- Comfort and motion sickness prevention
- Multi-headset compatibility & app suspend/resume
- Memory usage and zero-crash stability
- Meta Virtual Reality Check (VRC), content, and privacy compliance

Official references:
- [Meta Quest Quick Start](https://developers.meta.com/vr/essentials/quick-start/)
- [Meta VR Publishing Requirements](https://developers.meta.com/vr/resources/publish-quest-req/)
- [Meta App Testing & Review Lifecycle](https://developers.meta.com/vr/resources/publish-app-review/)
- [Meta Game Launch Checklist](https://developers.meta.com/vr/resources/launch-your-app/)
- [Meta Publishing Instructions](https://developers.meta.com/vr/resources/publish-submit/)
- [SideQuest](https://sidequestvr.com/)
- [Steam Wishlist Documentation](https://partner.steamgames.com/doc/marketing/wishlist?language=english)
- [itch.io](https://itch.io/)

---

## 11. Marketing & Monetization Strategy

- **Funnel:** Short-form gameplay clips → Landing page & 30s trailer → Demo/Beta + Discord → Store page/Wishlist → Downloads & retention.
- **Channels:** YouTube Shorts, Instagram Reels, TikTok (where available), Reddit, Discord.
- **Content Cadence:** 3–5 short videos/week (authentic devlogs, 360° scares, plant fusion reveals, adaptive AI moments, boss fights, funny bugs).
- **Planning Targets (non-guaranteed):** 1,000 social followers → 20–50 beta testers → 100–300 demo players → 500–1,000 launch downloads → 5,000 milestone → 10,000+ long-term.
- **Key Metrics:** Store visits, conversion rate, downloads, DAU, avg playtime, level completion, D1/D7 retention, crash rate, reviews. *(If players quit after 5 minutes, fix gameplay before spending on marketing.)*
- **Monetization:** Free demo + Paid full game *(illustrative example: $9.99)* + optional cosmetic upgrades, expansion packs, and seasonal events. **No aggressive ads, no pay-to-win, no fake downloads/reviews.**
