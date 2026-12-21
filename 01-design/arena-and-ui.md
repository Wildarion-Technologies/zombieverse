# Arena Layout, Diegetic UI & VR Comfort

> **Principle:** In standalone VR, the world *is* the interface. Keep the player's view uncluttered, readable at a glance, and comfortable for long sessions.

---

## 1. 360° Courtyard Sanctuary Layout (`MVP`)

```text
                    [ NORTH: Archway Gate ]
                              |
              (Stone Wall)   (O)   (Lantern)
                        \           /
   [ WEST:         (O)   \  Inner  /   (O)         EAST: ]
   [ Orchard ] ----       [ Player ]       ---- [ Greenhouse ]
   [ Fence   ]     (O)   /  Center \   (O)      [ Wall       ]
                        /   Ring    \
              (Lantern)      (O)   (Heartbloom Tree)
                              |
                    [ SOUTH: Old Fountain Gate ]

   Legend:  (O) = Plantable Soil Plots (6–8 rings around the player)
```

### Spatial Zones
| Zone | Distance / Purpose | Gameplay Role |
|---|---|---|
| **Center Sanctuary Ring** | Player standing/teleport comfort area | Safe home base; minimal artificial locomotion needed |
| **Inner Soil Ring (6–8 Plots)** | Comfortable arm's reach / short gentle seed-toss | Easy planting & quick side-by-side hybrid fusion |
| **Mid-Ring Landmarks** | Low stone walls, arches, named glowing lanterns | Sightlines, environmental storytelling, Sneaker cover (`LATER`) |
| **4 Cardinal Gates** | North, East, South, West | Clear 360° spawning lanes; each gate flashes purple when opening |

---

## 2. Diegetic VR HUD (Zero Floating Spreadsheet Panels)

| Information | Where It Lives in VR | Visual Design |
|---|---|---|
| **Player Health** | Non-dominant wrist vine bracelet + subtle edge vignette on hit | Green leaves fade/curl as HP drops; gentle red-purple pulse on hit |
| **Energy (Planting Resource)** | Glowing orange orb counter floating on Seed Pouch / left belt | Shows crisp icon + bold number only when glanced at |
| **Blaster Ammo / Charge** | Built-in crystal bar on the back of the **Seed Blaster** | Deep green/orange bars drain & recharge smoothly |
| **Threat Direction (360°)** | Color-coded perimeter lanterns + directional spatial audio | Orange = calm, flickering purple = incoming wave on that lane |
| **Plant Health & Fusion Ready** | Subtle petal droop/glow directly on the plant + faint bridge spark | No ugly floating health bars everywhere |
| **Main Menu & End Summary** | Floating **Heartbloom Score Totem** + shootable seed-pods | Shoot `START` / `ENDLESS` / `GARDEN LAB` right in-world |

---

## 3. VR Comfort & Motion Sickness Rules

- **Primary play style:** Standing **or** seated 360° (include snap-turn option for seated Quest players!).
- **Avoid forced camera movement:** Never pull, shake, or rotate the player's head automatically.
- **Readable visual cues:** High contrast between Deep Green arena, Orange energy/UI, and Electric Purple threats.
- **Safe ground cues:** Soft glowing soil rings for valid planting spots; subtle orange ground arcs for boss slams.
- **Target performance:** Rock-solid native Quest frame rate *(72/90 Hz target depending on final Quest hardware)* — prioritize stylized low-poly geometry, baked lighting where possible, and object pooling.
