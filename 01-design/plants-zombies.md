# Plants, Hybrids, Zombies & Boss Cards

> **One-Card Format:** Keep every entry short and easy to compare. Numeric stats are starting placeholders to tune during playtesting.

---

## 1. Base Plant Roster (6 Species)

| Plant | Silhouette & Color | Core Ability | Role | Status |
|---|---|---|---|---|
| **Sunflower** | Tall glowing orange petals, warm smiling core | Generates floating orange **Energy** orbs periodically | Economy | **MVP** |
| **Ice Flower** | Translucent cyan-blue crystal petals, frost mist | Shoots chilling pulse that **slows zombies** | Crowd Control | **MVP** |
| **Electric Vine** | Deep-green twisting tendrils with electric-purple sparks | **Chains electric damage** between nearby zombies | Multi-target DPS | **MVP** |
| **Fire Bloom** | Bold orange-red flame bud with ember ring | Shoots **fireballs** with small splash damage | Heavy DPS | `LATER` *(or swap in for MVP)* |
| **Shield Root** | Thick gnarled roots forming curved bark wall | Creates **protective barrier** blocking damage/rushers | Tank / Defense | `LATER` |
| **Healing Mushroom** | Soft emerald-green cap with floating gentle spores | Periodically **restores player health** inside aura | Support / Sustain | `LATER` |

---

## 2. Hybrid Plant Recipes (Predefined First)

| Hybrid Name | Recipe | Combined Ability | Visual Effect | Status |
|---|---|---|---|---|
| **Frozen Lightning** | `Ice Flower` + `Electric Vine` | Chains **icy electric arcs** that slow AND damage clusters | Sparkling cyan-purple jagged bolts + frost shatter | **MVP** |
| **Solar Flame** | `Fire Bloom` + `Sunflower` | Fires **superheated solar orbs** + bonus energy bursts on kill | Bright gold-orange flare + rising ember vortex | `MVP?` *(confirm in `decisions.md`)* |
| **Regeneration Barrier** | `Shield Root` + `Healing Mushroom` | Durable **living shield wall** that slowly heals itself & nearby player | Deep-green bark interlaced with glowing healing veins | `LATER` |

> **Design Note:** To make 2 hybrids work cleanly inside MVP with only 3 base plants, we can either (a) include `Fire Bloom` as a 4th base plant, **or** (b) add a second recipe using the 3 MVP plants (e.g., `Sunflower` + `Electric Vine` = **Storm Bloom**, which pops energy orbs whenever it zaps!). Decide in [decisions.md](../05-tracking/decisions.md).

---

## 3. Zombie Archetypes (6 Types)

| Zombie | Silhouette & Color | Movement & Behavior | Threat Focus | Counterplay | Status |
|---|---|---|---|---|---|
| **Normal Zombie** | Stylized mossy garden ghoul, faint purple eyes | Steady walk straight toward player | Baseline pressure | Standard shots; farm energy/compost | **MVP** |
| **Runner** | Lean hunched silhouette, glowing orange/purple veins | Sprints rapidly along lane | Surprise & time pressure | Spatial audio check + Ice Flower slow | **MVP** |
| **Plant Destroyer** | Broad bark-clawed brute with purple spore back | Ignores player initially; smashes nearest plants | Breaks defense & economy | Priority target before plants drop | **MVP** |
| **Sneaker** | Low dark-green hooded silhouette | Uses planters/walls as cover before lunging close | Ambush tension | Watch flanking lanterns & movement | `LATER` |
| **Adaptive Zombie** | Standard body with **glowing electric-purple mutation spikes** | Picks counter-behavior from `ZombieAdaptationManager` | Punishes spam | Vary lanes, weapons & hybrids | **MVP** *(modifier)* |
| **Boss Zombie** | Giant multi-phase landmark creature | Unique telegraphed arena attacks | Climax / set-piece | Combine shooting + dodging + hybrids | **MVP** *(Root-Crusher)* |

---

## 4. Boss Card — The Root-Crusher (`MVP` / Ch. 1)

- **Visual:** Towering twisted oak-stump body draped in purple Rotfall spores, glowing orange weak-point cracks inside chest/shoulders.
- **Scale:** ~2.5–3× player height for dramatic VR presence.
- **Phase 1 (100% → 50% HP):**
  - Slow advancing steps + telegraphed ground slam (warning ring on soil).
  - Summons 2–3 Normal Zombies to test player awareness.
  - Chest cracks open after slam → shoot glowing orange core for critical damage.
- **Phase 2 (50% → 0% HP):**
  - Eyes glow bright electric purple; faster charge.
  - Roars purple spore wave down one lane, temporarily weakening un-upgraded plants there.
  - Player wins by combining **weak-point shooting + hybrid slow/chain + lane rotation**.
- **Defeat Payoff:** Bursts into golden pollen; triggers *Thriving* Dawn Bloom across the whole arena.

### Future Boss Slots (`LATER`)
- **Ch. 2:** Hollow Vine-Stalker *(TBD)*
- **Ch. 3:** Spore Conductor *(TBD)*
- **Ch. 4:** The Overgrowth Monarch *(TBD)*
