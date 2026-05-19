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