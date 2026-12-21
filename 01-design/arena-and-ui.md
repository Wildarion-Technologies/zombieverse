# Arena Layout, Bedroom Hub, Diegetic UI & VR Comfort

> **Status:** Locked v3 (Dream Garden PvZ Edition) — sized for **standing or seated Meta Quest 2 (`72 Hz`)**.

---

## 1. Scene 1: `Bedroom_Hub` *(Main Menu & Wake-Up Ending)*

- Small cozy room (`4m × 4m`) — tiny draw calls, loads in `< 1s`!
- **Bed + Glowing Pillow** (in front-left) → Tap/grab to **Sleep → Enter Dream**.
- **Nightstand + Alarm Clock** (right of bed) → Tap to **Exit Game cleanly**.
- **Wide Window** (straight ahead) → Shows **moonlit empty yard** before play; **sunny blooming yard** after victory!
- **Windowsill Trophy Shelf** → Empty at first; unlocks glowing **Dream Flowers** each victory (*Night 1 = Sunflower*, *Night 2 = Ice/Ember Bud*, *Night 3 = Shield Root*).
- Subtle clean wooden sign floating beside bed: `PLAY` · `SETTINGS` · `EXIT` *(so players can also click directly without guessing)*.

---

## 2. Scene 2: `GardenArena` — House Porch + Clear PvZ Lanes (`MVP`)

*Player stands on the **front porch edge `(0, 0, 0)`** with the **Cozy House right behind them** — zero confusion about what you're defending!*

```text
                       [ FAR GARDEN GATE (14m) ]
                     (Wave 5: Root-Crusher Smash!)
                |          |            |          |
            [Left Fence]   |   Center   |     [Right Fence]
            (W4 Flank)     |    Lane    |      (W4 Flank)
                |          |            |          |
              (Plot 5)   (Plot 3)    (Plot 4)   (Plot 6)   <-- Outer soil row
                |          |            |          |
                \        (Plot 1)    (Plot 2)      /       <-- Front reach row
                 \         \          /           /
                  ===== [ PLAYER / PORCH ] =====
                       [ COZY HOUSE DOOR ]                 <-- Guard this!
                       (Behind Player — 100 HP)
```

### Real-World VR Measurements
| Zone | Distance from Player | Feel in VR | Purpose |
|---|---|---|---|
| **Porch Sanctuary** | `0m → 1.2m` | Safe standing/seated deck | Easy step/dodge without artificial walking |
| **House Door Behind You** | `2.2m` behind | Clearly visible when you glance back | **PvZ win/loss stake** (glowing orange heart lantern dims when hit) |
| **Front Soil Row (Plots 1–2)** | `1.8m → 2.4m` ahead | Arm's reach / short cozy seed toss | Natural starter planting + easiest **Frozen Lightning** pair |
| **Outer Soil Row (Plots 3–6)** | `3.5m → 5.5m` ahead | Gentle arc toss or point-to-plant | Full **PvZ lane defense** + second fusion pair |
| **Far Garden Gate** | `14m` ahead | ~10s Normal walk · ~4.5s Runner | Clear readable threat horizon |
| **Side Flank Gates (L/R)** | `11m` sides | Activate from Wave 2–4 | Exciting 180°–360° awareness without overwhelming Wave 1! |

---

## 3. Diegetic VR HUD (Simple & Readable)

| Information | Location in VR | Visual Design |
|---|---|---|
| **Player HP** | Left wrist **Vine Bracelet** (5 green leaf segments) | Green → amber → blinking orange on low HP |
| **House Door HP** | Glowing **Porch Lantern** + subtle small icon on doorway | Warm orange = safe · cracked/pulsing purple = zombie banging door! |
| **Energy Resource** | Floating above **Left Belt Seed Pouch** | Glowing orange orb icon + bold crisp number |
| **Blaster Charge** | Built-in **5-bar Crystal Gauge** on back of Seed Blaster | Orange-green bars recharge smoothly |
| **Wave / Day-Night** | **The Sky Itself** + 1 tiny wooden porch post sign (`Day` / `Wave 1–5`) | Instant glance without cluttering your eyes |
| **Incoming Lane Alert** | Purple glow on active gate lantern + **`Flicker`** zipping toward flank | Crystal-clear peripheral threat cues |
| **Pause / Exit Card** | Floating carved wooden menu (`Y` button) | `RESUME` · `RECENTER` · `RESTART` · `BEDROOM MENU` · `EXIT GAME` |

---

## 4. VR Comfort & Accessibility (Quest 2 Friendly)

- Works cleanly **Standing OR Seated** (auto height calibration on start).
- **Snap Turn** (`30°` / `45°` default) + optional Smooth Turn; never force-rotates or shakes camera.
- **Smooth Eyelid Blink Fade** (`0.8s`) between `Bedroom_Hub` ↔ `GardenArena` (feels dreamy AND eliminates jarring cuts!).
- **Colorblind-safe shapes:** Round orange orbs = Energy, geometric cyan crystals = Frost, jagged purple arcs = Electric, spiky purple shards = Threat.
- **Full 3D Mono Spatial Audio** for behind/side zombies + soft directional audio ping if a zombie reaches your house door.
