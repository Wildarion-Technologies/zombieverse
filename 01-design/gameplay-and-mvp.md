# Gameplay Design, Balance & MVP Specification

> **Status:** Detailed Draft v2 — **Locked MVP Scope:** `Sunflower` + `Ice Flower` + `Electric Vine` → **`Frozen Lightning`** + **`Storm Bloom`** · `Flicker` onboarding guide · **Meta Quest 2 (`72 Hz`)**. All numeric values are **Starting Tuning Baselines** — adjust freely during real Quest playtests.

---

## 1. Core VR Gameplay Loop

```mermaid
flowchart LR
    A["Sleep in Bedroom\n(Main Menu)"] --> B["Day: Plant Empty Yard\n(Grow & Bloom)"]
    B --> C["Dusk Shifts Purple\n(Draw Seed Blaster)"]
    C --> D["Night: Guard House\n(Shoot + Plant + Fuse)"]
    D --> E["Wave Clears\n(Local Adaptive AI)"]
    E -->|Waves 1-4| D
    E -->|Boss Defeated| F["Dawn Bloom → Wake Up\n(Flower Trophy · Exit)"]
```

---

## 2. Meta Quest Touch Controller Mapping

*Supports both **Right-Handed** (default) and **Left-Handed** mirror option.*

| Input | Right Controller (Weapon Hand) | Left Controller (Plant/Utility Hand) |
|---|---|---|
| **Index Trigger** | Fire **Seed Blaster** (hold = auto-cadence or tap = precision) | Activate **Orb Magnet Pull** (gentle stream toward pouch) |
| **Grip Button** | Quick-draw / holster weapon (auto-holsters gently if needed) | **Grab Seed** from belt pouch / pinch **Fusion Spark** |
| **Thumbstick** | **Snap Turn** (default `30°` or `45°`; optional smooth turn) | Optional subtle teleport / micro-reposition inside Sanctuary Ring |
| **A / X Button** | Manual **Cool / Vent Blaster** (optional quick reload pulse) | Toggle quick **Seed Slot Cycle** (if not reaching pouch directly) |
| **B / Y Button** | Context ping / highlight nearest plant under attack | Toggle **Pause / Comfort Menu** (diegetic floating leaf card) |
| **Menu Button** | — | System pause / recenter view |

---

## 3. Energy Economy & Combat Rules *(Baseline Tuning)*

| Rule | Baseline Value | Design Intent |
|---|---|---|
| **Starting Energy** | `60` | Enough to plant 1 **Sunflower** immediately + 1 starter defense quickly |
| **Player Max HP** | `100` | ~4–5 direct zombie hits before Nightmare wake-up |
| **House Door Max HP** | `100` | Classic **PvZ lose condition** — zombies hitting the porch door drain it! |
| **Energy Orb (Sunflower)** | `+15` every `8s` | Rewards protecting economy plants |
| **Energy Orb (Zombie Kill)** | `+8` Normal · `+12` Runner · `+18` Destroyer | Keeps action rewarding even if a Sunflower falls |
| **Seed Blaster Damage** | `20` body · `40` headshot/weak-point | 2–3 shots for Normal, 1 crisp headshot for Runner pressure |
| **Blaster Charge / Heat** | `12` shots before quick `1.2s` passive cool (or `0.5s` vent) | Adds rhythm without clunky magazine fumbling for first-time VR players |
| **Plant Refund on Destroy** | `25%` compost sparkle (small recovery) | Losing a plant hurts, never soft-locks the run |
| **Plot Count (MVP)** | `6` active soil plots (`8` post-MVP) | Forces meaningful choices & easy adjacency for fusions |

---

## 4. MVP Session Pacing Table (Sleep → Day → Waves 1–5 → Wake Up · ~11 Minutes)

| Phase / Wave | Target Duration | Gate Pattern | Spawns (Baseline) | Adaptation Active? | Teaching / Pacing Goal |
|---|---|---|---|---|---|
| **Bedroom + Day Phase** | `~90s` | Peaceful (0 zombies) | None — plant empty dirt! | Off | Sleep transition → grow & bloom your own garden first |
| **Dusk Shift** | `~30s` | Far Gate opens | 0 (draw Blaster!) | Off | Genre flip from cozy garden → spooky night battle |
| **Wave 1** | `~60s` | Center Gate only | 5 Normal | Off | Clear **PvZ lane** shooting & guard House Door |
| **Wave 2** | `~75s` | Center + Left/Right | 6 Normal, 3 Runner | Light (logs data) | Side lanes & spatial audio; plant Ice Flower + Electric Vine |
| **Wave 3** | `~90s` | Clustered Center + Right | 7 Normal, 4 Runner, 2 Destroyer | Light (recommends Fusion) | Trigger **Frozen Lightning** (or **Storm Bloom**) fusion wow-moment |
| **Wave 4** | `~105s` | **Adaptive Flank** (biases opposite player's top lane!) | 6 Normal, 5 Runner, 4 Destroyer + **Adaptive Modifiers** | **ACTIVE** | First unmistakable moment the nightmare learns your tactics |
| **Breather** | `30s` | All gates closed → golden rain | `+45` bonus orbs + pat `Flicker` | Prepares Boss | Catch breath → purple lantern flip → rising rumble |
| **Wave 5 (Boss)** | `~120–150s` | Far Gate smash + side adds | **The Root-Crusher** + 2–3 Normal adds | Phase 2 lane spore | Guard house + smash orange core → **Dawn Bloom → Wake Up!** |

---

## 5. Lightweight Local Adaptive AI Spec (`ZombieAdaptationManager`)

No cloud AI, no API costs, zero lag. Runs locally at the end of every wave using **5 simple counters**:

| Counter | How It's Measured | Threshold Trigger | Adaptation Selected | Visible Telegraph (So Players Notice!) |
|---|---|---|---|---|
| **Facing Bias** | % of wave time player looks inside each `90°` quadrant (`N/E/S/W`) | `> 55%` in 1 quadrant | Shift **+40% spawn weight** to the opposite quadrant next wave | Opposite gate flares purple faster + horn cue |
| **Top Plant Type** | Count of planted species / active hybrids | `≥ 2` same defense or `1` high-kill hybrid | Prioritize **Plant Destroyers** toward that exact plot cluster | Destroyers glow matching faint purple outline while marching |
| **Accuracy Score** | `hits / shots fired` | `> 70%` high · `< 35%` low | High: add slightly faster zig-zag Runners / armored crest. Low: slightly widen orb drops & ease spawn tempo. | Dynamic difficulty stays fair & exciting |
| **Headshot Reliance** | % kills from headshots | `> 60%` | Grant 1–2 **Adaptive Zombies** a wooden spore helmet (breaks in 1 shot) | Distinct purple-tinted cap visible immediately |
| **Static Position** | Player doesn't turn > `90°` or stays locked on one lane | `> 20s` streak | Boss/Wave spawns 1 brief **Spore Mist** patch pushing attention to a new lane | Soft violet mist swirls outward from ground |

### Anti-Frustration Guardrails
- **Cooldown:** Never stack more than **2** adaptive counters in the same wave during MVP.
- **Readability:** Always play a subtle horn + glowing purple crystal icon above mutated zombies so players realize *"WAIT — it's adapting to me!"* rather than thinking the game feels unfair.

---

## 6. Progression & Local Save Unlocks (`SaveManager` — Offline JSON)

| Unlock | Trigger Condition | Effect | Scope |
|---|---|---|---|
| **Best Score & Wave Record** | End of any run | Displayed on Heartbloom Score Totem | **MVP** |
| **Hybrid Codex Entry** | First time fusing a recipe | Permanent glowing icon carved onto Sanctuary stone pedestal | **MVP** |
| **Blaster Charge Boost (+15%)** | Beat Wave 3 once | Permanent crisp upgrade card unlocked on totem | **MVP** |
| **Rapid Seed Sprout (-25% grow)** | Beat The Root-Crusher | Faster emergency replanting for Endless / replays | **MVP** |
| **Cosmetic Blaster Skin (Amber Vine)** | Beat run with Adaptation Rating `S` | Stylized visual reward (no pay-to-win) | `LATER` |

---

## 7. Fail State ("Nightmare"), Proper Exit & Instant Retry

- If **Player HP hits `0` OR House Door HP hits `0`**:
  - Soft slow fade to violet mist (`0.8s` — zero harsh camera shake).
  - Wake up in the **Bedroom** (`"Nightmare — they reached the porch!"`) showing **Wave Reached** + **Top Habit Exploited** + clean wooden buttons: **`SLEEP AGAIN (Retry)`** · **`PEACEFUL GARDEN`** · **`EXIT GAME`**.
- Exiting cleanly (`Application.Quit()`) works from both the **Bedroom Alarm Clock / `EXIT` sign** and the **Pause Menu (`Y`)**.

---

## 8. Strict MVP Acceptance Tests (Exit Gate Before Night 2)

- [ ] Launches cleanly into cozy **`Bedroom_Hub`** with working `PLAY`, `SETTINGS`, and `EXIT`.
- [ ] Sleeping transitions smoothly into sunlit **empty garden**; planting visibly turns dirt green & blooms.
- [ ] Dusk shifts smoothly to Night; **Seed Blaster** draws cleanly and shoots accurately across all lanes.
- [ ] Zombies march toward **House Door**; both Player HP & House Door HP lose states wake you cleanly.
- [ ] Complete **Bedroom → Day → Waves 1–5 → Root-Crusher → Dawn Bloom → Morning Bedroom (flower trophy on windowsill!)** with **0 crashes**.
- [ ] At least **1 hybrid fusion** (`Frozen Lightning` or `Storm Bloom`) and **1 adaptive flank** shine clearly.
- [ ] Locked **`72 Hz`** comfort on **Meta Quest 2** standing **and** seated.
- [ ] 3 of 5 brand-new testers understand Bedroom → Plant → Guard House without verbal hints.
