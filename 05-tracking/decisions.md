# Decisions Log & Production Setup

> **One Source of Truth.** Every major choice is recorded here so you (and AI assistants) always know what is locked vs. still pending.

---

## Locked Production Setup *(Confirmed 2026-12-21)*

| # | Decision | Locked Choice | Practical Impact |
|---|---|---|---|
| **1** | **Target Headset** | **Meta Quest 2** | Lock performance at **`72 Hz` standalone** baseline (if it flies on Quest 2, it runs effortlessly on Quest 3/3S later!). |
| **2** | **Development Computers** | **Windows PC (good GPU & storage)** + **Mac mini** | **Windows PC** = primary Unity 6 VR dev, live Quest Link playtesting & builds (+ easy future Steam PCVR). **Mac mini** = design docs, Blender modeling, GitHub management, Shorts/Reels editing. |
| **3** | **Development Team** | **Solo + AI Developer** | Keep scope laser-focused on the 10-minute MVP; automate boilerplate & lean on modular ScriptableObjects. |
| **4** | **Budget Tier** | **Free tools first (`$0` start)** | Unity 6 Personal, Blender, Mixamo, Audacity, CC0/free Asset Store packs (all logged in `license-log.md`), GitHub, Discord, organic clips. |
| **5** | **Primary Goal (Now)** | **Free Community Game** | Build players, testers, feedback & community first on SideQuest + itch.io (+ free Meta Horizon once eligible). Optional monetization stays `LATER`. |
| **8** | **MVP Plants & 2nd Hybrid** | **Option A (Lean Solo Default):** `Sunflower` + `Ice Flower` + `Electric Vine` → **`Frozen Lightning`** + **`Storm Bloom`** | Only 3 base plant models to build/animate for MVP while still delivering 2 fun hybrids (`Fire Bloom` / `Solar Flame` saved for Ch. 2). |
| **9** | **Guide Mascot** | **Yes — `Flicker` (tiny golden firefly-bud, Waves 1–2 only)** | Gives zero-text VR onboarding for first-time players without cluttering menus. |
| **10** | **Story Tone** | **Balanced Adventure** | Colorful comic-fantasy tension — welcoming, clip-worthy, never depressing horror. |

---

## Still Open (`Action Required` / Check Before Launch)

| # | Item | Next Action | Status |
|---|---|---|---|
| **6** | **Meta Horizon Store Eligibility** | Re-check developer org verification & regional availability on your Meta dashboard. **SideQuest + itch.io** are ready immediately for free community releases regardless. | **Action Required** |
| **7** | **Final Title & Trademark Check** | Confirm `ZOMBIEVERSE` has no conflicts across Meta Horizon, SideQuest, Steam, and domains before public launch trailer. | Open (Working Title) |

*(Want to change #8, #9, or #10? Edit this table anytime — easy to swap before Unity implementation starts!)*

---

## Decision History Log

| Date | Decision | Reason |
|---|---|---|
| 2026-12-21 | Use **Unity 6 + C# + OpenXR + URP** | Cross-headset future-proofing & standalone Quest 2 performance |
| 2026-12-21 | **Stylized 3D fantasy** art direction (`Deep Green` / `Electric Purple` / `Orange`) | Distinctive identity + fast Quest 2 rendering |
| 2026-12-21 | **Offline-first** MVP with local JSON saves & local adaptive AI | Zero cloud bills or backend complexity for a free solo v1.0 |
| 2026-12-21 | **Design-first workflow** (`01-design/` locked before `03-game/`) | Keeps scope focused on a great 10-minute playable VR slice |
| 2026-12-21 | Confirmed **Quest 2**, **Windows PC + Mac mini**, **Solo + AI**, **Free tools**, **Free community game** | Locked production setup; ready for Phase 1 Unity setup on Windows |
| 2026-12-21 | Selected **Option A MVP plants** (`Frozen Lightning` + `Storm Bloom`), **`Flicker` guide**, **Balanced Adventure tone** | Leanest high-impact MVP for solo dev — swap anytime before Week 10 |
| 2026-12-21 | **Narrative locked (v3):** Cozy **Bedroom Hub** → Sleep → **Empty House Garden (Day Bloom)** → **Night First-Person PvZ Defense** → **Wake Up w/ Windowsill Flower & Exit** | Simpler, instantly relatable in 3 seconds, stronger viral hook, and easier for solo Quest 2 dev! |
| 2026-12-21 | **100% Original Visual IP Pivot (v5):** *Botanical Lanterns* (`Sun-Lantern Pod`, `Frost-Bell Orchid`, `Coil-Fern Tesla`, `Rime-Arc Spire`, `Solar-Coil Lantern`), *Blight-Husks* (`Moss-Husk Drifter`, `Thorn-Skitter`, `Mirror-Prism Husk`, `Cairn-Breaker`), twin-prong **`Bloom-Caster`**, **curved semi-circular moon-garden** | Zero look-alikes to *Plants vs. Zombies* — unmistakable original brand safe for public/commercial release! |
