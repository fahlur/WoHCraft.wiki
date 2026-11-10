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

## 🌊 1. Underwater & Environmental Utility

> [!IMPORTANT]
> **Category Rule:** Extended (Redstone) modifications only. Level II versions are completely removed.

### Conduit Power
* **Recipe:** `Awkward Potion` + `Heart of the Sea`
* **Modifiers:** `Redstone Only` | `No Level II`

| Potion Type | Base Duration | Extended Duration | Level II Duration |
| :--- | :---: | :---: | :---: |
| **Drinkable / Splash** | 3:00 | -:- | -:- |
| **Lingering** | 0:45 | -:- | -:- |
| **Tipped Arrow** | -:- | -:- | -:- |

---

### Dolphin’s Grace
* **Recipe:** `Awkward Potion` + `Nautilus Shell`
* **Modifiers:** `Redstone Only` | `No Level II` *(Prevents chunk-loading issues)*

| Potion Type | Base Duration | Extended Duration | Level II Duration |
| :--- | :---: | :---: | :---: |
| **Drinkable / Splash** | 1:30 | -:- | -:- |
| **Lingering** | 0:22 | -:- | -:- |
| **Tipped Arrow** | -:- | -:- | -:- |

---

## ⛏️ 2. Mining & Motion Modifiers

### Haste
* **Recipe:** `Awkward Potion` + `Amethyst Shard`
* **Modifiers:** `Both Allowed` *(Redstone or Glowstone)*

| Potion Type | Base Duration | Extended Duration | Level II Duration |
| :--- | :---: | :---: | :---: |
| **Drinkable / Splash** | 3:00 | -:- | -:- |
| **Lingering** | 0:45 | -:- | -:- |
| **Tipped Arrow** | -:- | -:- | -:- |

---

### Mining Fatigue
* **Recipe:** `Potion of Haste` + `Fermented Spider Eye`
* **Modifiers:** `Glowstone Only` | `No Extended` *(Prevents long-term PvP griefing)*

| Potion Type | Base Duration | Extended Duration | Level II Duration |
| :--- | :---: | :---: | :---: |
| **Drinkable / Splash** | 1:30 | -:- | -:- |
| **Lingering** | 0:22 | -:- | -:- |
| **Tipped Arrow** | -:- | -:- | -:- |

---

### Levitation
* **Recipe:** `Potion of Slow Falling` + `Fermented Spider Eye`
* **Modifiers:** `Redstone Only` | `No Level II` *(Prevents instant fall-damage deaths)*

| Potion Type | Base Duration | Extended Duration | Level II Duration |
| :--- | :---: | :---: | :---: |
| **Drinkable / Splash** | 0:30 | -:- | -:- |
| **Lingering** | 0:07 | -:- | -:- |
| **Tipped Arrow** | -:- | -:- | -:- |

---

## ⚔️ 3. Combat & Health Potions

### Absorption
* **Recipe:** `Awkward Potion` + `Golden Apple`
* **Modifiers:** `Glowstone Only` | `No Extended` *(Golden hearts do not passively regenerate)*

| Potion Type | Base Duration | Extended Duration | Level II Duration | Special Notes |
| :--- | :---: | :---: | :---: | :--- |
| **Drinkable / Splash** | 1:30 | -:- | -:- | — |
| **Lingering** | 0:22 | -:- | -:- | — |
| **Tipped Arrow** | -:- | -:- | -:- | — |

---

### Health Boost
* **Recipe:** `Awkward Potion` + `Torchflower`
* **Modifiers:** `Fixed Stats`

| Potion Type | Base Duration | Extended Duration | Level II Duration |
| :--- | :---: | :---: | :---: |
| **Drinkable / Splash** | 3:00 | -:- | -:- |
| **Lingering** | 0:45 | -:- | -:- |
| **Tipped Arrow** | -:- | -:- | -:- |

---

### Resistance
* **Recipe:** `Awkward Potion` + `Turtle Scute`
* **Modifiers:** `Fixed Stats`

| Potion Type | Base Duration | Extended Duration | Level II Duration |
| :--- | :---: | :---: | :---: |
| **Drinkable / Splash** | 1:30 | -:- | -:- |
| **Lingering** | 0:22 | -:- | -:- |
| **Tipped Arrow** | -:- | -:- | -:- |

---

### Wither
* **Recipe:** `Awkward Potion` + `Wither Rose`
* **Modifiers:** `Both Allowed` *(Redstone or Glowstone | Mirrors vanilla Poison logic)*

| Potion Type | Base Duration | Extended Duration | Level II Duration |
| :--- | :---: | :---: | :---: |
| **Drinkable / Splash** | 0:45 | -:- | -:- |
| **Lingering** | 0:11 | -:- | -:- |
| **Tipped Arrow** | -:- | -:- | -:- |

---

## 🍎 4. Sustenance & Metabolic Potions

### Saturation
* **Recipe:** `Awkward Potion` + `Pitcher Pod`
* **Modifiers:** `Fixed Level VI (Amplifier 5)`

| Potion Type | Base Duration | Extended Duration | Level II Duration | Special Notes |
| :--- | :---: | :---: | :---: | :--- |
| **Drinkable / Splash** | 0:01 | -:- | -:- | Instant saturation burst (Level VI) |
| **Lingering** | 0:01 | -:- | -:- | Instant saturation cloud (Level VI) |
| **Tipped Arrow** | -:- | -:- | -:- | — |

---

### Hunger
* **Recipe:** `Potion of Saturation` + `Fermented Spider Eye`[cite: 2] *(Corrupted Saturation)*
* **Modifiers:** `Fixed Stats`

| Potion Type | Base Duration | Extended Duration | Level II Duration |
| :--- | :---: | :---: | :---: |
| **Drinkable** | 0:45 | -:- | -:- |
| **Splash** | 0:30 | -:- | -:- |
| **Lingering** | 0:07 | -:- | -:- |
| **Tipped Arrow** | -:- | -:- | -:- |

---

## 👁️ 5. Vision & Information

### Glowing
* **Recipe:** `Awkward Potion` + `Glowstone Block`
* **Modifiers:** `Redstone Only` | `No Level II` *(Effect is binary)*

| Potion Type | Base Duration | Extended Duration | Level II Duration |
| :--- | :---: | :---: | :---: |
| **Drinkable / Splash** | 3:00 | -:- | -:- |
| **Lingering** | 0:45 | -:- | -:- |
| **Tipped Arrow** | -:- | -:- | -:- |

---

### Darkness
* **Recipe:** `Potion of Glowing` + `Fermented Spider Eye`
* **Modifiers:** `Redstone Only` | `No Level II` *(Level II flash-blinds players completely)*

| Potion Type | Base Duration | Extended Duration | Level II Duration |
| :--- | :---: | :---: | :---: |
| **Drinkable / Splash** | 0:30 | -:- | -:- |
| **Lingering** | 0:07 | -:- | -:- |
| **Tipped Arrow** | -:- | -:- | -:- |

---

## 👑 6. Luck & Treasure Looting

> [!WARNING]
> **Non-Brewable Potions:** These potions cannot be brewed at a Stand and are obtainable **only via Treasure Chest Loot**. They feature fixed stats and are incompatible with Redstone or Glowstone modifiers.

| Potion Effect | Drinkable / Splash | Extended Duration | Level II Duration | Lingering | Tipped Arrow | Acquisition |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **Luck** | 1:00 | -:- | -:- | 0:15 | -:- | Treasure Chest Loot Only |
| **Bad Luck** | 1:00 | -:- | -:- | 0:15 | -:- | Treasure Chest Loot Only |
| **Hero of the Village** | 5:00 | -:- | -:- | 1:15 | -:- | Treasure Chest Loot Only |