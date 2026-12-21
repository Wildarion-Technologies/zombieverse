<div align="center">

# ZOMBIEVERSE

### *The Garden That Fights Back*

Original first-person VR **Action · Survival · Strategy · Ecosystem Simulation** built for **Meta Quest standalone** using **Unity 6 & C#**.

![Phase](https://img.shields.io/badge/Phase-0%20%E2%80%94%20Pre--Production-8A2BE2?style=flat-square)
![Engine](https://img.shields.io/badge/Engine-Unity%206%20%7C%20C%23-1F6F3D?style=flat-square)
![Platform](https://img.shields.io/badge/Platform-Meta%20Quest%20(OpenXR)-F28C28?style=flat-square)
![Mode](https://img.shields.io/badge/MVP-Offline--First%2010--Min%20Slice-2E8B57?style=flat-square)

[Story & World](01-design/story-and-world.md) · [Storyboard](01-design/storyboard.md) · [Gameplay & MVP](01-design/gameplay-and-mvp.md) · [Plants & Zombies](01-design/plants-zombies.md) · [Roadmap](05-tracking/roadmap.md) · [Decisions](05-tracking/decisions.md)

</div>

---

## About the Game

After a mysterious purple spore meteor called **The Rotfall** turns the world into dead gray soil, you are the **Last Plant Guardian** defending **The Core Garden**.

Instead of a standard wave shooter, you fight with **physical VR weapons and a living, evolving garden**:
- Shoot zombies from every **360° direction** with your **Seed Blaster**
- Physically **grab and plant seeds** with your hands
- **Fuse two plant species** into powerful hybrid defenses
- Outsmart **adaptive zombies** that learn from your repeated habits
- Watch the entire garden **transform visually** based on your decisions

> **Status:** Working title (`ZOMBIEVERSE` — trademark & store-name availability check pending).  
> **Current Phase:** `Phase 0 — Pre-Production & Design` (design is being locked before creating the Unity 6 project in `03-game/`).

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

## Visual Direction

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

## Distribution Targets

1. **Meta Horizon Store** — Primary commercial Quest storefront *(developer org verification & regional eligibility check pending)*
2. **SideQuest** — Early testing, community discovery & sideloaded builds
3. **Steam (PC VR)** — Later PC VR release & wishlists
4. **itch.io** — Demos, experimental builds & early feedback

See [04-marketing/store-checklist.md](04-marketing/store-checklist.md) for testing, VRC compliance, and monetization planning.

---

## How to Start Working on This Repo

1. **Review & answer open choices** in [05-tracking/decisions.md](05-tracking/decisions.md) (`headset`, `computer`, `team`, `budget`, `goal`, `MVP plants`).
2. **Review & refine the story** in [01-design/story-and-world.md](01-design/story-and-world.md) and [01-design/storyboard.md](01-design/storyboard.md).
3. **Lock the MVP** in [01-design/gameplay-and-mvp.md](01-design/gameplay-and-mvp.md).
4. **Initialize Unity 6** inside `03-game/` only after Steps 1–3 are confirmed.

### Working Rules
- **One source of truth:** Put each fact in one file and link to it instead of duplicating text.
- **Tag scope clearly:** Label every new feature idea as **`MVP`** or **`LATER`**.
- **Log every asset:** Record every third-party model, animation, font, and sound in [02-art-and-audio/license-log.md](02-art-and-audio/license-log.md).
- **AI assistants:** Read [AGENTS.md](AGENTS.md) before making changes.

---

## License

All project documentation and original assets are currently **All Rights Reserved** (commercial game in development). Third-party assets will be tracked individually in [02-art-and-audio/license-log.md](02-art-and-audio/license-log.md).
