# Windows PC + Quest 2 Unity 6 Setup Checklist (Free Tools First)

> **Your Setup:** **Windows PC** (primary Unity 6 & Quest Link machine) · **Mac mini** (docs, Blender, video editing, Git) · **Meta Quest 2** (`72 Hz` target) · **100% Free Tools**.

---

## 1. Free Tool Stack (`$0`)

| Tool | Use | Where to Install |
|---|---|---|
| **Unity Hub + Unity 6 LTS (Personal — Free)** | Game engine & C# VR build | Windows PC |
| **Android Build Support** *(SDK, NDK, OpenJDK — bundled inside Unity Hub)* | Builds `.apk` directly for Meta Quest 2 | Windows PC |
| **Meta Quest Link PC App** | Instant live Play-in-Editor testing on Quest 2 via USB-C cable or Air Link | Windows PC |
| **SideQuest (Desktop App)** | Sideload `.apk` builds, test easily & publish free community builds | Windows PC or Mac mini |
| **Blender** | Create/edit stylized 3D models & decimate polys for Quest 2 | Mac mini or Windows PC |
| **Mixamo** | Free zombie rigging & animations | Browser |
| **Audacity** | Trim & convert audio to Mono `.wav` (3D spatial) / Stereo `.ogg` | Mac mini or Windows PC |
| **Git + GitHub Desktop** *(optional)* | Sync repo between Mac mini & Windows PC | Both |

*(Free SFX sources: Freesound.org CC0, Kenney.nl, Sonniss GDC bundles — **log every asset** in [license-log.md](../02-art-and-audio/license-log.md)!)*

---

## 2. Step-by-Step Unity 6 Setup (On Your Windows PC)

1. **Pull the repo** on your Windows PC:
   ```bash
   git clone https://github.com/kaushalboii/zombieverse.git
   ```
2. **Install Unity 6 LTS** via Unity Hub with these modules checked:
   - [x] **Android Build Support**
   - [x] **OpenJDK**
   - [x] **Android SDK & NDK Tools**
   - [x] **Microsoft Visual Studio Community** *(or VS Code with C# Dev Kit)*
3. **Create the Unity Project** inside `zombieverse/03-game/`:
   - Template: **Universal 3D (URP)** *(or **VR Core** template if shown — URP 3D is cleanest)*
   - Location: `...\zombieverse\03-game`
   - *(Note: `.gitignore` at the repo root already ignores `Library/`, `Temp/`, `Builds/`, and `.apk`!)*
4. **Install Essential Free Packages** (`Window → Package Manager`):
   - **OpenXR Plugin**
   - **XR Plugin Management**
   - **XR Interaction Toolkit** *(+ Starter Assets sample)*
   - **Meta XR Core SDK** *(optional — adds Quest-specific perf/audio helpers)*
   - **TextMeshPro** *(crisp diegetic world numbers)*
5. **Configure Android / Quest 2 Settings** (`Edit → Project Settings → XR Plug-in Management`):
   - **PC Tab (for Quest Link testing):** Enable **OpenXR** + check **Meta Quest Support** / Oculus Touch controller profile.
   - **Android Tab (for standalone Quest 2 APK):** Enable **OpenXR** + add **Oculus Touch Controller Profile** + **Meta Quest Feature Group**.
   - `Player Settings → Android`:
     - Minimum API Level: **Android 10 (API 29)** or **12L (API 32)** per Unity 6 OpenXR requirement
     - Scripting Backend: **IL2CPP**
     - Target Architectures: **ARM64** *(uncheck ARMv7)*
     - Texture Compression: **ASTC**
     - Color Space: **Linear**
     - Graphics API: **Vulkan** *(or OpenGLES3 fallback if needed)*
6. **Enable Developer Mode on Quest 2** *(one-time)*:
   - Phone Meta Horizon app → Devices → Quest 2 → Headset Settings → Developer Mode **ON**.
   - Connect USB-C cable → allow USB debugging inside headset → run `Build And Run`!

---

## 3. Recommended Mac Mini ↔ Windows PC Workflow

- **On Mac mini:** Edit docs (`01-design/`), sketch/edit `.blend` assets in `02-art-and-audio/`, edit Shorts/Reels, manage GitHub issues & Discord.
- **On Windows PC:** Unity 6 development (`03-game/`), Quest Link live testing, Quest 2 `.apk` builds & profiling.
- **Sync:** `git pull` before starting work on either machine, `git commit && git push` when done!
