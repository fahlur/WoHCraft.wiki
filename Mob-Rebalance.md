## ⚔️ Mob Rebalance
> *The longer you survive in a region, the smarter and deadlier its monsters become.*

Hostile mobs across the world dynamically scale with **Local (Regional) Difficulty**, dimension, and depth[cite: 4]. Rather than relying on inflated health pools or one-shot damage multipliers, mobs evolve through **tiered equipment, armor trims, capped enchantments, and synergistic potion buffs**[cite: 4, 5].

---

### 🛡️ Spawn & Gear Overhaul
When eligible humanoid mobs spawn, the server rolls equipment sequentially across their gear slots[cite: 4]:
* **Eligible Mobs:** Zombies (and variants), Drowned, Skeletons (and variants), Piglins, and Piglin Brutes[cite: 4].
* **Sequential Equipment Rolls:** Armor slots are evaluated in order (`Helmet` → `Chestplate` → `Leggings` → `Boots`), followed by main-hand weapons and off-hand shields with controlled drop and pickup rates[cite: 4].
* **Material Tier Scaling:** Armor and weapon material tiers scale from **Leather** and **Chainmail** up through **Copper**, **Gold**, **Iron**, and **Diamond** as regional difficulty increases—with **Netherite** gated exclusively to high-difficulty **Nether** spawns[cite: 4].
* **Random Armor Trims:** Equipped armor pieces can also roll **random armor trims** (combining trim patterns and trim materials) for added visual variety across mob gear profiles[cite: 5].

---

### 🗡️ Weapon Styles & Combat Pools
Armed mobs roll from weighted weapon pools tailored to their archetype, matching enchantments to the rolled weapon style[cite: 4]:

| Weapon Style | Supported Enchantment Focus |
| :--- | :--- |
| **Swords & Axes** | Melee damage, Knockback, Fire Aspect, Unbreaking |
| **Spears** | Melee damage, Knockback, Fire Aspect, Lunge, Unbreaking |
| **Tridents** | Impaling, Loyalty, Channeling, Riptide, Unbreaking |
| **Bows** | Power, Punch, Flame, Unbreaking |
| **Crossbows** | Quick Charge, Piercing, Multishot, Unbreaking |

---

### ✨ Early-to-Mid Tier Enchantment System
Rolled equipment strips vanilla enchantments and independently rolls up to **3 enchantment slots** per piece under strict balance rules[cite: 4]:
* **Level Hard Caps:** All enchantments are capped at **early-to-mid tier levels** (for example, *Protection*, *Sharpness*, *Power*, and *Lunge* never exceed **Level II**, while *Thorns*, *Knockback*, and *Quick Charge* are capped at **Level I**) to prevent unfair one-shots[cite: 4].
* **80% Usable Combat Pool:** Roughly **80%** of rolled enchantments provide functional combat or survival utility matching the gear slot (including piece-exclusive enchants like *Feather Falling* or *Respiration*)[cite: 4].
* **20% "Junk" & Loot Filler Pool:** Roughly **20%** of rolled enchantments pull from non-combat filler pools (such as *Mending*, *Looting*, *Sweeping Edge*, *Infinity*, or *Curse of Vanishing*)—adding visual glint and rewarding player drops without spiking mob lethality[cite: 4].

---

### 🧪 "PvP Trio" Potion Buffs
Non-armored mobs clear any native starting effects on spawn and can roll **Tier I** potion buffs from the **PvP Trio** pool—**Speed I**, **Strength I**, and **Fire Resistance I**[cite: 4].

* **Bundle Tier Scaling:** Rather than stacking high potion amplifiers, environmental factors—**Regional Difficulty**, **Dimension (Nether)**, and **Subterranean Depth (Y-level)**—scale how many distinct effects a mob receives[cite: 4]:
  * **Tier 1:** 1 random effect from the pool[cite: 4].
  * **Tier 2:** 2 distinct random effects from the pool[cite: 4].
  * **Tier 3:** All 3 effects from the pool[cite: 4].

#### Mob-Specific Potion Rules
| Mob | Eligible Primary Pool | Special Rules |
| :--- | :--- | :--- |
| **Spiders & Cave Spiders** | Speed I, Strength I, Fire Resistance I[cite: 4] | Separate independent chance to roll **Invisibility I**[cite: 4] |
| **Endermen** | Speed I, Strength I, Fire Resistance I[cite: 4] | Full PvP Trio access[cite: 4] |
| **Creepers** | Speed I, Fire Resistance I[cite: 4] | Excluded from **Strength I**[cite: 4] |