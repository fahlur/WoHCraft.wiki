## ⚔️ Mob Rebalance
> *The longer you survive in a region, the smarter and deadlier its monsters become.*

Hostile mobs across the world dynamically scale with **Local (Regional) Difficulty**, dimension, depth, and lunar phase. Rather than relying on inflated health pools or one-shot damage multipliers, mobs evolve through **tiered equipment, armor trims, capped enchantments, and synergistic potion buffs**.

---

### 🛡️ Spawn & Gear Overhaul
When eligible humanoid mobs spawn, the server rolls equipment sequentially across their gear slots:
* **Eligible Mobs:** Zombies (and variants), Drowned, Skeletons (and variants), Piglins, and Piglin Brutes.
* **Sequential Equipment Rolls:** Armor slots are evaluated in order (`Helmet` → `Chestplate` → `Leggings` → `Boots`), followed by main-hand weapons and off-hand shields with controlled drop and pickup rates.
* **Material Tier Scaling:** Armor and weapon material tiers scale from **Leather** and **Chainmail** up through **Copper**, **Gold**, **Iron**, and **Diamond** as regional difficulty increases—with **Netherite** gated exclusively to high-difficulty **Nether** spawns.
* **Random Armor Trims:** Equipped armor pieces can also roll **random armor trims** (combining trim patterns and trim materials) for added visual variety across mob gear profiles.

---

### 🗡️ Weapon Styles & Combat Pools
Armed mobs roll from weighted weapon pools tailored to their archetype, matching enchantments to the rolled weapon style:

| Weapon Style | Supported Enchantment Focus |
| :--- | :--- |
| **Swords & Axes** | Melee damage, Knockback, Fire Aspect, Unbreaking |
| **Spears** | Melee damage, Knockback, Fire Aspect, Lunge, Unbreaking |
| **Tridents** | Impaling, Loyalty, Channeling, Riptide, Unbreaking |
| **Bows** | Power, Punch, Flame, Unbreaking |
| **Crossbows** | Quick Charge, Piercing, Multishot, Unbreaking |

---

### ✨ Early-to-Mid Tier Enchantment System
Rolled equipment strips vanilla enchantments and independently rolls up to **3 enchantment slots** per piece under strict balance rules:
* **Level Hard Caps:** All enchantments are capped at **early-to-mid tier levels** (for example, *Protection*, *Sharpness*, *Power*, and *Lunge* never exceed **Level II**, while *Thorns*, *Knockback*, and *Quick Charge* are capped at **Level I**) to prevent unfair one-shots.
* **80% Usable Combat Pool:** Roughly **80%** of rolled enchantments provide functional combat or survival utility matching the gear slot (including piece-exclusive enchants like *Feather Falling* or *Respiration*).
* **20% "Junk" & Loot Filler Pool:** Roughly **20%** of rolled enchantments pull from non-combat filler pools (such as *Mending*, *Looting*, *Sweeping Edge*, *Infinity*, or *Curse of Vanishing*)—adding visual glint and rewarding player drops without spiking mob lethality.

---

### 🧪 "PvP Trio" Potion Buffs
Non-armored mobs clear any native starting effects on spawn and can roll **Tier I** potion buffs from the **PvP Trio** pool—**Speed I**, **Strength I**, and **Fire Resistance I**.

* **Bundle Tier Scaling:** Rather than stacking high potion amplifiers, environmental factors—**Regional Difficulty**, **Dimension (Nether)**, **Subterranean Depth (Y-level)**, and **Moon Phase**—scale how many distinct effects a mob receives:
  * **Tier 1:** 1 random effect from the pool.
  * **Tier 2:** 2 distinct random effects from the pool.
  * **Tier 3:** All 3 effects from the pool.

#### Mob-Specific Potion Rules
| Mob | Eligible Primary Pool | Special Rules |
| :--- | :--- | :--- |
| **Spiders & Cave Spiders** | Speed I, Strength I, Fire Resistance I | Separate independent chance to roll **Invisibility I** |
| **Endermen** | Speed I, Strength I, Fire Resistance I | Full PvP Trio access |
| **Creepers** | Speed I, Fire Resistance I | Excluded from **Strength I** |