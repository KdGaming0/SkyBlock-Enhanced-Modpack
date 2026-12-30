# 🛠 Update 6.1.0

Version 6.1.0 brings some smaller but very nice improvements to the modpack.

## ✨ Highlights

- **Inventory Buttons are back!**
  The original Inventory Buttons mod hasn't updated to Minecraft 26.3, so I've built it directly into **SkyBlock Enhancements**. If you had buttons set up with the old mod, they will automatically convert over. It also improves on the original with a visual drag-and-drop editor (`/sbe buttons`), multiple click triggers (so left-click and right-click can run two different actions on the same button), action types like running commands, copying text, opening URLs, switching presets, opening config screens, and toggling settings, and much more.
- **Customizable AH/BZ in Tooltips**
  AH/BZ tooltip prices have moved from Skyblocker to **SkyBlock Enhancements** for much more flexibility. You can use `/sbe prices` to customize which lines appear and how they look — including order, formatting, colors, and more. *(Existing installs are automatically migrated so prices won't show twice.)*
- **More Improvements & Fixes**
  Includes updates to multiple mods listed below, fixing bugs and adding improvements.

## ➕ Added
### Resource Packs
- **Defrosted**
## 🔄 Updated
### Mods
- **Enhancedsoundcontrol**: 1.0.0-26.3-fabric -> **1.1.0+26.3-fabric**
- **Iconographic**: 1.0.0-beta.7-26.3+c8ef76e7 -> **1.0.0-beta.9-26.3+228cd4ea**
- **Obe**: 26.3-2.0.0-beta.7 -> **26.3-2.0.0-beta.10**
- **Packcore**: 6.0.4+26.3 -> **6.0.5+26.3**
- **Scaleme**: 4.0.3+26.3 -> **4.0.4+26.3**
- **Skyblock Enhancements**: 2.0.0-26.3 -> **2.1.1+26.3**
- **SkyHanni**: 9.11.0-mc26.3 -> **9.12.0-mc26.3**
- **Enhanced Storage**: 2.1.1-26.3 -> **2.1.2+26.3**
- **Sodium Shadowy Path Blocks Fabric**: 8.1.0 -> **8.1.1**

## Default Config v6.0.3

### BZ/AH Prices
- BZ/AH in tooltips now come from **SkyBlock Enhancements** instead of Skyblocker. Use `/sbe prices` to edit what lines are active and how they look.

### Skyblocker
- Turned off the **NPC**, **George**, **Motes**, **Bazaar**, **Lowest BIN**, and **Average BIN** prices in tooltips, so they do not show twice. **Crafting Price** and **Est. Item Value** stay on.

### SkyHanni
- Turned off **Show Motes Price** in the Rift, for the same reason.

---

### ❓ FAQ
- **Does the pack work on Lunar Client?**
  Not out of the box, due to mod conflicts with Lunar's built-in features. To launch on Lunar, you must disable: *Cull Fewer Leaves, OneConfig, ChatTweaks, Chatting, Polydium,* and *PolyCompose*. For the best experience, Modrinth App (or Prism Launcher) is strongly recommended.
- **Why is my chunk render distance low after updating?**
  In 6.0, **Bobby was removed** and replaced by **SBO's Chunk Cache** for keeping distant chunks loaded on Hypixel. If you updated from 5.x instead of doing a fresh install, your old SBO config won't have it turned on yet. To fix this, run `/sbo settings` → **Performance** → **Chunk Cache**, enable **Chunk Cache** and **Everywhere** (and optionally **Save to Disk** so cached chunks appear immediately when rejoining an island).

### 💡 Need Help?
Join us on **[Discord](https://discord.gg/pdwxyjTta7)** or **[Fluxer](https://fluxer.gg/3jJy9cp6)** for support.

Thanks for using SkyBlock Enhanced!
