# Gameplay Design & MVP Spec

> **Rule:** Keep the core loop tight and fun in **10 minutes** before adding extra modes, maps, or cloud features.

---

## 1. Core VR Gameplay Loop

```mermaid
flowchart LR
    A["Spot Threat\n(360° audio + lantern cues)"] --> B["Shoot / Dodge\n(Seed Blaster)"]
    B --> C["Collect Energy\n(Orbs + Compost)"]
    C --> D["Plant & Fuse\n(Physical seeds → Hybrids)"]
    D --> E["Zombies Adapt\n(Counter your top habit)"]
    E --> A
```

---

## 2. The Five Unique Gameplay Systems

| System | Player Fantasy | How It Works (Keep It Simple) | MVP? |
|---|---|---|---|
| **Living Garden** | My sanctuary is alive and grows with me. | Plants sprout physically, animate dynamically, generate orbs, and react visually when attacked or thriving. | **Yes** |
| **Adaptive Zombies** | Enemies actually notice what I spam. | Local counters pick smarter spawn lanes, targets, or resistances between waves — zero cloud AI needed. | **Yes** (basic) |
| **Hybrid Plants** | Mixing plants creates awesome surprises. | Place two compatible plants side by side (or use a fusion spark) to trigger a predefined hybrid species. | **Yes** (2 combos) |
| **360° Combat** | Danger can come from any direction. | 4 cardinal gates around the player + strong spatial audio cues + subtle peripheral lantern flashes. | **Yes** |
| **Dynamic World** | My choices reshape the arena. | Lighting, ground veins, sky tint, fog, and Heartbloom glow shift dynamically between *Thriving / Contested / Critical*. | **Yes** (visual) |

---

## 3. Game Modes

| Mode | Description | Scope Tag |
|---|---|---|
| **Survival (Ch. 1)** | 5-wave core run ending with The Root-Crusher boss. | **MVP** |
| **Story Mode** | 4-chapter campaign with unique arenas, objectives & bosses. | `LATER` |
| **Endless Survival** | Infinite escalating waves for high scores & mastery. | `LATER` (easy post-MVP unlock) |
| **Garden Evolution** | Sandbox-style planting, hybrid discovery & defense building. | `LATER` |
| **Boss Challenge** | Replay giant boss fights with special modifiers. | `LATER` |

---

## 4. Strict MVP Scope (First Playable Version)

| Component | Locked MVP Limit | Why |
|---|---|---|
| Environment | 1 garden arena (*Courtyard Sanctuary*) | Polish one space to perfection |
| Weapons | 1 primary gun (*Seed Blaster*) | Great gunfeel > 5 weak guns |
| Zombies | 3 types (Normal, Runner, Plant Destroyer + basic adaptive modifiers) | Clear silhouettes & roles |
| Base Plants | 3 types (*confirm final 3 in `decisions.md`*) | Enough for meaningful choice + fusion |
| Hybrid Plants | 2 predefined combinations | Showcases the signature mechanic |
| Waves | 5 waves (with 10s breather before Wave 5) | Clean ~10-minute session |
| Boss | 1 boss (*The Root-Crusher*) | Memorable climax for players & trailers |
| Mode | Survival | Fastest path to playable feedback |
| Controls | Controller shooting + physical seed planting | Pure VR physicality |
| Saves / Backend | Local offline save (score + unlocks) | Zero backend friction for v1 |

### MVP Success Criteria (Exit Gate to Expand)
- [ ] Launches and completes a full 5-wave session without crashing.
- [ ] Player can shoot enemies cleanly in any 360° direction.
- [ ] Plants can be physically placed, grow visibly, and execute abilities.
- [ ] Zombies attack both the player and defensive plants.
- [ ] Stable frame rate & comfort on the target Meta Quest headset.
- [ ] First-time testers understand controls without constant text instructions.

---

## 5. Lightweight Local Adaptive AI (No Cloud Needed)

At the end of each wave, `ZombieAdaptationManager` reads 5 simple local counters:

| Tracked Input | Example Pattern Detected | Simple Counter-Response |
|---|---|---|
| Most-used weapon | Player relies on precision headshots / blaster spam | Spawn faster **Runners** or shield/armored variants |
| Most-used attack direction | Player faces **North** 70% of the wave | Shift extra spawns to **South / behind** gates |
| Preferred defensive plant | Player stacks **Ice Flower / Frozen Lightning** | Send **Plant Destroyers** targeting that exact plant cluster |
| Player accuracy | Very high accuracy (>70%) / low accuracy (<30%) | Adjust wave pressure & Sneaker weaving frequency |
| Repeated tactics | Player never moves or always plants same pair | Trigger purple spore zone on that lane to encourage rotation |

*(Always telegraph adaptations visually — e.g., glowing purple shoulder spores + subtle horn cue — so players **notice** the game outsmarting them!)*
