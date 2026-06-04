# 🔌 WoHCraft Supported Mods Directory

Welcome to the official WoHCraft client-side mod guide. To enhance your experience, we have integrated server-side components for several popular utility and immersion mods. Below you will find configuration steps, features, and safe-download links.

## 📌 Quick Navigation
* [🎙️ Simple Voice Chat](#️-simple-voice-chat)
* [🗺️ JourneyMap Support](#-journeymap-support)
* [📊 MiniHUD Support](#-minihud-support)
* [🍖 AppleSkin Support](#-appleskin-support)

---

# 🎙️ Simple Voice Chat

To enhance immersion and community interaction on the server, we utilize the **Simple Voice Chat** mod. This allows for real-time proximity-based audio, private group channels, and immersive sound mechanics.

### 📥 Required Installation Files
To use voice chat, you must have the mod installed on your local game profile. Make sure your version matches our current profile settings.

| File Component | Modrinth Link | CurseForge Link |
| :--- | :--- | :--- |
| **1. Simple Voice Chat** | [Modrinth](https://modrinth.com/plugin/simple-voice-chat) | [CurseForge](https://www.curseforge.com/minecraft/mc-mods/simple-voice-chat) |
| **2. Fabric API** *(Required Dependency)* | [Modrinth](https://modrinth.com/mod/fabric-api) | [CurseForge](https://www.curseforge.com/minecraft/mc-mods/fabric-api) |

> ⚠️ **Important:** While this mod is highly recommended to fully hear or speak with other players, it is completely optional. You can still connect and play on the server without it.

<br>

### ⚙️ Server Configuration Settings
We have tuned our voice settings to balance realism with gameplay. Below are our active server-side distance thresholds and rules:

| Setting | Value | Description |
| :--- | :--- | :--- |
| **Max Voice Distance** | `48.0` Blocks | The maximum range at which your voice can be heard normally. |
| **Whisper Distance** | `24.0` Blocks | The reduced range when using the "Whisper" function. |
| **Group Chats** | `Enabled` | Create private, distance-independent group radio channels. |
| **Recording** | `Allowed` | Voice chat audio is allowed to be recorded for content creation. |

<br>

### ⌨️ Default Controls & Keybinds
Once in-game, you can manage your audio settings and channels using these primary hotkeys:

* <kbd>V</kbd> **Settings Menu** — Open the main configuration dashboard (select your Mic/Speakers, test levels, adjust player volumes).
* <kbd>H</kbd> **Group Chat Menu** — Create, join, or manage custom private radio channels.
* <kbd>M</kbd> **Microphone Mute** — Instantly toggle your microphone on or off.
* <kbd>N</kbd> **Deafen Toggle** — Mute all incoming audio from other players.
* <kbd>Left Alt</kbd> **Push-to-Talk** — Holds open your voice line (if "Push-to-Talk" activation is selected in the settings menu).

<br>

### 🛠️ Custom In-Game Audio Items
The server-side component activates recipes for specialized audio hardware you can craft:

* 📻 **Radio:** Allows for secure, long-distance communication with players on the same channel across the map.
* 🎙️ **Recorder:** Used to capture live audio clips in-world and play them back later.
* 🔊 **Speaker:** Broadcasts recorded audio or active transmissions directly to a localized area.

<br>

### ❓ Troubleshooting & Common Issues

> 💡 **I can't hear anyone!**
> 1. Press <kbd>V</kbd> and ensure your **Output Device** is explicitly set to your headphones/speakers rather than *Default*.
> 2. Look at the volume sliders and verify your **Voice Chat Volume** is not accidentally set to 0%.

> 🛑 **The voice icon in the corner is crossed out or red!**
> This indicates that your client mod isn't establishing a handshake with the server's voice port, or your operating system is blocking microphone access. Double-check your **Input Device** in the <kbd>V</kbd> settings menu, or run `/reload` on your connection.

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