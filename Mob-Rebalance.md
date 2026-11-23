## ⚔️ Mob Rebalance
> *The longer you survive in a region, the smarter and deadlier its monsters become.*

Hostile mobs across the world dynamically scale with **Local (Regional) Difficulty**, dimension, and depth. Rather than relying on inflated health pools or one-shot damage multipliers, mobs evolve through **tiered equipment, armor trims, capped enchantments, and synergistic potion buffs**.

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
Rolled equipment strips vanilla enchantments and independently rolls