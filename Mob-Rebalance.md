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
Armed mobs roll from weighted weapon styles (`Sword`, `Axe`, `Spear`, `Trident`, `Bow`, and `Crossbow`), matching enchantments to the rolled weapon style:

| Weapon Style | Supported Enchantment Focus & Caps |
| :--- | :--- |
| **Sword & Axe** | *Sharpness*, *Smite*, *Bane of Arthropods*, *Lunge* (Spear), *Unbreaking* (up to **Lvl II**); *Knockback*, *Fire Aspect* (up to **Lvl I**) |
| **Spear** | *Sharpness*, *Smite*, *Bane of Arthropods*, *Lunge*, *Unbreaking* (up to **Lvl II**); *Knockback*, *Fire Aspect* (up to **Lvl I**) |
| **Trident** | *Impaling*, *Loyalty*, *Unbreaking* (up to **Lvl II**); *Channeling* (up to **Lvl I**) |
| **Bow** | *Power*, *Unbreaking* (up to **Lvl II**); *Punch*, *Flame* (up to **Lvl I**) |
| **Crossbow** | *Piercing*, *Unbreaking* (up to **Lvl II**); *Quick Charge*, *Multishot* (up to **Lvl I**) |

---

### ✨ Early-to-Mid Tier Enchantment System
Rolled equipment strips vanilla enchantments and independently rolls up to **3 enchantment slots** per piece under strict balance rules:
* **Level Hard Caps:** All enchantments are capped at **early-to-mid tier levels**:
  * **Capped at Level II:** *Protection*, *Fire Protection*, *Blast Protection*, *Projectile Protection*, *Unbreaking*, *Respiration*, *Feather Falling*, *Depth Strider*, *Sharpness*, *Smite*, *Bane of Arthropods*, *Lunge*, *Impaling*, *Loyalty*, *Power*, and *Piercing*.
  * **Capped at Level I:** *Thorns*, *Aqua Affinity*, *Swift Sneak*, *Frost Walker*, *Soul Speed*, *Knockback*, *Fire Aspect*, *Channeling*, *Punch*, *Flame*, *Quick Charge*, *Multishot*, and all filler/curse enchantments.
* **80% Usable Combat Pool:** Roughly **80%** of rolled enchantments provide functional combat or survival utility matching the gear slot (including piece-exclusive enchants like *Respiration*, *Aqua Affinity*, *Swift Sneak*, *Feather Falling*, *Depth Strider*, *Frost Walker*, and *Soul Speed*).
* **20% "Junk" & Loot Filler Pool:**