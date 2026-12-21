# Story & World Bible — Dream Garden Edition

> **Status:** Locked v3 — Built around **your exact vision**: *Sleep in a cozy room → wake up in an empty garden with a house → plant & bloom it → hunt zombies & guard the house (First-Person PvZ VR) → win & wake up with a real ending.*  
> **Tagline:** *The Garden That Fights Back*  
> **Narrative Rule:** Super simple, heartfelt, zero-cutscene VR storytelling. Anyone understands the game in **3 seconds**.

---

## 1. The Core Premise (Heart + Hook)

On your real bedroom windowsill sits a **dry, empty clay pot** beside a **faded framed photo** and a dusty seed packet that reads: **`"Try again."`**

You fall asleep wishing you could bring the garden back to life — and wake up inside a vivid dream, standing on the wooden porch of a simple cozy house facing an **empty dirt yard**. First you **plant seeds to make it grow and bloom**. Then dusk falls, your fears creep in as **electric-purple dream fog**, and **playful stylized zombies** march toward your house door. Defend the porch in **first-person Plants vs. Zombies VR**, fuse hybrid plants, outsmart the adapting nightmare, free the **Root-Crusher** oak stump's blazing orange heart, and **wake back up to golden morning light** — *to find that exact dead clay pot on your windowsill now glowing alive with the Sunflower you saved.*

> **Architecture Consistency Lock:** Night 1 (`MVP`) uses ONE cohesive visual style — **Cozy Wooden Cottage + Picket Fence + Deep-Green Hedges** (matching `00`, `05`, `06`, `07`). The taller **Stone Glasshouse Arches** (`01`/`04` wings) are reserved for **Night 2 (Conservatory Expansion)**!

---

## 1.5 Three "Micro-Story" Wooden Notes *(5 Words Each — Zero Essays in VR)*
1. **Bedroom seed packet:** *"One seed beats the dark."*
2. **Porch post (Dusk):** *"Don't let them reach home."*
3. **Morning Victory card:** *"You brought the garden back."*

---

## 2. The Complete Dream Loop (Proper Game — Start to Exit)

```mermaid
flowchart LR
    A["1. Cozy Bedroom\n(Main Menu · Sleep)"] --> B["2. Empty Garden\n(Day · Plant & Bloom)"]
    B --> C["3. Dusk Shift\n(Dream Turns Purple)"]
    C --> D["4. Night Defense\n(PvZ VR · Guard House)"]
    D --> E["5. Dawn Bloom\n(Victory!)"]
    E --> F["6. Wake Up in Bedroom\n(Flower Trophy · Replay · Exit)"]
```

- **Start:** Touch/tap the **bed pillow** (or click `PLAY`) in your bedroom to fall asleep.
- **Pause:** Left `Y` button opens a simple wooden floating menu (`RESUME` · `RECENTER` · `RESTART` · `WAKE UP / MENU` · `EXIT`).
- **Win:** Survive Waves 1–5 and defeat **The Root-Crusher** → watch **Dawn Bloom** explode across the yard → wake gently in the sunlit bedroom with a **new glowing flower on your windowsill**.
- **Lose (Nightmare):** If Player HP or **House Door HP** hits `0` → soft fade, jolt awake in your bedroom (`"It was just a nightmare… try again!"`) → `SLEEP AGAIN` / `EXIT`.
- **Proper Exit:** Tap the **alarm clock** on your nightstand or hit `EXIT GAME` cleanly.

---

## 3. Characters & Key Locations

### Location 1 — *The Cozy Bedroom* (`Bedroom_Hub` — Menu & Ending)
- Small, warm, inviting room (super low poly — instant load on Quest 2!).
- **Bed + Glowing Pillow** → Start / Sleep into the dream.
- **Nightstand** → **Faded framed photo** + **empty dry clay pot** (`"Try again."` seed packet) + **Alarm Clock** (`EXIT GAME`).
- **Wide Window** → Shows calm moonlit empty yard before play; shows **golden blooming sunlight + single drifting firefly (`Flicker`!)** after victory!
- **Windowsill Trophy Shelf** → Once-dead pot springs to life after Night 1; **every dream victory adds a glowing flower** *(the "Was it really just a dream?" twist!)*.

### Location 2 — *The Dream House & Empty Garden* (`GardenArena`)
- **Simple Cozy House** sits right behind you — its **Front Porch Door** is what you protect!
- **Empty Dirt Yard** sits straight ahead in **3–5 clear PvZ-style lanes** bordered by a wooden fence & deep-green hedges (with side/back flank gates opening on Wave 4 for 360° excitement!).
- During the peaceful **Day Phase**, planting makes the dead dirt **visibly spread green grass and bloom**.

### You — *The Dreamer / Gardener*
- First-person VR hands:
  - **Left Hand:** Living **Seed Pouch** belt + **Vine Health Bracelet** on wrist.
  - **Right Hand:** Wooden-amber **Seed Blaster** *(appears cleanly when Dusk begins, or usable right away to pop floating `START` / target pods)*.

### Guide Companion — **`Flicker`**
- Tiny golden firefly-bud floating beside the porch:
  - Waves peacefully over empty soil plots during **Day Planting**.
  - Hides behind your shoulder & zips toward sneaking flank zombies at **Night**.
  - Touch **`Flicker`** with your empty hand during breathers for a happy chime + small energy spark!

### The Zombies — *Nightmare Garden Intruder Horde*
- Playful stylized cartoon-fantasy zombies (mossy coats, upside-down flowerpots, watering cans — **fun & readable, never grim horror**).
- Clear simple goal: **shamble down the garden lanes and break into your House Door** (or lunge at you if you stand right in their path!).
- When they sense you relying on one lane or one plant, they glow with **electric-purple dream-mutation crystals** (*"The nightmare is adapting!"*).

---

## 4. Dynamic Dream States (Exact Visual Mood Shifts)

| Phase / State | Sky & Sun | Garden Ground | Porch Lantern | Audio Mood |
|---|---|---|---|---|
| **Bedroom (Before Play)** | Calm starry night outside window | Quiet empty silhouettes | Warm bedside lamp (`#F28C28`) | Soft ticking clock, faint breeze |
| **Day — Plant & Bloom** | Bright sunny morning sky | Empty dirt → **spreading green grass & sprouts!** | Warm golden glow | Cheerful birdsong, soft marimba |
| **Dusk — Dream Shift** | Amber sunset → violet haze | Purple mist creeps past the outer fence gate | Flips **electric purple** | Breeze stops → low hum → distant groan |
| **Night — Hunt & Guard** | Deep twilight purple + bright orange rim light | Active purple rifts on spawning gates; plants glow brightly | Pulses purple on active threat lane | Spatial footsteps, zaps, snappy blaster pops |
| **Dawn Bloom — Victory!** | Rapid golden sunrise sweep | Every plot & hedge explodes into blooming flowers! | Bright golden celebratory glow | Uplifting sunrise swell + chimes |
| **Bedroom (Morning After)** | Crisp morning sunlight pours in | New glowing **Dream Flower** sits on windowsill! | Warm sunny room | Peaceful birdsong + gentle chime |

---

## 5. Multi-Night Progression (Future Expansion Plan)

| Dream Night | Scope | Setting Twist | New Unlock / Windowsill Flower |
|---|---|---|---|
| **Night 1 — Empty Yard** | **MVP** | Simple house porch + empty dirt yard + `Sunflower`, `Ice Flower`, `Electric Vine` + **`Frozen Lightning` & `Storm Bloom`** + **Root-Crusher Boss** | **Glowing Sunflower** on windowsill |
| **Night 2 — Glasshouse Night** | `LATER` | Expanded side greenhouse + **Sneaker** zombies hiding behind planters + `Fire Bloom` & `Solar Flame` | **Crystal Ice / Ember Bud** on windowsill |
| **Night 3 — Stormy Porch** | `LATER` | Rainy dream wind + heavy Adaptive packs + `Shield Root`, `Healing Mushroom` & `Regeneration Barrier` | **Glowing Shield Root** on windowsill |
| **Peaceful Garden Mode** | `LATER` | Endless sunny Day dream with **zero zombies** — just plant, bloom & experiment | Unlocks cozy Sandbox flowerbed |

---

## 6. Why Players Will Remember This (Emotional Micro-Moments)

1. **"Try Again." → Alive on the Windowsill** — Opening with a faded photo & dry dead pot makes waking up to a blooming Sunflower genuinely heartwarming (zero dialogue needed!).
2. **"It Was Empty… I Built This!"** — Starting with bare dirt and personally turning it green before zombies arrive makes you *actually care* about protecting your house.
3. **Touchable `Flicker` & Funny Zombies** — `Flicker` lands gently on your outstretched fingertip during breathers; one zombie tilts its watering can over dry soil before lunging; after the boss falls, **one lone flowerpot rolls to your porch steps and sprouts a smiling white daisy**.
4. **The Morning Firefly Cliffhanger** — As golden sunlight fills your bedroom, a single tiny golden firefly drifts outside the window toward the moonlit greenhouse (`Night 2` tease!).
