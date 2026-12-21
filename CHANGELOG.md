# Changelog & Version History

> **IMPORTANT:** All `v0.x.0-plan` releases are **Architecture, Story, Visual & Pre-Production Planning Snapshots ONLY** — **NOT playable game code yet**. Development builds (`v0.x.0-alpha`) begin inside `03-game/` later once planning & visual references are finalized.

---

## Release Track Overview

| Stage | Tag Pattern | Purpose | Status |
|---|---|---|---|
| **Pre-Production / Plan** | `v0.x.0-plan` | Story, architecture, specs, prompts, pitch & setup docs | **ACTIVE (`v0.8.0-plan`)** |
| **Development (Unity 6)** | `v0.x.0-alpha` | Playable Quest 2 greybox & feature `.apk` builds (Rungs 1–4) | Planned Later |
| **Community Playtest** | `v0.9.x-beta` | Polished free beta on SideQuest & itch.io (20–50 testers) | Planned Later |
| **Public Launch & Pitch** | `v1.0.0` | Free community v1.0 release + full pitch & trailer kit | Planned Later |

---

## How to Go Back to Any Previous Version (Safe Rollback)

### Option 1 — Peek at an old version safely *(recommended)*
```bash
git checkout v0.4.0-plan
```
*(When you're done looking, return to latest with `git checkout main`.)*

### Option 2 — Start a new branch from an old version *(never deletes your newer work!)*
```bash
git checkout -b my-alt-version v0.4.0-plan
```

### Option 3 — Download any version as a ZIP
Open [GitHub Releases](https://github.com/kaushalboii/zombieverse/releases) → pick any tag (`v0.1.0-plan` → `v0.8.0-plan`) → click **Source code (zip)**.

### Option 4 — Compare exactly what changed between two versions
`https://github.com/kaushalboii/zombieverse/compare/v0.5.0-plan...v0.6.0-plan`

---

## Detailed Plan Release Log

### `v0.8.0-plan` — Complete Architecture & Release Baseline *(Current)*
- Added `CHANGELOG.md` with full version history and safe rollback guide.
- Added `05-tracking/releases-and-pitch-plan.md` mapping plan releases → dev alphas → beta → launch + **pitch kit outline**.
- Tagged & published **every previous milestone (`v0.1.0-plan` → `v0.8.0-plan`)** as downloadable GitHub pre-releases.

### `v0.7.0-plan` — Unified `00`–`10` Visual Master Prompt Bible (`97d7d9f`)
- Upgraded `02-art-and-audio/references/original-art-prompts.md` into the complete **`00` → `10` Visual Master Prompt Bible**.
- Locked **`05-empty-garden-bloom.jpg`** as the single **Master Style Anchor** for all remaining 10 sheets.
- Added status tracking board & exact negative constraints (`no PvZ smiling flowers, no brown-coat/flowerpot zombies, no rectangular grid`).

### `v0.6.0-plan` — 100% Original IP Pivot: Botanical Lanterns & Blight-Husks (`ed306db`)
- Replaced PvZ-adjacent identity with **100% original IP**:
  - Plants → **Sun-Lantern Pod**, **Frost-Bell Orchid**, **Coil-Fern Tesla**, **Rime-Arc Spire**, **Solar-Coil Lantern**
  - Enemies → **Moss-Husk Drifter**, **Thorn-Skitter**, **Mirror-Prism Husk**, **Cairn-Breaker**
  - Weapon → twin-prong **Bloom-Caster**
- Generated & replaced `05-empty-garden-bloom.jpg` with the **original semi-circular sunken moon-garden**.
- Locked strict **Originality & IP-Safety Rule** across `AGENTS.md`, `art-direction.md`, `plants-zombies.md`, `decisions.md`, `license-log.md`.

### `v0.5.0-plan` — Story Heart Hooks, Quest 2 Look-Dev & 5-Rung Ladder (`c95ff4c`)
- Added emotional bedroom hooks (*faded framed photo + dry clay pot `"Try again."`*), **3 micro-story 5-word notes**, daisy flowerpot victory, and morning firefly cliffhanger.
- Added Quest 2 `72 Hz` look-dev secrets (`256×256` palette atlas, baked AO, fake Fresnel rim glow, dirt→green blend shader) and **Audio & Haptic Juice Matrix**.
- Added **5-Rung Playable Ladder** inside `05-tracking/roadmap.md`.
- Added 5 art/model sheets (`06`–`10`) *(later marked for original-IP regeneration in `v0.6.0-plan`)*.

### `v0.4.0-plan` — Dream Bedroom → Empty Garden → PvZ VR Story Pivot (`0cbede2`)
- Replaced heavy fantasy meteor lore with the simpler, viral **Dream Bedroom → Empty House Garden (Day Bloom) → Night House Defense → Wake Up Ending w/ Windowsill Flower & Exit**.
- Added `00-bedroom-dream-hub.jpg` and initial `05-empty-garden-bloom.jpg`.
- Simplified planned Unity scenes to **`Bedroom_Hub` + `GardenArena`**; added `DreamTransitionController`, `HouseDoorController`, and `WindowsillTrophyManager`.

### `v0.3.0-plan` — Locked Hardware Setup, Windows Guide & First 4 Concept Panels (`f44de0b`)
- Locked confirmed production setup: **Meta Quest 2 (`72 Hz`)**, **Windows PC + Mac mini**, **Solo + AI**, **Free tools first**, **Free community game**.
- Added `03-game/UNITY-SETUP-CHECKLIST.md` + 4 initial concept frames (`01`–`04`).
- Created **5 GitHub Milestones** and **6 Starter Issues** (`#1`–`#6`).
- Updated distribution order to **SideQuest + itch.io first → free Meta Horizon → Steam PCVR**.

### `v0.2.0-plan` — Detailed Production Specs, Balance & Video Scripts (`b1b2b51`)
- Expanded all 9 design/architecture docs (`+639 / -291` lines): Quest Touch controls, energy economy, Wave 1–5 pacing, local **Adaptive AI** math, **Root-Crusher Phase 1 & 2 state machine**, exact arena meter distances, Quest 2 poly/draw-call budgets, `ScriptableObject` schemas, and 4 Shorts/Reels scripts.

### `v0.1.0-plan` — Initial Organized Pre-Production Repository (`b17a90a`)
- Created clean 5-room repository architecture (`01-design/` → `05-tracking/`), `README.md`, `AGENTS.md`, `CONTRIBUTING.md`, Unity 6/Blender `.gitignore`, GitHub issue templates, and labels.
