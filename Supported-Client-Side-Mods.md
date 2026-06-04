# 🔌 WoHCraft Supported Mods Directory

Welcome to the official WoHCraft client-side mod guide. To enhance your experience, we have integrated server-side components for several popular utility mods. Below you will find configuration steps, features, and safe-download links.

## 📌 Quick Navigation
* [🗺️ JourneyMap Support](#-journeymap-support)
* [📊 MiniHUD Support](#-minihud-support)
* [🍖 AppleSkin Support](#-appleskin-support)

---

# 🗺️ JourneyMap Support

While JourneyMap can be used purely as a client-side mod on any server, we have integrated the server-side component to unlock extra features, sync world data, and ensure a seamless mapping experience as you explore.

### ⚙️ Server-Side Integration
> **How it works:** Because we run JourneyMap server-side, your client mod hooks into advanced features that vanilla servers block.

* **Radar Syncing:** See nearby players, pets, and villager icons accurately synced with server data (subject to server safety rules).
* **Server-Side Waypoints:** Important community milestones, spawn zones, or public warp locations can be automatically pushed directly to your map.
* **World Mapping Alignment:** Helps keep your client-side map seamlessly aligned with the server's world border and multi-world setups.

<br>

### 📥 Where to Download
Make sure to download the version that matches our current server version.

| Platform | Download Link |
| :--- | :--- |
| **Modrinth** *(Recommended)* | [Download JourneyMap on Modrinth](https://modrinth.com/mod/journeymap) |
| **CurseForge** | [Download JourneyMap on CurseForge](https://www.curseforge.com/minecraft/mc-mods/journeymap) |

> ⚠️ **Note:** JourneyMap requires a mod loader. Ensure you are launching Minecraft using the correct loader (such as Fabric) corresponding to your client profile.

---

# 📊 MiniHUD Support

We welcome the use of **MiniHUD** on WoHCraft! It is an excellent utility for technical players who want a highly customizable, lightweight alternative to the cluttered vanilla `F3` debug screen.

### ⚙️ Multiplayer Bounding Box Support (Servux)
> **How it works:** Normally, structure bounding boxes do not work on multiplayer because vanilla servers do not send structure data. To support our technical builders, **WoHCraft has Servux installed server-side** to safely bridge this data to your client.

* **Structure Bounding Boxes:** Visually track the exact active spawn zones for Nether Fortresses, Witch Huts, Ocean Monuments, and Villages.
* **Basic Info Lines:** Monitor your coordinates, FPS, precise current speed, current biome, and facing angles flawlessly.

> 💡 **Slime Chunks Note:** Because server seeds are hidden to protect gameplay integrity, the live slime chunk overlay requires a seed. If you need to align a slime farm build-zone, reach out to a staff member for assistance.

<br>

### 📥 Required Installation Files
To use MiniHUD on the server, you will need to add the client mod and its mandatory core library, **MaLiLib**, to your local mods folder.

| File Component | Modrinth Link | CurseForge Link |
| :--- | :--- | :--- |
| **1. MiniHUD Mod** | [Modrinth](https://modrinth.com/mod/minihud) | [CurseForge](https://www.curseforge.com/minecraft/mc-mods/minihud) |
| **2. MaLiLib** *(Required Dependency)* | [Modrinth](https://modrinth.com/mod/malilib) | [CurseForge](https://www.curseforge.com/minecraft/mc-mods/malilib) |

<br>

### ⌨️ Default Controls & Keybinds
Use these primary hotkeys to manage the user interface once you load into the server:

* <kbd>H</kbd> **Master Toggle** — Instantly turns **ON/OFF** the entire HUD display and all active overlays.
* <kbd>H</kbd> + <kbd>C</kbd> **Config Menu** — Opens the interface where you can toggle specific info lines, customize text colors, adjust font sizes, and activate overlay renderers like light-level markers or despawn spheres.

---

# 🍖 AppleSkin Support

While AppleSkin is widely used as a client-side visual mod, we have installed it server-side to provide a perfectly accurate experience when managing your food, saturation, and healing mechanics.

### ⚙️ Why Server-Side Support Matters
> **How it works:** In vanilla Minecraft, the server does not natively sync your exact saturation or exhaustion levels. By running AppleSkin server-side, WoHCraft constantly syncs these values to eliminate client-side guessing.

* **Zero Desync:** Your client HUD displays your exact saturation level in real time. You will no longer experience moments where your hunger bar suddenly drops chunks out of nowhere due to server lag.
* **Accurate Visualizations:** Holding any food item will show an exact translucent preview of how much hunger *and* actual saturation it will restore before you eat it.
* **Health Regen Previews:** Visualizes exactly how much health you will regenerate from the saturation boost of consuming a specific item.

<br>

### 📥 Where to Download
To see these indicators on your screen, you simply need the mod installed on your local game profile.

| Platform | Download Link |
| :--- | :--- |
| **Modrinth** *(Recommended)* | [Download AppleSkin on Modrinth](https://modrinth.com/mod/appleskin) |
| **CurseForge** | [Download AppleSkin on CurseForge](https://www.curseforge.com/minecraft/mc-mods/appleskin) |

> 💡 **Reminder:** AppleSkin is completely optional. If you prefer the clean vanilla HUD, you can join without it perfectly fine—the server-side handler will only send data packets if it detects you have the mod active on your client.