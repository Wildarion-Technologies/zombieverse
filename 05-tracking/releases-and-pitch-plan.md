# Release Plan & Future Pitch Blueprint

> **Current Stage:** **`PRE-PRODUCTION / ARCHITECTURE PLAN ONLY`** (`v0.8.0-plan`).  
> No Unity build or shipped assets exist yet — this plan lets you pitch the vision clearly, iterate safely with versioned rollbacks, and move cleanly into Development and Production later.

---

## 1. Planned Release Ladder (From Architecture → Public Launch)

| Version | Type | What Ships | Ready For |
|---|---|---|---|
| **`v0.1.0-plan` → `v0.8.0-plan`** | GitHub Pre-Release *(Plan Only)* | Full docs, story, original IP, visual bible, Quest 2 budgets, setup checklist | **Review, rollback & pitching the idea** |
| **`v0.9.0-plan`** *(next)* | GitHub Pre-Release *(Plan Only)* | Remaining 10 regenerated original concept/model sheets (`00`–`04`, `06`–`10`) + final title check | Locking visual art bible before 3D modeling |
| **`v0.1.0-alpha`** | Dev Build (Rung 1 `.apk`) | Greybox `Bedroom_Hub` + `GardenArena` + blink sleep transition at `72 Hz` | First headset smoke test |
| **`v0.2.0-alpha`** | Dev Build (Rung 2 `.apk`) | Capsule enemies + twin-prong `Bloom-Caster` feel, charge bar & haptics | Combat feel validation |
| **`v0.3.0-alpha`** | Dev Build (Rung 3 `.apk`) | Physical seed pouch, dirt→green blend, `Sun-Lantern`, `Frost-Bell`, `Coil-Fern` | Core dream-gardening validation |
| **`v0.4.0-alpha`** | Dev Build (Rung 4 `.apk`) | Hybrids (`Rime-Arc Spire`, `Solar-Coil Lantern`), Adaptive AI, `Root-Crusher`, Wake-Up Ending & Exit | Complete 11-min playable game! |
| **`v0.9.0-beta`** | Free Community Beta | Original 3D art, baked Quest 2 lighting, mono 3D SFX, `Flicker`, 20–50 SideQuest/itch.io testers | Feedback, clips & retention check |
| **`v1.0.0`** | **Public Free Community Launch** | Polished Night 1 release on SideQuest + itch.io (+ Meta Horizon once eligible) | Community growth, creator keys & pitching Night 2 / studio vision |

---

## 2. How to Version Every Future Change Safely

1. Keep `main` always clean and reviewed.
2. When finishing a major design or dev milestone, tag it:
   - Planning edits → `v0.x.0-plan`
   - Playable dev builds → `v0.x.0-alpha`
   - External tester builds → `v0.9.x-beta`
   - Public launch → `v1.0.0`
3. Check [CHANGELOG.md](../CHANGELOG.md) for **4 safe ways to inspect or restore any older version**.

---

## 3. Pitch Kit Outline *(For Collaborators, Creators, Communities & Future Grants)*

Use this clean 8-slide structure when pitching **ZOMBIEVERSE** (or final trademarked title):

1. **Slide 1 — Hook:** Name + tagline (*"The Garden That Fights Back"*) + master key art (`05-empty-garden-bloom.jpg`) + *"Fall asleep in VR, wake up in an empty moon-garden, grow it, and defend your house from adapting dream-husks."*
2. **Slide 2 — The Problem:** Most Quest zombie games are dark, repetitive hallway shooters with generic assets.
3. **Slide 3 — Our Unique Twist (3-Second Pitch):** Cozy daytime dream gardening → dusk flips electric purple → **original bioluminescent Botanical Lanterns + ceramic-mask Blight-Husks + twin-prong Bloom-Caster + local Adaptive AI** → wake up with the flower on your real bedroom windowsill!
4. **Slide 4 — Visual Identity:** Show `00` Bedroom, `05` Moon-Garden, `08` Lantern Lineup, `09` Blight-Husk Lineup, `10` Bloom-Caster Blueprint (*100% original IP*).
5. **Slide 5 — Gameplay Loop & MVP Scope:** Diagram of the 11-minute complete start-to-exit game (`Sleep → Bloom → Guard → Boss → Wake Up`).
6. **Slide 6 — Technical Smarts:** Unity 6 LTS + OpenXR + URP targeting locked **`72 Hz` on Meta Quest 2**, offline-first, local adaptive AI (zero cloud bills!).
7. **Slide 7 — Release & Growth Strategy:** Free community beta first (**SideQuest + itch.io + Discord + Shorts/Reels**) → validate retention & clips → Meta Horizon Store & future PC VR / Night 2 expansion.
8. **Slide 8 — Milestones & Ask:** Show the **5-Rung Playable Ladder** + what you're asking for *(playtesters / 3D artist collaborator / creator coverage / feedback)*.
