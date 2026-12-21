# Arena Dimensions, Diegetic VR UI & Comfort Spec

> **Status:** Detailed Draft v2 — exact spatial measurements tuned for **standing or seated Meta Quest 360° VR**.

---

## 1. Courtyard Sanctuary Measurements (`MVP`)

*All distances measured from Player Center `(0, 0, 0)`.*

```text
                       [ NORTH: Archway Gate ]  (14m)
                                 |
          [Lantern N-W]     (Plot 1)     [Lantern N-E]
                 (Plot 6)     \   /     (Plot 2)
  [ WEST: ]                     o                     [ EAST: ]
  [Orchard] (14m)          [ Player ]            (14m) [Greenhouse]
  [ Fence ]                    / \                    [ Wall ]
                 (Plot 5)   (Plot 4)   (Plot 3)
          [Lantern S-W]    [Heartbloom]  [Lantern S-E]
                                 |
                     [ SOUTH: Old Fountain ]  (14m)
```

| Zone | Radius from Center | Real-World Feel in VR | Gameplay Purpose |
|---|---|---|---|
| **Playable Sanctuary Circle** | `0m → 1.2m` | Small safe step circle (works in tiny bedrooms & seated!) | Comfortable dodging of boss shockwaves without artificial walking |
| **Inner Soil Ring (6 Plots)** | `1.8m → 2.6m` | Easy arm's reach / short cozy toss (`~0.8m` arc) | Effortless physical planting & clear side-by-side fusion pairs |
| **Mid-Ring Landmarks & Props** | `5.5m → 7.5m` | Stone walls (`0.9m` tall), glowing lanterns (`2.4m` tall), garden arches | Visual sightlines, orientation landmarks, Sneaker cover (`LATER`) |
| **Heartbloom Tree** | `7.0m` (SE edge) | Tall comforting landmark (~`9m` tall canopy arching overhead) | World health indicator + prevents feeling lost when spinning 360° |
| **4 Cardinal Spawn Gates** | `13.5m → 15.0m` | ~10 seconds walk time for Normal Zombie, ~4.5s for Runner | Gives fair reaction time once spatial audio + lantern trigger |
| **Outer Backdrop / Horizon** | `25m → 45m` | Stylized forest silhouettes, purple crystal ridge in distance | Rich world scale at near-zero GPU cost |

### Fusion Adjacency Pairs (6-Plot Ring)
- `Plot 1 ↔ Plot 2` (NE), `Plot 3 ↔ Plot 4` (SE/S), `Plot 5 ↔ Plot 6` (W/NW) — every player immediately spots **two natural pairs** around them without rotating awkwardly.

---

## 2. Diegetic VR HUD Specification

*Rule: No floating flat health bars glued to the player's face (causes eye strain & breaks VR immersion).*

| HUD Element | Anchor Location | Visual State Mapping | Readability Target |
|---|---|---|---|
| **Player Health** | Left wrist **Vine Bracelet** (5 glowing leaf segments) + subtle peripheral hit vignette | `5–4` green → `3–2` amber → `1` blinking orange/red | Glanceable in `< 0.3s` |
| **Energy Counter** | Floating softly above **Left Belt Seed Pouch** (`40°` downward glance) | Glowing orange orb icon + crisp bold `Sans` integer | Always stays sharp at `0.6m` |
| **Seed Blaster Charge** | Embedded **5-bar Crystal Gauge** on top-rear of weapon barrel | Bright orange-green when full → dims rapidly when cooling | Zero UI clutter; right along aim line |
| **360° Threat Lanterns** | 4 named gate lanterns (`N/E/S/W`) + tall subtle light pillar beam | Warm steady orange = clear · Flickering **electric purple** = active spawn | Seen effortlessly in peripheral vision |
| **Plant Status** | Directly on plant mesh | Healthy = bright upright · Low HP = gentle droop + purple flicker · Fusion Ready = humming blue-purple arc between pair | Instant world-level feedback |
| **Adaptation Indicator** | Above mutated zombie + brief soft horn | Glowing **purple crystal halo** on shoulders | Tells players *"They adapted!"* |
| **Score / End Totem** | Carved floating **Heartbloom Stone Totem** (`2.8m` ahead after Wave 5) | Score, Hybrids Created, Adaptation Grade (`B/A/S`), Unlock Card, `ENDLESS` / `GARDEN LAB` shootable pods | Shareable Victory Screenshot frame! |

---

## 3. VR Comfort, Motion & Accessibility Checklist

- **Default Mode:** Roomscale / Standing 360° **OR** Seated 360° (auto-height calibration on first frame).
- **Turn Options:** Snap Turn `30°` / `45°` (default `45°` on Right stick) · Optional Smooth Turn for VR veterans.
- **No Forced Camera:** Never shake, pan, or rotate the player's camera programmatically.
- **Edge Hit Vignette:** Soft, brief translucent peripheral pulse (`0.2s` max) — never flashes rapidly (photosensitivity safe).
- **Colorblind-Friendly Differentiation:** Pair every color cue with a **distinct shape**:
  - Healthy / Economy (`Orange`) → Round orb / smooth petals
  - Frost (`Cyan`) → Sharp geometric crystal
  - Electric (`Purple-Blue`) → Jagged crackling line
  - Rotfall Threat (`Electric Purple`) → Spiky shards / pulsing rift ring
- **Pause Anytime:** Left `Y` button opens a soft floating pause card with `RESUME`, `RECENTER`, `SNAP ANGLE`, `HANDEDNESS`, `MASTER / SFX VOLUME`.
- **Audio Clarity:** Full 3D HRTF spatializer enabled on all zombie footsteps, groans, twigs, and gate rifts — essential for fair 360° play even without turning constantly.
