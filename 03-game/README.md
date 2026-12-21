# Unity 6 Project (`03-game/`)

> **Not created yet — intentionally!** Complete Phase 0 design review in [01-design/](../01-design/story-and-world.md) and lock [05-tracking/decisions.md](../05-tracking/decisions.md) before initializing Unity 6 here.

## Planned Tech Stack
- **Unity 6** + **C#**
- **OpenXR** (cross-headset VR support)
- **Meta XR SDK** (Quest-specific optimization & features)
- **XR Interaction Toolkit** (grab/plant interactions where appropriate)
- **ScriptableObjects** (plant, hybrid recipe, zombie, wave, weapon configs)
- **Object Pooling** (projectiles, zombies, VFX, energy orbs)
- **Local Save System** (offline-first progression)

## Planned `Assets/` Layout
```text
03-game/
├── Assets/
│   ├── Art/ (Characters, Zombies, Plants, Weapons, Environment)
│   ├── Animations/
│   ├── Audio/
│   ├── Materials/
│   ├── Prefabs/
│   ├── Scenes/ (MainMenu, Tutorial, GardenArena, BossArena)
│   ├── Scripts/ (Player, Weapons, Zombies, Plants, AI, Waves, Progression, UI)
│   ├── UI/
│   └── Settings/
└── ProjectSettings/
```

## Core C# Scripts Map
| Script | Responsibility |
|---|---|
| `VRPlayerController` | Player rig and headset tracking |
| `VRWeaponController` | Shooting, trigger input, haptics, recoil |
| `ProjectileController` | Pooled projectile movement and hit detection |
| `ZombieAIController` | Individual enemy state machine and behaviors |
| `ZombieAdaptationManager` | Tracks player habits and picks counter-behaviors |
| `ZombieSpawner` | 360° directional spawning around the garden |
| `PlantPlacementController` | Physical seed grabbing and planting in VR |
| `PlantGrowthController` | Growth stages, visuals, and active abilities |
| `PlantFusionManager` | Detects pairs and executes hybrid plant recipes |
| `WaveDirector` | Wave pacing, composition, and escalation |
| `BossController` | Multi-phase boss mechanics and weak points |
| `GardenEvolutionManager` | Visual/mechanical world changes over time |
| `SaveManager` | Local offline progression and settings storage |
