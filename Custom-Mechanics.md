> [!NOTE]
> **Wiki Under Development:** This page is currently a work in progress. Content may be added, removed, or updated as new features are implemented within the **StellarEngine** suite. Check back frequently for the latest information.

## ⚡ Death Visuals & Audio
**Feature:** Custom Death Lightning & Sound  
> *A tempest marks the fallen. The skies reverberate with their defeat.*

When a player meets their demise, a custom global death sequence triggers at their last known location to inform nearby players of their fate.

### 🛠️ Mechanics & Utility
* **Visuals & Audio:** Triggers a **Death Sound** and **Lightning Strike** at the exact coordinates of the player's death.
* **Safety & Protection:** The lightning strike is strictly visual and auditory—it **will not destroy dropped items** nor ignite fire on surrounding blocks.
* **Broadcast Range:** The hearing radius for the death sound will be fully configurable in the future; it is currently set to a **250-block radius** from the location of death.

## 📖 Villager Inspection Tool

The **Villager Inspection Tool** is a server utility designed to help players and staff track down elusive villager mechanics. Instead of guessing where a villager is pathfinding or why they refuse to restock their trades, you can query their internal AI data directly using a standard **Book and Quill**.

---

### 🛠️ How It Works

Equip a **Book and Quill** in either your main hand or off-hand, approach any villager, and use one of the following interactions. The coordinates will pop up directly above your hotbar on the **Action Bar** to keep your main chat clean.

| Interaction | Action | Output Description |
| :--- | :--- | :--- |
| **Right-Click** | Inspect Bed | Displays the exact coordinates of the villager's claimed bed (`HOME`). |
| **Shift + Right-Click** | Inspect Workstation | Displays the exact coordinates of the villager's claimed job site (`JOB_SITE`). |

> ⚠️ **Note:** Interacting with a villager while holding a Book and Quill will **override and suppress** their standard trading GUI, allowing you to check their data without constantly closing menus.

---

### 💬 Action Bar Indicators

When you successfully ping a villager, you will see one of the following colored messages on your screen:

* 🟩 **Green text:** `Workstation located at X: [Coord], Y: [Coord], Z: [Coord]`
* 🟦 **Aqua text:** `Bed located at X: [Coord], Y: [Coord], Z: [Coord]`
* 🟥 **Red text:** `This villager does not have a claimed [workstation/bed].`

---

### 🔍 Troubleshooting & Edge Cases

* **Unclaimed Stations:** If a villager has lost access to their block (e.g., it was broken or pathfinding failed for too long), the tool will immediately return the red failure message.
* **Nitwits & Unemployed:** Nitwits and unemployed villagers will always return a failure message for the workstation check, as they lack the capability to store a `JOB_SITE` memory.
* **Claim Protections:** This utility safely queries entity data client-side/server-side and does not bypass or violate regional territory protections.