# Art Direction, Palette & Meta Quest Technical Budgets

Drop moodboard images, concept sketches, color swatches, and generated storyboard panels into this folder (`02-art-and-audio/references/`).

---

## 1. Visual Style Pillars

- **Colorful Stylized 3D Fantasy** — Hand-painted / clean-gradient look with exaggerated readable shapes.
- **Avoid:** Photorealistic grime, muddy brown-on-brown lighting, noisy 4K micro-textures, heavy real-time shadows.
- **Silhouette First Rule:** Every plant, hybrid, zombie, and boss must be recognizable **purely by silhouette** from 12+ meters away in twilight lighting.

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

## 3. Meta Quest Standalone Asset Budgets *(Target Guidelines)*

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

## 4. Audio Direction & Spatial Spec

- **Format:** Mono `.wav` (`44.1 kHz`) for all 3D spatialized sound effects (required for accurate HRTF directional positioning); Stereo `.ogg` for ambient wind/music beds.
- **Essential Signature Audio Layers:**
  - *Behind-player warnings:* Crisp twig snap, gravel crunch, fast runner panting.
  - *Blaster feedback:* Punchy organic *thwip* + crisp headshot bell pop.
  - *Plant identity:* Harp chime (Sunflower), icy shimmer (Ice Flower), crisp electric crackle (Electric Vine), thunder-glass chord (Frozen Lightning).
  - *Dynamic World:* Calm birdsong/breeze crossfades smoothly into deep purple drone & distant creaking timber during Waves 4–5.
