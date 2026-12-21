# Art Direction, Palette & Meta Quest Technical Budgets

Drop moodboard images, concept sketches, color swatches, and generated storyboard panels into this folder (`02-art-and-audio/references/`).

---

## 1. Visual Style Pillars & Originality Rule *(Zero Look-Alikes!)*

- **100% Original IP Rule:** **NO cartoon smiling faces on plants, NO brown-coat/flowerpot/conehead zombies, NO straight rectangular PvZ grass grid.** Every silhouette must be unmistakably unique to this game!
- **Internal Reference Only:** Generated concept/lineup images guide our Blender modeling and color mood only — **every shipped 3D model, texture, SFX, logo & screenshot must be originally authored.**
- **Signature Visual Aesthetic:** Storybook bioluminescent 3D fantasy (*hanging glass-petal botanical lanterns + cracked ceramic-mask Blight-Husks + twin-prong Bloom-Caster + semi-circular sunken moon-garden*).
- **Avoid:** Photorealistic grime, muddy brown-on-brown lighting, noisy 4K micro-textures, heavy real-time shadows.
- **Silhouette First Rule:** Every plant, hybrid, husk, and boss must be recognizable **purely by silhouette** from 12+ meters away in twilight lighting.

---

## 2. Official Color Palette *(Starting Hex Targets)*

| Role | Color Name | Hex | Usage |
|---|---|---|---|
| **Primary World** | Deep Sanctuary Green | `#1B4D3E` | Hedges, healthy foliage, main arena base |
| **Secondary World** | Fresh Moss Green | `#3A7D44` | Grass highlights, sprouting leaves, friendly UI accents |
| **Warm Energy / UI** | Solar Orange | `#F28C28` | Sunflowers, energy orbs, lantern calm glow, boss weak points |
| **Energy Highlight** | Golden Pollen | `#FFC857` | Dawn Bloom, critical sparkles, orb halos |
| **Threat / Corruption** | Electric Purple | `#8A2BE2` | Rotfall rifts, adaptive crystals, creeping ground veins |
| **Frost Element** | Crystal Cyan | `#4ADEDE` | Ice Flower petals, Frozen Lightning frost shards |
| **Ground Neutral** | Warm Slate Soil | `#2F2A33` | Courtyard stone paths, dark soil rings (high contrast base) |

---

## 3. Quest 2 Look-Dev Secrets (`72 Hz` Without Heavy Graphics!)

1. **Baked Soft Lighting + 1 Dynamic Sun Light:** Bake cozy shadows/AO onto the bedroom walls, wooden cottage, fence, and hedges (`0` runtime cost!). Only the player, zombies, and particles use dynamic lighting.
2. **Shared Gradient Palette Atlas (`256×256`):** Paint props, plants, and zombies using **1–2 crisp gradient/palette atlas textures** instead of dozens of heavy `2K` files → cohesive Pixar-like look, tiny APK, ultra-low draw calls.
3. **Fake Rim Glow Instead of Heavy Bloom:** Skip expensive full-screen URP Bloom on Quest 2. Add a lightweight unlit Fresnel rim glow on orange weak points, cyan frost, and purple crystals — *glows crisply at `72 Hz`!*
4. **Dirt → Green Lawn Blend Shader (`0.0 → 1.0`):** One float parameter smoothly ripples dead brown soil into bright green grass as each seed is planted!
5. **Contrast Hierarchy (Zero Visual Mud):** Calm cool-dark greens (`#1B4D3E`) for background hedges, muted slate-brown (`#2F2A33`) for soil, **saturated bright Orange / Cyan / Electric Purple** only on interactive gameplay elements!

---

## 4. Meta Quest 2 Standalone Asset Budgets *(Target Guidelines)*

| Asset Type | Max Triangles | Texture Size | Material / Shader Rule |
|---|---|---|---|
| **Base Plant** | `600 – 1,200` tris | `512×512` (or shared atlas) | Single URP Simple Lit / stylized unlit-ramp shader |
| **Hybrid Plant** | `1,200 – 2,200` tris | `512×512` – `1024×1024` | Shared atlas + minimal emissive pulse |
| **Normal / Runner Zombie** | `1,500 – 2,800` tris | `512×512` – `1024×1024` | Skinned mesh, GPU instancing friendly where possible |
| **Plant Destroyer** | `2,500 – 4,000` tris | `1024×1024` | Distinct chunky silhouette + emissive spore back |
| **Root-Crusher Boss** | `6,000 – 10,000` tris | `1024×1024` – `2048×2048` | Single boss on screen; emissive orange weak core |
| **Seed Blaster (Hero)** | `1,500 – 3,000` tris | `1024×1024` | Always up close — invest detail in barrel & crystal bar |
| **Courtyard Arena Total** | `< 80,000` tris visible | Shared `1024–2048` trim/atlas | Baked lightmaps + minimal dynamic lights |

### Global Quest Performance Targets
- **Frame Rate:** Locked `72 Hz` (Quest 2 baseline) / `90 Hz` (Quest 3 / 3S stretch)
- **Draw Calls:** Target `< 120` per eye (static batching + texture atlases + object pooling)
- **Real-Time Lights:** `1` directional Sun/Moon light + subtle baked lightmaps *(avoid stacking dozens of dynamic point lights!)*
- **Post-Processing:** Keep super lean — prefer emissive shaders & billboard glow sprites over heavy full-screen bloom.

---

## 5. Audio & "Juice" Haptic Matrix *(Free CC0 SFX via Freesound + Audacity)*

- **Format:** Mono `.wav` (`44.1 kHz`) for all 3D spatialized sound effects (required for accurate HRTF directional positioning); Stereo `.ogg` for ambient wind/music beds.

| Moment | Visual Juice | Audio Layer | Haptic Feel |
|---|---|---|---|
| **Plant Seed** | Dirt pop + bouncy squash-stretch (`1.15× → 1.0×`) | Soft soil *thump* + rising 4-note wooden marimba | Warm soft pulse (`0.25`) |
| **Shoot Blaster** | Quick barrel kick + golden leaf puff | Snappy organic *thwip* + crisp glass chime on headshot | Tight recoil tick (`0.45`, `45ms`) |
| **Hybrid Fusion** | Plants spiral up + `0.08s` hitstop flash + arc crackle | Rising synth swell → glass-crack + thunder pop | Dual-controller wave (`0.2 → 0.9`) |
| **Behind/Side Threat** | `Flicker` zips near lane + lantern flips purple | **Mono 3D HRTF** twig snap & gravel crunch! | Urgent tap if `< 2.5m` |
| **Boss Weak-Point Hit** | Orange spark burst + white rim flash | Deep resonant bell ring | Punchy bass pop (`0.7`) |
| **Morning Wake Up** | Eyelid blink fade + dust motes in sunbeam | Soft birdsong + gentle music-box chord | Warm gentle flutter |

- **Dynamic Mood:** Calm birdsong/breeze crossfades smoothly into low purple drone & creaking timber during Waves 4–5, then blooms into triumphant sunrise music at Dawn Bloom!
