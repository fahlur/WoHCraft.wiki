# 🧪 Custom Potion Brewing Guide

> [!WARNING]
> **Work in Progress:** This documentation is actively being developed. The information provided is subject to change and may not be 100% accurate at this time.

Welcome to the official **Custom Alchemy & Brewing** documentation. This page outlines all server-specific brewing recipes, modifier rules, and duration tables across Drinkable/Splash, Lingering, and Tipped Arrow formats.

> [!NOTE]
> **Core Balance & Brewing Rules**
> * **Redstone Expansion Standard:** Most environmental and utility potions allow **Redstone (Extended)** modifications only.
> * **Level II Restrictions:** Level II versions of specific utility effects (*Conduit Power, Dolphin's Grace, Levitation*) are disabled to prevent game-breaking movement speeds, server chunk-loading issues, and instant fall-damage exploits.
> * **PvP Protection:** Combat debuffs (*Mining Fatigue, Darkness, Hunger*) feature strictly capped durations to prevent long-term griefing in PvP scenarios.

---

## 🔥 Potent Blaze Powder
**Item:** Blaze Powder *(Potent Blaze Powder)*  
> *Superheated fuel distilled with potent sulfur to drive brewing stands at double speed.*

**Potent Blaze Powder** upgrades standard brewing fuel for faster potion runs while holding **10 brews** per charge. It is intended exclusively as **brewing stand fuel** rather than a potion ingredient.

### Crafting Recipe
Shapeless crafting using **1x Potent Sulfur** and **1x Blaze Powder**:

| | | |
| :---: | :---: | :---: |
| **Potent Sulfur** | **Blaze Powder** | |
| | | |
| | | |

### 💎 Required Materials & Stats
- **1x Potent Sulfur:** Provides the volatile catalytic boost.
- **1x Blaze Powder:** Supplies the base powder fuel.
- **Fuel Capacity:** **10 brews** per use.
- **Brewing Speed:** **2x** standard speed.
- **Slot Usage:** Valid in the **brewing fuel slot**; not intended for the top ingredient slot.

---

## 🌊 1. Underwater & Environmental Utility

> [!IMPORTANT]
> **Category Rule:** Extended (Redstone) modifications only. Level II versions are completely removed.

### Conduit Power
* **Recipe:** `Awkward Potion` + `Heart of the Sea`
* **Modifiers:** `Redstone Only` | `No Level II`

---

### Dolphin’s Grace
* **Recipe:** `Awkward Potion` + `Nautilus Shell`
* **Modifiers:** `Redstone Only` | `No Level II` *(Prevents chunk-loading issues)*

---

## ⛏️ 2. Mining & Motion Modifiers

### Haste
* **Recipe:** `Awkward Potion` + `Amethyst Shard`
* **Modifiers:** `Both Allowed` *(Redstone or Glowstone)*

---

### Mining Fatigue
* **Recipe:** `Potion of Haste` + `Prismarine Shard`
* **Modifiers:** `Glowstone Only` | `No Extended` *(Prevents long-term PvP griefing)*

---

### Levitation
* **Recipe:** `Potion of Slow Falling` + `Shulker Shell`
* **Modifiers:** `Redstone Only` | `No Level II` *(Prevents instant fall-damage deaths)*

---

## ⚔️ 3. Combat & Health Potions

### Absorption
* **Recipe:** `Awkward Potion` + `Golden Apple`
* **Modifiers:** `Glowstone Only` | `No Extended` *(Golden hearts do not passively regenerate)*

---

### Health Boost
* **Recipe:** `Awkward Potion` + `Torchflower`
* **Modifiers:** `Fixed Stats`

---

### Resistance
* **Recipe:** `Awkward Potion` + `Turtle Scute`
* **Modifiers:** `Fixed Stats`

---

### Wither
* **Recipe:** `Awkward Potion` + `Wither Rose`
* **Modifiers:** `Both Allowed` *(Redstone or Glowstone | Mirrors vanilla Poison logic)*

---

## 🍎 4. Sustenance & Metabolic Potions

### Saturation
* **Recipe:** `Awkward Potion` + `Pitcher Pod`
* **Modifiers:** `Fixed Level VI (Amplifier 5)`
* **Notes:** Instant saturation burst (Level VI)

---

### Hunger
* **Recipe:** `Potion of Saturation` + `Rotten Flesh`
* **Modifiers:** `Fixed Stats`

---

## 👁️ 5. Vision & Information

### Glowing
* **Recipe:** `Awkward Potion` + `Glowstone Block`
* **Modifiers:** `Redstone Only` | `No Level II` *(Effect is binary)*

---

### Darkness
* **Recipe:** `Potion of Glowing` + `Echo Shard`
* **Modifiers:** `Redstone Only` | `No Level II` *(Level II flash-blinds players completely)*

---

## 👑 6. Luck & Treasure Looting

> [!WARNING]
> **Non-Brewable Potions:** These potions cannot be brewed at a Stand and are obtainable **only via Treasure Chest Loot**. They feature fixed stats and are incompatible with Redstone or Glowstone modifiers.

| Potion Effect | Acquisition / Notes |
| :--- | :--- |
| **Bad Luck** | Wandering Trader |
| **Luck**  | Wandering Trader |
| **Hero of the Village** | Treasure Chest Loot Only |