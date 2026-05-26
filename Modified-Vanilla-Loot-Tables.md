# Custom Loot Tables

This page documents the modified loot tables for **Fishing** and **Piglin Bartering** within the **Stellar Engine** mod.

> **How probabilities work:**
> Minecraft uses a **Weighted Random** system. The chance for any specific item is calculated as: `Item Weight / Total Pool Weight`.

---

## 🎣 Fishing Loot Table
The fishing pool has been overhauled and now acts as a complete replacement for the vanilla loot table. The **Total Pool Weight is 253**.

| Rarity | Item | Weight | Chance (Approx) |
| :--- | :--- | :---: | :---: |
| **Common** | Cod | 60 | ~23.7% |
| **Common** | Salmon | 25 | ~9.9% |
| **Common** | Stick / String / Kelp | 5 | ~2.0% |
| **Uncommon** | Tropical Fish | 15 | ~5.9% |
| **Uncommon** | Pufferfish | 13 | ~5.1% |
| **Uncommon** | Bone / Leather / Bowl / Ink Sacs / Flesh | 10 | ~4.0% |
| **Rare** | **Wet Sponge** | 10 | ~4.0% |
| **Rare** | Name Tag / Nautilus Shell | 8 | ~3.2% |
| **Rare** | Saddle / Water Potion / Leather Boots | 5 | ~2.0% |
| **Epic** | Bow / Fishing Rod | 5 | ~2.0% |
| **Epic** | Experience Bottle / Breathing Potion | 3 | ~1.2% |
| **Epic** | Iron Ingot | 2 | ~0.8% |
| **Legendary** | Diamond / Scrap / Heart of Sea | 1 | ~0.4% |
| **Legendary** | Enchanted Book / Rod / G-Apple | 1 | ~0.4% |

*Note: Items with `Quality` modifiers (Uncommon and higher) benefit from the Luck status effect, increasing their effective drop rates.*

---

## 🐖 Piglin Bartering (Additions)
These items have been **injected** into the existing vanilla loot pool. They do not replace any standard trades. 

Because the vanilla pool has a base weight of **459**, adding your custom items creates a **New Total Pool Weight of 601**.

| Item | Weight | Chance (Approx) |
| :--- | :---: | :---: |
| **Calcite** | 60 | ~9.98% |
| **Glowstone Dust** | 40 | ~6.66% |
| **Gilded Blackstone** | 40 | ~6.66% |
| **Music Disc (Pigstep)** | 1 | ~0.17% |
| **Netherite Scrap** | 1 | ~0.17% |

> **Note:** The percentages above reflect the probability of receiving that specific item per gold ingot trade. The remaining **~73.36%** of the time, the Piglin will drop a standard vanilla item.

---

### 🛠️ Configuration
These changes are applied server-side. If you are a pack developer looking to modify these values, please refer to the mod's `data/` folder under the respective loot table JSON files.