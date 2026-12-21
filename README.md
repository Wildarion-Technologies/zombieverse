<div align="center">

# ZOMBIEVERSE

### *The Garden That Fights Back*

Original first-person VR **Action · Survival · Strategy · Ecosystem Simulation** built for **Meta Quest standalone** using **Unity 6 & C#**.

![Phase](https://img.shields.io/badge/Stage-Plan%20%26%20Architecture%20(v0.8.0--plan)-8A2BE2?style=flat-square)
![Target](https://img.shields.io/badge/Target-Meta%20Quest%202%20(72%20Hz)-F28C28?style=flat-square)
![Engine](https://img.shields.io/badge/Engine-Unity%206%20%7C%20C%23%20%7C%20OpenXR-1F6F3D?style=flat-square)
![Goal](https://img.shields.io/badge/Release-Free%20Community%20Game-2E8B57?style=flat-square)

[Story & World](01-design/story-and-world.md) · [Storyboard](01-design/storyboard.md) · [Gameplay & MVP](01-design/gameplay-and-mvp.md) · [Original IP](01-design/plants-zombies.md) · [Releases & Rollback](CHANGELOG.md) · [Pitch Plan](05-tracking/releases-and-pitch-plan.md)

> **PLANNING & ARCHITECTURE SNAPSHOT ONLY (`v0.8.0-plan`):** This repository currently contains the complete pre-production blueprint, story, visual prompt bible, and Unity 6 architecture — **not playable game code yet**. Development & production happen next. Browse or roll back to any earlier version on [GitHub Releases](https://github.com/kaushalboii/zombieverse/releases).

</div>

---

## About the Game

You go to sleep inside your **cozy bedroom** and wake up inside a vivid dream: standing on the front porch of a simple house facing an **empty dirt garden**.

First, you **plant seeds to make the yard grow and bloom**. Then dusk falls, the dream turns electric purple, and **first-person Plants vs. Zombies VR** begins:
- **Guard your House Door** across clear garden lanes (with side/back flanks as the dream adapts!)
- **Hunt zombies yourself** with your physical wooden-amber **Seed Blaster**
- Physically **grab and plant seeds** & **fuse two species** into powerful hybrids (*Frozen Lightning* & *Storm Bloom*)
- Defeat **The Root-Crusher boss** to trigger **Dawn Bloom** and wake up in morning light — *with a glowing flower waiting on your bedroom windowsill!*

```mermaid
flowchart LR
    A["Sleep in Bedroom\n(Menu · Exit)"] --> B["Day: Empty Garden\n(Plant & Bloom)"]
    B --> C["Dusk Shifts Purple\n(Draw Blaster)"]
    C --> D["Night: Guard House\n(PvZ VR · Boss)"]
    D --> E["Dawn Bloom!\n(Wake Up · Flower Trophy)"]
```

> **Status:** Working title (`ZOMBIEVERSE` — trademark & store-name check pending).  
> **Current Phase:** `Phase 0 Locked → Phase 1 Ready` — Setup locked for **Meta Quest 2 (`72 Hz`)**, **Windows PC (primary VR dev) + Mac mini**, **Solo + AI**, **Free Tools First**, **Free Community Game**.  
> **Next Step:** Follow [03-game/UNITY-SETUP-CHECKLIST.md](03-game/UNITY-SETUP-CHECKLIST.md) on your Windows PC to initialize Unity 6!

---

## The Five Core Systems

| System | What Makes It Unique |
|---|---|
| **Living Garden** | Plants physically sprout, grow, interact, and generate energy inside your arena. |
| **Adaptive Zombies** | Lightweight local telemetry tracks your weapon, direction, plants & accuracy so enemies counter repeated tactics — no cloud AI required. |
| **Hybrid Plants** | Combine two species side-by-side to unlock new abilities (*e.g., Ice Flower + Electric Vine → **Frozen Lightning***). |
| **360° Combat** | Threats attack from all four cardinal gates with directional spatial audio & color-coded lantern cues. |
| **Dynamic World** | Lighting, sky, ground veins, and the **Heartbloom Tree** shift dynamically between *Thriving*, *Contested*, and *Critical*. |

---

## Game Modes & MVP Scope

**Full Vision:** Story Mode (4 chapters) · Endless Survival · Garden Evolution · Boss Challenge

**First Playable Version (MVP — 10-Minute Vertical Slice):**

| Component | MVP Scope |
|---|---|
| Environment | 1 garden arena (*The Courtyard Sanctuary*) |
| Weapons | 1 primary VR gun (*Seed Blaster*) |
| Zombies | 3 types (*Normal, Runner, Plant Destroyer*) + adaptive modifier |
| Plants & Hybrids | 3 base plants + 2 predefined hybrid combinations |
| Waves & Boss | 5 waves ending with **The Root-Crusher** boss |
| Core Loop | Controller shooting + physical seed planting + local save |

Full rules & exit criteria: [01-design/gameplay-and-mvp.md](01-design/gameplay-and-mvp.md)

---

> **Originality Note (v5):** All shipped 3D models, textures, audio, and screenshots must be **100% original** (*Living Botanical Lanterns*, ceramic-mask *Blight-Husks*, twin-prong *Bloom-Caster*, curved sunken moon-garden — **zero PvZ look-alikes**). `05-empty-garden-bloom.jpg` is the **master style anchor**; the complete unified `00` → `10` prompt bible is ready in [original-art-prompts.md](02-art-and-audio/references/original-art-prompts.md) (awaiting image quota reset to render the remaining 10 sheets).

## Concept Art & Visual Direction *(Mood References — Internal Only)*

| Scene 0 · Cozy Bedroom Hub | Scene 1 · Empty Garden → Grow & Bloom |
|---|---|
| ![Bedroom Dream Hub](02-art-and-audio/references/00-bedroom-dream-hub.jpg) | ![Day Garden Bloom](02-art-and-audio/references/05-empty-garden-bloom.jpg) |
| **Scene 2 · House Courtyard & Blaster** | **Scene 5 · Frozen Lightning Fusion** |
| ![Courtyard Sanctuary](02-art-and-audio/references/01-courtyard-sanctuary.jpg) | ![Frozen Lightning Fusion](02-art-and-audio/references/02-frozen-lightning-fusion.jpg) |
| **Scene 6 · Adaptive Flank** | **Scene 8 · The Root-Crusher Boss** |
| ![Adaptive Flank](02-art-and-audio/references/03-adaptive-flank.jpg) | ![The Root-Crusher Boss](02-art-and-audio/references/04-root-crusher-boss.jpg) |
| **Scene 9A · Dawn Bloom Victory** | **Scene 9B · Morning Wake-Up Ending** |
| ![Dawn Bloom Victory](02-art-and-audio/references/06-dawn-bloom-victory.jpg) | ![Morning Wake-Up Ending](02-art-and-audio/references/07-morning-wakeup-ending.jpg) |

### Production Model Reference Sheets *(Blender / Unity 6)*
- **Plants & Hybrids (`Sunflower` · `Ice Flower` · `Electric Vine` · `Frozen Lightning` · `Storm Bloom`):** [08-plant-lineup-sheet.jpg](02-art-and-audio/references/08-plant-lineup-sheet.jpg)
- **Zombies (`Normal` · `Runner` · `Adaptive` · `Plant Destroyer`):** [09-zombie-lineup-sheet.jpg](02-art-and-audio/references/09-zombie-lineup-sheet.jpg)
- **Seed Blaster (Side · 3/4 · Rear 5-Bar Charge Gauge):** [10-seed-blaster-blueprint.jpg](02-art-and-audio/references/10-seed-blaster-blueprint.jpg)

| Color | Role in World |
|---|---|
| **Deep Green** | Healthy living garden, safe soil, player power |
| **Orange** | Energy orbs, Sunflowers, fire attacks, warm UI highlights, boss weak points |
| **Electric Purple** | The Rotfall blight, adaptive mutations, incoming gates, boss aura |

Consistent **stylized 3D fantasy** art direction for a memorable identity and smooth standalone Quest performance.

---

## Repository Structure

```text
zombieverse/
├── README.md                    # Project home & overview (you are here)
├── AGENTS.md                    # Context & workflow rules for AI assistants
├── CONTRIBUTING.md              # Organization, tagging & commit conventions
├── .gitignore                   # Unity 6, Blender, Quest builds, OS ignores
├── .github/ISSUE_TEMPLATE/      # Bug report, design idea & milestone templates
│
├── 01-design/                   # LAYER 1 & 2 — Story, storyboard & game rules
│   ├── story-and-world.md       # World lore, characters, tone, 4-chapter arc
│   ├── storyboard.md            # Scene-by-scene VR storyboard (0:00–10:00)
│   ├── gameplay-and-mvp.md      # Core loop, 5 pillars, MVP rules, adaptive AI
│   ├── plants-zombies.md        # Plant, hybrid, zombie & boss cards
│   └── arena-and-ui.md          # 360° map layout, diegetic HUD & VR comfort
│
├── 02-art-and-audio/            # Source art & commercial asset rights
│   ├── references/              # Color palette, art direction & moodboards
│   ├── blender-source/          # Editable .blend files (kept outside Unity)
│   └── license-log.md           # License proof log for every shipped asset
│
├── 03-game/                     # LAYER 3 — Unity 6 project (created after design lock)
│   └── README.md                # Planned Assets/ layout & C# scripts map
│
├── 04-marketing/                # LAYER 4 — Launch, community & store prep
│   ├── brand-identity.md        # Title checks, visual identity & brand assets
│   ├── content-ideas.md         # Growth funnel, video hooks & 6-month calendar
│   └── store-checklist.md       # Meta Horizon, SideQuest, Steam, itch.io & VRC
│
└── 05-tracking/                 # Planning & feedback
    ├── roadmap.md               # 24-week schedule & 17 milestone checkboxes
    ├── decisions.md             # Open [TBD] decisions & locked choices log
    └── playtest-notes.md        # Metrics tracker & tester feedback template
```

---

## Development Roadmap (24 Weeks)

```mermaid
flowchart LR
    P1["Weeks 1–2\nPre-Production"] --> P2["Weeks 3–6\nVR & Shooting"]
    P2 --> P3["Weeks 7–12\nZombies & Plants"]
    P3 --> P4["Weeks 13–18\nHybrids, AI & Boss"]
    P4 --> P5["Weeks 19–22\nPolish & Playtest"]
    P5 --> P6["Weeks 23–24\nLaunch Prep"]
```

Track all **17 milestones** in [05-tracking/roadmap.md](05-tracking/roadmap.md).

---

## Distribution Targets *(Free Community Release First)*

1. **SideQuest** — Primary immediate launchpad for free Quest 2 builds & community testers
2. **itch.io** — Free community demos, devlogs, patch notes & reviews
3. **Meta Horizon Store** — Official Quest storefront *(free listing once org verification & regional eligibility are resolved)*
4. **Steam (PC VR)** — Later PC VR port & wishlists *(straightforward from your Windows PC)*

See [04-marketing/store-checklist.md](04-marketing/store-checklist.md) for testing, VRC compliance, and monetization planning.

---

## How to Start Working on This Repo

1. **Review the locked setup & storyboard** in [05-tracking/decisions.md](05-tracking/decisions.md) and [01-design/storyboard.md](01-design/storyboard.md).
2. **Check title & Meta eligibility** ([brand-identity.md](04-marketing/brand-identity.md) & [store-checklist.md](04-marketing/store-checklist.md)).
3. **Initialize Unity 6 on your Windows PC** inside `03-game/` using [03-game/UNITY-SETUP-CHECKLIST.md](03-game/UNITY-SETUP-CHECKLIST.md).
4. **Sync between Mac mini & Windows PC** with `git pull` / `git push` (docs & Blender on Mac mini; VR builds & Quest Link tests on Windows).

### Working Rules
- **One source of truth:** Put each fact in one file and link to it instead of duplicating text.
- **Tag scope clearly:** Label every new feature idea as **`MVP`** or **`LATER`**.
- **Log every asset:** Record every third-party model, animation, font, and sound in [02-art-and-audio/license-log.md](02-art-and-audio/license-log.md).
- **AI assistants:** Read [AGENTS.md](AGENTS.md) before making changes.

---

## License

All project documentation and original assets are currently **All Rights Reserved** (commercial game in development). Third-party assets will be tracked individually in [02-art-and-audio/license-log.md](02-art-and-audio/license-log.md).
