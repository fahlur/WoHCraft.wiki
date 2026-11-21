# Wandering Trader Custom Trades

The **StellarEngine** mod enhances the vanilla Wandering Trader by appending two additional custom trade slots to their existing inventory. Whenever a Wandering Trader spawns or refreshes its trades, it retains its first 5 vanilla offers and adds **1 Common Trade** and **1 Rare/Legendary Trade** selected at random from the pools below.

---

## Trade Mechanics

* **Vanilla Offers Kept:** Up to 5 (any extra vanilla offers beyond 5 are trimmed).
* **Custom Offers Added:** 2 per Wandering Trader (1 from the Common Pool, 1 from the Rare/Legendary Pool).
* **Restocking:** Wandering Traders do not restock; once a trade reaches its **Max Uses**, it permanently locks for that trader.

---

## Common Trade Pool
Each Wandering Trader has an equal **1 in 6 (~16.7%)** chance to offer one of the following trades:

| Item Sold | Quantity | Cost | Max Uses | Player XP |
| :--- | :---: | :--- | :---: | :---: |
| **Resin Block** | 1 – 3 | 13 Emeralds | 1 | 10 |
| **Spore Blossom** | 1 | 5 Emeralds | 1 | 10 |
| **Wind Charge** | 3 – 7 | 10 Emeralds | 3 | 5 |
| **Random Pottery Sherd** *(any valid sherd)* | 1 | 10 Emeralds | 3 | 5 |
| **Magma Block** | 3 – 9 | 13 Emeralds | 1 | 10 |
| **Calcite** | 3 – 9 | 7 Emeralds | 1 | 10 |

> **Note:** The Pottery Sherd trade dynamically pulls from the `#minecraft:decorated_pot_sherds` item tag, meaning it supports all vanilla sherds as well as any sherds added by other mods.

---

## Rare & Legendary Trade Pool
Each Wandering Trader has an equal **1 in 8 (12.5%)** chance to roll one of the following categories:

### Standard Rare Items

| Item Sold | Quantity | Cost | Max Uses | Player XP |
| :--- | :---: | :--- | :---: | :---: |
| **Sniffer Egg** | 1 | 32 Emeralds | 1 | 10 |
| **Netherite Upgrade Smithing Template** | 1 | 8 Diamonds + 1 Netherite Ingot | 1 | 10 |
| **Enchanted Golden Apple** | 1 | 8 Gold Blocks + 1 Golden Apple | 1 | 5 |
| **Heart of the Sea** | 1 | 48 Emeralds | 1 | 10 |
| **Budding Amethyst** | 1 | 1 Diamond Block | 1 | 5 |

---

### Sub-Pool: Turtle Master Potions *(1 in 8 Category)*
If this category is rolled, the trader offers one of the following potions at random (**1 in 3** chance each):

| Item Sold | Effect / Variant | Cost | Max Uses | Player XP |
| :--- | :--- | :--- | :---: | :---: |
| **Potion of the Turtle Master** | Standard (0:20) | 4 Emeralds | 3 | 15 |
| **Potion of the Turtle Master** | Extended / Long (0:40) | 6 Emeralds | 3 | 15 |
| **Potion of the Turtle Master** | Enhanced / Strong (0:20, II) | 8 Emeralds | 3 | 15 |

---

### Sub-Pool: Luck & Bad Luck *(1 in 8 Category)*
If this category is rolled, there is a **50% chance** for **Luck** and a **50% chance** for **Bad Luck**, followed by an equal **1 in 4** roll for the delivery format:

| Item Sold | Effect & Duration | Quantity | Cost | Max Uses | Player XP |
| :--- | :--- | :---: | :--- | :---: | :---: |
| **Potion of Luck** | Luck (5:00) | 1 | 16 Emeralds | 3 | 15 |
| **Splash Potion of Luck** | Luck (5:00) | 1 | 16 Emeralds | 3 | 15 |
| **Lingering Potion of Luck** | Luck (5:00) | 1 | 16 Emeralds | 3 | 15 |
| **Arrow of Luck** | Luck | 16 | 8 Emeralds | 5 | 10 |
| **Potion of Bad Luck** | Bad Luck (3:00 / 3600 ticks) | 1 | 8 Emeralds | 5 | 10 |
| **Splash Potion of Bad Luck** | Bad Luck (3:00 / 3600 ticks) | 1 | 8 Emeralds | 5 | 10 |
| **Lingering Potion of Bad Luck** | Bad Luck (3:00 / 3600 ticks) | 1 | 8 Emeralds | 5 | 10 |
| **Arrow of Bad Luck** | Bad Luck (0:45 / 900 ticks) | 16 | 8 Emeralds | 5 | 10 |

---

### Sub-Pool: Custom Knowledge Books *(1 in 8 Category)*
If this category is rolled, the trader offers one of the following custom recipe unlock books at random (**1 in 3** chance each):

| Book Name | Unlocks Recipe | Cost | Max Uses | Player XP |
| :--- | :--- | :--- | :---: | :---: |
| **Elytra Recipe** | `extended_recipes/elytra` | 3 Emeralds | 1 | 10 |
| **Call of the Wild** | `custom_items/call_of_the_wild` | 3 Emeralds | 1 | 10 |
| **Name Tag** | `extended_recipes/name_tag` | 3 Emeralds | 1 | 10 |