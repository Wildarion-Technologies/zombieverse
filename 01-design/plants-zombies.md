# Detailed Production Cards — Original Botanical Lanterns, Blight-Husks & Bosses

> **Originality Rule (v5):** **ZERO cartoon smiling flower faces, ZERO brown-coat/flowerpot zombies!** Every creature and plant below has a 100% original silhouette built for this game.  
> Numeric values are **starting tuning baselines** for `ScriptableObjects` inside Unity 6.

---

## 0. Original IP Name Map *(Old Placeholder → Unique ZOMBIEVERSE Name)*

| Role | Original Unique Name | Silhouette Identity |
|---|---|---|
| Economy Plant | **Sun-Lantern Pod** *(formerly Sunflower)* | Curved copper-bark arch holding a glowing amber glass-petal lotus lantern |
| Frost Plant | **Frost-Bell Orchid** *(formerly Ice Flower)* | Three drooping porcelain-teal origami bell blossoms hovering over frost mist |
| Electric Plant | **Coil-Fern Tesla** *(formerly Electric Vine)* | Twin spiraling bronze-emerald fiddlehead ferns around a violet plasma seed |
| Hybrid #1 | **Rime-Arc Spire** *(formerly Frozen Lightning)* | Twisting porcelain frost-bell tower wrapped in crackling copper fern coils |
| Hybrid #2 | **Solar-Coil Lantern** *(formerly Storm Bloom)* | Double-ringed amber lotus orb spinning inside a violet plasma fern cage |
| Basic Enemy | **Moss-Husk Drifter** *(formerly Normal Zombie)* | Tall lean woven-root spirit wearing a cracked ivory ceramic owl-leaf mask |
| Fast Enemy | **Thorn-Skitter** *(formerly Runner)* | Low crouched four-legged bramble/twig runner with amber slit eyes |
| Adaptive Enemy | **Mirror-Prism Husk** *(formerly Adaptive Zombie)* | Driftwood stalker carrying floating translucent shards reflecting your spam color |
| Plant Breaker | **Cairn-Breaker** *(formerly Plant Destroyer)* | Wide stacked river-stone garden-wall golem bound in purple roots |
| Hero Weapon | **Bloom-Caster** *(formerly Seed Blaster)* | Curved walnut-and-brass twin-prong caster with a hovering spinning amber seed-core |

---

## 1. Base Plant Roster (6 Species)

### 1.1 Sunflower — `MVP` *(Economy)*
| Field | Spec |
|---|---|
| **Visual Silhouette** | Tall curved green stem, warm round face, layered bright **orange-gold** petals, subtle sway |
| **Energy Cost / Grow Time** | `25` energy · `2.0s` sprout animation |
| **HP / Targetable?** | `60` HP · Yes (priority target for Plant Destroyers) |
| **Core Ability** | Spits **1 Energy Orb (`+15`)** every `8s` (bounces gently within 1m so player sees & swipes it) |
| **VFX & Audio** | Warm pollen puff + cheerful soft harp chime when orb pops |
| **Quest Budget** | ~600–900 tris · 1 stylized material |
| **Hybrid Pairs** | `Fire Bloom` → **Solar Flame** · `Electric Vine` → **Storm Bloom** (`MVP`) |

### 1.2 Ice Flower — `MVP` *(Crowd Control)*
| Field | Spec |
|---|---|
| **Visual Silhouette** | Geometric **cyan-blue crystal petals**, frosty core hovering slightly inside, drifting chill particles |
| **Energy Cost / Grow Time** | `35` energy · `2.0s` sprout |
| **HP** | `75` HP |
| **Core Ability** | Fires frost shard every `1.8s` within `10m` — `10` dmg + **40% slow for `3s`** |
| **VFX & Audio** | Glossy blue ice rim coats hit zombie · crisp crystalline *tink-shimmer* |
| **Quest Budget** | ~700–1,000 tris · 1 stylized mat + soft additive frost puff |
| **Hybrid Pairs** | `Electric Vine` → **Frozen Lightning** |

### 1.3 Electric Vine — `MVP` *(Chain DPS)*
| Field | Spec |
|---|---|
| **Visual Silhouette** | Coiled deep-green thorny stems wrapped with glowing **electric-purple** nodes & bobbing bulb tip |
| **Energy Cost / Grow Time** | `45` energy · `2.2s` sprout |
| **HP** | `80` HP |
| **Core Ability** | Fires zap every `1.6s` within `9m` — `18` dmg to primary + **chains to 2 nearby zombies** (`12`, `8` dmg) |
| **VFX & Audio** | Snappy jagged line-renderer bolt (pooled!) · punchy electric *zzzt* |
| **Quest Budget** | ~800–1,100 tris · 1 mat |
| **Hybrid Pairs** | `Ice Flower` → **Frozen Lightning** · `Sunflower` → **Storm Bloom** (`MVP`) |

### 1.4 Fire Bloom — `LATER` *(or swap in for MVP)* *(Heavy Burst DPS)*
| Field | Spec |
|---|---|
| **Visual Silhouette** | Bold tulip-like dark stem holding a floating **bright orange-red flame bud** |
| **Energy Cost / Grow Time** | `50` energy · `2.5s` sprout |
| **HP** | `75` HP |
| **Core Ability** | Lobs fireball every `2.4s` within `12m` — `35` direct + `15` splash (`2.5m` radius) |
| **VFX & Audio** | Trailing ember arc + warm fiery pop *fwoosh* |
| **Hybrid Pairs** | `Sunflower` → **Solar Flame** |

### 1.5 Shield Root — `LATER` *(Physical Barrier Tank)*
| Field | Spec |
|---|---|
| **Visual Silhouette** | Wide curved wall of interlocked gnarled roots laced with glowing green bark veins |
| **Energy Cost / Grow Time** | `40` energy · `2.5s` sprout |
| **HP** | `240` HP *(high durability wall)* |
| **Core Ability** | Blocks melee zombies & Runners physically in its lane, forcing them to chew through |
| **VFX & Audio** | Bark chips fly on hit + deep woody *thud* |
| **Hybrid Pairs** | `Healing Mushroom` → **Regeneration Barrier** |

### 1.6 Healing Mushroom — `LATER` *(Sustain Support)*
| Field | Spec |
|---|---|
| **Visual Silhouette** | Plump glowing **emerald-green cap** with soft pulsing spots releasing rising gentle spores |
| **Energy Cost / Grow Time** | `45` energy · `2.2s` sprout |
| **HP** | `70` HP |
| **Core Ability** | Emits gentle aura pulse every `5s`: restores **`+8` player HP** and **`+10` HP** to adjacent plants |
| **VFX & Audio** | Rising soft green sparkles + warm breathy flute chime |
| **Hybrid Pairs** | `Shield Root` → **Regeneration Barrier** |

---

## 2. Hybrid Plant Recipes (Fused Species)

| Hybrid Name | Recipe | Fusion Cost | Combined Ability | Visual Upgrade | Audio Signature | Scope |
|---|---|---|---|---|---|---|
| **Frozen Lightning** | `Ice Flower` + `Electric Vine` | `30` energy *(spark pinch)* | Every `1.5s`, fires jagged **icy-electric arc**: `28` dmg, **chains up to 4 zombies**, applies **50% slow + brittle (`+20%` blaster dmg)** for `3s`! | Taller intertwined crystal-vine spiral flashing cyan + electric purple | Glass-crack + crisp thunder snap | **MVP** |
| **Solar Flame** | `Fire Bloom` + `Sunflower` | `35` energy | Every `2.2s`, launches blazing **solar orb** (`45` splash dmg) + enemies killed by it burst **bonus `+10` Energy**! | Radiant golden sun-crown petals orbiting floating fireball | Deep warm flare + bright coin shimmer | `LATER` *(Ch. 2)* |
| **Regeneration Barrier** | `Shield Root` + `Healing Mushroom` | `35` energy | `300` HP living wall that **self-heals `+15` HP/s** and restores **`+6` player HP** every `4s`! | Massive moss-emerald arch glowing with soft soothing pulse veins | Low mossy hum + gentle bell pulse | `LATER` *(Ch. 3)* |
| **Storm Bloom** | `Sunflower` + `Electric Vine` | `25` energy | Every `1.8s`, zaps 2 enemies (`16` dmg) and **drops `+10` Energy Orb every 3rd kill**! | Golden glowing sunflower ringed by tiny arcing purple petals | Upbeat zap + sparkly chime | **MVP** |

---

## 3. Zombie Archetypes (6 Types)

| Archetype | Height / Scale | HP | Speed | Target Priority | Behavior & Key Telegraph | Reward | Scope |
|---|---|---|---|---|---|---|---|
| **Normal Zombie** | `1.7m` | `60` | `1.4 m/s` | **House Door** (or nearby Player) | Steady mossy shambler with flowerpots/watering cans (briefly tilts can humorously before lunging!) | `+8` Energy · `100` Score | **MVP** |
| **Runner** | `1.6m` | `40` | `3.2 m/s` | **House Door** / Player | Low hunched sprinter; sharp gravel crunch + raspy pant | `+12` Energy · `150` Score | **MVP** |
| **Plant Destroyer** | `2.0m` | `130` | `1.2 m/s` | **Defensive Plants first!** | Wide bark-clawed brute with purple spore hump; raises claws with 0.6s windup before smashing | `+18` Energy · `250` Score | **MVP** |
| **Sneaker** | `1.5m` | `55` | `2.2 m/s` | Flanks behind player | Ducks behind mid-ring planters/walls; eyes glint briefly before dashing between cover | `+16` Energy · `220` Score | `LATER` |
| **Adaptive Modifier** | *Overlay* | `+20%` | `+10%` | Selected by AI counters | Adds **glowing electric-purple shoulder crystals** (and optional wooden cap for anti-headshot counter) | `+5` bonus Energy | **MVP** *(mod)* |
| **Boss Zombie** | `4.5–5.5m` | *See Sec. 4* | Variable | Multi-phase scripted | Giant landmark encounter with clear telegraphed weak points | Massive burst + Unlock | **MVP** *(Root-Crusher)* |

---

## 4. Detailed Boss State Machine — **The Root-Crusher** (`MVP` / Ch. 1)

- **Silhouette:** Towering `4.8m` corrupted oak-stump golem draped in electric-purple spore fungus; massive mossy slam fists; armored chest plates shielding a blazing **orange Heart-Core weak point**.
- **Baseline Total HP:** `900` HP *(scales easily for future Endless tiers)*.
- **Damage Multiplier:** Bark armor = `0.5×` · Glowing orange chest core = **`2.0×` Critical**.

### Phase 1 (`900 → 450 HP` · 100%–50%)
| State | Duration | Behavior | Telegraph | Player Counterplay |
|---|---|---|---|---|
| **Entrace Smash** | `4.0s` | Splinters through North hedge with leaf burst, roars | Lanterns flip purple + ground rumble | Track position, prepare first shots |
| **Heavy Stomp Walk** | `4–6s` | Advances slowly down courtyard (`0.8 m/s`) | Slow bass footsteps | Keep distance; let **Frozen Lightning** slow legs |
| **Ground Slam** | `2.2s` | Raises both fists high → slams down sending short shockwave | **Bright orange ground arc** lights up `1.2s` before impact | Step/sidestep clear; bark chest plates swing **open** for `3.0s`! |
| **Exposed Core Window** | `3.0s` | kneels slightly breathing hard, orange core glows bright | Hissing steam + warm glow + open pose | **DUMP blaster shots into orange core** for `2.0×` crits! |
| **Summon Call** | Once at `675 HP` | Slams chest, spawns 2 Normal Zombies from `E`/`W` | Side gates flash briefly | Quick 360° check to stay safe |

### Phase Transition (`450 HP` · 50%)
- Roars upward (`2.5s` brief stagger), eyes flare bright **electric purple**, spore crystals erupt along shoulders.

### Phase 2 (`450 → 0 HP` · 50%–0%)
| State | Behavior | Telegraph | Player Counterplay |
|---|---|---|---|
| **Spore Lane Roar** | Fires visible violet spore cone across 1 plant lane, temporarily slowing affected plants by 50% for `6s` | Chest glows purple `1.5s` before roar | Shoot open mouth/core to interrupt OR rely on second healthy lane |
| **Faster Slam Combo** | Quicker stride (`1.3 m/s`) + slightly wider shockwave arc | Stronger orange arc + higher bass slam | Sidestep + keep hybrid slow/zap ticking + punish `3.0s` open chest |
| **Defeat Sequence (`0 HP`)** | Freezes `0.4s` → cracks radiate golden light → explodes into golden pollen triggering **Dawn Bloom** (one lone flowerpot rolls to your porch and sprouts a smiling daisy!) | Triumphant audio swell | Watch the yard bloom → wake up in your Bedroom! |

### Later Boss Concepts (`LATER`)
- **Ch. 2 — Hollow Vine-Stalker:** Agile spider-vine ambush boss hiding behind glasshouse pillars; player lights lanterns to reveal weak spots.
- **Ch. 3 — Spore Conductor:** Towering storm-rod brute channeling electric-purple arcs across rain terraces; destroy floating spore coils while behind **Regeneration Barriers**.
- **Ch. 4 — The Overgrowth Monarch:** 3-phase crater titan combining summons, terrain spore zones, and full multi-hybrid synergy checks.
