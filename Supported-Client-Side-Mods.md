# 🗺️ JourneyMap Support

We officially support **JourneyMap** on WoHCraft! 

While JourneyMap can be used purely as a client-side mod on any server, we have integrated the server-side component to unlock extra features, sync world data, and ensure a seamless mapping experience as you explore the world.

---

## 🚀 Server-Side Features
Because we have JourneyMap running on the server, your client mod hooks into a few extra capabilities:

* **Radar Syncing:** See nearby players, pets, and villager icons accurately synced with server data (subject to server safety rules).
* **Server-Side Waypoints:** Important community milestones, spawn zones, or public warp locations can be automatically pushed directly to your map.
* **World Mapping Alignment:** Helps keep your client-side map seamlessly aligned with the server's world border and multi-world setups.

---

## 📥 Where to Download

To get the full benefits on WoHCraft, you will need to add the client mod to your local mods folder. Make sure to download the version that matches our current server version.

* **Modrinth:** [Download JourneyMap on Modrinth](https://modrinth.com/mod/journeymap) *(Recommended)*
* **CurseForge:** [Download JourneyMap on CurseForge](https://www.curseforge.com/minecraft/mc-mods/journeymap)

> ⚠️ **Note:** JourneyMap requires a mod loader. Ensure you are launching Minecraft using the correct loader (such as Fabric) corresponding to your client profile.

---

# 📊 MiniHUD Support

We welcome the use of **MiniHUD** on WoHCraft! It is an excellent utility for players who want a highly customizable, lightweight alternative to the cluttered vanilla `F3` debug screen.

---

## ⚙️ Multiplayer Bounding Box Support (Servux)

Normally, advanced overlay features like structure bounding boxes do not work on multiplayer servers because vanilla Minecraft does not send structure data to the client. 

To support our technical builders, **WoHCraft has Servux installed server-side**. This bridge mod safely communicates with your client, unlocking advanced MiniHUD overlays directly on the server:

* **Structure Bounding Boxes:** Visually track the exact active spawn zones for Nether Fortresses, Witch Huts, Ocean Monuments, and Villages.
* **Basic Info Lines:** Monitor your coordinates, FPS, precise current speed, current biome, and facing angles flawlessly.

> 💡 **Slime Chunks Note:** Because server seeds are hidden to protect gameplay integrity, the live slime chunk overlay requires a seed. If you need to align a slime farm build-zone, reach out to a staff member for assistance.

---

## 📥 Where to Download

To use MiniHUD on the server, you will need to add the client mod and its mandatory core library, **MaLiLib**, to your local mods folder.

### 1. Download MiniHUD
* **Modrinth:** [Download MiniHUD on Modrinth](https://modrinth.com/mod/minihud)
* **CurseForge:** [Download MiniHUD on CurseForge](https://www.curseforge.com/minecraft/mc-mods/minihud)

### 2. Download MaLiLib (Required Dependency)
MiniHUD **will not launch** without this configuration library. Make sure the version matches your game client profile:
* **Modrinth:** [Download MaLiLib on Modrinth](https://modrinth.com/mod/malilib)
* **CurseForge:** [Download MaLiLib on CurseForge](https://www.curseforge.com/minecraft/mc-mods/malilib)

---

## ⌨️ Default Controls

Once installed, you can manage the HUD using these primary hotkeys:

* **`H`** — Master Toggle: Instantly turns **ON/OFF** the entire HUD display and all active overlays.
* **`H + C`** — Config Menu: Opens the interface where you can toggle specific info lines, customize text colors, adjust font sizes, and activate overlay renderers like light-level markers or despawn spheres.