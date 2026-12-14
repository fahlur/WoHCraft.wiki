# 🌌 Welcome to the WoHCraft Wiki

Experience a deep, expanded Minecraft environment without the hassle of a modpack. We are a **Fabric-powered** server designed to push the boundaries of what is possible in Vanilla Minecraft.

> [!IMPORTANT]
> **Join our Community:** [Click here to join the WoHCraft Discord](https://discord.com/invite/E4kN7un) for news, support, and community events.

---

## 🚀 Performance & Gameplay
We believe that advanced features shouldn't come at the cost of stability.

*   **Optimized Performance:** We strive to provide the best performance possible, utilizing a highly tuned Fabric environment.
*   **Mechanical Integrity:** Our optimizations are "invisible"—we ensure that server performance never negatively affects vanilla game mechanics, redstone timing, or mob behavior.
*   **Vanilla Compatibility:** Join using a standard **Vanilla Minecraft (1.21.1)** client with zero local mods required.

---

## 📜 Joining the Community
To ensure a high-quality survival environment, we utilize a whitelisting system for all community members.

1.  **Join the Discord:** Head over to our [official server](https://discord.com/invite/E4kN7un).
2.  **Submit an Application:** Navigate to the **#apply-to-join** channel to start the whitelisting process.
3.  **Review the Rules:** Ensure you have read our community guidelines within the Discord before applying.

---

## 🛠️ Key Features at a Glance

### 💎 [Custom Recipes](Custom-Recipes)
The game doesn't end at the dragon. Forge your own **Elytra**, craft the elemental **Call of the Wild** horn, or use the Stonecutter for advanced woodworking.

### ✨ [Custom Enchantments](Custom-Enchantments)
Upgrade your gear with unique augments like **Blessing of Kings**, **Lumber**, and **Magical Barrier**. View the full list of compatible enchants and where to find them.

### 🎙️ [Simple Voice Chat](Simple-Voice-Chat)
Experience immersive, proximity-based audio. While we recommend the [Voice Chat Mod](Simple-Voice-Chat#installation) for the best experience, the server handles the heavy lifting for you.

### 🎨 [Custom Resource Pack](Resource-Pack)
To bring our custom items and features—such as the **Paxels** and our unique mechanical overlays—to life, WoHCraft utilizes a custom server resource pack.

*   **Automatic Installation:** When you join the server, you will be prompted to download the required resource pack. We highly recommend clicking **"Yes"** to ensure all custom models, textures, and UI elements appear correctly.
*   **Manual Setup:** If you accidentally clicked "No" or wish to check your settings:
    1.  In your multiplayer menu, select **WoHCraft** from your server list.
    2.  Click **Edit**.
    3.  Ensure the "Server Resource Packs" setting is set to **Enabled** or **Prompt**.
    4.  Re-join the server to trigger the download prompt.
*   **Performance:** Our resource pack is highly optimized. It only replaces necessary assets to support custom gameplay features, ensuring it remains lightweight and does not interfere with your standard gameplay experience.

> [!NOTE]
> **Troubleshooting:** If you see "magenta and black" textures or missing models, try removing any conflicting local resource packs or re-joining the server to refresh your cached server-specific assets.

---

> [!TIP]
> **Technical Note:** All custom items and mechanics are part of the **StellarEngine** module library managed by **Fahlur**. For technical support, please reach out to the **WoHCraft Staff Team** via Discord.

---

_Maintained by the **WoHCraft Staff Team**._





<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>Item Wiki — Crafting Recipe</title>
  <style>
    body {
      font-family: system-ui, sans-serif;
      background: #18181b;
      color: #f4f4f5;
      max-width: 720px;
      margin: 2rem auto;
      padding: 0 1rem;
    }
    .crafting-box {
      display: inline-flex;
      align-items: center;
      gap: 14px;
      background: #c6c6c6;
      border: 2px solid #555;
      padding: 12px;
      border-radius: 4px;
      color: #111;
    }
    .grid-3x3 {
      display: grid;
      grid-template-columns: repeat(3, 44px);
      gap: 2px;
    }
    .slot, .output-slot {
      width: 44px;
      height: 44px;
      background: #8b8b8b;
      border-top: 2px solid #373737;
      border-left: 2px solid #373737;
      border-right: 2px solid #ffffff;
      border-bottom: 2px solid #ffffff;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 10px;
      font-weight: 700;
      text-align: center;
      line-height: 1.1;
      padding: 2px;
      box-sizing: border-box;
    }
    .output-slot {
      width: 52px;
      height: 52px;
    }
    .arrow {
      font-size: 24px;
      font-weight: bold;
      color: #3f3f46;
    }
  </style>
</head>
<body>
  <h1>Soulbound Tome</h1>
  <p>Custom endgame item page with a 3x3 crafting table display.</p>

  <div class="crafting-box" aria-label="Crafting recipe">
    <div class="grid-3x3" id="grid"></div>
    <div class="arrow">➜</div>
    <div class="output-slot" id="output"></div>
  </div>

  <script>
    const recipe = {
      slots: [
        "Nether Star", "Enchanted Apple", "Nether Star",
        "Dragon Breath", "Book", "Dragon Breath",
        "", "Totem", ""
      ],
      result: "Soulbound Tome"
    };

    const gridEl = document.getElementById("grid");
    recipe.slots.forEach((item) => {
      const div = document.createElement("div");
      div.className = "slot";
      div.textContent = item;
      gridEl.appendChild(div);
    });
    document.getElementById("output").textContent = recipe.result;
  </script>
</body>
</html>
