# Decisions Log & Production Setup Guide

> **One Source of Truth.** Record major project choices here so you (and AI assistants) never lose track of what's locked vs. still open.

---

## Open Decisions (`[TBD]` — Fill These In First)

| # | Decision | Options | Your Choice | Status |
|---|---|---|---|---|
| **1** | **Target Headset** | Quest 2 / Quest 3 / Quest 3S / Quest Pro / Not purchased yet | `[TBD]` | Open |
| **2** | **Development Computer** | Mac mini (Apple Silicon) / Mac mini (Intel) / Windows PC / Other | `[TBD]` | Open |
| **3** | **Development Team** | Solo + AI / Small team / Hiring contractors | `[TBD]` | Open |
| **4** | **Budget Tier** | Lowest possible (free tools first) / Small budget / Professional investment | `[TBD]` | Open |
| **5** | **Final Primary Goal** | Commercial downloads & revenue / Free community game / Build a VR studio | `[TBD]` | Open |
| **6** | **Meta Horizon Eligibility** | Earlier dashboard showed regional availability issue — verify org & store eligibility early | `[TBD]` | **Action Required** |
| **7** | **Final Working Title** | Keep `ZOMBIEVERSE` or rename after trademark/store check | `ZOMBIEVERSE` (working) | Open |
| **8** | **MVP Base Plants & 2nd Hybrid** | **Option A:** 3 base (`Sunflower` + `Ice Flower` + `Electric Vine`) → `Frozen Lightning` + `Storm Bloom`<br>**Option B:** 4 base (add `Fire Bloom`) → `Frozen Lightning` + `Solar Flame` | `[TBD]` | Open |
| **9** | **Guide Companion Mascot?** | **Yes** (`Sprout/Flicker` tiny floating firefly-bud for Waves 1–2) / **No** (pure glowing world cues) | `[TBD]` | Open |
| **10** | **Story Tone Slider** | Lighter & Funnier / Balanced Adventure *(default)* / Darker & Tense | `[TBD]` | Open |

---

## Quick Guide: What Each Setup Choice Actually Affects

### 1. Target Headset
- **Quest 2** → Strictest GPU/CPU budget (`72 Hz` target); great baseline because if it runs great on Quest 2, it flies on Quest 3 & 3S!
- **Quest 3 / 3S** → ~2× GPU headroom (`90 Hz` target), sharper visuals & future mixed-reality (MR) possibility where zombies enter *your real room*.

### 2. Development Computer
- **Mac mini (Apple Silicon)** → Great for Unity 6 + Android/Quest APK builds & Blender, **no native PCVR Link** preview (test directly on headset via USB build or Quest Link alternatives; Steam PCVR build needs Windows/cross-platform planning later).
- **Windows PC (with VR GPU)** → Instant Play-in-Editor headset testing via Link + easiest path for future Steam PC VR.

### 3. Budget Tier
- **Lowest ($0–$100)** → Unity Personal (free), Blender, Mixamo, free CC0/Asset Store packs (check licenses carefully!), organic Shorts/Reels marketing.
- **Small ($100–$500)** → Adds polished stylized asset/audio bundles, domain name, possible LLC/org verification or small creator gifts.
- **Pro Investment ($500+)** → Custom 3D hero models, commissioned audio/music, trailer editing, targeted launch marketing.

### 4. MVP Plant Choice (Decision #8)
- **Option A (`Sunflower` + `Ice Flower` + `Electric Vine`)** keeps MVP leaner (only 3 plant models to build/animate!) while still delivering 2 exciting hybrids (`Frozen Lightning` + `Storm Bloom`).
- **Option B (add `Fire Bloom`)** matches your original blueprint's exact hybrid (`Solar Flame`) with 1 extra plant model to build.

---

## Locked Decisions Log

| Date | Decision | Reason |
|---|---|---|
| 2026-12-21 | Use **Unity 6 + C# + OpenXR + URP** | Cross-headset future-proofing & standalone Quest performance |
| 2026-12-21 | **Stylized 3D fantasy** art direction (`Deep Green` / `Electric Purple` / `Orange`) | Distinctive brand identity + efficient Quest rendering |
| 2026-12-21 | **Offline-first** MVP with local JSON saves & local adaptive AI | Zero cloud costs or internet dependency for v1.0 |
| 2026-12-21 | **Design-first workflow** (`01-design/` locked before `03-game/`) | Guarantees a cohesive, polished 10-minute playable VR slice |
| 2026-12-21 | GitHub repo hosted at `kaushalboii/zombieverse` | Single organized home for docs, tracking, issues & future Unity code |
