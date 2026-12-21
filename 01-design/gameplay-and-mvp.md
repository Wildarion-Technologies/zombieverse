# Gameplay Design, Balance & MVP Specification

> **Status:** Detailed Draft v2 — **Locked MVP Scope:** `Sunflower` + `Ice Flower` + `Electric Vine` → **`Frozen Lightning`** + **`Storm Bloom`** · `Flicker` onboarding guide · **Meta Quest 2 (`72 Hz`)**. All numeric values are **Starting Tuning Baselines** — adjust freely during real Quest playtests.

---

## 1. Core VR Gameplay Loop

```mermaid
flowchart LR
    A["Scan 360° Arena\n(Spatial audio + gate lanterns)"] --> B["Shoot & Reposition\n(Seed Blaster)"]
    B --> C["Collect Energy\n(Sunflower orbs + compost drops)"]
    C --> D["Plant & Fuse\n(Physical seeds → Hybrids)"]
    D --> E["Wave Clears\n(Local Adaptive AI evaluates habits)"]
    E --> F["Next Wave Mutates\n(Purple spore counter-spawns)"]
    F --> A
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
| **Player Max HP** | `100` | ~4–5 direct zombie hits before fail (fair, readable tension) |
| **Energy Orb (Sunflower)** | `+15` every `8s` | Rewards protecting economy plants |
| **Energy Orb (Zombie Kill)** | `+8` Normal · `+12` Runner · `+18` Destroyer | Keeps action rewarding even if a Sunflower falls |
| **Seed Blaster Damage** | `20` body · `40` headshot/weak-point | 2–3 shots for Normal, 1 crisp headshot for Runner pressure |
| **Blaster Charge / Heat** | `12` shots before quick `1.2s` passive cool (or `0.5s` vent) | Adds rhythm without clunky magazine fumbling for first-time VR players |
| **Plant Refund on Destroy** | `25%` compost sparkle (small recovery) | Losing a plant hurts, never soft-locks the run |
| **Plot Count (MVP)** | `6` active soil plots (`8` post-MVP) | Forces meaningful choices & easy adjacency for fusions |

---

## 4. MVP Wave Pacing Table (Waves 1–5 · ~10 Minutes Total)

| Wave | Target Duration | Gate Pattern | Spawns (Baseline) | Adaptation Active? | Teaching / Pacing Goal |
|---|---|---|---|---|---|
| **Wave 1** | `~60s` | `N` only → then `N + E` | 5 Normal | Off | Build confidence, shooting feel, 1st Sunflower + 1st defense |
| **Wave 2** | `~75s` | `N + S` (behind!) + `E` | 6 Normal, 3 Runner | Light (logs data) | Deliver the **360° surprise moment** & spatial audio trust |
| **Wave 3** | `~90s` | Clustered `N + E`, stray `W` | 7 Normal, 4 Runner, 2 Destroyer | Light (recommends Fusion) | Highlight **Frozen Lightning** hybrid fusion against dense cluster |
| **Wave 4** | `~105s` | **Adaptive Flank** (biases opposite player's top facing lane!) | 6 Normal, 5 Runner, 4 Destroyer + **Adaptive Spore Modifiers** | **ACTIVE** | First unmistakable moment enemies counter repeated player habits |
| **Breather** | `30s` | All gates closed → golden rain | `+45` bonus orbs drift down | Prepares Boss | Calm breath → purple lantern flip → rising rumble |
| **Wave 5** | `~120–150s` | Far `N` smash + rotating `E/W/S` adds | **The Root-Crusher Boss** + small add waves (2–3 Normal) | Boss Phase 2 lane spore | Climactic synthesis of shooting + dodging + hybrids → **Dawn Bloom** |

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

## 7. Fail State & Instant Retry

- If **Player HP hits `0`**:
  - Brief soft slow-mo fade to violet mist (0.8s — zero harsh spinning camera).
  - Show compact diegetic totem with **Wave Reached**, **Top Habit the Zombies Exploited** *(e.g., "You relied on North Gate & Frozen Lightning!")*, and shootable **`RETRY WAVE`** or **`RESTART`** pods.
  - Reload takes `< 2s` cleanly via pooled object reset.

---

## 8. Strict MVP Acceptance Tests (Exit Gate Before Chapter 2)

- [ ] App boots directly into sunlit Courtyard Sanctuary in `< 5s` on Quest standalone.
- [ ] Complete 5-wave run from `START` pod → **Root-Crusher** → **Dawn Bloom** with **0 crashes**.
- [ ] Shoot hits register accurately across full `360°` range with clear haptic + visual + audio response.
- [ ] Physical seed grabbing + planting + energy orb pickup works smoothly standing **and** seated.
- [ ] At least **1 obvious hybrid fusion** triggers reliably and delights first-time testers.
- [ ] At least **1 obvious adaptive flank** happens by Wave 4 and is noticed by testers.
- [ ] Frame rate stays locked and comfortable with no thermal throttling during a 15-minute session.
- [ ] 3 of 5 brand-new testers complete Wave 1 without verbal hints from the developer.
