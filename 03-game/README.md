# Unity 6 Technical Architecture (`03-game/`)

> **Status:** Not initialized yet — intentionally waiting until Phase 0 design review in [01-design/](../01-design/story-and-world.md) and [05-tracking/decisions.md](../05-tracking/decisions.md) are confirmed.

---

## 1. Core Stack & Recommended Packages

| Layer | Technology / Package | Why |
|---|---|---|
| **Engine** | Unity 6 LTS + C# | Stable XR tooling, performance improvements, modern URP |
| **Render Pipeline** | URP *(Universal Render Pipeline — Quest-tuned)* | Best standalone Quest performance + clean stylized shaders |
| **VR Standard** | OpenXR + Meta XR SDK *(or Oculus XR feature group)* | Future-proof cross-headset support + Quest-specific optimizations |
| **VR Interactions** | XR Interaction Toolkit (XRI) | Reliable grab, holster, socket & ray interactions |
| **Spatial Audio** | Meta XR Audio SDK *(or Unity built-in spatializer)* | Accurate behind-the-head 360° zombie audio cues |
| **Data & Config** | `ScriptableObjects` | Designers tweak plant/zombie/wave stats without editing code |
| **Performance** | Unity `ObjectPool<T>` | Zero mid-wave GC spikes for bullets, orbs, zombies & VFX |
| **Saves (v1.0)** | Local JSON (`Application.persistentDataPath`) | Fast, reliable, offline-first progression |

---

## 2. Planned `Assets/` Layout

```text
03-game/
├── Assets/
│   ├── Art/ (Characters, Zombies, Plants, Weapons, Environment)
│   ├── Animations/
│   ├── Audio/ (SFX_3D, Ambient, Music)
│   ├── Data/ (ScriptableObjects: Plants, Hybrids, Zombies, Waves, Upgrades)
│   ├── Materials/
│   ├── Prefabs/ (Player, Weapons, Plants, Zombies, VFX, UI)
│   ├── Scenes/ (Bedroom_Hub, GardenArena)
│   ├── Scripts/ (Core, Player, Weapons, Zombies, Plants, AI, Waves, Progression, UI)
│   ├── UI/
│   └── Settings/ (URP Quest Asset, OpenXR Settings, Input Actions)
└── ProjectSettings/
```

---

## 3. ScriptableObject Data Schemas (Data-Driven Design)

| Asset Type | Key Fields |
|---|---|
| `PlantConfig` | `id`, `displayName`, `energyCost`, `maxHp`, `growDuration`, `attackRange`, `attackCooldown`, `damage`, `slowFactor`, `chainCount`, `prefab`, `seedIcon`, `isMvp` |
| `HybridRecipe` | `plantA`, `plantB`, `fusionCost`, `resultPlantConfig`, `fusionVfxPrefab`, `fusionSfx` |
| `ZombieConfig` | `id`, `displayName`, `maxHp`, `moveSpeed`, `attackDamage`, `energyReward`, `scoreReward`, `prioritizePlants`, `prefab` |
| `WaveConfig` | `waveNumber`, `targetDuration`, `spawnEntries[]`, `allowedGates[]`, `allowAdaptation`, `breatherDuration` |
| `WeaponConfig` | `damage`, `headshotMultiplier`, `fireRate`, `maxCharge`, `coolDuration`, `recoilHapticStrength` |

---

## 4. Core C# Scripts & Responsibilities

| Script | Responsibility | Talks To |
|---|---|---|
| `GameEvents` *(Static Event Bus)* | Decoupled notifications (`OnZombieKilled`, `OnEnergyChanged`, `OnPlantFused`, `OnWaveCompleted`) | All managers |
| `VRPlayerController` | XR Rig height calibration, seated/standing mode, snap turn, hit vignette | `Input`, `SaveManager` |
| `VRWeaponController` | Trigger input, fire cadence, blaster charge bar, recoil haptics, holster | `ProjectilePool`, `GameEvents` |
| `ProjectileController` | Pooled projectile ray/step movement, headshot vs body detection, hit VFX | `ZombieAIController`, `BossController` |
| `ObjectPoolManager` | Centralized pooling for projectiles, orbs, zombies, frost/zap VFX | Spawners, weapons, plants |
| `ZombieAIController` | State machine (`Spawning → Moving → Attacking → Staggered → Dead`), slow/brittle buffs | `PlantGrowthController`, `VRPlayerController` |
| `ZombieAdaptationManager` | Tracks 5 local player telemetry counters per wave & outputs wave modifiers | `WaveDirector`, `ZombieSpawner` |
| `ZombieSpawner` | 360° spawning across `N/E/S/W` gates with lantern telegraph flashes | `ObjectPoolManager`, `WaveDirector` |
| `PlantPlacementController` | Belt seed grabbing, soil ring highlight, toss/snap placement | `EnergyManager`, `PlantFusionManager` |
| `PlantGrowthController` | Sprout animation, targeting, attack/orb ticks, health & droop states | `ObjectPoolManager`, `ZombieAIController` |
| `PlantFusionManager` | Checks adjacent pairs against `HybridRecipe[]`, shows bridge spark, runs fusion animation | `PlantGrowthController`, `GameEvents` |
| `WaveDirector` | Drives Waves 1–5, 30s breather, triggers Boss Wave 5 & victory/fail transitions | `ZombieSpawner`, `GardenEvolutionManager` |
| `BossController` | Root-Crusher Phase 1 & Phase 2 state machine, chest core exposure, lane spore roar | `WaveDirector`, `GardenEvolutionManager` |
| `DreamTransitionController` | Eyelid blink fade between `Bedroom_Hub` ↔ `GardenArena`, Victory / Nightmare wake-up & `Application.Quit()` | `WaveDirector`, `SaveManager` |
| `HouseDoorController` | Tracks House Door HP (`100` max), cracks/lantern warning states, triggers Nightmare fail on `0` | `ZombieAIController`, `DreamTransitionController` |
| `WindowsillTrophyManager` | Unlocks & displays glowing Dream Flowers on the `Bedroom_Hub` windowsill after each win | `SaveManager` |
| `GardenEvolutionManager` | Smoothly interpolates `Day → Dusk → Night → Dawn Bloom` (grass spread, sky, fog, porch lantern) | `GameEvents` |
| `SaveManager` | Reads/writes local JSON (best score, wave record, discovered hybrids, upgrades, comfort prefs) | `VRPlayerController`, Score Totem |
