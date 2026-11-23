> [!NOTE]
> **Wiki Under Development:** This page is currently a work in progress. Content may be added, removed, or updated as new features are implemented within the **StellarEngine** suite. Check back frequently for the latest information.
# ⚙️ Modified Vanilla Mechanics

Unlike our [Custom Mechanics](Custom-Mechanics) which add entirely new items, these are fundamental changes to existing Minecraft behaviors. We have tweaked these vanilla systems to improve game flow, performance, and player experience.

---

## 🌙 World & Survival

### 🦇 Insomnia & Phantoms
To reduce the frequency of Phantom spawns, the "Insomnia" timer has been extended.
*   **Modified Mechanic:** Phantoms will now only begin to spawn after **7 in-game days** without sleep (increased from the vanilla 3 days).

### 🏛️ Ancient Cities: Reinforced Deepslate
The heart of the Ancient City is no longer indestructible.
*   **Mining Requirement:** Must use a **Pickaxe**.
*   **Mining Time:** Takes exactly **82.5 seconds** to break.
*   **Note:** This time is static. It is not affected by tool tier, Haste effects, or the Efficiency enchantment.

### 👃 Sniffers
The Sniffer's utility has been expanded to more desert-themed blocks.
*   **Expansion:** Sniffers can now dig for seeds in **Sand** and **Red Sand** in addition to Dirt/Moss variants.

---

## 🗝️ Trial Chambers & Vaults

We have modified Vaults to be repeatable resources rather than one-time rewards. 

| Vault Type | Reset Cooldown |
| :--- | :--- |
| **Standard Vault** | 30 Minutes |
| **Ominous Vault** | 1 Hour |

*   **Checking Time:** Left-click a Vault with the corresponding key (Trial or Ominous) to see exactly how much time remains on your personal cooldown.
*   **Personal Loot:** These cooldowns are tracked **per player**. One player's reward does not prevent another from opening the vault.

---

## 🐉 Ender Dragon & End Mechanics
**Feature:** Renewable Dragon Egg Spawn  
> *The ultimate trophy, no longer bound by singular fate.*

The Ender Dragon fights have been adjusted to reward persistent conquerors of the End dimension.
* **Mechanics & Utility:** The **Dragon Egg** will now respawn upon the death of the Ender Dragon **every single time** the dragon is killed, removing its status as a one-time-per-world item and allowing every victory to be fully rewarded.

**Feature:** Renewable Dragon Head Spawn  
> The ender dragon has a 10% chance of dropping its head.

## 🛡️ Items & Combat

### 📦 Shulker Box Stacking
To assist with large-scale projects and inventory organization, we have modified shulker box behavior.
*   **Modification:** **Empty** Shulker Boxes can now be stacked up to **64**. 
*   *Note: Boxes containing items still remain unstackable (1 per slot) to prevent infinite storage loops.*

### 🏺 Totems of Undying
Totems have been heavily buffed to act as a true "safety net."
*   **Inventory Access:** Totems will trigger from **anywhere in your inventory**. You are no longer required to hold them in your main or off-hand.
*   **Void Protection:** If you fall into the **Void**, the Totem will activate, saving you and teleporting you back to safety.

### 🛠️ Anvils & Enchanting
* **Level Cap:** The "Too Expensive!" limit has been removed. Anvil costs will **never exceed 35 levels**, allowing you to maintain and upgrade your gear indefinitely.
* **Anvil Cost Scaling:** The exponential cost factor for anvil operations has been reduced from 2.0 to 1.75, making long-term equipment maintenance more accessible.
* **Death Experience Penalty:** The death penalty mechanic has been overhauled; instead of the previous system allowing players to regain up to 7 levels worth of experience, you will now **drop 50% of your total experience points** upon death.
* **Crossbows:** Can now be enchanted with **Flame**, allowing you to fire flaming arrows/fireworks.
* **Infinity Enchantment:** To clear up precious inventory space, Infinity bows no longer require you to carry a regular arrow in your inventory to draw back and fire. 
  * *Ammo Priority:* Specialized ammunition like **Tipped Arrows** or **Spectral Arrows** will still be prioritized and consumed normally if they are equipped in either your hands.

### 🔨 The Mace
To balance the power of the heavy smash, we have introduced a brief recovery window.
*   **Cooldown:** There is now a **3 second cooldown** between successful smash attacks.

### 🐷 Piglin Interaction
*   **Gold Trims:** Piglins now recognize the value of **Gold Armor Trims**. Wearing any armor piece with a Gold Trim will prevent Piglins from becoming aggressive, just like wearing solid Gold armor.


## Composting

Many additional items and blocks can now be placed into a **Composter** to build up compost layers and produce bone meal. When an item successfully composts, it adds **1 layer** at a time (filling a composter to 7 layers before bone meal can be harvested).

### How Chances Work
* **Empty Composter Rule:** Adding an item to an empty composter uses the low compostable tier behavior, which adds **1 layer** immediately on an empty composter.
* **Subsequent Layers:** Once the composter already has at least 1 layer, each item has a chance to add **1 additional layer** based on its tier below.

---
### Low Chance (30% chance for +1 layer)
* **Dyes** (all 16 colors)
* **Carpets** (all 16 colors)
* **Wool** (all 16 colors)
* **Chorus & End/Nether:** Chorus Fruit, Popped Chorus Fruit, Chorus Flower
* **Honey & Slime:** Honey Block, Honeycomb Block, Slime Block
* **Mob & Animal Drops:** Rotten Flesh, Egg, Turtle Egg, Leather, Goat Horn, Nautilus Shell
* **Foliage & Ground Cover:** Dead Bush, Muddy Mangrove Roots, Pale Moss Carpet, Pale Hanging Moss, Bush, Firefly Bush, Cactus Flower, Dry Short Grass, Dry Tall Grass, Leaf Litter, Wildflowers
* **Misc. Materials:** Charcoal, Paper, Cobweb

### Low-Medium Chance (50% chance for +1 layer)
* **Cooked Meats:** Cooked Chicken, Cooked Cod, Cooked Mutton, Cooked Porkchop, Cooked Rabbit, Cooked Beef, Cooked Salmon
* **Nylium:** Crimson Nylium, Warped Nylium

### Medium Chance (65% chance for +1 layer)
* **Crops & Bees:** Poisonous Potato, Bee Nest
* **Corals (Alive & Dead):** Tube Coral, Brain Coral, Bubble Coral, Fire Coral, Horn Coral, and their matching Coral Fans

### Medium-High Chance (85% chance for +1 layer)
* **Stews:** Beetroot Soup, Mushroom Stew, Rabbit Stew, Suspicious Stew
* **Coral Blocks (Alive & Dead):** Tube Coral Block, Brain Coral Block, Bubble Coral Block, Fire Coral Block, Horn Coral Block (both alive and dead)
* **Sculk:** Sculk Vein

### Always Adds 1 Layer (100% chance for +1 layer)
* **Fungi & Sculk:** Mycelium, Sculk, Sculk Catalyst, Sculk Shrieker, Sculk Sensor, Calibrated Sculk Sensor

---

> [!TIP]
> **Performance Note:** These modifications are handled by the **StellarEngine** to ensure they do not interfere with standard redstone or mob AI logic.

---

_Managed by the **WoHCraft Staff Team**._