# 🛠 Update 6.1.1

## 🔄 Updated
### Mods
- **Packcore**: 6.0.5+26.3 -> **6.0.6+26.3**
- **Scaleme**: 4.0.4+26.3 -> **4.0.5+26.3**
- **Skyblock Enhancements**: 2.1.1+26.3 -> **2.1.2+26.3**
- **SkyHanni**: 9.12.0-mc26.3 -> **10.0.0-mc26.3**
- **Skyblocker**: 6.12.0-beta.3-26.3 -> **6.12.0+26.3**

## Default Config v6.0.4

### Skyblocker
- Turned off **Obtained Date** in item tooltips (`enableObtainedDate: false`), since SkyBlock Enhancements now provides it.

---

### ❓ FAQ
- **Does the pack work on Lunar Client?**
  Not out of the box, due to mod conflicts with Lunar's built-in features. To launch on Lunar, you must disable: *Cull Fewer Leaves, OneConfig, ChatTweaks, Chatting, Polydium,* and *PolyCompose*. For the best experience, Modrinth App (or Prism Launcher) is strongly recommended.
- **Why is my chunk render distance low after updating?**
  In 6.0, **Bobby was removed** and replaced by **SBO's Chunk Cache** for keeping distant chunks loaded on Hypixel. If you updated from 5.x instead of doing a fresh install, your old SBO config won't have it turned on yet. To fix this, run  → **Performance** → **Chunk Cache**, enable **Chunk Cache** and **Everywhere** (and optionally **Save to Disk** so cached chunks appear immediately when rejoining an island).

### 💡 Need Help?
Join us on **[Discord](https://discord.gg/pdwxyjTta7)** or **[Fluxer](https://fluxer.gg/3jJy9cp6)** for support.

Thanks for using SkyBlock Enhanced!

---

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

---

# 🛠 Update 6.0.6

## 🔄 Updated
### Mods
- **Btrbz**: 0.18.1-alpha+26.3 -> **0.18.2-alpha+26.3**
- **Skyrecipes**: 0.7.0-26.3 -> **0.7.1+26.3**
- **Obe**: 26.3-2.0.0-beta.5 -> **26.3-2.0.0-beta.7**
- **Packcore**: 6.0.3+26.3 -> **6.0.4+26.3**
- **SkyHanni**: 9.10.0-mc26.3 -> **9.11.0-mc26.3**

## Fixes
- Fixed a crash caused by the new OBE update and Entity Culling

---

### Good To Know about 6.0
1. Lunar Client: The pack no longer works on Lunar Client unless you disable the following mods: Cull Fewer Leaves, OneConfig, ChatTweaks, Chatting, Polydium, and PolyCompose. For the best experience, Modrinth is highly recommended.
2. Low Chunk Render Distance: If you updated the modpack instead of doing a fresh install, your render distance may appear low. To fix this, enable Chunk Caching for all islands in SBO.

### 💡 Need Help?
Join us on **[Discord](https://discord.gg/pdwxyjTta7)** or **[Fluxer](https://fluxer.gg/3jJy9cp6)** for support.

Thanks for using SkyBlock Enhanced!

---

# 🛠 Update 6.0.5

## 🔄 Updated
### Mods
- **Gnetum**: 4.7.0-26.3-fabric -> **4.8.0+26.3-fabric**
- **Modernfix Fabric**: 5.29.1 -> **5.29.1-build.2**
- **OneConfig**: 26.3-fabric-1.12.0 -> **26.3-fabric-1.13.0**
- **Obe**: 26.3-1.3.3 -> **26.3-2.0.0-beta.5**
- **Polycompose**: 26.3-fabric-3.2.2 -> **26.3-fabric-3.3.0**
- **Polydium**: 1.5.0-26.3 -> **1.5.3+26.3**
- **SkyBlockPv**: 1.10.1-26.3 -> **1.10.2-26.3**
- **Uilib Fabric**: 22.1.1 -> **22.1.2**

## Default Config v6.0.2

### Chatting
- Added a default **COOP** chat tab (`config/chatting/chattabs.json`) that captures SkyBlock Co-op chat messages, channel notifications, member invites/joins/leaves/kicks, and automatically prefixes outgoing messages with `/cc `.

---

### Good To Know about 6.0
1. Lunar Client: The pack no longer works on Lunar Client unless you disable the following mods: Cull Fewer Leaves, OneConfig, ChatTweaks, Chatting, Polydium, and PolyCompose. For the best experience, Modrinth is highly recommended.
2. Low Chunk Render Distance: If you updated the modpack instead of doing a fresh install, your render distance may appear low. To fix this, enable Chunk Caching for all islands in SBO.

### 💡 Need Help?
Join us on **[Discord](https://discord.gg/pdwxyjTta7)** or **[Fluxer](https://fluxer.gg/3jJy9cp6)** for support.

Thanks for using SkyBlock Enhanced!

---

# 🛠 Update 6.0.4

## 🔄 Updated
### Mods
- **Btrbz**: 0.18.0-alpha+26.3 -> **0.18.1-alpha+26.3**
- **Chattweaks**: 1.2.8+26.3 -> **1.2.9+26.3**
- **Chatting**: 3.2.10+26.3 -> **3.2.11+26.3**
- **Modernfix**: 5.27.21-build.2 -> **5.29.1**
- **Packcore**: 6.0.2+26.3 -> **6.0.3+26.3**
- **SkyOcean**: 1.19.1-26.3 -> **1.19.3-26.3**

## Fixes
- Shaders (SkyHanni): Fixed SkyHanni's lines and boxes—such as navigation lines and the correct Livid line—not showing when shaders are enabled.
- Shaders (Skyblocker): Fixed Skyblocker's waypoints and highlight boxes appearing as a giant white cube when using shaders with Vulkan. (this was fixed in 6.0.3)

## Default Config v6.0.1

### ImmediatelyFast
- Disabled **Font Atlas Resizing** (`font_atlas_resizing: false`) to prevent a redundant font reload on startup caused by the Hypixel server resource pack.

### Mod Menu
- Disabled **Update Checker** (`update_checker: false`) to reduce background network activity during startup (mod updates are managed through the modpack).

---

### Good To Know about 6.0
1. Lunar Client: The pack no longer works on Lunar Client unless you disable the following mods: Cull Fewer Leaves, OneConfig, ChatTweaks, Chatting, Polydium, and PolyCompose. For the best experience, Modrinth is highly recommended.
2. Low Chunk Render Distance: If you updated the modpack instead of doing a fresh install, your render distance may appear low. To fix this, enable Chunk Caching for all islands in SBO.

### 💡 Need Help?
Join us on **[Discord](https://discord.gg/pdwxyjTta7)** or **[Fluxer](https://fluxer.gg/3jJy9cp6)** for support.

Thanks for using SkyBlock Enhanced!

---

# 🛠 Update 6.0.3

## 🔄 Updated
### Mods
- **Btrbz**: 0.17.0-alpha+26.3 -> **0.18.0-alpha+26.3**
- **Chattweaks**: 1.2.7+26.3 -> **1.2.8+26.3**
- **Chatting**: 3.2.8-26.3 -> **3.2.10+26.3**
- **FastServerPings**: 1.1.5+26.4 -> **1.1.6+26.4**
- **Packcore**: 6.0.1-26.3 -> **6.0.2+26.3**

---

### Good To Know about 6.0
1. Lunar Client: The pack no longer works on Lunar Client unless you disable the following mods: Cull Fewer Leaves, OneConfig, ChatTweaks, Chatting, Polydium, and PolyCompose. For the best experience, Modrinth is highly recommended.
2. Low Chunk Render Distance: If you updated the modpack instead of doing a fresh install, your render distance may appear low. To fix this, enable Chunk Caching for all islands in SBO.

### 💡 Need Help?
Join us on **[Discord](https://discord.gg/pdwxyjTta7)** or **[Fluxer](https://fluxer.gg/3jJy9cp6)** for support.

Thanks for using SkyBlock Enhanced!

---

# 🛠 Update 6.0.2

## 🔄 Updated
### Mods
- **CustomScoreboard**: 1.14.1-26.3 -> **1.14.2-26.3**
- **Scaleme**: 4.0.1-26.3 -> **4.0.3+26.3**
- **SkyOcean**: 1.19.0-26.3 -> **1.19.1-26.3**

## Good To Know about 6.0
1. Lunar Client: The pack no longer works on Lunar Client unless you disable the following mods: Cull Fewer Leaves, OneConfig, ChatTweaks, Chatting, Polydium, and PolyCompose. For the best experience, Modrinth is highly recommended.
2. Low Chunk Render Distance: If you updated the modpack instead of doing a fresh install, your render distance may appear low. To fix this, enable Chunk Caching for all islands in SBO.

---

### 💡 Need Help?
Join us on **[Discord](https://discord.gg/pdwxyjTta7)** or **[Fluxer](https://fluxer.gg/3jJy9cp6)** for support.

Thanks for using SkyBlock Enhanced!

---

# 🛠 Update 6.0.1

A quick security patch updating **SBO** to `0.9.0`. The SBO developers patched a potential security issue found in older versions—there are no known cases of it being exploited (it would require their own server to be compromised), but everyone is encouraged to update as a precaution.

## 🔄 Updated
### Mods
- **SBO**: `0.8.1+26.3-fabric` → **`0.9.0+26.3-fabric`**

## Good To Know about 6.0
1. **Lunar Client:** The pack no longer works on Lunar Client unless you disable the following mods: *Cull Fewer Leaves, OneConfig, ChatTweaks, Chatting, Polydium,* and *PolyCompose*. For the best experience, Modrinth is highly recommended.
2. **Low Chunk Render Distance:** If you updated the modpack instead of doing a fresh install, your render distance may appear low. To fix this, enable **Chunk Caching for all islands** in SBO.

---

### 💡 Need Help?
Join us on **[Discord](https://discord.gg/pdwxyjTta7)** or **[Fluxer](https://fluxer.gg/3jJy9cp6)** for support.

Thanks for using SkyBlock Enhanced!

---

# SkyBlock Enhanced 6.0.0

Version **6.0.0** is here! A new major update bringing the pack to **Minecraft 26.3**. Update 6.0 has been long in the making and offers significant improvements over 5.x when it comes to stability and performance. It features major updates to my own SkyBlock mods, along with a trimmed mod list focused on performance and a cleaner out-of-the-box experience.

This update was built around the idea that no modpack can be perfect for everyone, but a solid foundation can go a long way. Since 5.0 released, Modrinth has updated their app so adding and disabling mods in a modpack is easier than ever. With that in mind, I wanted SBE 6.0 to be a base that covers the needs of 98% of users without adding 10 extra mods just to please the last 2%. For those extras, you can easily add or toggle mods yourself in just a couple of clicks in the Modrinth App.

To do so just: 

1. Install the modpack.
2. Open the instance.
3. To disable a mod, click **View Content** and toggle off the mod you don't want from the list. They will stay disabled across modpack updates, so you can still easily update the rest of the pack.
4. To add content, click **Add Content**, search for the mod, resource pack, or shader pack you want, and add it. Added mods also stay when you update the modpack — just remember to update them when the pack moves to a new Minecraft version (an **Update Mods** button will appear right below **Add Content**).

That's how easy it is to personalize the pack while still getting a solid, pre-configured foundation you can jump right into.

## What's new

Here are the major highlights of this update:

- **Updated to Minecraft 26.3**
- **Defaulting to the Vulkan graphics API** for massive performance gains
- **PackCore 6.0.1** — redesigned Configuration menu and Welcome Wizard, faster backups, and a smaller jar size
- **Major updates to my own mods** — Scale Me 4.0, Enhanced Storage 2.1, Enhanced Sound Control 1.0, and SkyBlock Enhancements 2.0
- **New mods** — Polydium (VulkanMod+), PolyReflex, Windows Priority Boost, Particle Core, Cull Fewer Leaves, Chatting, ChatTweaks, and Iconographic
- **Streamlined mod, resource pack, and shader list** — removed less-used mods and resource packs to make the pack download faster, run better, and stay more stable. If you used any of the removed mods or resource packs, you can easily add them back yourself.
- **Anonymous telemetry** — added 100% anonymous telemetry (opt-out in the Welcome Wizard) covering which choices you make in the Welcome Wizard and which mods you disable from the base pack, helping me decide which default configs to use and which mods to add or remove from the pack.

## Updating

For most users, you can **update as normal**.

A fresh install is recommended if:
- You want a clean start on the new 6.0 default configs, or
- You run into issues carrying over an older 5.x install.

> If you have added your own mods, make sure to update them to **Minecraft 26.3**.

## Mod, resource pack & shader changes

<details>
<summary>Added</summary>

**Mods**
- **Chatting (Chat Animations + More)** (`v3.2.8`)
- **ChatTweaks (Compact Chat + More)** (`v1.2.7`)
- **Cull Fewer Leaves** (`1.1.3`)
- **Iconographic** (`1.0.0-beta.7+c8ef76e7`)
- **Particle Core** (`0.3.3+fix1+26.2`) — replaces AsyncParticles
- **Polydium (VulkanMod+)** (`1.5.0`)
- **PolyReflex (Reflex / Anti-Lag / Hit-Reg)** (`0.2.4`)
- **Windows Priority Boost** (`1.0.0`)

**Dependencies**
- **Fzzy Config** (`0.7.7+fix3+26.3`) — required by Particle Core
- **OneConfig** (`1.12.0`) — required by Chatting / ChatTweaks
- **PolyCompose** (`v3.2.2`)

**Shaders**
- **Complementary Shaders - Reimagined** (`r5.10.1`)

</details>

<details>
<summary>Removed</summary>

**Mods**
- **AsyncParticles** — replaced by Particle Core
- **Auth Me**
- **Bobby** — now handled by SBO
- **Controlling**
- **Cubes Without Borders** — Minecraft now has built-in borderless fullscreen
- **Enhanced Chat** — replaced by Chatting & ChatTweaks
- **Force Close World Loading Screen** — Debugify has the same functionality
- **Inventory Buttons**
- **Language Reload**
- **MarketGuard for Hypixel SkyBlock**
- **More Culling** — replaced by Cull Fewer Leaves
- **Network Protocol Disconnect** — built into PackCore 6.0
- **ping-offset-miner**
- **ScamScreener for Hypixel SkyBlock**

**Dependencies**
- **Cloth Config API**
- **oωo (owo-lib)**
- **Searchables**

**Resource Packs**
- **Skyblock Dark Mode**
- **defrosted**
- **Faithful 32x**
- **looshy**
- **Sophie's Hypixel Skyblock Enchants**

**Shaders**
- **Complementary Shaders - Unbound** — replaced by Complementary Shaders - Reimagined
- **MakeUp - Ultra Fast**

</details>

<details>
<summary>Updated (Notable)</summary>

- **Minecraft**: 26.2 → **26.3**
- **PackCore**: 5.2.3 → **6.0.1**
- **Scale Me**: 3.3.2 → **4.0.1**
- **Enhanced Storage**: 2.0.0 → **2.1.1**
- **Enhanced Sound Control**: 0.2.0 → **1.0.0**
- **Enhanced SkyRecipes**: 0.6.3 → **0.7.0**
- **SkyBlock Enhancements**: 1.2.1 → **2.0.0**
- **SkyHanni**: 9.9.0 → **9.10.0**
- **Skyblocker**: 6.12.0-beta.2 → **6.12.0-beta.3**
- **Sodium**: 0.9.2 → **0.9.4**
- **Sodium Extra**: 0.9.5 → **0.9.7**
- **Sodium Shadowy Path Blocks**: 7.0.1 → **8.1.0**
- **Lithium**: 0.25.3 → **0.26.6**
- **ImmediatelyFast**: 1.16.6 → **1.17.2**
- **Iris Shaders**: 1.11.4 → **1.12.3**
- **Optimized Block Entities [OBE]**: 1.2.18 → **1.3.3**
- **Fabric API**: 0.161.2 → **0.170.0**
- **Odin**: 0.3.6 → **0.4.2**
- **BtrBz**: 0.16.0-alpha → **0.17.0-alpha**
- **Better Hypixel Chat**: 0.3.2 → **0.3.3**
- **Modern Warp Menu**: 0.2.4 → **0.2.5**
- **Mod Menu**: 20.0.5 → **21.0.3**
- **Debugify**: 26.2.0.1 → **26.3.0.0**
- **No Chat Reports**: 2.20.5 → **2.21.3**
- **No Chat Restrictions**: 1.3.0 → **1.4.0**
- **SBO**: 0.8.1-beta.9 → **0.8.1**
- **ModernFix-mVUS**: 5.27.21-build.1 → **5.27.21-build.2**
- **Text Placeholder API**: 3.1.0-beta.1 → **3.2.0**
- **UI Lib**: 21.1.2 → **22.1.1**

</details>

---

### Special Thanks
A huge thanks to **FeBa10** for helping test and giving valuable feedback throughout the development of 6.0!

### Need Help?
Join us on **[Discord](https://discord.gg/pdwxyjTta7)** or **[Fluxer](https://fluxer.gg/3jJy9cp6)** for support.

Thanks for using SkyBlock Enhanced!

---

# 🛠 Update 6.0.1

A notable update featuring mod additions, removals, and various updates.

## ➕ Added
### Mods
- **26.3**
- **ChatTweaks (Compact Chat + More)**
- **Chatting**
- **Cull Fewer Leaves**
- **Fzzy Config**
- **Hypixel Mod API**
- **Iconographic**
- **OneConfig**
- **Particle Core**
- **PolyCompose**
- **PolyReflex (Reflex / Anti Lag / Hit Reg)**
- **Polydium**
- **Stella | Hypixel Skyblock**
- **Windows Priority Boost**

### Shaders
- **Complementary Shaders Reimagined**
## ➖ Removed
### Mods
- **26.2**
- **26.1.2**
- **AsyncParticles**
- **Auth Me**
- **Bobby**
- **Cloth Config API (Fabric/Forge/NeoForge)**
- **Controlling**
- **Cubes Without Borders**
- **Enhanced Chat**
- **Inventory Buttons**
- **Language Reload**
- **MarketGuard For HypixelSkyblock**
- **MoreCulling**
- **Network Protocol Disconnect**
- **PackCore**
- **ScamScreener For Hypixel SkyBlock**
- **Searchables**
- **Stella**
- **Kennytvs Epic Force Close Loading Screen Mod For Fabric**
- **Oωo (owo Lib)**
- **Ping Offset Miner**

### Resource Packs
- **Faithful 32x**
- **Skyblock Dark Mode**
- **Sophie's Hypixel Skyblock Enchants**
- **Defrosted**
- **Looshy**

### Shaders
- **Complementary Shaders Unbound**
- **MakeUp Ultra Fast | Shaders**
## 🔄 Updated
### Mods
- **Better Hypixel Chat**: 0.3.2+26.2 -> **0.3.3+26.3**
- **Btrbz**: 0.16.0-alpha+26.2 -> **0.17.0-alpha+26.3**
- **Catharsis**: 1.0.0-beta.23-26.2 -> **1.0.0-beta.23-26.3**
- **CustomScoreboard**: 1.14.1-26.2 -> **1.14.1-26.3**
- **Debugify**: 26.2.0.1 -> **26.3.0.0**
- **Skyrecipes**: 0.6.3+26.2 -> **0.7.0-26.3**
- **Enhancedsoundcontrol**: 0.2.0+26.2 -> **1.0.0-26.3-fabric**
- **Entityculling Fabric**: 1.12.3-mc26.2 -> **1.12.3-mc26.3**
- **Fabric Api**: 0.161.1+26.2 -> **0.170.0-26.3**
- **Feesh**: 1.20.0+26.2-fabric -> **1.21.0+26.3-fabric**
- **Gnetum**: 4.6.5+26.2-fabric -> **4.7.0-26.3-fabric**
- **ImmediatelyFast Fabric**: 1.16.5+26.2 -> **1.17.2-26.3**
- **Iris Fabric**: 1.11.4 -> **1.12.3-mc26.3**
- **Ixeris**: 4.7.0+26.2-fabric -> **4.7.1-26.3-fabric**
- **Lithium Fabric**: 0.25.3 -> **0.26.6-mc26.3**
- **Modmenu**: 20.0.5 -> **21.0.3**
- **Modernwarpmenu**: 0.2.4+26.2 -> **0.2.5+26.3**
- **Modernfix**: 5.27.21-build.1 -> **5.27.21-build.2**
- **NoChatReports FABRIC MC26.2**: 26.2-v2.20.5 -> **26.3-v2.21.3**
- **NoChatRestrictions Fabric MC26.2**: 26.2-v1.3.0 -> **26.3-v1.4.0**
- **Odin**: 0.3.6 -> **0.4.2**
- **Obe**: 26.2-1.2.17 -> **26.3-1.3.3**
- **PacketFixer Fabric**: 3.3.6 -> **3.3.6**
- **Reliable Recipe Viewer**: 9.0.4+26.2-fabric -> **9.0.4-26.3-fabric**
- **Scaleme**: 3.3.2+26.2 -> **4.0.1-26.3**
- **Skinlayers3d Fabric**: 1.12.0-mc26.2 -> **1.12.0-mc26.3**
- **Skyblock Enhancements**: 1.2.1+26.2 -> **2.0.0-26.3**
- **SkyBlockPv**: 1.10.1-26.2 -> **1.10.1-26.3**
- **SkyHanni**: 9.8.0-mc26.2 -> **9.9.0-mc26.3**
- **SkyOcean**: 1.19.0-26.2 -> **1.19.0-26.3**
- **Enhanced Storage**: 2.0.0+26.2 -> **2.1.1-26.3**
- **SBO**: 0.8.1-beta.9+26.2-fabric -> **0.8.1+26.3-fabric**
- **Skyblocker**: 6.12.0-beta.2+26.2 -> **6.12.0-beta.3-26.3**
- **Sodium Fabric**: 0.9.2 -> **0.9.4-mc26.3**
- **Sodium Extra Fabric**: 0.9.5 -> **0.9.7-mc26.3**
- **Sodium Shadowy Path Blocks Fabric**: 7.0.1 -> **8.1.0**
- **Stella**: 1.0.7+26.2 -> **1.0.8+26.3**
- **Stfu**: 2.9.1-26.2 -> **2.9.1-26.3**
- **Placeholder Api**: 3.1.0-beta.1+26.2 -> **3.2.0-26.3**
- **Uilib Fabric**: 21.1.2 -> **22.1.1**
- **Yet Another Config Lib**: 3.9.12+26.2-fabric -> **3.9.12-26.3-fabric**
- **Zoomify**: 2.17.2 -> **2.17.2-mc26.3-universal**

---

### 🛠 Troubleshooting & Tips
- Getting random crashes and you are using shaders? Disable Iris. The mod has been unstable lately, as it is on life support while a new replacement is being developed.
- The first launch after updating may take slightly longer than usual.
- If Modrinth does not show the update, refresh the instance page or just wait abit.

### 💡 Need Help?
Join us on **[Discord](https://discord.gg/pdwxyjTta7)** or **[Fluxer](https://fluxer.gg/3jJy9cp6)** for support.

Thanks for using SkyBlock Enhanced!

---

# 🛠 Update 5.4.17

## ➕ Added
### Mods
- **Hypixel Mod API**

## 🔄 Updated
### Mods
- **Cloth Config**: 26.2.155 -> **26.2.171**
- **Cwb**: 5.0.0+26.2 -> **5.0.1+26.2**
- **Fabric Api**: 0.161.1+26.2 -> **0.161.2+26.2**
- **Feesh**: 1.20.0+26.2-fabric -> **1.21.0+26.2-fabric**
- **Gnetum**: 4.6.5+26.2-fabric -> **4.7.0+26.2-fabric**
- **ImmediatelyFast Fabric**: 1.16.5+26.2 -> **1.16.6+26.2**
- **Ixeris**: 4.7.0+26.2-fabric -> **4.7.1+26.2-fabric**
- **Obe**: 26.2-1.2.17 -> **26.2-1.2.18**
- **SkyHanni**: 9.8.0-mc26.2 -> **9.9.0-mc26.2**
- **Stella**: 1.0.7+26.2 -> **1.0.8+26.2**

### Resource Packs
- **! §3defrosted §8[§f16x§8] [v1.4.1]**: 1.4.1] -> **1.5]**

---

### 🛠 Troubleshooting & Tips
- Getting random crashes and you are using shaders? Disable Iris. The mod has been unstable lately, as it is on life support while a new replacement is being developed.
- The first launch after updating may take slightly longer than usual.
- If Modrinth does not show the update, refresh the instance page or just wait abit.

### 💡 Need Help?
Join us on **[Discord](https://discord.gg/pdwxyjTta7)** or **[Fluxer](https://fluxer.gg/3jJy9cp6)** for support.

Thanks for using SkyBlock Enhanced!

---

# 🛠 Update 5.4.16

## 🔄 Updated
### Mods
- **Cloth Config**: 26.2.155 -> **26.2.171**
- **Fabric Api**: 0.161.1+26.2 -> **0.161.2+26.2**
- **Gnetum**: 4.6.5+26.2-fabric -> **4.7.0+26.2-fabric**
- **ImmediatelyFast Fabric**: 1.16.5+26.2 -> **1.16.6+26.2**
- **Ixeris**: 4.7.0+26.2-fabric -> **4.7.1+26.2-fabric**
- **SkyHanni**: 9.8.0-mc26.2 -> **9.9.0-mc26.2**

---

### 🛠 Troubleshooting & Tips
- Getting random crashes and you are using shaders? Disable Iris. The mod has been unstable lately, as it is on life support while a new replacement is being developed.
- The first launch after updating may take slightly longer than usual.
- If Modrinth does not show the update, refresh the instance page or just wait abit.

### 💡 Need Help?
Join us on **[Discord](https://discord.gg/pdwxyjTta7)** or **[Fluxer](https://fluxer.gg/3jJy9cp6)** for support.

Thanks for using SkyBlock Enhanced!

---

# 🛠 Update 5.4.15

## 🔄 Updated
### Mods
- **Modmenu**: 20.0.4 -> **20.0.5**
- **Reliable Recipe Viewer**: 9.0.2+26.2-fabric -> **9.0.4+26.2-fabric**
- **Skinlayers3d Fabric**: 1.11.4-mc26.2 -> **1.12.0-mc26.2**
- **SkyBlockPv**: 1.10.0-26.2 -> **1.10.1-26.2**
- **SBO**: 0.8.1-beta.4+26.2-fabric -> **0.8.1-beta.9+26.2-fabric**
- **Skyblocker**: 6.12.0-beta.1+26.2 -> **6.12.0-beta.2+26.2**
- **Sodium Shadowy Path Blocks Fabric**: 7.0.0 -> **7.0.1**

---

### 🛠 Troubleshooting & Tips
- Getting random crashes and you are using shaders? Disable Iris. The mod has been unstable lately, as it is on life support while a new replacement is being developed.
- The first launch after updating may take slightly longer than usual.
- If Modrinth does not show the update, refresh the instance page or just wait abit.

### 💡 Need Help?
Join us on **[Discord](https://discord.gg/pdwxyjTta7)** or **[Fluxer](https://fluxer.gg/3jJy9cp6)** for support.

Thanks for using SkyBlock Enhanced!

---

# 🛠 Update 5.4.14

## 🔄 Updated
### Mods
- **Btrbz**: 0.15.1-alpha+26.2 -> **0.16.0-alpha+26.2**
- **CustomScoreboard**: 1.13.2-26.2 -> **1.14.1-26.2**
- **Entityculling Fabric**: 1.12.2-mc26.2 -> **1.12.3-mc26.2**
- **Feesh**: 1.19.0+26.2-fabric -> **1.20.0+26.2-fabric**
- **SkyBlock Legacy**: old -> **new**
- **Ixeris**: 4.6.11+26.2-fabric -> **4.7.0+26.2-fabric**
- **Reliable Recipe Viewer**: 9.0.1+26.2-fabric -> **9.0.2+26.2-fabric**
- **Yet Another Config Lib**: 3.9.7+26.2-fabric -> **3.9.12+26.2-fabric**
- **Zoomify**: 2.17.1 -> **2.17.2**

---

### 🛠 Troubleshooting & Tips
- Getting random crashes and you are using shaders? Disable Iris. The mod has been unstable lately, as it is on life support while a new replacement is being developed.
- The first launch after updating may take slightly longer than usual.
- If Modrinth does not show the update, refresh the instance page or just wait abit.

### 💡 Need Help?
Join us on **[Discord](https://discord.gg/pdwxyjTta7)** or **[Fluxer](https://fluxer.gg/3jJy9cp6)** for support.

Thanks for using SkyBlock Enhanced!

---

# 🛠 Update 5.4.13

## 🔄 Updated
### Mods
- **Skyrecipes**: 0.6.2+26.2 -> **0.6.3+26.2**
- **SkyHanni**: 9.7.0-mc26.2 -> **9.8.0-mc26.2**

---

### 🛠 Troubleshooting & Tips
- Getting random crashes and you are using shaders? Disable Iris. The mod has been unstable lately, as it is on life support while a new replacement is being developed.
- The first launch after updating may take slightly longer than usual.
- If Modrinth does not show the update, refresh the instance page or just wait abit.

### 💡 Need Help?
Join us on **[Discord](https://discord.gg/pdwxyjTta7)** or **[Fluxer](https://fluxer.gg/3jJy9cp6)** for support.

Thanks for using SkyBlock Enhanced!

---

# 🛠 Update 5.4.12

## 🔄 Updated
### Mods
- **AsyncParticles**: 26.2.2.13+26.2 -> **26.2.2.14+26.2**
- **Skyrecipes**: 0.6.0+26.2 -> **0.6.2+26.2**
- **Fabric Api**: 0.161.0+26.2 -> **0.161.1+26.2**
- **Fabric Language Kotlin**: 1.14.2+kotlin.2.4.21 -> **1.14.4+kotlin.2.5.0**
- **Feesh**: 1.18.3+26.2-fabric -> **1.19.0+26.2-fabric**
- **Modernfix**: 5.27.19-build.2 -> **5.27.21-build.1**
- **Obe**: 26.2-1.2.16 -> **26.2-1.2.17**
- **Reliable Recipe Viewer**: 8.11.3+26.2-fabric -> **9.0.1+26.2-fabric**
- **SkyHanni**: 9.6.0-mc26.2 -> **9.7.0-mc26.2**
- **SkyOcean**: 1.18.2-26.2 -> **1.19.0-26.2**
- **SBO**: 0.8.1-beta.3+26.2-fabric -> **0.8.1-beta.4+26.2-fabric**

### Shaders
- **ComplementaryUnbound R5.10**: 5.10 -> **5.10.1**

---

### 🛠 Troubleshooting & Tips
- Getting random crashes and you are using shaders? Disable Iris. The mod has been unstable lately, as it is on life support while a new replacement is being developed.
- The first launch after updating may take slightly longer than usual.
- If Modrinth does not show the update, refresh the instance page or just wait abit.

### 💡 Need Help?
Join us on **[Discord](https://discord.gg/pdwxyjTta7)** or **[Fluxer](https://fluxer.gg/3jJy9cp6)** for support.

Thanks for using SkyBlock Enhanced!

---

# 🛠 Update 5.4.11

## 🔄 Updated
### Mods
- **Skyrecipes**: 0.5.13+26.2 -> **0.6.0+26.2**
- **Modmenu**: 20.0.3 -> **20.0.4**
- **SkyHanni**: 9.5.0-mc26.2 -> **9.6.0-mc26.2**
- **SBO**: 0.8.1-beta.1+26.2-fabric -> **0.8.1-beta.3+26.2-fabric**
- **Skyblocker**: 6.11.0+26.2 -> **6.12.0-beta.1+26.2**

---

### 🛠 Troubleshooting & Tips
- Getting random crashes and you are using shaders? Disable Iris. The mod has been unstable lately, as it is on life support while a new replacement is being developed.
- The first launch after updating may take slightly longer than usual.
- If Modrinth does not show the update, refresh the instance page or just wait abit.

### 💡 Need Help?
Join us on **[Discord](https://discord.gg/pdwxyjTta7)** or **[Fluxer](https://fluxer.gg/3jJy9cp6)** for support.

Thanks for using SkyBlock Enhanced!

---

# 🛠 Update 5.4.10

## 🔄 Updated
### Mods
- **AsyncParticles**: 26.2.2.12+26.2 -> **26.2.2.13+26.2**
- **Catharsis**: 1.0.0-beta.22-26.2 -> **1.0.0-beta.23-26.2**
- **Compacting**: 1.1.1+26.2 -> **1.2.0+26.2**
- **Entityculling Fabric**: 1.12.1-mc26.2 -> **1.12.2-mc26.2**
- **Feesh**: 1.18.2+26.2-fabric -> **1.18.3+26.2-fabric**
- **NoChatReports FABRIC MC26.2**: 26.2-v2.20.4 -> **26.2-v2.20.5**
- **Obe**: 26.2-1.2.13 -> **26.2-1.2.16**
- **SBO**: 0.7.2-beta.3+26.2-fabric -> **0.8.1-beta.1+26.2-fabric**
- **Stella**: 1.0.6+26.2 -> **1.0.7+26.2**
- **Zoomify**: 2.17.0 -> **2.17.1**

### Resource Packs
- **Sophie's Enchants V2.3.1**: 2.3.1 -> **2.3.2**

### Shaders
- **MakeUp UltraFast**: 9.6 -> **9.6b**

---

### 🛠 Troubleshooting & Tips
- Getting random crashes and you are using shaders? Disable Iris. The mod has been unstable lately, as it is on life support while a new replacement is being developed.
- The first launch after updating may take slightly longer than usual.
- If Modrinth does not show the update, refresh the instance page or just wait abit.

### 💡 Need Help?
Join us on **[Discord](https://discord.gg/pdwxyjTta7)** or **[Fluxer](https://fluxer.gg/3jJy9cp6)** for support.

Thanks for using SkyBlock Enhanced!

---

# 🛠 Update 5.4.9

A small patch with a few mod updates and stability improvements.

## 🔄 Updated
### Mods
- **Feesh**: 1.18.1+26.2-fabric -> **1.18.2+26.2-fabric**
- **NoChatReports FABRIC MC26.2**: 26.2-v2.20.3 -> **26.2-v2.20.4**

---

### 🛠 Troubleshooting & Tips
- Getting random crashes and you are using shaders? Disable Iris. The mod has been unstable lately, as it is on life support while a new replacement is being developed.
- The first launch after updating may take slightly longer than usual.
- If Modrinth does not show the update, refresh the instance page or just wait abit.

### 💡 Need Help?
Join us on **[Discord](https://discord.gg/pdwxyjTta7)** or **[Fluxer](https://fluxer.gg/3jJy9cp6)** for support.

Thanks for using SkyBlock Enhanced!

---

# 🛠 Update 5.4.8

## 🔄 Updated
### Mods
- **Feesh**: 1.18.0+26.2-fabric -> **1.18.1+26.2-fabric**
- **NoChatReports FABRIC**: 26.2-v2.20.2 -> **26.2-v2.20.3**
- **NoChatRestrictions Fabric MC26.2**: 26.2-v1.2.3 -> **26.2-v1.3.0**
- **Obe**: 26.2-1.2.5 -> **26.2-1.2.13**
- **SkyHanni**: 9.4.0-mc26.2 -> **9.5.0-mc26.2**

### Shaders
- **ComplementaryUnbound R5.9.3**: 5.9.3 -> **5.10**

---

### 🛠 Troubleshooting & Tips
- Getting random crashes and you are using shaders? Disable Iris. The mod has been unstable lately, as it is on life support while a new replacement is being developed.
- The first launch after updating may take slightly longer than usual.
- If Modrinth does not show the update, refresh the instance page or just wait abit.

### 💡 Need Help?
Join us on **[Discord](https://discord.gg/pdwxyjTta7)** or **[Fluxer](https://fluxer.gg/3jJy9cp6)** for support.

Thanks for using SkyBlock Enhanced!

---


# 🛠 Update 5.4.7

## 🔄 Updated
### Mods
- **AsyncParticles**: 26.2.2.11+26.2 -> **26.2.2.12+26.2**
- **Feesh**: 1.17.0+26.2-fabric -> **1.18.0+26.2-fabric**
- **Packcore**: 5.2.2+26.2 -> **5.2.3+26.2**

---

### 🛠 Troubleshooting & Tips
- Getting random crashes and you are using shaders? Disable Iris. The mod has been unstable lately, as it is on life support while a new replacement is being developed.
- The first launch after updating may take slightly longer than usual.
- If Modrinth does not show the update, refresh the instance page or just wait abit.

### 💡 Need Help?
Join us on **[Discord](https://discord.gg/pdwxyjTta7)** or **[Fluxer](https://fluxer.gg/3jJy9cp6)** for support.

Thanks for using SkyBlock Enhanced!

---

# 🛠 Update 5.4.6

## 🔄 Updated
### Mods
- **Entityculling Fabric**: 1.11.3-mc26.2 -> **1.12.1-mc26.2**
- **FastServerPings**: 1.1.5+26.3 -> **1.1.5+26.4**
- **Gnetum**: 4.6.4+26.2-fabric -> **4.6.5+26.2-fabric**
- **Obe**: 26.2-1.2.1 -> **26.2-1.2.5**
- **SkyHanni**: 9.3.0-mc26.2 -> **9.4.0-mc26.2**

### Resource Packs
- **Sophie's Enchants V2.3.0**: 2.3.0 -> **2.3.1**

---

### 🛠 Troubleshooting & Tips
- Getting random crashes and you are using shaders? Disable Iris. The mod has been unstable lately, as it is on life support while a new replacement is being developed.
- The first launch after updating may take slightly longer than usual.
- If Modrinth does not show the update, refresh the instance page or just wait abit.

### 💡 Need Help?
Join us on **[Discord](https://discord.gg/pdwxyjTta7)** or **[Fluxer](https://fluxer.gg/3jJy9cp6)** for support.

Thanks for using SkyBlock Enhanced!

---

# 🛠 Update 5.4.5

## 🔄 Updated
### Mods
- **Moreculling Fabric**: 26.2-1.8.1 -> **26.2-1.8.2**
- **Obe**: 26.2-1.2.0 -> **26.2-1.2.1**
- **Reliable Recipe Viewer**: 8.11.2+26.2-fabric -> **8.11.3+26.2-fabric**
- **SkyBlockPv**: 1.9.2-26.2 -> **1.10.0-26.2**
- **SBO**: 0.7.2-beta.2+26.2-fabric -> **0.7.2-beta.3+26.2-fabric**

---

### 🛠 Troubleshooting & Tips
- Getting random crashes and you are using shaders? Disable Iris. The mod has been unstable lately, as it is on life support while a new replacement is being developed.
- The first launch after updating may take slightly longer than usual.
- If Modrinth does not show the update, refresh the instance page or just wait abit.

### 💡 Need Help?
Join us on **[Discord](https://discord.gg/pdwxyjTta7)** or **[Fluxer](https://fluxer.gg/3jJy9cp6)** for support.

Thanks for using SkyBlock Enhanced!

---


# 🛠 Update 5.4.4

## 🔄 Updated
### Mods
- **Btrbz**: 0.15.0-alpha+26.2 -> **0.15.1-alpha+26.2**
- **Feesh**: 1.16.0+26.2-fabric -> **1.17.0+26.2-fabric**
- **Gnetum**: 4.6.3+26.2-fabric -> **4.6.4+26.2-fabric**
- **SkyBlock Legacy**: old -> **new**
- **Ixeris**: 4.6.10+26.2-fabric -> **4.6.11+26.2-fabric**
- **Reliable Recipe Viewer**: 8.11.1+26.2-fabric -> **8.11.2+26.2-fabric**
- **Rpc**: 1.2.10+26.1-26.3 -> **1.3.0+26.1-26.3-fabric**
- **Scamscreener**: 2.6.1+26.2 -> **2.7.0+26.2**
- **SBO**: 0.7.2-beta.1+26.2-fabric -> **0.7.2-beta.2+26.2-fabric**

---

### 🛠 Troubleshooting & Tips
- Getting random crashes and you are using shaders? Disable Iris. The mod has been unstable lately, as it is on life support while a new replacement is being developed.
- The first launch after updating may take slightly longer than usual.
- If Modrinth does not show the update, refresh the instance page or just wait abit.

### 💡 Need Help?
Join us on **[Discord](https://discord.gg/pdwxyjTta7)** or **[Fluxer](https://fluxer.gg/3jJy9cp6)** for support.

Thanks for using SkyBlock Enhanced!

---

# 🛠 Update 5.4.3

## 🔄 Updated
### Mods
- **Fabric 0.19.5**: 0.19.5 -> **0.20.1**
- **Cwb**: 4.1.0+26.2 -> **5.0.0+26.2**
- **SkyBlock Legacy**: old -> **new**
- **Marketguard**: 1.5.0+26.2 -> **1.5.1+26.2**
- **SkyHanni**: 9.2.0-mc26.2 -> **9.3.0-mc26.2**
- **Sodium Extra Fabric**: 0.9.4 -> **0.9.5**

---

### 🛠 Troubleshooting & Tips
- Getting random crashes and you are using shaders? Disable Iris. The mod has been unstable lately, as it is on life support while a new replacement is being developed.
- The first launch after updating may take slightly longer than usual.
- If Modrinth does not show the update, refresh the instance page or just wait abit.

### 💡 Need Help?
Join us on **[Discord](https://discord.gg/pdwxyjTta7)** or **[Fluxer](https://fluxer.gg/3jJy9cp6)** for support.

Thanks for using SkyBlock Enhanced!

---

# 🛠 Update 5.4.2

## 🔄 Updated
### Mods
- **Btrbz**: 0.14.0-alpha+26.2 -> **0.15.0-alpha+26.2**
- **Ixeris**: 4.6.9+26.2-fabric -> **4.6.10+26.2-fabric**
- **Obe**: 26.2-1.1.53 -> **26.2-1.2.0**
- **Reliable Recipe Viewer**: 8.10.11+26.2-fabric -> **8.11.1+26.2-fabric**
- **Rpc**: 1.2.9+26.1-26.3 -> **1.2.10+26.1-26.3**
- **SBO**: 0.7.0+26.2-fabric -> **0.7.2-beta.1+26.2-fabric**

### Shaders
- **MakeUp UltraFast**: 9.5g -> **9.6**

---

### 🛠 Troubleshooting & Tips
- Getting random crashes and you are using shaders? Disable Iris. The mod has been unstable lately, as it is on life support while a new replacement is being developed.
- The first launch after updating may take slightly longer than usual.
- If Modrinth does not show the update, refresh the instance page or just wait abit.

### 💡 Need Help?
Join us on **[Discord](https://discord.gg/pdwxyjTta7)** or **[Fluxer](https://fluxer.gg/3jJy9cp6)** for support.

Thanks for using SkyBlock Enhanced!

---

# 🛠 Update 5.4.1

## 🔄 Updated
### Mods
- **AsyncParticles**: 26.2.2.10+26.2 -> **26.2.2.11+26.2**
- **Feesh**: 1.15.1+26.2-fabric -> **1.16.0+26.2-fabric**
- **Ixeris**: 4.6.8+26.2-fabric -> **4.6.9+26.2-fabric**
- **Obe**: 26.2-1.1.52 -> **26.2-1.1.53**
- **Reliable Recipe Viewer**: 8.10.10+26.2-fabric -> **8.10.11+26.2-fabric**
- **Rpc**: 1.2.8+26.1-26.3 -> **1.2.9+26.1-26.3**
- **Skinlayers3d Fabric**: 1.11.3-mc26.2 -> **1.11.4-mc26.2**
- **SkyOcean**: 1.18.1-26.2 -> **1.18.2-26.2**
- **Skyblocker**: 6.10.4+26.2 -> **6.11.0+26.2**

### Resource Packs
- **Skyblock Dark UI 1.18 For 26.1.2+**: 1.18 -> **1.19**
- **Sophie's Enchants V2.2.0**: 2.2.0 -> **2.3.0**

---

### 🛠 Troubleshooting & Tips
- Getting random crashes and you are using shaders? Disable Iris. The mod has been unstable lately, as it is on life support while a new replacement is being developed.
- The first launch after updating may take slightly longer than usual.
- If Modrinth does not show the update, refresh the instance page or just wait abit.

### 💡 Need Help?
Join us on **[Discord](https://discord.gg/pdwxyjTta7)** or **[Fluxer](https://fluxer.gg/3jJy9cp6)** for support.

Thanks for using SkyBlock Enhanced!

---

# 🛠 Update 5.4.0

This update brings Enhanced Storage 2.0, with up to 5× higher FPS in the storage overlay and lots of new features. You can see the full list on [Modrinth](https://modrinth.com/mod/skyblock-enhanced-storage).

## 🔄 Updated
### Mods
- **Asynclogger**: 2.2.2+26.1.2-fabric -> **2.2.3+26.1.2-fabric**
- **Btrbz**: 0.13.0-alpha+26.2 -> **0.14.0-alpha+26.2**
- **Obe**: 26.2-1.1.51 -> **26.2-1.1.52**
- **Reliable Recipe Viewer**: 8.10.9+26.2-fabric -> **8.10.10+26.2-fabric**
- **Rpc**: 1.2.7+26.1-26.2 -> **1.2.8+26.1-26.3**
- **SkyHanni**: 9.1.0-mc26.2 -> **9.2.0-mc26.2**
- **Enhanced Storage**: 1.2.2+26.2 -> **2.0.0+26.2**

---

### 🛠 Troubleshooting & Tips
- Getting random crashes and you are using shaders? Disable Iris. The mod has been unstable lately, as it is on life support while a new replacement is being developed.
- The first launch after updating may take slightly longer than usual.
- If Modrinth does not show the update, refresh the instance page or just wait abit.

### 💡 Need Help?
Join us on **[Discord](https://discord.gg/pdwxyjTta7)** or **[Fluxer](https://fluxer.gg/3jJy9cp6)** for support.

Thanks for using SkyBlock Enhanced!

---

# 🛠 Update 5.3.6

## 🔄 Updated
### Mods
- **CustomScoreboard**: 1.12.14-26.2 -> **1.13.2-26.2**
- **FastServerPings**: 1.1.4+26.3 -> **1.1.5+26.3**
- **Obe**: 26.2-1.1.50 -> **26.2-1.1.51**
- **SBO**: 0.6.0+26.2-fabric -> **0.7.0+26.2-fabric**

---

### 🛠 Troubleshooting & Tips
- Getting random crashes and you are using shaders? Disable Iris. The mod has been unstable lately, as it is on life support while a new replacement is being developed.
- The first launch after updating may take slightly longer than usual.
- If Modrinth does not show the update, refresh the instance page or just wait abit.

### 💡 Need Help?
Join us on **[Discord](https://discord.gg/pdwxyjTta7)** or **[Fluxer](https://fluxer.gg/3jJy9cp6)** for support.

Thanks for using SkyBlock Enhanced!

---

# 🛠 Update 5.3.5

## 🔄 Updated
### Mods
- **AsyncParticles**: 26.2.2.9+26.2 -> **26.2.2.10+26.2**
- **Entityculling Fabric**: 1.11.2-mc26.2 -> **1.11.3-mc26.2**
- **Fabric Language Kotlin**: 1.14.1+kotlin.2.4.20 -> **1.14.2+kotlin.2.4.21**
- **Feesh**: 1.15.0+26.2-fabric -> **1.15.1+26.2-fabric**
- **SkyBlock Legacy**: old -> **new**
- **SkyOcean**: 1.17.2-26.2 -> **1.18.1-26.2**
- **Zoomify**: 2.16.3+26.2 -> **2.17.0**

### Resource Packs
- **Sophie's Enchants 2.2.0 Beta 2**: 2.2.0 -> **2.2.0**

---

### 🛠 Troubleshooting & Tips
- Getting random crashes and you are using shaders? Disable Iris. The mod has been unstable lately, as it is on life support while a new replacement is being developed.
- The first launch after updating may take slightly longer than usual.
- If Modrinth does not show the update, refresh the instance page or just wait abit.

### 💡 Need Help?
Join us on **[Discord](https://discord.gg/pdwxyjTta7)** or **[Fluxer](https://fluxer.gg/3jJy9cp6)** for support.

Thanks for using SkyBlock Enhanced!

---

# 🛠 Update 5.3.4

## 🔄 Updated
### Mods
- **Btrbz**: 0.12.0-alpha+26.2 -> **0.13.0-alpha+26.2**
- **Skyrecipes**: 0.5.12+26.2 -> **0.5.13+26.2**
- **Feesh**: 1.14.0+26.2-fabric -> **1.15.0+26.2-fabric**
- **Gnetum**: 4.6.1+26.2-fabric -> **4.6.3+26.2-fabric**
- **SkyBlock Legacy**: old -> **new**
- **Language Reload**: 1.7.7+26.2 -> **1.7.8+26.2**
- **NoChatRestrictions Fabric MC26.2**: 26.2-v1.2.2 -> **26.2-v1.2.3**
- **Odin**: 0.3.4 -> **0.3.6**
- **Obe**: 26.2-1.1.49 -> **26.2-1.1.50**
- **Scaleme**: 3.3.1+26.2 -> **3.3.2+26.2**

### Resource Packs
- **§dlooshy §7[§f26.1§7] [v0.13]**: 26.1§7] -> **26.1§7]**

### Shaders
- **MakeUp UltraFast**: 9.5f -> **9.5g**

---

### 🛠 Troubleshooting & Tips
- Getting random crashes and you are using shaders? Disable Iris. The mod has been unstable lately, as it is on life support while a new replacement is being developed.
- The first launch after updating may take slightly longer than usual.
- If Modrinth does not show the update, refresh the instance page or just wait abit.

### 💡 Need Help?
Join us on **[Discord](https://discord.gg/pdwxyjTta7)** or **[Fluxer](https://fluxer.gg/3jJy9cp6)** for support.

Thanks for using SkyBlock Enhanced!

---

# 🛠 Update 5.3.3

A small patch with a few mod updates and stability improvements.

## 🔄 Updated
### Mods
- **SkyBlockPv**: 1.9.1-26.2 -> **1.9.2-26.2**
- **SBO**: 0.5.2+26.2-fabric -> **0.6.0+26.2-fabric**

---

### 🛠 Troubleshooting & Tips
- Getting random crashes and you are using shaders? Disable Iris. The mod has been unstable lately, as it is on life support while a new replacement is being developed.
- The first launch after updating may take slightly longer than usual.
- If Modrinth does not show the update, refresh the instance page or just wait abit.

### 💡 Need Help?
Join us on **[Discord](https://discord.gg/pdwxyjTta7)** or **[Fluxer](https://fluxer.gg/3jJy9cp6)** for support.

Thanks for using SkyBlock Enhanced!

---

# 🛠 Update 5.3.2

## 🔄 Updated
### Mods
- **Debugify**: 26.2.0.0 -> **26.2.0.1**
- **Skyrecipes**: 0.5.11+26.2 -> **0.5.12+26.2**
- **Modmenu**: 20.0.2 -> **20.0.3**
- **Modernfix**: 5.27.19-build.1 -> **5.27.19-build.2**
- **Obe**: 26.2-1.1.46 -> **26.2-1.1.49**
- **Packcore**: 5.2.0+26.2 -> **5.2.2+26.2**
- **Reliable Recipe Viewer**: 8.10.5+26.2-fabric -> **8.10.9+26.2-fabric**
- **SkyBlockPv**: 1.8.9-26.2 -> **1.9.1-26.2**
- **Stella**: 1.0.6+26.2-b4 -> **1.0.6+26.2**
- **Zoomify**: 2.16.1+26.2 -> **2.16.3+26.2**

### Resource Packs
- **Sophie's Enchants V2.1.0**: 2.1.0 -> **2.2.0**

### Shaders
- **MakeUp UltraFast**: 9.5e -> **9.5f**

---

### 🛠 Troubleshooting & Tips
- Getting random crashes and you are using shaders? Disable Iris. The mod has been unstable lately, as it is on life support while a new replacement is being developed.
- The first launch after updating may take slightly longer than usual.
- If Modrinth does not show the update, refresh the instance page or just wait abit.

### 💡 Need Help?
Join us on **[Discord](https://discord.gg/pdwxyjTta7)** or **[Fluxer](https://fluxer.gg/3jJy9cp6)** for support.

Thanks for using SkyBlock Enhanced!

---

# 🛠 Update 5.3.1

## 🔄 Updated
### Mods
- **Entityculling Fabric**: 1.11.1-mc26.2 -> **1.11.2-mc26.2**
- **Gnetum**: 4.6.0+26.2-fabric -> **4.6.1+26.2-fabric**

---

### 🛠 Troubleshooting & Tips
- Getting random crashes and you are using shaders? Disable Iris. The mod has been unstable lately, as it is on life support while a new replacement is being developed.
- The first launch after updating may take slightly longer than usual.
- If Modrinth does not show the update, refresh the instance page or just wait abit.

### 💡 Need Help?
Join us on **[Discord](https://discord.gg/pdwxyjTta7)** or **[Fluxer](https://fluxer.gg/3jJy9cp6)** for support.

Thanks for using SkyBlock Enhanced!

---

# 🛠 Update 5.3.0

Full change log between 5.2.11 and 5.3.0

## ➕ Added
### Mods
- **26.2**
- **Ping Offset Miner**
## 🔄 Updated
### Mods
- **AsyncParticles**: 26.1.2.6+26.1.2 -> **26.2.2.9+26.2**
- **Authme Fabric**: 9.2.1+26.1 -> **9.3.0+26.2**
- **Better Hypixel Chat**: 0.3.1+26.1.2 -> **0.3.2+26.2**
- **Bobby**: 5.2.13 -> **5.2.15**
- **Btrbz**: 0.11.3-alpha+26.1.x -> **0.12.0-alpha+26.2**
- **Catharsis**: 1.0.0-beta.21-26.1 -> **1.0.0-beta.22-26.2**
- **Cloth Config**: 26.1.154 -> **26.2.155**
- **Compacting**: 1.1.1+26.1 -> **1.1.1+26.2**
- **Controlling Fabric**: 26.1.2-26.1.2.4 -> **26.2-26.2.4**
- **CrashAssistant Fabric**: 26.1-1.11.12 -> **26.2-26.3-1.11.14**
- **Cwb**: 4.1.0+26.1 -> **4.1.0+26.2**
- **CustomScoreboard**: 1.12.14-2-26.1 -> **1.12.14-26.2**
- **Debugify**: 26.1.2.2 -> **26.2.0.0**
- **Enhanced Chat**: 0.3.1+26.1.2 -> **0.4.0+26.2**
- **Skyrecipes**: 0.5.11+26.1.2 -> **0.5.11+26.2**
- **Enhancedsoundcontrol**: 0.2.0+26.1.2 -> **0.2.0+26.2**
- **Entityculling Fabric**: 1.10.5-mc26.1 -> **1.11.1-mc26.2**
- **Fabric Api**: 0.155.3+26.1.2 -> **0.161.0+26.2**
- **Feesh**: 1.13.0+26.1-fabric -> **1.14.0+26.2-fabric**
- **Gnetum**: 4.5.4+26.1.2-fabric -> **4.6.0+26.2-fabric**
- **ImmediatelyFast Fabric**: 1.15.3+26.1 -> **1.16.5+26.2**
- **Inventorybuttons**: 26.1-1.2.3 -> **26.2-1.2.3**
- **Iris Fabric**: 1.11.4 -> **1.11.4**
- **Ixeris**: 4.6.5+26.1.2-fabric -> **4.6.8+26.2-fabric**
- **Language Reload**: 1.7.7+26.1.2 -> **1.7.7+26.2**
- **Lithium Fabric**: 0.24.7 -> **0.25.3**
- **Marketguard**: 1.5.0-beta.3+26.1.2 -> **1.5.0+26.2**
- **Modmenu**: 18.0.1 -> **20.0.2**
- **Modernwarpmenu**: 0.2.4+26.1.2 -> **0.2.4+26.2**
- **Modernfix**: 5.27.19-build.1 -> **5.27.19-build.1**
- **Moreculling Fabric**: 26.1.2-1.7.3 -> **26.2-1.8.1**
- **NoChatReports FABRIC**: 26.1-v2.19.0 -> **26.2-v2.20.2**
- **NoChatRestrictions Fabric MC26.1**: 26.1-v1.1.2 -> **26.2-v1.2.2**
- **Odin**: 0.3.2 -> **0.3.4**
- **Obe**: 26.1.2-1.1.47-beta.1 -> **26.2-1.1.46**
- **Packcore**: 5.1.4+26.1.2 -> **5.2.0+26.2**
- **Packetfixer Fabric**: 3.3.5-26.1.2 -> **3.3.6**
- **Reliable Recipe Viewer**: 8.10.4+26.1.2-fabric -> **8.10.5+26.2-fabric**
- **Scaleme**: 3.3.1+26.1.2 -> **3.3.1+26.2**
- **Scamscreener**: 2.6.1+26.1.2 -> **2.6.1+26.2**
- **Searchables Fabric**: 26.1.2-1.0.2 -> **26.2-1.0.1**
- **Stfu**: 2.9.1-26.1 -> **2.9.1-26.2**
- **Skinlayers3d Fabric**: 1.11.2-mc26.1 -> **1.11.3-mc26.2**
- **Skyblock Enhancements**: 1.1.12+26.1.2 -> **1.2.1+26.2**
- **SkyBlockPv**: 1.8.9-26.1 -> **1.8.9-26.2**
- **SkyHanni**: 7.56.0-mc26.1 -> **9.1.0-mc26.2**
- **SkyOcean**: 1.17.2-26.1 -> **1.17.2-26.2**
- **Enhanced Storage**: 1.2.2+26.1.2 -> **1.2.2+26.2**
- **SBO**: 0.5.2+26.1.2-fabric -> **0.5.2+26.2-fabric**
- **Skyblocker**: 6.10.2+26.1.2 -> **6.10.4+26.2**
- **Sodium Fabric**: 0.9.2 -> **0.9.2**
- **Sodium Extra Fabric**: 0.9.3 -> **0.9.4**
- **Stella**: 1.0.6+26.1-b4 -> **1.0.6+26.2-b4**
- **Placeholder Api**: 3.0.0+26.1 -> **3.1.0-beta.1+26.2**
- **Uilib Fabric**: 20.1.4 -> **21.1.2**
- **Yet Another Config Lib**: 3.9.6+26.1-fabric -> **3.9.7+26.2-fabric**
- **Zoomify**: 2.16.1+26.1 -> **2.16.1+26.2**
- **Forcecloseloadingscreen**: 2.3.5 -> **2.3.6**
- **Owo Lib**: 0.13.1+26.1 -> **0.13.1+26.2**

### Resource Packs
- **Faithful 32x 26.1**: 26.1 -> **26.2**

### Shaders
- **ComplementaryUnbound R5.9.1**: 5.9.1 -> **5.9.3**

---

### 🛠 Troubleshooting & Tips
- Getting random crashes and you are using shaders? Disable Iris. The mod has been unstable lately, as it is on life support while a new replacement is being developed.
- The first launch after updating may take slightly longer than usual.
- If Modrinth does not show the update, refresh the instance page or just wait abit.

### 💡 Need Help?
Join us on **[Discord](https://discord.gg/pdwxyjTta7)** or **[Fluxer](https://fluxer.gg/3jJy9cp6)** for support.

Thanks for using SkyBlock Enhanced!

---

# 🛠 Update 5.3.0-beta.3

## 🔄 Updated
### Mods
- **Catharsis**: 1.0.0-beta.21-26.2 -> **1.0.0-beta.22-26.2**
- **CrashAssistant Fabric**: 26.2-1.11.12 -> **26.2-26.3-1.11.13**
- **Odin**: 0.3.4 -> **0.3.4**
- **Reliable Recipe Viewer**: 8.10.4+26.2-fabric -> **8.10.5+26.2-fabric**
- **SkyHanni**: 7.56.0-mc26.2 -> **7.57.0-mc26.2**
- **Skyblocker**: 6.10.3+26.2 -> **6.10.4+26.2**
- **Sodium Extra Fabric**: 0.9.3 -> **0.9.4**

## Know Issues
- When using shaders, enchanted items in the hotbar go dark, and while in the inventory they flicker. Temporary fix is to disable Gentum.

---

### 🛠 Troubleshooting & Tips
- Getting random crashes and you are using shaders? Disable Iris. The mod has been unstable lately, as it is on life support while a new replacement is being developed.
- The first launch after updating may take slightly longer than usual.
- If Modrinth does not show the update, refresh the instance page or just wait abit.

### 💡 Need Help?
Join us on **[Discord](https://discord.gg/pdwxyjTta7)** or **[Fluxer](https://fluxer.gg/3jJy9cp6)** for support.

Thanks for using SkyBlock Enhanced!

---

# 🛠 Update 5.3.0-beta.2

## ➕ Added
### Mods
- **Odin**
## 🔄 Updated
### Mods
- **AsyncParticles**: 26.2.2.8+26.2 -> **26.2.2.9+26.2**
- **Feesh**: 1.13.0+26.2-fabric -> **1.14.0+26.2-fabric**
- **Skyblock Enhancements**: 1.2.0+26.2 -> **1.2.1+26.2**
- **Skyblocker**: 6.10.2+26.2 -> **6.10.3+26.2**

### Shaders
- **ComplementaryUnbound R5.9.1**: 5.9.1 -> **5.9.3**

---

### 🛠 Troubleshooting & Tips
- Getting random crashes and you are using shaders? Disable Iris. The mod has been unstable lately, as it is on life support while a new replacement is being developed.
- The first launch after updating may take slightly longer than usual.
- If Modrinth does not show the update, refresh the instance page or just wait abit.

### 💡 Need Help?
Join us on **[Discord](https://discord.gg/pdwxyjTta7)** or **[Fluxer](https://fluxer.gg/3jJy9cp6)** for support.

Thanks for using SkyBlock Enhanced!

---

# 🛠 Update 5.3.0-beta.1

After a long wait, the modpack has finally been updated to 26.2!

There aren't many notable changes this time around, just a version bump and the addition of a new mod, Ping Offset Miner.

Odin has also been removed because it won't be updated to 26.2. It's skipping straight to 26.3, so it won't be added back until the modpack updates to 26.3.

## ➕ Added
### Mods
- **26.2**
- **Ping Offset Miner**
## ➖ Removed
### Mods
- **26.1.2**
- **Odin Hypixel Skyblock**
## 🔄 Updated
### Mods
- **AsyncParticles**: 26.1.2.6+26.1.2 -> **26.2.2.8+26.2**
- **Authme Fabric**: 9.2.1+26.1 -> **9.3.0+26.2**
- **Better Hypixel Chat**: 0.3.1+26.1.2 -> **0.3.2+26.2**
- **Bobby**: 5.2.13 -> **5.2.15**
- **Btrbz**: 0.11.3-alpha+26.1.x -> **0.11.3-alpha+26.2**
- **Catharsis**: 1.0.0-beta.21-26.1 -> **1.0.0-beta.21-26.2**
- **Cloth Config**: 26.1.154 -> **26.2.155**
- **Compacting**: 1.1.1+26.1 -> **1.1.1+26.2**
- **Controlling Fabric**: 26.1.2-26.1.2.4 -> **26.2-26.2.2**
- **CrashAssistant Fabric**: 26.1-1.11.12 -> **26.2-1.11.12**
- **Cwb**: 4.1.0+26.1 -> **4.1.0+26.2**
- **CustomScoreboard**: 1.12.14-2-26.1 -> **1.12.14-26.2**
- **Debugify**: 26.1.2.2 -> **26.2.0.0**
- **Enhanced Chat**: 0.3.1+26.1.2 -> **0.4.0+26.2**
- **Skyrecipes**: 0.5.11+26.1.2 -> **0.5.11+26.2**
- **Enhancedsoundcontrol**: 0.2.0+26.1.2 -> **0.2.0+26.2**
- **Entityculling Fabric**: 1.10.5-mc26.1 -> **1.10.5-mc26.2**
- **Fabric Api**: 0.155.3+26.1.2 -> **0.160.0+26.2**
- **Feesh**: 1.13.0+26.1-fabric -> **1.13.0+26.2-fabric**
- **Gnetum**: 4.5.4+26.1.2-fabric -> **4.5.5+26.2-fabric**
- **ImmediatelyFast Fabric**: 1.15.3+26.1 -> **1.16.4+26.2**
- **Inventorybuttons**: 26.1-1.2.3 -> **26.2-1.2.3**
- **Iris Fabric**: 1.11.4 -> **1.11.4**
- **Ixeris**: 4.6.5+26.1.2-fabric -> **4.6.5+26.2-fabric**
- **Language Reload**: 1.7.7+26.1.2 -> **1.7.7+26.2**
- **Lithium Fabric**: 0.24.7 -> **0.25.3**
- **Marketguard**: 1.5.0-beta.3+26.1.2 -> **1.5.0-beta.3+26.2**
- **Modmenu**: 18.0.1 -> **20.0.2**
- **Modernwarpmenu**: 0.2.4+26.1.2 -> **0.2.4+26.2**
- **Modernfix**: 5.27.19-build.1 -> **5.27.19-build.1**
- **Moreculling Fabric**: 26.1.2-1.7.3 -> **26.2-1.8.1**
- **NoChatReports FABRIC**: 26.1-v2.19.0 -> **26.2-v2.20.2**
- **NoChatRestrictions Fabric MC26.1**: 26.1-v1.1.2 -> **26.2-v1.2.2**
- **Obe**: 26.1.2-1.1.47-beta.1 -> **26.2-1.1.46**
- **Packcore**: 5.1.4+26.1.2 -> **5.2.0+26.2**
- **Packetfixer Fabric**: 3.3.5-26.1.2 -> **3.3.6**
- **Reliable Recipe Viewer**: 8.10.4+26.1.2-fabric -> **8.10.4+26.2-fabric**
- **Scaleme**: 3.3.1+26.1.2 -> **3.3.1+26.2**
- **Scamscreener**: 2.6.1+26.1.2 -> **2.6.1+26.2**
- **Searchables Fabric**: 26.1.2-1.0.2 -> **26.2-1.0.1**
- **Stfu**: 2.9.1-26.1 -> **2.9.1-26.2**
- **Skinlayers3d Fabric**: 1.11.2-mc26.1 -> **1.11.2-mc26.2**
- **Skyblock Enhancements**: 1.1.12+26.1.2 -> **1.2.0+26.2**
- **SkyBlockPv**: 1.8.9-26.1 -> **1.8.9-26.2**
- **SkyHanni**: 7.56.0-mc26.1 -> **7.56.0-mc26.2**
- **SkyOcean**: 1.17.2-26.1 -> **1.17.2-26.2**
- **Enhanced Storage**: 1.2.2+26.1.2 -> **1.2.2+26.2**
- **SBO**: 0.5.2+26.1.2-fabric -> **0.5.2+26.2-fabric**
- **Skyblocker**: 6.10.2+26.1.2 -> **6.10.2+26.2**
- **Sodium Fabric**: 0.9.2 -> **0.9.2**
- **Sodium Extra Fabric**: 0.9.3 -> **0.9.3**
- **Stella**: 1.0.6+26.1-b4 -> **1.0.6+26.2-b4**
- **Placeholder Api**: 3.0.0+26.1 -> **3.1.0-beta.1+26.2**
- **Uilib Fabric**: 20.1.4 -> **21.1.2**
- **Yet Another Config Lib**: 3.9.6+26.1-fabric -> **3.9.6+26.2-fabric**
- **Zoomify**: 2.16.1+26.1 -> **2.16.1+26.2**
- **Forcecloseloadingscreen**: 2.3.5 -> **2.3.6**
- **Owo Lib**: 0.13.1+26.1 -> **0.13.1+26.2**

### Resource Packs
- **Faithful 32x 26.1**: 26.1 -> **26.2**

---

### 🛠 Troubleshooting & Tips
- Getting random crashes and you are using shaders? Disable Iris. The mod has been unstable lately, as it is on life support while a new replacement is being developed.
- The first launch after updating may take slightly longer than usual.
- If Modrinth does not show the update, refresh the instance page or just wait abit.

### 💡 Need Help?
Join us on **[Discord](https://discord.gg/pdwxyjTta7)** or **[Fluxer](https://fluxer.gg/3jJy9cp6)** for support.

Thanks for using SkyBlock Enhanced!

---


# 🛠 Update 5.2.11

## 🔄 Updated
### Mods
- **Iris Fabric**: 1.11.3 -> **1.11.4**
- **Modmenu**: 18.0.0 -> **18.0.1**
- **Obe**: 26.1.2-1.1.45 -> **26.1.2-1.1.47-beta.1**
- **SkyHanni**: 7.55.0-mc26.1 -> **7.56.0-mc26.1**
- **Sodium Fabric**: 0.9.1 -> **0.9.2**

### Shaders
- **ComplementaryUnbound R5.9**: 5.9 -> **5.9.1**

---

### 🛠 Troubleshooting & Tips
- Getting random crashes and you are using shaders? Disable Iris. The mod has been unstable lately, as it is on life support while a new replacement is being developed.
- The first launch after updating may take slightly longer than usual.
- If Modrinth does not show the update, refresh the instance page or just wait abit.

### 💡 Need Help?
Join us on **[Discord](https://discord.gg/pdwxyjTta7)** or **[Fluxer](https://fluxer.gg/3jJy9cp6)** for support.

Thanks for using SkyBlock Enhanced!

---


# 🛠 Update 5.2.10

## 🔄 Updated
### Mods
- **Skyrecipes**: 0.5.9+26.1.2 -> **0.5.11+26.1.2**
- **Fabric Api**: 0.155.2+26.1.2 -> **0.155.3+26.1.2**
- **Fabric Language Kotlin**: 1.13.13+kotlin.2.4.10 -> **1.14.1+kotlin.2.4.20**
- **Inventorybuttons**: 26.1-1.2.2 -> **26.1-1.2.3**
- **Reliable Recipe Viewer**: 8.10.2+26.1.2-fabric -> **8.10.4+26.1.2-fabric**
- **Scamscreener**: 2.6.1+26.1.2 -> **2.6.1+26.1.2**
- **SkyHanni**: 7.54.0-mc26.1 -> **7.55.0-mc26.1**

### Shaders
- **MakeUp UltraFast**: 9.5d -> **9.5e**

---

### 🛠 Troubleshooting & Tips
- Getting random crashes and you are using shaders? Disable Iris. The mod has been unstable lately, as it is on life support while a new replacement is being developed.
- The first launch after updating may take slightly longer than usual.
- If Modrinth does not show the update, refresh the instance page or just wait abit.

### 💡 Need Help?
Join us on **[Discord](https://discord.gg/pdwxyjTta7)** or **[Fluxer](https://fluxer.gg/3jJy9cp6)** for support.

Thanks for using SkyBlock Enhanced!

---





# 🛠 Update 5.2.9

A small patch with a few mod updates and stability improvements.

## 🔄 Updated
### Mods
- **Skyrecipes**: 0.5.7+26.1.2 -> **0.5.9+26.1.2**
- **Reliable Recipe Viewer**: 8.9.2+26.1.2-fabric -> **8.10.2+26.1.2-fabric**
- **SkyHanni**: 7.53.0-mc26.1 -> **7.54.0-mc26.1**

---

### 🛠 Troubleshooting & Tips
- Getting random crashes and you are using shaders? Disable Iris. The mod has been unstable lately, as it is on life support while a new replacement is being developed.
- The first launch after updating may take slightly longer than usual.
- If Modrinth does not show the update, refresh the instance page or just wait abit.

### 💡 Need Help?
Join us on **[Discord](https://discord.gg/pdwxyjTta7)** or **[Fluxer](https://fluxer.gg/3jJy9cp6)** for support.

Thanks for using SkyBlock Enhanced!

---

# 🛠 Update 5.2.8

## 🔄 Updated
### Mods
- **Skyrecipes**: 0.5.6+26.1.2 -> **0.5.7+26.1.2**
- **Skyblocker**: 6.10.1+26.1.2 -> **6.10.2+26.1.2**

---

### 🛠 Troubleshooting & Tips
- Getting random crashes and you are using shaders? Disable Iris. The mod has been unstable lately, as it is on life support while a new replacement is being developed.
- The first launch after updating may take slightly longer than usual.
- If Modrinth does not show the update, refresh the instance page or just wait abit.

### 💡 Need Help?
Join us on **[Discord](https://discord.gg/pdwxyjTta7)** or **[Fluxer](https://fluxer.gg/3jJy9cp6)** for support.

Thanks for using SkyBlock Enhanced!

---

# 🛠 Update 5.2.7

## 🔄 Updated
### Mods
- **Odin**: 0.3.1 -> **0.3.2**
- **Obe**: 26.1.2-1.1.41 -> **26.1.2-1.1.45**
- **Reliable Recipe Viewer**: 8.9.1+26.1.2-fabric -> **8.9.2+26.1.2-fabric**
- **SkyHanni**: 7.52.0-mc26.1 -> **7.53.0-mc26.1**
- **Skyblocker**: 6.9.2+26.1.2 -> **6.10.1+26.1.2**

### Shaders
- **ComplementaryUnbound R5.8.1**: 5.8.1 -> **5.9**

---

### 🛠 Troubleshooting & Tips
- Getting random crashes and you are using shaders? Disable Iris. The mod has been unstable lately, as it is on life support while a new replacement is being developed.
- The first launch after updating may take slightly longer than usual.
- If Modrinth does not show the update, refresh the instance page or just wait abit.

### 💡 Need Help?
Join us on **[Discord](https://discord.gg/pdwxyjTta7)** or **[Fluxer](https://fluxer.gg/3jJy9cp6)** for support.

Thanks for using SkyBlock Enhanced!

---

# 🛠 Update 5.2.6

## 🔄 Updated
### Mods
- **Fabric 0.19.3**: 0.19.3 -> **0.19.5**
- **Skyblock Enhancements**: 1.1.11+26.1.2 -> **1.1.12+26.1.2**
- **SkyHanni**: 7.51.0-mc26.1 -> **7.52.0-mc26.1**
- **Enhanced Storage**: 1.2.1+26.1.2 -> **1.2.2+26.1.2**
- **Skyblocker**: 6.9.1+26.1.2 -> **6.9.2+26.1.2**

---

### 🛠 Troubleshooting & Tips
- Getting random crashes and you are using shaders? Disable Iris. The mod has been unstable lately, as it is on life support while a new replacement is being developed.
- The first launch after updating may take slightly longer than usual.
- If Modrinth does not show the update, refresh the instance page or just wait abit.

### 💡 Need Help?
Join us on **[Discord](https://discord.gg/pdwxyjTta7)** or **[Fluxer](https://fluxer.gg/3jJy9cp6)** for support.

Thanks for using SkyBlock Enhanced!

---

# 🛠 Update 5.2.5

## 🔄 Updated
### Mods
- **AsyncParticles**: 26.1.2.5+26.1.2 -> **26.1.2.6+26.1.2**
- **Btrbz**: 0.11.2-alpha+26.1.x -> **0.11.3-alpha+26.1.x**
- **Skyrecipes**: 0.5.5+26.1.2 -> **0.5.6+26.1.2**

### Resource Packs
- **Skyblock Dark UI 1.17 For 1.21.11+**: 1.17 -> **1.18**

---

### 🛠 Troubleshooting & Tips
- Getting random crashes and you are using shaders? Disable Iris. The mod has been unstable lately, as it is on life support while a new replacement is being developed.
- The first launch after updating may take slightly longer than usual.
- If Modrinth does not show the update, refresh the instance page or just wait abit.

### 💡 Need Help?
Join us on **[Discord](https://discord.gg/pdwxyjTta7)** or **[Fluxer](https://fluxer.gg/3jJy9cp6)** for support.

Thanks for using SkyBlock Enhanced!

---

# 🛠 Update 5.2.4

Small patch with an important fix for the game crashing.

## 🔄 Updated
### Mods
- **SkyBlock Legacy**: old -> **new**
- **SkyHanni**: 7.50.0-mc26.1 -> **7.51.0-mc26.1**

---

### 🛠 Troubleshooting & Tips
- Getting random crashes and you are using shaders? Disable Iris. The mod has been unstable lately, as it is on life support while a new replacement is being developed.
- The first launch after updating may take slightly longer than usual.
- If Modrinth does not show the update, refresh the instance page or just wait abit.

### 💡 Need Help?
Join us on **[Discord](https://discord.gg/pdwxyjTta7)** or **[Fluxer](https://fluxer.gg/3jJy9cp6)** for support.

Thanks for using SkyBlock Enhanced!

---

# 🛠 Update 5.2.3

## 🔄 Updated
### Mods
- **AsyncParticles**: 26.1.2.3+26.1.2 -> **26.1.2.5+26.1.2**
- **Btrbz**: 0.11.1-alpha+26.1.x -> **0.11.2-alpha+26.1.x**
- **Gnetum**: 4.5.3+26.1.2-fabric -> **4.5.4+26.1.2-fabric**
- **Packcore**: 5.1.3+26.1.2 -> **5.1.4+26.1.2**
- **Reliable Recipe Viewer**: 8.9.0+26.1.2-fabric -> **8.9.1+26.1.2-fabric**
- **SkyHanni**: 7.49.0-mc26.1 -> **7.50.0-mc26.1**

---

### 🛠 Troubleshooting & Tips
- Getting random crashes and you are using shaders? Disable Iris. The mod has been unstable lately, as it is on life support while a new replacement is being developed.
- The first launch after updating may take slightly longer than usual.
- If Modrinth does not show the update, refresh the instance page or just wait abit.

### 💡 Need Help?
Join us on **[Discord](https://discord.gg/pdwxyjTta7)** or **[Fluxer](https://fluxer.gg/3jJy9cp6)** for support.

Thanks for using SkyBlock Enhanced!

---

# 🛠 Update 5.2.2

## 🔄 Updated
### Mods
- **Feesh**: 1.12.3+26.1-fabric -> **1.13.0+26.1-fabric**
- **SkyHanni**: 7.48.0-mc26.1 -> **7.49.0-mc26.1**
- **SBO**: 0.5.1+26.1.2-fabric -> **0.5.2+26.1.2-fabric**

### Resource Packs
- **Sophie's Enchants V2.0.2**: 2.0.2 -> **2.1.0**

---

### 🛠 Troubleshooting & Tips
- Getting random crashes and you are using shaders? Disable Iris. The mod has been unstable lately, as it is on life support while a new replacement is being developed.
- The first launch after updating may take slightly longer than usual.
- If Modrinth does not show the update, refresh the instance page or just wait abit.

### 💡 Need Help?
Join us on **[Discord](https://discord.gg/pdwxyjTta7)** or **[Fluxer](https://fluxer.gg/3jJy9cp6)** for support.

Thanks for using SkyBlock Enhanced!

---

# 🛠 Update 5.2.1

## 🔄 Updated
### Mods
- **Skyrecipes**: 0.5.4+26.1.2 -> **0.5.5+26.1.2**
- **NoChatRestrictions Fabric MC26.1**: 26.1-v1.1.1 -> **26.1-v1.1.2**
- **Packcore**: 5.1.2+26.1.2 -> **5.1.3+26.1.2**
- **SBO**: 0.4.3+26.1.2-fabric -> **0.5.1+26.1.2-fabric**

### Resource Packs
- **§dlooshy §7[§f26.1§7] [v0.12]**: 26.1§7] -> **26.1§7]**

---

### 🛠 Troubleshooting & Tips
- Getting random crashes and you are using shaders? Disable Iris. The mod has been unstable lately, as it is on life support while a new replacement is being developed.
- The first launch after updating may take slightly longer than usual.
- If Modrinth does not show the update, refresh the instance page or just wait abit.

### 💡 Need Help?
Join us on **[Discord](https://discord.gg/pdwxyjTta7)** or **[Fluxer](https://fluxer.gg/3jJy9cp6)** for support.

Thanks for using SkyBlock Enhanced!

---

# 🛠 Update 5.2.0

Full changelog between 5.1.6 and 5.2.0.

Note: Voxy has been removed, and I have reverted to Bobby. After receiving bug reports about weird chunk rendering in 5.2.0-beta.1, I found that Voxy performs poorly on lower-end hardware and does not work on macOS. So, sadly, I have been forced to revert the change.

I still believe Voxy is the better mod, but only if you have the hardware to run it. If you want to use Voxy, you can do !add-mod in any chat in the discord to learn how to add it back.

## ➕ Added
### Mods
- **Custom Scoreboard**
- **Fast Server Pings**
- **Oωo (owo Lib)**
## ➖ Removed
### Mods
- **Fast IP Ping**
## 🔄 Updated
### Mods
- **AsyncParticles**: 26.1.2.2+26.1.2 -> **26.1.2.3+26.1.2**
- **Btrbz**: 0.10.3-alpha+26.1.x -> **0.11.1-alpha+26.1.x**
- **CrashAssistant Fabric**: 26.1-1.11.11 -> **26.1-1.11.12**
- **Skyrecipes**: 0.5.1+26.1.2 -> **0.5.4+26.1.2**
- **Ixeris**: 4.6.3+26.1.2-fabric -> **4.6.5+26.1.2-fabric**
- **NoChatRestrictions Fabric MC26.1**: 26.1-v1.1.0 -> **26.1-v1.1.1**
- **Odin**: 0.3.0 -> **0.3.1**
- **Obe**: 26.1.2-1.1.40-hotfix.2 -> **26.1.2-1.1.41**
- **Packcore**: 5.1.1+26.1.2 -> **5.1.2+26.1.2**
- **Reliable Recipe Viewer**: 8.7.3+26.1.2-fabric -> **8.9.0+26.1.2-fabric**
- **Scaleme**: 3.3.0+26.1.2 -> **3.3.1+26.1.2**
- **SkyHanni**: 7.45.0-mc26.1 -> **7.48.0-mc26.1**
- **Enhanced Storage**: 1.1.1+26.1.2 -> **1.2.1+26.1.2**

### Shaders
- **MakeUp UltraFast**: 9.5c -> **9.5d**

---

# Default Config v5.2

### Stella
| Setting           | Value |
| ----------------- | ----- |
| Check for Updates | `Off` |
| Load Message      | `Off` |
| Cosmetics         | `Off` |
### SkyHanni
| Setting           | Value |
| ----------------- | ----- |
| Custom Scoreboard | `Off` |

---

### 🛠 Troubleshooting & Tips
- Getting random crashes and you are using shaders? Disable Iris. The mod has been unstable lately, as it is on life support while a new replacement is being developed.
- The first launch after updating may take slightly longer than usual.
- If Modrinth does not show the update, refresh the instance page or just wait abit.

### 💡 Need Help?
Join us on **[Discord](https://discord.gg/pdwxyjTta7)** or **[Fluxer](https://fluxer.gg/3jJy9cp6)** for support.

Thanks for using SkyBlock Enhanced!

---

# 🛠 Update 5.2.0-beta.1

New update with new changes, wow! This time around the big change is the addition of Voxy and the removal of Bobby. For the past few months there have been quite a few crashes related to a corrupt Bobby cache and just general issues with cache chunks showing up in the wrong islands. With the change to Voxy this should now be fixed, and you are also able to see even further! (You will now be able to see all islands from the hub after you load in the chunks one time first.) The downside may be a small hit to your FPS, but it should be minor, so I hope you're able to run the modpack with this mod. If you run into issues, please let me know.

I also recommend running `/packcore performance-profile maxfps|balanced|quality|shaders_balanced|shaders_quality` to apply new optimized video configs for use with Voxy.

## ➕ Added
### Mods
- **Custom Scoreboard** - Added custom scoreboard as Skyhanni version is deprecated
- **Fast Server Pings** - Repalces Fast IP Ping, is even faster
- **Voxy Hypixel Addon** - Let's Voxy-cache each skyblock island separately so they don't overlap, with the option to cache chunks that share a coordinate space together so you can see all of them.
- **Voxy** - Renders chunks outside your render distance in lower quality LODs to let you see far without killing your FPS (if you are on mobile you want to add Poxy to or disable Voxy.)
- **owo-lib** - Need for the new BtrBz version
## ➖ Removed
### Mods
- **Bobby**
- **Fast IP Ping**
## 🔄 Updated
### Mods
- **AsyncParticles**: 26.1.2.2+26.1.2 -> **26.1.2.3+26.1.2**
- **Btrbz**: 0.10.3-alpha+26.1.x -> **0.11.0-alpha+26.1.x**
- **CrashAssistant Fabric**: 26.1-1.11.11 -> **26.1-1.11.12**
- **Skyrecipes**: 0.5.1+26.1.2 -> **0.5.3+26.1.2**
- **Ixeris**: 4.6.3+26.1.2-fabric -> **4.6.5+26.1.2-fabric**
- **Odin**: 0.3.0 -> **0.3.1**
- **Obe**: 26.1.2-1.1.40-hotfix.2 -> **26.1.2-1.1.41**
- **Packcore**: 5.1.1+26.1.2 -> **5.1.2+26.1.2**
- **Reliable Recipe Viewer**: 8.7.3+26.1.2-fabric -> **8.8.0+26.1.2-fabric**
- **Scaleme**: 3.3.0+26.1.2 -> **3.3.1+26.1.2**
- **SkyHanni**: 7.45.0-mc26.1 -> **7.47.0-mc26.1**
- **Enhanced Storage**: 1.1.1+26.1.2 -> **1.2.0+26.1.2**

### Shaders
- **MakeUp UltraFast**: 9.5c -> **9.5d**

## Default Config v5.2

### Stella
| Setting           | Value |
| ----------------- | ----- |
| Check for Updates | `Off` |
| Load Message      | `Off` |
| Cosmetics         | `Off` |
### SkyHanni
| Setting           | Value |
| ----------------- | ----- |
| Custom Scoreboard | `Off` |

---

### 🛠 Troubleshooting & Tips
- Getting random crashes and you are using shaders? Disable Iris. The mod has been unstable lately, as it is on life support while a new replacement is being developed.
- The first launch after updating may take slightly longer than usual.
- If Modrinth does not show the update, refresh the instance page or just wait abit.

### 💡 Need Help?
Join us on **[Discord](https://discord.gg/pdwxyjTta7)** or **[Fluxer](https://fluxer.gg/3jJy9cp6)** for support.

Thanks for using SkyBlock Enhanced!

---


# 🛠 Update 5.1.6

## 🔄 Updated
### Mods
- **Asynclogger**: 2.2.1+26.1.2-fabric -> **2.2.2+26.1.2-fabric**
- **Btrbz**: 0.10.2-alpha+26.1.x -> **0.10.3-alpha+26.1.x**
- **Feesh**: 1.12.2+26.1-fabric -> **1.12.3+26.1-fabric**
- **Ixeris**: 4.6.2+26.1.2-fabric -> **4.6.3+26.1.2-fabric**
- **Modernwarpmenu**: 0.2.3+26.1.2 -> **0.2.4+26.1.2**
- **Scamscreener**: 2.6.0+26.1.2 -> **2.6.1+26.1.2**
- **SkyHanni**: 7.44.0-mc26.1 -> **7.45.0-mc26.1**
- **Skyblocker**: 6.9.0+26.1.2 -> **6.9.1+26.1.2**

---

### 🛠 Troubleshooting & Tips
- Getting random crashes and you are using shaders? Disable Iris. The mod has been unstable lately, as it is on life support while a new replacement is being developed.
- The first launch after updating may take slightly longer than usual.
- If Modrinth does not show the update, refresh the instance page or just wait abit.

### 💡 Need Help?
Join us on **[Discord](https://discord.gg/pdwxyjTta7)** or **[Fluxer](https://fluxer.gg/3jJy9cp6)** for support.

Thanks for using SkyBlock Enhanced!

---

# 🛠 Update 5.1.5

A mid-cycle maintenance update with several mod updates.

## 🔄 Updated
### Mods
- **AsyncParticles**: 26.1.2.0+26.1.2 -> **26.1.2.2+26.1.2**
- **Btrbz**: 0.10.1-alpha+26.1.x -> **0.10.2-alpha+26.1.x**
- **Gnetum**: 4.5.1+26.1.2-fabric -> **4.5.3+26.1.2-fabric**
- **Marketguard**: 1.5.0-beta.2+26.1.2 -> **1.5.0-beta.3+26.1.2**
- **Obe**: 26.1.2-1.1.39 -> **26.1.2-1.1.40-hotfix.2**
- **Reliable Recipe Viewer**: 8.7.2+26.1.2-fabric -> **8.7.3+26.1.2-fabric**
- **SkyHanni**: 7.43.0-mc26.1 -> **7.44.0-mc26.1**

---

### 🛠 Troubleshooting & Tips
- The first launch after updating may take slightly longer than usual.
- If Modrinth does not show the update, refresh the instance page or just wait abit.

### 💡 Need Help?
Join us on **[Discord](https://discord.gg/pdwxyjTta7)** or **[Fluxer](https://fluxer.gg/3jJy9cp6)** for support.

Thanks for using SkyBlock Enhanced!

---

# 🛠 Update 5.1.4

## 🔄 Updated
### Mods
- **AsyncParticles**: 26.1.2.0-beta.5+26.1.2 -> **26.1.2.0+26.1.2**
- **Btrbz**: 0.10.0-alpha+26.1.x -> **0.10.1-alpha+26.1.x**
- **Feesh**: 1.12.1+26.1-fabric -> **1.12.2+26.1-fabric**
- **Obe**: 26.1.2-1.1.38 -> **26.1.2-1.1.39**
- **SkyBlockPv**: 1.8.8-26.1 -> **1.8.9-26.1**
- **SkyHanni**: 7.42.0-mc26.1 -> **7.43.0-mc26.1**
- **Stella**: 1.0.6+26.1-b3 -> **1.0.6+26.1-b4**

---

### 🛠 Troubleshooting & Tips
- The first launch after updating may take slightly longer than usual.
- If Modrinth does not show the update, refresh the instance page or just wait abit.

### 💡 Need Help?
Join us on **[Discord](https://discord.gg/pdwxyjTta7)** or **[Fluxer](https://fluxer.gg/3jJy9cp6)** for support.

Thanks for using SkyBlock Enhanced!

---

# 🛠 Update 5.1.3

## 🔄 Updated
### Mods
- **AsyncParticles**: 26.1.2.0-beta.2+26.1.2 -> **26.1.2.0-beta.5+26.1.2**
- **Feesh**: 1.12.0+26.1-fabric -> **1.12.1+26.1-fabric**
- **SkyBlock Legacy**: old -> **new**
- **SkyHanni**: 7.41.0-mc26.1 -> **7.42.0-mc26.1**
- **Skyblocker**: 6.8.2+26.1.2 -> **6.9.0+26.1.2**

---

### 🛠 Troubleshooting & Tips
- The first launch after updating may take slightly longer than usual.
- If Modrinth does not show the update, refresh the instance page or just wait abit.

### 💡 Need Help?
Join us on **[Discord](https://discord.gg/pdwxyjTta7)** or **[Fluxer](https://fluxer.gg/3jJy9cp6)** for support.

Thanks for using SkyBlock Enhanced!

---

# 🛠 Update 5.1.2

## 🔄 Updated
### Mods
- **AsyncParticles**: 26.1.2.0-beta.1+26.1.2 -> **26.1.2.0-beta.2+26.1.2**
- **Skyrecipes**: 0.4.4+26.1.2 -> **0.5.1+26.1.2**
- **Enhancedsoundcontrol**: 0.1.1+26.1.2 -> **0.2.0+26.1.2**
- **Feesh**: 1.11.0+26.1-fabric -> **1.12.0+26.1-fabric**
- **Iris Fabric**: 1.11.2 -> **1.11.3**
- **Moreculling Fabric**: 26.1.2-1.7.2 -> **26.1.2-1.7.3**
- **Odin**: 0.2.3 -> **0.3.0**
- **Reliable Recipe Viewer**: 8.6.4+26.1.2-fabric -> **8.7.2+26.1.2-fabric**
- **Enhanced Storage**: 1.1.0+26.1.2 -> **1.1.1+26.1.2**

### Resource Packs
- **Skyblock Dark UI 1.16 For 1.21.11+**: 1.16 -> **1.17**

---

### 🛠 Troubleshooting & Tips
- The first launch after updating may take slightly longer than usual.
- If Modrinth does not show the update, refresh the instance page or just wait abit.

### 💡 Need Help?
Join us on **[Discord](https://discord.gg/pdwxyjTta7)** or **[Fluxer](https://fluxer.gg/3jJy9cp6)** for support.

Thanks for using SkyBlock Enhanced!

---


# 🛠 Update 5.1.1

A small patch with a few mod updates.

## 🔄 Updated
### Mods
- **Catharsis**: 1.0.0-beta.20-26.1 -> **1.0.0-beta.21-26.1**
- **Ixeris**: 4.6.1+26.1.2-fabric -> **4.6.2+26.1.2-fabric**
- **Marketguard**: 1.5.0-beta.1+26.1.2 -> **1.5.0-beta.2+26.1.2**

---

### 🛠 Troubleshooting & Tips
- The first launch after updating may take slightly longer than usual.
- If Modrinth does not show the update, refresh the instance page or just wait abit.

### 💡 Need Help?
Join us on **[Discord](https://discord.gg/pdwxyjTta7)** or **[Fluxer](https://fluxer.gg/3jJy9cp6)** for support.

Thanks for using SkyBlock Enhanced!

---

# 🛠 Update 5.1.0

Version 5.1 is now out of beta and ready for use. Below is a complete overview of the changes between versions **5.0.15** and **5.1**.

Note during the beta, 5.1 included **OneConfig**. After receiving feedback, I decided to remove it from the modpack. While it worked well for many users, others experienced compatibility issues and performance regressions, making it a poor fit overall.

OneConfig's unified config search and HUD editor were nice additions, but in practice they didn't outweigh the downsides. Since OneConfig only supports a limited number of mods, I often found it just as fast to search each mod's settings individually, starting with the larger ones. The HUD editor also wasn't perfect and could be difficult to work with, so using each mod's built-in editor was usually the better experience.

Taking all of this into account, I didn't feel the added complexity and potential performance regressions were worth the benefits, so I decided to remove it from the default modpack.

With both 5.0 and 5.1, my main focus has been improving performance and stability. That will continue with the upcoming 5.2 update, and I hope you understand and agree with the decision.

If you didn't experience any issues and would like to continue using OneConfig, you can easily add it back yourself. To learn how, type `!add-mod` in any Discord channel and the bot will reply with a tutorial.

## Added

### Optimized Block Entities

Replaces **Better Block Entities** with improved performance.

### Enhanced Sound Control

Replaces **Sound Controller**. Your existing Sound Controller configuration will automatically be migrated when you update.

Enhanced Sound Control also includes several new features:

* Press `N` (or run `/soundcontrol`) after hearing a sound to open a list of recently played sounds. You can edit them without needing to know their internal names.
* Configure sound volumes separately for each SkyBlock island. For example, you can mute block breaking sounds only in the Garden while keeping them unchanged everywhere else.

### AsyncParticles

Replaces **Particle Core** and provides better performance.

### Async Logger

## Removed

| Mod                   | Reason                                                                                                                                                                                     |
| --------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Better Block Entities | Replaced by Optimized Block Entities.                                                                                                                                                      |
| Sound Controller      | Replaced by Enhanced Sound Control.                                                                                                                                                        |
| Particle Core         | Replaced by AsyncParticles.                                                                                                                                                                |
| Fzzy Config           | No longer required now that Particle Core has been removed.                                                                                                                                |
| Longview              | Removed due to compatibility issues with other mods. It may return once those issues are resolved.                                                                                         |
| Wavey Capes           | While a fun cosmetic mod, it wasn't used by most players and only added extra bloat. If you'd like to keep using it, you can add it back yourself with the `!add-mod` tutorial in Discord. |

## Other Changes

### Updated Mods

* **Ixeris:** 4.5.2+26.1.2-fabric → **4.6.1+26.1.2-fabric**
* **Lithium Fabric:** 0.24.6 → **0.24.7**
* **Packcore:** 5.0.12+26.1.2 → **5.1.1+26.1.2**
* **Scaleme:** 3.2.1+26.1.2 → **3.3.0+26.1.2**
* **SkyHanni:** 7.38.0-mc26.1 → **7.41.0-mc26.1**
* **Enhanced Storage:** 1.0.1+26.1.2 → **1.1.0+26.1.2**
* **Skyblocker:** 6.7.0+26.1.2 → **6.8.2+26.1.2**

# Default Config v5.1

Most of the Odin configuration changes were contributed by **fuschen**. Thanks for the help!

<details>
<summary><b>Click to expand the full config list</b></summary>

### Odin

| Setting                                    | Value              |
| ------------------------------------------ | ------------------ |
| Invincibility Timer                        | `On`               |
| Invincibility Timer → Invincibility Timer  | `On`               |
| Invincibility Timer → Show in Boss         | `On`               |
| Breaker Display                            | `Off`              |
| Secret Clicked                             | `On`               |
| Secret Clicked → Style                     | `Filled Outline`   |
| Secret Clicked → Depth Check               | `On`               |
| Secret Clicked → Chime Sound               | `block.wool.break` |
| Secret Clicked → Chime Sound Volume        | `0.69`             |
| Mage Beam                                  | `On`               |
| Mage Beam → Color                          | `00DFF9FF`         |
| Mimic                                      | `On`               |
| Melody Message → Progress GUI              | `On`               |
| Melody Message → Melody Progress           | `On`               |
| Wither Dragons                             | `On`               |
| Wither Dragons → Solo Debuff on All Splits | `On`               |
| Arrows Device                              | `On`               |
| Arrows Device → Show Aim Positions         | `On`               |
| Simon Says                                 | `On`               |
| Simon Says → Block Wrong Clicks            | `On`               |
| Simon Says → Block Wrong on Start          | `On`               |
| Extra Stats                                | `On`               |
| Spirit Bear                                | `On`               |
| Chat Commands                              | `On`               |
| Chat Commands → Chat Emotes                | `On`               |
| Chat Commands → Odin                       | `Off`              |
| Chat Commands → Coords (`coords`)          | `Off`              |
| Chat Commands → Party Transfer (`pt`)      | `On`               |
| Chat Commands → Reinvite                   | `On`               |
| Chat Commands → Kick Offline               | `On`               |

### Stella

| Setting           | Value |
| ----------------- | ----- |
| Dungeon Map       | `On`  |
| Check for Updates | `Off` |

### SkyHanni

| Setting                    | Value |
| -------------------------- | ----- |
| Death Counter Display      | `Off` |
| Personal Compactor Overlay | `Off` |
| Milestone Display          | `Off` |

### Skyblocker

| Setting                              | Value            |
| ------------------------------------ | ---------------- |
| Device Solvers → Solve Simon Says    | `Off`            |
| Gyro Overlay → Gyrokinetic Wand Mode | `Circle Outline` |
| Quick Navigation → Button 4          | `/loadout`       |

### Enhanced Chat

| Setting      | Value |
| ------------ | ----- |
| Compact Chat | `Off` |

</details>

---

## 🛠 Troubleshooting & Tips

* The first launch after updating may take slightly longer than usual.
* If Modrinth doesn't show the update immediately, refresh the instance page or wait a few minutes.

## 💡 Need Help?

Join us on **Discord** or **Fluxer** if you need support.

* https://discord.gg/pdwxyjTta7
* https://fluxer.gg/3jJy9cp6

Thanks for using SkyBlock Enhanced!

---

# 🛠 Update 5.1.0-beta.3

## 🔄 Updated
### Mods
- **OneConfig**: 26.1-fabric-1.0.10 -> **26.1-fabric-1.0.12**
- **SkyHanni**: 7.39.0-mc26.1 -> **7.40.0-mc26.1**

---

### 🛠 Troubleshooting & Tips
- The first launch after updating may take slightly longer than usual.
- If Modrinth does not show the update, refresh the instance page or just wait abit.

### 💡 Need Help?
Join us on **[Discord](https://discord.gg/pdwxyjTta7)** or **[Fluxer](https://fluxer.gg/3jJy9cp6)** for support.

Thanks for using SkyBlock Enhanced!

---

# 🛠 Update 5.1.0-beta.2

## 🔄 Updated
### Mods
- **OneConfig**: 26.1-fabric-1.0.9 -> **26.1-fabric-1.0.10**
- **SkyHanni**: 7.38.0-mc26.1 -> **7.39.0-mc26.1**
- **Enhanced Storage**: 1.0.1+26.1.2 -> **1.1.0+26.1.2**
- **Skyblocker**: 6.8.0+26.1.2 -> **6.8.1+26.1.2**

---

### 🛠 Troubleshooting & Tips
- The first launch after updating may take slightly longer than usual.
- If Modrinth does not show the update, refresh the instance page or just wait abit.

### 💡 Need Help?
Join us on **[Discord](https://discord.gg/pdwxyjTta7)** or **[Fluxer](https://fluxer.gg/3jJy9cp6)** for support.

Thanks for using SkyBlock Enhanced!

---

# 🛠 Update 5.1.0-beta.1

Time for another big update. This time around I've added and changed out a few mods for improved performance and better features, plus some improvements to the default configs when playing dungeons. If you run into any issues don't hesitate to report them in the Discord server. So, on to the changes:

## Added

**Optimized Block Entities** — replaces Better Block Entities.

**OneConfig** — the OneConfig menu can be opened with `Left Shift`. From there you can see all mods installed and open the config menu for all of them.

- OneConfig has global HUD editor integration for ***Odin, Skyblocker, SkyCubed, SkyHanni*** and OneConfig mods. This lets you edit GUI positions for most HUDs from one menu across different mods. Not all mods are supported, but the main ones are.
- It also has global settings search, which lets you search for a config options across most mods. Again, not all mods are supported.

**Chatting + Compacting** — replaces Enhanced Chat. Chatting has some improved features compared to Enhanced Chat, so I find it the better option at this moment in time. Compacting was added to replace the compact chat feature in Enhanced Chat, as Chatting doesn't have this. Compacting also works much better with Hypixel chat, where a lot of separator lines are sent.

**Enhanced Sound Control** — replaces Sound Controller. Your Sound Controller config will automatically migrate on update. Enhanced Sound Control also has extra features that Sound Controller doesn't have:

- When you hear a sound you want to edit, just press `N` or do `/soundcontrol`. This will open a menu with recently played sounds, and you can edit them without needing to know the name of the sound.
- It also has the option to edit sounds per SkyBlock island, so you can for example mute block breaking sounds in the Garden and still keep them the same everywhere else.

**AsyncParticles** — replaces Particle Core, has better performance.

**Async Logger**

## Removed

| Mod                   | Reason                                                                                                                                                                                                                                                |
| --------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Better Block Entities | Replaced by Optimized Block Entities                                                                                                                                                                                                                  |
| Enhanced Chat         | Replaced by Chatting + Compacting                                                                                                                                                                                                                     |
| Sound Controller      | Replaced by Enhanced Sound Control                                                                                                                                                                                                                    |
| Particle Core         | Replaced by AsyncParticles                                                                                                                                                                                                                            |
| Fzzy Config           | Not needed now that Particle Core is removed                                                                                                                                                                                                          |
| Longview              | Had some incompatibilities with other mods, so I found it was best to remove it for the time being until these get fixed.                                                                                                                             |
| Wavey Capes           | I found the mod cool, but think most people don't care, and because of that it just added bloat. If you like this mod you can always add it back yourself. (If you want to know how to add mods to the modpack send `!add-mod` in the discord server) |

## Other Changes between 5.0.15 and 5.1.0
### 🔄 Updated  
### Mods  
- **Skyrecipes**: 0.4.3+26.1.2 -> **0.4.4+26.1.2**  
- **Ixeris**: 4.5.2+26.1.2-fabric -> **4.6.1+26.1.2-fabric**  
- **Packcore**: 5.0.12+26.1.2 -> **5.1.0+26.1.2**  
- **Scaleme**: 3.2.1+26.1.2 -> **3.3.0+26.1.2**  
- **SkyHanni**: 7.37.0-mc26.1 -> **7.38.0-mc26.1**  
- **Skyblocker**: 6.7.0+26.1.2 -> **6.8.0+26.1.2**
  
## Default Config v5.1

Most of Odin config changes were brought to you by fuschen. Thanks for the help.

<details> <summary><b>Click to expand the full config list</b></summary>

### Odin

|Setting|Value|
|---|---|
|Invincibility Timer|`On`|
|Invincibility Timer → Invincibility Timer|`On`|
|Invincibility Timer → Show in Boss|`On`|
|Breaker Display|`Off`|
|Secret Clicked|`On`|
|Secret Clicked → Style|`Filled Outline`|
|Secret Clicked → Depth check|`On`|
|Secret Clicked → Chime Sound|`block.wool.break`|
|Secret Clicked → Chime Sound Volume|`0.69`|
|Mage Beam|`On`|
|Mage Beam → Color|`00DFF9FF`|
|Mimic|`On`|
|Melody Message → Progress GUI|`On`|
|Melody Message → Melody Progress|`On`|
|Wither Dragons|`On`|
|Wither Dragons → Solo Debuff on All Splits|`On`|
|Arrows Device|`On`|
|Arrows Device → Show Aim Positions|`On`|
|Simon Says|`On`|
|Simon Says → Block Wrong Clicks|`On`|
|Simon Says → Block Wrong on Start|`On`|
|Extra Stats|`On`|
|Spirit Bear|`On`|
|Chat Commands|`On`|
|Chat Commands → Chat Emotes|`On`|
|Chat Commands → Odin|`Off`|
|Chat Commands → Coords (`coords`)|`Off`|
|Chat Commands → Party transfer (`pt`)|`On`|
|Chat Commands → Reinvite|`On`|
|Chat Commands → Kick Offline|`On`|

### Stella

|Setting|Value|
|---|---|
|Dungeon Map|`On`|
|Check for Updates|`Off`|

### SkyHanni

|Setting|Value|
|---|---|
|Death Counter Display|`Off`|
|Personal Compactor Overlay|`Off`|
|Milestone Display|`Off`|

### Skyblocker

|Setting|Value|
|---|---|
|Device Solvers → Solve Simon Says|`Off`|
|Gyro Overlay → Gyrokinetic Wand Mode|`Circle Outline`|
|Quick Navigation → Button 4|`/loadout`|

</details>

---
  
### 🛠 Troubleshooting & Tips  
- The first launch after updating may take slightly longer than usual.  
- If Modrinth does not show the update, refresh the instance page or just wait abit.  
  
### 💡 Need Help?  
Join us on **[Discord](https://discord.gg/pdwxyjTta7)** or **[Fluxer](https://fluxer.gg/3jJy9cp6)** for support.  
  
Thanks for using SkyBlock Enhanced!

---


# 🛠 Update 5.0.15

## 🔄 Updated
### Mods
- **Skyrecipes**: 0.4.3+26.1.2 -> **0.4.4+26.1.2**
- **SkyHanni**: 7.37.0-mc26.1 -> **7.38.0-mc26.1**

---

### 🛠 Troubleshooting & Tips
- The first launch after updating may take slightly longer than usual.
- If Modrinth does not show the update, refresh the instance page or just wait abit.

### 💡 Need Help?
Join us on **[Discord](https://discord.gg/pdwxyjTta7)** or **[Fluxer](https://fluxer.gg/3jJy9cp6)** for support.

Thanks for using SkyBlock Enhanced!

---

# 🛠 Update 5.0.14

## 🔄 Updated
### Mods
- **Skyrecipes**: 0.4.2+26.1.2 -> **0.4.3+26.1.2**
- **Feesh**: 1.10.0+26.1-fabric -> **1.11.0+26.1-fabric**
- **SkyBlock Legacy**: old -> **new**
- **Marketguard**: 1.4.0+26.1.2 -> **1.5.0-beta.1+26.1.2**
- **SkyHanni**: 7.36.0-mc26.1 -> **7.37.0-mc26.1**
- **Sodium Extra Fabric**: 0.8.7 -> **0.9.3**

---

### 🛠 Troubleshooting & Tips
- The first launch after updating may take slightly longer than usual.
- If Modrinth does not show the update, refresh the instance page or just wait abit.

### 💡 Need Help?
Join us on **[Discord](https://discord.gg/pdwxyjTta7)** or **[Fluxer](https://fluxer.gg/3jJy9cp6)** for support.

Thanks for using SkyBlock Enhanced!

---

# 🛠 Update 5.0.13

A small patch with a few mod updates and stability improvements.

## 🔄 Updated
### Mods
- **Skyrecipes**: 0.4.1+26.1.2 -> **0.4.2+26.1.2**
- **Reliable Recipe Viewer**: 8.6.3+26.1.2-fabric -> **8.6.4+26.1.2-fabric**
- **SkyHanni**: 7.35.0-mc26.1 -> **7.36.0-mc26.1**
- **Yet Another Config Lib**: 3.9.5+26.1-fabric -> **3.9.6+26.1-fabric**

---

### 🛠 Troubleshooting & Tips
- The first launch after updating may take slightly longer than usual.
- If Modrinth does not show the update, refresh the instance page or just wait abit.

### 💡 Need Help?
Join us on **[Discord](https://discord.gg/pdwxyjTta7)** or **[Fluxer](https://fluxer.gg/3jJy9cp6)** for support.

Thanks for using SkyBlock Enhanced!

---

# 🛠 Update 5.0.12

## 🔄 Updated
### Mods
- **Btrbz**: 0.9.0-alpha+26.1.x -> **0.10.0-alpha+26.1.x**
- **Skyrecipes**: 0.3.1+26.1.2 -> **0.4.1+26.1.2**
- **Gnetum**: 4.4.1+26.1.2-fabric -> **4.5.1+26.1.2-fabric**
- **Packcore**: 5.0.11+26.1.2 -> **5.0.12+26.1.2**
- **SkyHanni**: 7.34.0-mc26.1 -> **7.35.0-mc26.1**
- **Enhanced Storage**: 1.0.0-beta.4+26.1.2 -> **1.0.1+26.1.2**
- **SkyBlockPv**: 1.8.7-26.1 -> **1.8.8-26.1**
- **SkyOcean**: 1.17.1-26.1 -> **1.17.2-26.1**

### Resource Packs
- **Sophie's Enchants**: 2.0.1 -> **2.0.2**

---

### 🛠 Troubleshooting & Tips
- The first launch after updating may take slightly longer than usual.
- If Modrinth does not show the update, refresh the instance page or just wait abit.

### 💡 Need Help?
Join us on **[Discord](https://discord.gg/pdwxyjTta7)** or **[Fluxer](https://fluxer.gg/3jJy9cp6)** for support.

Thanks for using SkyBlock Enhanced!

---


# 🛠 Update 5.0.11

## 🔄 Updated
### Mods
- **Fabric Api**: 0.155.0+26.1.2 -> **0.155.2+26.1.2**
- **Rpc**: 1.2.6+26.1-26.1.2 -> **1.2.7+26.1-26.2**
- **Enhanced Storage**: 1.0.0-beta.3+26.1.2 -> **1.0.0-beta.4+26.1.2**
- **Skyblocker**: 6.7.0-beta.1+26.1.2 -> **6.7.0+26.1.2**

---

### 🛠 Troubleshooting & Tips
- The first launch after updating may take slightly longer than usual.
- If Modrinth does not show the update, refresh the instance page or just wait abit.

### 💡 Need Help?
Join us on **[Discord](https://discord.gg/pdwxyjTta7)** or **[Fluxer](https://fluxer.gg/3jJy9cp6)** for support.

Thanks for using SkyBlock Enhanced!

---

# 🛠 Update 5.0.10

## 🔄 Updated
### Mods
- **Bbe Fabric**: 1.3.6 -> **1.3.7-beta.1**
- **Fabric Api**: 0.154.2+26.1.2 -> **0.155.0+26.1.2**
- **Fabric Language Kotlin**: 1.13.12+kotlin.2.4.0 -> **1.13.13+kotlin.2.4.10**
- **SkyBlock Legacy**: old -> **new**
- **Reliable Recipe Viewer**: 8.6.1+26.1.2-fabric -> **8.6.3+26.1.2-fabric**
- **Enhanced Storage**: 1.0.0-beta.2+26.1.2 -> **1.0.0-beta.3+26.1.2**
- **Stella**: 1.0.6+26.1-b2 -> **1.0.6+26.1-b3**

---

### 🛠 Troubleshooting & Tips
- The first launch after updating may take slightly longer than usual.
- If Modrinth does not show the update, refresh the instance page or just wait abit.

### 💡 Need Help?
Join us on **[Discord](https://discord.gg/pdwxyjTta7)** or **[Fluxer](https://fluxer.gg/3jJy9cp6)** for support.

Thanks for using SkyBlock Enhanced!

---

# 🛠 Update 5.0.9

## 🔄 Updated
### Mods
- **Odin**: 0.2.2 -> **0.2.3**
- **Packcore**: 5.0.10+26.1.2 -> **5.0.11+26.1.2**
- **Scamscreener**: 2.5.2+26.1.2 -> **2.6.0+26.1.2**
- **Skyblock Enhancements**: 1.1.10+26.1.2 -> **1.1.11+26.1.2**
- **SkyHanni**: 7.33.0-mc26.1 -> **7.34.0-mc26.1**
- **Enhanced Storage**: 1.0.0-beta.1+26.1.2 -> **1.0.0-beta.2+26.1.2**

---

### 🛠 Troubleshooting & Tips
- The first launch after updating may take slightly longer than usual.
- If Modrinth does not show the update, refresh the instance page or just wait abit.

### 💡 Need Help?
Join us on **[Discord](https://discord.gg/pdwxyjTta7)** or **[Fluxer](https://fluxer.gg/3jJy9cp6)** for support.

Thanks for using SkyBlock Enhanced!

---

# 🛠 Update 5.0.8

## 🔄 Updated
### Mods
- **CrashAssistant Fabric**: 26.1-1.11.10 -> **26.1-1.11.11**
- **Enhanced Storage**: 0.8.2+26.1.2 -> **1.0.0-beta.1+26.1.2**

### Resource Packs
- **FurSky Reborn**: v2.0-pre4 -> **v2.0-pre5**

---

### 🛠 Troubleshooting & Tips
- The first launch after updating may take slightly longer than usual.
- If Modrinth does not show the update, refresh the instance page or just wait abit.

### 💡 Need Help?
Join us on **[Discord](https://discord.gg/pdwxyjTta7)** or **[Fluxer](https://fluxer.gg/3jJy9cp6)** for support.

Thanks for using SkyBlock Enhanced!

---

# 🛠 Update 5.0.7

An update bringing in some new mods along with the usual maintenance updates.

## ➕ReAdded
### Mods
- **Iris** (This actually happened in the last update, but I forgot to add it to the changelog)

## ➕ Added
### Mods
- **Inventory Buttons** (tip: this mod supports importing your old Firmament layout if you don't want to set it up again)
- **ResourcePackCached**

## 🔄 Updated
### Mods
- **Bbe Fabric**: 1.3.5 -> **1.3.6**
- **Skyrecipes**: 0.3.0+26.1.2 -> **0.3.1+26.1.2**
- **Packcore**: 5.0.8+26.1.2 -> **5.0.10+26.1.2**
- **SkyHanni**: 7.32.0-mc26.1 -> **7.33.0-mc26.1**
- **Btrbz**: 0.8.0-alpha+26.1.x -> **0.9.0-alpha+26.1.x** (Note this update added breaking changes to the Bookmarks & Alerts, so any saved Bookmarks or Alerts will be reset and you need to readd them)
- **Reliable Recipe Viewer**: 8.5.0+26.1.2-fabric -> **8.6.1+26.1.2-fabric**

---

### 🛠 Troubleshooting & Tips
- The first launch after updating may take slightly longer than usual.
- If Modrinth does not show the update, refresh the instance page or just wait abit.

### 💡 Need Help?
Join us on **[Discord](https://discord.gg/pdwxyjTta7)** or **[Fluxer](https://fluxer.gg/3jJy9cp6)** for support.

Thanks for using SkyBlock Enhanced!

---









# 🛠 Update 5.0.7

An update bringing in some new mods along with the usual maintenance updates.

## ➕ReAdded
### Mods
- **Iris** (This actually happened in the last update, but I forgot to add it to the changelog)

## ➕ Added
### Mods
- **Inventory Buttons** (tip: this mod supports importing your old Firmament layout if you don't want to set it up again)
- **ResourcePackCached**

## 🔄 Updated
### Mods
- **Bbe Fabric**: 1.3.5 -> **1.3.6**
- **Skyrecipes**: 0.3.0+26.1.2 -> **0.3.1+26.1.2**
- **Packcore**: 5.0.8+26.1.2 -> **5.0.10+26.1.2**
- **Reliable Recipe Viewer**: 8.5.0+26.1.2-fabric -> **8.6.0+26.1.2-fabric**
- **SkyHanni**: 7.32.0-mc26.1 -> **7.33.0-mc26.1**

---

### 🛠 Troubleshooting & Tips
- The first launch after updating may take slightly longer than usual.
- If Modrinth does not show the update, refresh the instance page or just wait abit.

### 💡 Need Help?
Join us on **[Discord](https://discord.gg/pdwxyjTta7)** or **[Fluxer](https://fluxer.gg/3jJy9cp6)** for support.

Thanks for using SkyBlock Enhanced!

---

# 🛠 Update 5.0.7

An update bringing in some new mods along with the usual maintenance updates.

## ➕ReAdded
### Mods
- **Iris** (This actually happened in the last update, but I forgot to add it to the changelog)

## ➕ Added
### Mods
- **Inventory Buttons** (tip: this mod supports importing your old Firmament layout if you don't want to set it up again)
- **ResourcePackCached**

## 🔄 Updated
### Mods
- **Bbe Fabric**: 1.3.5 -> **1.3.6**
- **Skyrecipes**: 0.3.0+26.1.2 -> **0.3.1+26.1.2**
- **Packcore**: 5.0.8+26.1.2 -> **5.0.10+26.1.2**
- **Reliable Recipe Viewer**: 8.5.0+26.1.2-fabric -> **8.6.0+26.1.2-fabric**
- **SkyHanni**: 7.32.0-mc26.1 -> **7.33.0-mc26.1**

---

### 🛠 Troubleshooting & Tips
- The first launch after updating may take slightly longer than usual.
- If Modrinth does not show the update, refresh the instance page or just wait abit.

### 💡 Need Help?
Join us on **[Discord](https://discord.gg/pdwxyjTta7)** or **[Fluxer](https://fluxer.gg/3jJy9cp6)** for support.

Thanks for using SkyBlock Enhanced!

---

# 🛠 Update 5.0.6

## 🔄 Updated
### Mods
- **Marketguard**: 1.3.2+26.1.2 -> **1.4.0+26.1.2**
- **Reliable Recipe Viewer**: 8.4.2+26.1.2-fabric -> **8.5.0+26.1.2-fabric**
- **SkyBlockPv**: 1.8.6-26.1 -> **1.8.7-26.1**
- **SkyOcean**: 1.17.0-26.1 -> **1.17.1-26.1**

---

### 🛠 Troubleshooting & Tips
- The first launch after updating may take slightly longer than usual.
- If Minecraft appears frozen while loading, wait a moment before closing it.
- If Modrinth does not show the update, refresh the instance page.

### 💡 Need Help?
Join us on **[Fluxer](https://fluxer.gg/3jJy9cp6)** (recommended) or **[Discord](https://discord.gg/pdwxyjTta7)** for support.

Thanks for using SkyBlock Enhanced!

---

# 🛠 Update 5.0.5

## 🔄 Updated
### Mods
- **SkyBlock Legacy**: old -> **new**
- **Modmenu**: 18.0.0-beta.1 -> **18.0.0**
- **SkyHanni**: 7.31.0-mc26.1 -> **7.32.0-mc26.1**
- **Skyblocker**: 6.6.0+26.1.2 -> **6.7.0-beta.1+26.1.2**
- **Sodium Fabric**: 0.9.1-beta.4 -> **0.9.1**

---

### 🛠 Troubleshooting & Tips
- The first launch after updating may take slightly longer than usual.
- If Minecraft appears frozen while loading, wait a moment before closing it.
- If Modrinth does not show the update, refresh the instance page.

### 💡 Need Help?
Join us on **[Fluxer](https://fluxer.gg/3jJy9cp6)** (recommended) or **[Discord](https://discord.gg/pdwxyjTta7)** for support.

Thanks for using SkyBlock Enhanced!

---

# 🛠 Update 5.0.4

The Hypixel SkyBlock Legacy resource pack has been added as an option to revert back to vanilla items after the new Hypixel texture pack came out today. The resource pack menu will also reopen on startup after the update to let you select it.
## Added
### Resource Packs
- Faithful 32x
- Hypixel SkyBlock Legacy

Also there may be bugs with some of the mods in the pack after the Skyblock update. If so, please be patient and wait for the mods to update. A new modpack update will be out as soon as the mods update.
### Current know issues:

Skyhanni (taken from skyhanni discord): 
- Features not working due to icon changes for stats and such, e.g.:
    - Farming Fortune detection
    - Lottery/Sky Mall
    - Pest cooldown detection(?)
- Rift
    - Vampire Slayer features
        - Fix Sound Spam
    - Wilted Berberis helper

Skyblocker (taken from skyblocker discord):
- Wardrobe Keybinds - Will be changed to work in /armor and /equipment.
- Equipment in Inventory
- Fancy Status Bars & Vanilla Mana Bar

## 🔄 Updated
### Mods
- **Packcore**: 5.0.6+26.1.2 -> **5.0.8+26.1.2**

---

### 🛠 Troubleshooting & Tips
- The first launch after updating may take slightly longer than usual.
- If Minecraft appears frozen while loading, wait a moment before closing it.
- If Modrinth does not show the update, refresh the instance page.

### 💡 Need Help?
Join us on **[Fluxer](https://fluxer.gg/3jJy9cp6)** (recommended) or **[Discord](https://discord.gg/pdwxyjTta7)** for support.

Thanks for using SkyBlock Enhanced!

---

# 🛠 Update 5.0.3

## 🔄 Updated
### Mods
- **Fabric Api**: 0.154.0+26.1.2 -> **0.154.2+26.1.2**
- **Feesh**: 1.9.0+26.1-fabric -> **1.10.0+26.1-fabric**
- **Ixeris**: 4.5.1+26.1.2-fabric -> **4.5.2+26.1.2-fabric**
- **Scamscreener**: 2.5.1+26.1.2 -> **2.5.2+26.1.2**
- **SkyHanni**: 7.30.0-mc26.1 -> **7.31.0-mc26.1**
- **SkyOcean**: 1.16.1-26.1 -> **1.17.0-26.1**
- **Sodium Fabric**: 0.9.1-beta.3 -> **0.9.1-beta.4**

## 🔄 Downgraded
### Mods
- **Sodium Extra**: 0.9.1 -> **0.8.7** (Fixes a compatibility issue with SkyHanni and other mods when using the Hide Particles option.)

---

### 🛠 Troubleshooting & Tips
- The first launch after updating may take slightly longer than usual.
- If Minecraft appears frozen while loading, wait a moment before closing it.
- If Modrinth does not show the update, refresh the instance page.

### 💡 Need Help?
Join us on **[Fluxer](https://fluxer.gg/3jJy9cp6)** (recommended) or **[Discord](https://discord.gg/pdwxyjTta7)** for support.

Thanks for using SkyBlock Enhanced!

---

# 🛠 Update 5.0.2

## 🔄 Updated
### Mods
- **Catharsis**: 1.0.0-beta.19-26.1 -> **1.0.0-beta.20-26.1**
- **Skyrecipes**: 0.2.5+26.1.2 -> **0.3.0+26.1.2**
- **Modernfix**: 5.27.17-build.2 -> **5.27.19-build.1**
- **Packcore**: 5.0.5+26.1.2 -> **5.0.6+26.1.2**
- **Scamscreener**: 2.5.0+26.1.2 -> **2.5.1+26.1.2**
- **Skyblock Enhancements**: 1.1.7+26.1.2 -> **1.1.10+26.1.2**
- **Skyblock Dark UI 1.15 For 1.21.11+**: 1.15 -> **1.16**
- **SBO**: 0.4.2+26.1.2-fabric -> **0.4.3+26.1.2-fabric**
- **Skyblocker**: 6.5.3+26.1.2 -> **6.6.0+26.1.2**
- **Uilib Fabric**: 20.1.3 -> **20.1.4**
- **SkyHanni**: 7.29.0-mc26.1 -> **7.30.0-mc26.1**

## Default Config v5.0.4

- Enabled Skyblocker AH and BZ price in tooltip

## Default Config v5.0.3

- Disabled SBO Spade Guess 

---

### 🛠 Troubleshooting & Tips
- The first launch after updating may take slightly longer than usual.
- If Minecraft appears frozen while loading, wait a moment before closing it.
- If Modrinth does not show the update, refresh the instance page.

### 💡 Need Help?
Join us on **[Fluxer](https://fluxer.gg/3jJy9cp6)** or **[Discord](https://discord.gg/pdwxyjTta7)** for support.

Thanks for using SkyBlock Enhanced!

---

# 🛠 Update 5.0.2

## 🔄 Updated
### Mods
- **Catharsis**: 1.0.0-beta.19-26.1 -> **1.0.0-beta.20-26.1**
- **Skyrecipes**: 0.2.5+26.1.2 -> **0.3.0+26.1.2**
- **Modernfix**: 5.27.17-build.2 -> **5.27.19-build.1**
- **Packcore**: 5.0.5+26.1.2 -> **5.0.6+26.1.2**
- **Scamscreener**: 2.5.0+26.1.2 -> **2.5.1+26.1.2**
- **Skyblock Enhancements**: 1.1.7+26.1.2 -> **1.1.10+26.1.2**
- **Skyblock Dark UI 1.15 For 1.21.11+**: 1.15 -> **1.16**
- **SBO**: 0.4.2+26.1.2-fabric -> **0.4.3+26.1.2-fabric**
- **Skyblocker**: 6.5.3+26.1.2 -> **6.6.0+26.1.2**
- **Uilib Fabric**: 20.1.3 -> **20.1.4**

## Default Config v5.0.4

- Enabled Skyblocker AH and BZ price in tooltip

## Default Config v5.0.3

- Disabled SBO Spade Guess 

---

### 🛠 Troubleshooting & Tips
- The first launch after updating may take slightly longer than usual.
- If Minecraft appears frozen while loading, wait a moment before closing it.
- If Modrinth does not show the update, refresh the instance page.

### 💡 Need Help?
Join us on **[Fluxer](https://fluxer.gg/3jJy9cp6)** or **[Discord](https://discord.gg/pdwxyjTta7)** for support.

Thanks for using SkyBlock Enhanced!

---

# 🛠 Update 5.0.1

## 🔄 Updated
### Mods
- **Packcore**: 5.0.4+26.1.2 -> **5.0.5+26.1.2**

---

### 🛠 Troubleshooting & Tips
- The first launch after updating may take slightly longer than usual.
- If Minecraft appears frozen while loading, wait a moment before closing it.
- If Modrinth does not show the update, refresh the instance page.

### 💡 Need Help?
Join us on **[Fluxer](https://fluxer.gg/3jJy9cp6)** (recommended) or **[Discord](https://discord.gg/pdwxyjTta7)** for support.

Thanks for using SkyBlock Enhanced!

---

# 🛠 Update 5.0.0

## Removed
### Mods
- BetterF3

> This mod doesn't really have a big use case anymore. Since Minecraft 1.21.11, you can customize the F3 screen in vanilla, and let's be honest, how often do you even open the debug screen? Since the mod is rarely used, I've come to the conclusion that it's just adding unnecessary bloat. If you still want it, you can always add it back yourself.

## 🔄 Updated
### Mods
- **Skyrecipes**: 0.2.4+26.1.2 -> **0.2.5+26.1.2**
- **Fabric Api**: 0.153.0+26.1.2 -> **0.154.0+26.1.2**
- **ImmediatelyFast Fabric**: 1.15.2+26.1.2 -> **1.15.3+26.1**
- **Scamscreener**: 2.4.3+26.1.2 -> **2.5.0+26.1.2**
- **Skyblock Enhancements**: 1.1.6+26.1.2 -> **1.1.7+26.1.2**
- **SkyHanni**: 7.28.0-mc26.1 -> **7.29.0-mc26.1**
- **Enhanced Storage**: 0.8.1+26.1.2 -> **0.8.2+26.1.2**
- **Sodium Fabric**: 0.9.1-beta.2 -> **0.9.1-beta.3**

---

### 🛠 Troubleshooting & Tips
- The first launch after updating may take slightly longer than usual.
- If Minecraft appears frozen while loading, wait a moment before closing it.
- If Modrinth does not show the update, refresh the instance page.

### 💡 Need Help?
Join us on **[Fluxer](https://fluxer.gg/3jJy9cp6)** or **[Discord](https://discord.gg/pdwxyjTta7)** for support.

Thanks for using SkyBlock Enhanced!

---

# 🛠 Update 5.0.0-beta.6

## Removed
### Mods
- Continuity (The mod was not used, so it was just adding bloat)

## 🔄 Updated
### Mods
- **Catharsis**: 1.0.0-beta.18-26.1 -> **1.0.0-beta.19-26.1**
- **Marketguard**: 1.3.1+26.1.2 -> **1.3.2+26.1.2**
- **Reliable Recipe Viewer**: 8.4.0+26.1.2-fabric -> **8.4.2+26.1.2-fabric**
- **SkyHanni**: 7.27.0-mc26.1 -> **7.28.0-mc26.1**
- **Enhanced Storage**: 0.8.0+26.1.2 -> **0.8.1+26.1.2**
- **Sodium Extra Fabric**: 0.8.7 -> **0.9.1**
- **Stella**: 1.0.6+26.1-b1 -> **1.0.6+26.1-b2**

### Resource Packs
- **Sophie's Enchant Books V2**: old -> **2.0.1**

> This may be the last beta before full release unless more issues are found. The 5.0 should be in a stable state now.

---

### 🛠 Troubleshooting & Tips
- The first launch after updating may take slightly longer than usual.
- If Minecraft appears frozen while loading, wait a moment before closing it.
- If Modrinth does not show the update, refresh the instance page.

### 💡 Need Help?
Join us on **[Fluxer](https://fluxer.gg/3jJy9cp6)** (recommended) or **[Discord](https://discord.gg/pdwxyjTta7)** for support.

Thanks for using SkyBlock Enhanced!

---

# 🛠 Update 5.0.0-beta.5

## Removed
### Mods
- Caxton

> Caxton has been removed from the pack because of an issue with stability. If you were using the mod before and would like to keep using it, you'll have to add it back manually.

## Re-added
### Resource Packs
- Sophie's Hypixel Skyblock Enchants

## 🔄 Updated
### Mods
- **Enhanced Chat**: 0.3.0+26.1.2 -> **0.3.1+26.1.2**
- **Packcore**: 5.0.3+26.1.2 -> **5.0.4+26.1.2**
- **SkyBlockPv**: 1.8.4-26.1 -> **1.8.6-26.1**
- **Enhanced Storage**: 0.7.1+26.1.2 -> **0.8.0+26.1.2**

### Shaders
- **MakeUp UltraFast**: 9.5b -> **9.5c**

---

### 🛠 Troubleshooting & Tips
- The first launch after updating may take slightly longer than usual.
- If Minecraft appears frozen while loading, wait a moment before closing it.
- If Modrinth does not show the update, refresh the instance page.

### 💡 Need Help?
Join us on **[Fluxer](https://fluxer.gg/3jJy9cp6)** (recommended) or **[Discord](https://discord.gg/pdwxyjTta7)** for support.

Thanks for using SkyBlock Enhanced!

---

# 🛠 Update 5.0.0-beta.4

## 🔄 Updated
### Mods
- **Catharsis**: 1.0.0-beta.17-26.1 -> **1.0.0-beta.18-26.1**
- **FurfSky Reborn.cats**: old -> **new**
- **Longview**: 1.2.1 -> **1.2.2**
- **Skyblock Enhancements**: 1.1.5+26.1.2 -> **1.1.6+26.1.2**
- **Enhanced Storage**: 0.7.0+26.1.2 -> **0.7.1+26.1.2**

### Firmament replacement options:

If you are looking for an alternative to Firmament inventory buttons, you can use Stella inventory buttons instead. /stella buttons
If you are looking for Slot Binding was this added to Skyblock Enhancements. Hold L then click the two slots you want to bind.

## Known Issues

- The modpack will crash on Apple Silicon.
  - Fix: disable Caxton.

---

### 🛠 Troubleshooting & Tips
- The first launch after updating may take slightly longer than usual.
- If Minecraft appears frozen while loading, wait a moment before closing it.
- If Modrinth does not show the update, refresh the instance page.

### 💡 Need Help?
Join us on **[Fluxer](https://fluxer.gg/3jJy9cp6)** (recommended) or **[Discord](https://discord.gg/pdwxyjTta7)** for support.

Thanks for using SkyBlock Enhanced!

---

# 🛠 Update 5.0.0-beta.3

This update should fix a few crashes that users have been experiencing. If you run into issues let me know!

### Added
### Mods
- Better Hypixel Chat

## 🔄 Updated
### Mods
- **Btrbz**: 0.7.2-alpha+26.1.x -> **0.8.0-alpha+26.1.x**
- **Enhanced Chat**: 0.2.0+26.1.2 -> **0.3.0+26.1.2**
- **Feesh**: 1.8.1+26.1-fabric -> **1.9.0+26.1-fabric**
- **Packcore**: 5.0.2+26.1.2 -> **5.0.3+26.1.2**
- **SkyHanni**: 7.26.0-mc26.1 -> **7.27.0-mc26.1**
- **Enhanced Storage**: 0.6.1+26.1.2 -> **0.7.0+26.1.2**
- **Sodium Fabric**: 0.9.0-beta.1 -> **0.9.1-beta.2**
- **Yet Another Config Lib**: 3.9.4+26.1-fabric -> **3.9.5+26.1-fabric**
- **Zoomify**: 2.16.0+26.1 -> **2.16.1+26.1**

---

### 🛠 Troubleshooting & Tips
- The first launch after updating may take slightly longer than usual.
- If Minecraft appears frozen while loading, wait a moment before closing it.
- If Modrinth does not show the update, refresh the instance page.

### 💡 Need Help?
Join us on **[Fluxer](https://fluxer.gg/3jJy9cp6)** or **[Discord](https://discord.gg/pdwxyjTta7)** for support.

Thanks for using SkyBlock Enhanced!

---

# 🛠 Update 5.0.0-beta.3

This update should fix a few crashes that users have been experiencing. If you run into issues let me know!

### Added
### Mods
- Better Hypixel Chat

## 🔄 Updated
### Mods
- **Btrbz**: 0.7.2-alpha+26.1.x -> **0.8.0-alpha+26.1.x**
- **Enhanced Chat**: 0.2.0+26.1.2 -> **0.3.0+26.1.2**
- **Feesh**: 1.8.1+26.1-fabric -> **1.9.0+26.1-fabric**
- **Packcore**: 5.0.2+26.1.2 -> **5.0.3+26.1.2**
- **SkyHanni**: 7.26.0-mc26.1 -> **7.27.0-mc26.1**
- **Enhanced Storage**: 0.6.1+26.1.2 -> **0.7.0+26.1.2**
- **Sodium Fabric**: 0.9.0-beta.1 -> **0.9.1-beta.2**
- **Yet Another Config Lib**: 3.9.4+26.1-fabric -> **3.9.5+26.1-fabric**
- **Zoomify**: 2.16.0+26.1 -> **2.16.1+26.1**

---

### 🛠 Troubleshooting & Tips
- The first launch after updating may take slightly longer than usual.
- If Minecraft appears frozen while loading, wait a moment before closing it.
- If Modrinth does not show the update, refresh the instance page.

### 💡 Need Help?
Join us on **[Fluxer](https://fluxer.gg/3jJy9cp6)** or **[Discord](https://discord.gg/pdwxyjTta7)** for support.

Thanks for using SkyBlock Enhanced!

---

# 🛠 Update 5.0.0-beta.2  

## Added
### Mods
- BtrBz - New Bazzar mod to replace Bazaar Uitls.

## 🔄 Updated  
### Mods  
- **Fabric Api**: 0.152.1+26.1.2 -> **0.153.0+26.1.2**  
- **Packcore**: 5.0.1+26.1.2 -> **5.0.2+26.1.2**  
- **Skyblock Enhancements**: 1.1.4+26.1.2 -> **1.1.5+26.1.2**  
- **SkyHanni**: 7.25.0-mc26.1 -> **7.26.0-mc26.1**  
- **Enhanced Storage**: 0.6.0+26.1.2 -> **0.6.1+26.1.2**  
- **SBO**: 0.4.1+26.1.2-fabric -> **0.4.2+26.1.2-fabric**   

### 🛠 Troubleshooting & Tips  
- The first launch after updating may take slightly longer than usual.  
- If Minecraft appears frozen while loading, wait a moment before closing it.  
- If Modrinth does not show the update, refresh the instance page.  
    
### 💡 Need Help?  
Join us on **[Fluxer](https://fluxer.gg/3jJy9cp6)** (recommended) or **[Discord](https://discord.gg/pdwxyjTta7)** for support.  
    
Thanks for using SkyBlock Enhanced!

---

# 🛠 Update 5.0.0-beta.2

## 🔄 Updated
### Mods
- **Fabric Api**: 0.152.1+26.1.2 -> **0.153.0+26.1.2**
- **Packcore**: 5.0.1+26.1.2 -> **5.0.2+26.1.2**
- **Skyblock Enhancements**: 1.1.4+26.1.2 -> **1.1.5+26.1.2**
- **SkyHanni**: 7.25.0-mc26.1 -> **7.26.0-mc26.1**
- **Enhanced Storage**: 0.6.0+26.1.2 -> **0.6.1+26.1.2**
- **SBO**: 0.4.1+26.1.2-fabric -> **0.4.2+26.1.2-fabric**

---

### 🛠 Troubleshooting & Tips
- The first launch after updating may take slightly longer than usual.
- If Minecraft appears frozen while loading, wait a moment before closing it.
- If Modrinth does not show the update, refresh the instance page.

### 💡 Need Help?
Join us on **[Fluxer](https://fluxer.gg/3jJy9cp6)** (recommended) or **[Discord](https://discord.gg/pdwxyjTta7)** for support.

Thanks for using SkyBlock Enhanced!

---

# 1 Million Downloads — and v5.0 is here!

Hey everyone! The pack has officially crossed **1 million downloads**. I honestly can't thank you all enough — when I started this I never imagined it reaching even a fraction of this many people, and knowing that so many of you load it up and find it useful is the best reward I could ask for.

To celebrate, I'm dropping one of the biggest updates the pack has ever had: **version 5.0**. (Totally not just a coincidence that this lined up with the milestone, and was definitely planned) With 5.0 have I done close to a complete pass over the whole pack, from the mod list to performance to the default configs.

## What's new

- **Updated to Minecraft 26.1**
- **Reworked Item Recipe list & view** for better browsing
- **~40% better average FPS in the Hub** with smoother frame times
- **Brand-new default configs (v5)** — with massive improvements for a cleaner first-time experience
- **Revamped mod selection** for better stability and features

Everything below is split into sections — expand whichever ones you want to know more about.

## Performance: 4.0 vs 5.0

- Average FPS in the Hub improved by **~40%**
- Noticeably fewer frametime stutters for smoother gameplay
- Game startup is **~12% faster** (roughly 2–3 seconds quicker, varies by system)

## Updating

For most people, you can simply **update as normal** and everything will be fine.

A fresh install is worth considering if:

- You haven't made major config changes and want a clean start on the new defaults, or
- You're running into issues with your current install.

On startup you'll be asked whether to apply the new default configs or keep your own. **If you've tweaked your configs to your liking, I recommend keeping your own.**

> If you've added your own mods to the pack, remember to update them to **26.1**.

## Mod & resource pack changes

<details>
<summary>Removed</summary>

**Mods**

- **Emoji Type** — not available on 26.1
- **Firmament** — no longer needed; its features are now handled by more optimized mods
- **Krypton** — can cause more issues than it solves, removed to hopefully improve stability
- **BadOptimizations** — replaced by STFU
- **Secret Routes Mod** — replaced by Stella
- **Respackopts** — no longer needed; no resource pack uses it

**Resource Packs**

- **Sophie's Hypixel Skyblock Enchants** — not available for Catharsis

</details>

<details>

<summary>Temporarily removed</summary>

These will be added back as soon as they're updated.

- **Iris** — not yet updated to support Sodium 0.9.0

- **Bazaar Utils** — not yet updated to 26.1

</details>

<details>
<summary>Added</summary>

**Mods**

- Longview
- STFU
- Enhanced Chat
- Enhanced Storage
- Enhanced SkyRecipes
- No Chat Restrictions
- Network Protocol Disconnect
- Stella

</details>

## Default Config v5

Default configs v5 took almost **20 hours** of tediously reading every config option in every mod in the pack, then tuning each one so all the necessary QoL is on — and making sure no two mods have the same feature enabled at once. If you see something disabled, it's usually because another mod already covers it. I've also turned on a handful of options I think everyone will appreciate.

<details>
<summary>Full list of default config changes</summary>

### Minecraft

- Music & Sound Options - Music (Off)

### Skyblocker

- Update Notifications (Off)
- Inventory Search (Off)
- Show Overlay Mid Air (On)
- Smooth AOTE - Enable Wither Impact (Off)
- AH/BZ Search Overlay - Keep Previous Searches (On)
- AH/BZ Search Overlay - Open from commands (On)
- Flame Overlay - Flame Height (35%)
- Fishing Helper - Enable Fishing Helper (Off)
- Fishing Helper - Fishing Timer Notification (Off)
- Fishing Helper - Sea Creature Cap Notification (Off)
- Chivalrous Carnival - Catch a Fish Helper (Off)
- Chivalrous Carnival - Zombie Shootout Helper (Off)
- Great Spook Event - Enable Math Teacher Helper (Off)
- Glacite Tunnels - Cold Overlay (Off)
- Glacite Tunnels - Corpse Finder (On)
- Glacite Tunnels - Parse Corpses From Chat (On)
- Glacite Tunnels - Automatically Share Found Corpses In Chat (On)
- Lasso Hud - Enabled (Off)
- Hunting Mobs - Highlight Hideonleaf (On)
- The End - Ender Node Waypoint Type (Outlined Highlight)
- Chat Confirmation Prompt Helper (On)
- Dungeons - Dungeon Secret Waypoints - Adaptive Box Size (On)
- Dungeons - Door Highlight - Door Highlight Type (Outline)
- Dungeons - Dungeon Score - Enable Dungeon Score 270 Message (On)
- Slayers - Hide Slayers Miniboss Spawn Messages (Move to action bar)
- Slayer - Slayer Kill Time (Off)
- Slayer - Vampire Slayer - Enable Steak Stake Indicator (Off)
- Added Chat Rules to send notification on Hidden Jerry Spawn

### SkyHanni

- The Great Spook - Primal Fear Solvers - Math (On)
- The Great Spook - Primal Fear Solvers - Public Speaking (On)
- Ordered Waypoints - Enable Ordered Waypoints (Off)
- Corpse Locator - Enabled (Off)
- Corpse Locator - Auto Send Location (Off)
- Stereo Harmony - Hide When None (On)
- Hideonleaf Highlight - Highlight Hideonleaf (Off)
- Plot Menu Highlighting (Removed Pest from List)
- Update Stream (Full)
- Custom Scoreboard - Appearance (Move Arrows below North Stars)
- Garden Level - Display (On)
- Money Per Hour - Show Money Per Hour (On)
- Money Per Hour - Compact price (On)
- Farming Toolkit - Replace Menu Icons (Off)
- Visitor Timer - Sixth Visitor Warning (Off)
- Rare Sea Creatures - Alert (Own Sea Creatures) (Off)
- Barn Fishing Timer - Warn Personal Cap (Off)
- Barn Fishing Timer - Warn Global Cap (Off)
- Barn Fishing Timer - Time Alert (Off)
- Wormhole Finder - Departure Alert (Off)
- Bait Warnings - Bait Change Warning (Off)
- Trophy Fishing Chat Messages - Trophy Counter (On)
- Trophy Fishing Chat Messages - Trophy Counter Design (Style 3)
- Trophy Fishing Display - Enabled (On)
- Trophy Fishing Display - When Show (Rod in hand)
- Mining - Dark Monolith - Highlight - Enabled (On)
- Mining - Notifications - Enabled (On)
- Mining - Powder for 10 Levels (Off)
- Foraging - Moonglade Beacon - Alert when ready (Off)
- Foraging - Whispers for 10 Levels (Off)
- Combat - Instance Chest Profit - Instance Chest Profit (On)
- Combat - Instance Chest Profit - Croesus Chest Price Overlay (On)
- Inventory - RNG Meter - Selected Drop (On)
- Inventory - RNG Meter - Floor Names (On)
- Inventory - RNG Meter - No Drop (On)
- Inventory - Super Crafting - Presets - Enabled (On)
- Inventory - Estimated Item Value - Enabled (On)
- Inventory - Estimated Item Value - Show Always (Off)
- Inventory - Evolving Items - Time Held In Lore (On)
- Inventory - Evolving Items - Time Left In Lore (On)
- Inventory - Trade Value - Enabled (On)
- Inventory - Item Number (Removed 'New Year Cake' and 'Rancher's Boot Speed' from the list)
- Inventory - Vacuum Bag Cap (Off)
- Inventory - Anvil Combine Helper (On)
- Inventory - Bazaar - Cancelled Buy Order Clipboard (On)
- Inventory - Bazaar - Price Website (On)
- Inventory - Enchant Parsing - Stacking Enchant Progress (Off)
- Inventory - Item Abilities - Depleted Bonzo's Masks (On)
- Inventory - Chocolate Factory - Missing Location Rabbits (On)
- Inventory - Chocolate Factory - Missing Resident Rabbits (On)
- Inventory - Chocolate Factory - Missing Hotspot Rabbits (On)
- Events - Hoppity Eggs - Egg Waypoints - Enabled (Off)
- Skill Progress - Custom Goal - Display (Off)
- Skill Progress - Custom Goal - Progress Bar (Off)
- Misc - Particle Hider - Block Break Particle - Only on Garden (On)
- Misc - Colorful Item Tooltips - Add Stat Icons (On)
- Dungeon - Terminal Waypoints (Off)
- Dungeon - Creation Cooldown - Send Chat Message (On)
- Dungeon - Creation Cooldown - Block Command Send (On)
- Dungeon - Milestone Display (On)
- Dungeon - Death Counter Display (On)
- Slayer - Enderman - Hide Particles (On)
- Slayer - Miniboss Highlight (Off)
- Slayer - Slayer Cocoon Title (On)
- Slayer - Blaze - Clear View (On)
- Slayer - Blaze - Fire Pits (On)
- Slayer - Blaze - Hellion Shields - Colored Mods (On)
- Crimson Isle - Vanquisher Waypoint - Read Global Chat (On)

### Odin

- Dungeon - Better Party Finder (On)
- Dungeon - Breaker Display (On)
- Boss - Melody Message (On)
- Boss - Terracotta Timer (On)

### SBO

- General - Waypoints From Chat (Off)

### SkyOcean

- Mining - Key Announce (Off)
- Chat - Consistent Player Message Colour (On)
- Fishing - Hotspot Features - Surface (Off)
- Inventory - Highlight Undonated Museum Items (Off)
- Custom Hotkeys - Enabled (Off)
- Miscellaneous - Minister in Calendar (Off)

### Feesh

- Alerts - Sea creatures - Alert on sea creatures (On)
- Alerts - Rare drops - Alert source (Own)
- Alerts - Deployables - Alert when deployables item expires soon (Off)
- Alerts - Pets - Alert when a pet reached max level (Off)
- Alerts - Pets - Show estimated price for leveling up a pet (Off)
- Alerts - Other - Alerts when no fishing armor equipped (Off)
- Alerts - Other - Alerts when 'Lootshare!' message appears in party chat (Off)
- Alerts - Other - Alerts when a Chum / Chumcap bucket is automatically picked up (Off)
- Alerts - Other - Alerts when a Golden Fish has spawned (Off)
- Chat - Sea creatures - Send a party chat message when killed by a fishing boss (Off)
- Chat - Trophy - Share Trophy Frog discovery to the PARTY chat (Off)
- Chat - Trophy - Share Trophy Fish discovery to the PARTY chat (Off)

</details>

## Cool config options worth knowing

These aren't enabled by default, but they're handy to flip on if they suit your playstyle.

<details>
<summary>Optional config picks</summary>

### SkyOcean

- Miscellaneous - Previous Server (Send a chat message when you join a server you were just in)
- Miscellaneous - Hide Implosion Particles (Removes the wither blade implosion particles)

### SkyHanni

- Custom Keybinds (Lets you set alternative keybinds when holding a farming tool)
- Farming Lane - Lane Switch Notification (Notifies you when approaching the end of a lane so you know to switch)
- Gemstone Money Per Hour Display
- Clean Tree View (Hides the floating blocks when mining trees in Galatea)
- Prevent Hunt-trap Misclick (Prevents clicking empty traps in the Hunting Toolkit)
- Hideonleaf Finder (Shows a route to the nearest possible Hideonleaf spawn point)
- Hide Damage Splash (Hides all damage splashes anywhere in SkyBlock)
- Not Clickable Items (Grays out items that aren't clickable in the current inventory: Auction House, Bazaar, Accessory Bag, etc.)
- Protect Rarely Sold Items (Grays out items not commonly sold to NPCs in shop menus)
- Estimated Item Value (Displays an estimated value for the item you hover over)
- ETA Display (Shows your active skill with XP/hour, ETA to next level, and session time)
- Last Servers (Notifies you when you rejoin a server you were just in)

### Skyblocker

- Salvage Helper - Only Highlight Donated Items (Only highlight salvage items you've already donated to the museum)
- Rare Room Alert (Alerts when your party finds a rare room)

</details>

## Default keybinds

<details>
<summary>Full keybind list</summary>

### General

- `M` – Warp Menu
- `K` – Toggle Shaders

### Skyblocker

- `F1` – Independent Wiki
- `F4` – Hypixel Wiki
- `F6` – Item Price Lookup
- `P` – Protect Item
- `Z` – Bazaar Refresh
- `I` – Show an Item Value breakdown menu

### SkyHanni

- `F7` – Move GUI / Editor
- `X` – Chat Peek
- `Z` – Garden Home / Mining Spot
- `H` – Set Garden Home / Rep Helper
- `B` – Barn Teleport
- `V` – Warp to Pest / Trapper
- `R` – Reset Fishing Timer
- `Y` – Share Waypoint
- `K` – Accept Visitor
- `Left Shift` – Fortune Breakdown
- `Left Ctrl` – Bypass Refuse Prevention
- `V` – Campfire Hotkey
  - `Z` – Next Spot Hotkey (Tunnel Maps)
- `Z` – Show next Hideonleaf (works if the Hideonleaf Finder is on)
- `Left Shift` – Show the normal tooltip for Personal Compactor instead of the custom SkyHanni tooltip
- `F` – See the Estimated Item Value of the hovered item
- `G` – Pull the hovered item from your sacks to fill the inventory with it
- `Left Shift` – Scroll in multi-page inventories even when hovering over an item
- `C` – Copy Underbid value to clipboard (hovered item's AH value minus 1 coin)
- `V` – Warp to nearest burrow waypoint (Mythological Event)

### SkyOcean

- `O` – Item Search
- `J` – Item Value
- `C` – Set Craft Helper Item

### RRV

- `R` – See the recipe for the current hovered item
- `U` – See the usage for the current hovered item
- `A` – Pin the current hovered item to the bookmarks side panel

</details>

### 🛠 Troubleshooting & Tips
- The first launch after updating may take slightly longer than usual.
- If Minecraft appears frozen while loading, wait a moment before closing it.
- If Modrinth does not show the update, refresh the instance page.

### 💡 Need Help?
Join us on **[Fluxer](https://fluxer.gg/3jJy9cp6)** (recommended) or **[Discord](https://discord.gg/pdwxyjTta7)** for support.

Thanks for using SkyBlock Enhanced!

---

# 1 Million Downloads — and v5.0 is here!

Hey everyone! The pack has officially crossed **1 million downloads**. I honestly can't thank you all enough — when I started this I never imagined it reaching even a fraction of this many people, and knowing that so many of you load it up and find it useful is the best reward I could ask for.

To celebrate, I'm dropping one of the biggest updates the pack has ever had: **version 5.0**. (Totally not just a coincidence that this lined up with the milestone, and was definitely planned) With 5.0 have I done close to a complete pass over the whole pack, from the mod list to performance to the default configs.

## What's new

- **Updated to Minecraft 26.1**
- **Reworked Item Recipe list & view** for better browsing
- **~40% better average FPS in the Hub** with smoother frame times
- **Brand-new default configs (v5)** — with massive improvements for a cleaner first-time experience
- **Revamped mod selection** for better stability and features

Everything below is split into sections — expand whichever ones you want to know more about.

## Performance: 4.0 vs 5.0

- Average FPS in the Hub improved by **~40%**
- Noticeably fewer frametime stutters for smoother gameplay
- Game startup is **~12% faster** (roughly 2–3 seconds quicker, varies by system)

## Updating

For most people, you can simply **update as normal** and everything will be fine.

A fresh install is worth considering if:

- You haven't made major config changes and want a clean start on the new defaults, or
- You're running into issues with your current install.

On startup you'll be asked whether to apply the new default configs or keep your own. **If you've tweaked your configs to your liking, I recommend keeping your own.**

> If you've added your own mods to the pack, remember to update them to **26.1**.

## Mod & resource pack changes

<details>
<summary>Removed</summary>

**Mods**

- **Emoji Type** — not available on 26.1
- **Firmament** — no longer needed; its features are now handled by more optimized mods
- **Krypton** — can cause more issues than it solves, removed to hopefully improve stability
- **BadOptimizations** — replaced by STFU
- **Secret Routes Mod** — replaced by Stella
- **Respackopts** — no longer needed; no resource pack uses it

**Resource Packs**

- **Sophie's Hypixel Skyblock Enchants** — not available for Catharsis

</details>

<details>

<summary>Temporarily removed</summary>

These will be added back as soon as they're updated.

- **Iris** — not yet updated to support Sodium 0.9.0

- **Bazaar Utils** — not yet updated to 26.1

</details>

<details>
<summary>Added</summary>

**Mods**

- Longview
- STFU
- Enhanced Chat
- Enhanced Storage
- Enhanced SkyRecipes
- No Chat Restrictions
- Network Protocol Disconnect
- Stella

</details>

## Default Config v5

Default configs v5 took almost **20 hours** of tediously reading every config option in every mod in the pack, then tuning each one so all the necessary QoL is on — and making sure no two mods have the same feature enabled at once. If you see something disabled, it's usually because another mod already covers it. I've also turned on a handful of options I think everyone will appreciate.

<details>
<summary>Full list of default config changes</summary>

### Minecraft

- Music & Sound Options - Music (Off)

### Skyblocker

- Update Notifications (Off)
- Inventory Search (Off)
- Show Overlay Mid Air (On)
- Smooth AOTE - Enable Wither Impact (Off)
- AH/BZ Search Overlay - Keep Previous Searches (On)
- AH/BZ Search Overlay - Open from commands (On)
- Flame Overlay - Flame Height (35%)
- Fishing Helper - Enable Fishing Helper (Off)
- Fishing Helper - Fishing Timer Notification (Off)
- Fishing Helper - Sea Creature Cap Notification (Off)
- Chivalrous Carnival - Catch a Fish Helper (Off)
- Chivalrous Carnival - Zombie Shootout Helper (Off)
- Great Spook Event - Enable Math Teacher Helper (Off)
- Glacite Tunnels - Cold Overlay (Off)
- Glacite Tunnels - Corpse Finder (On)
- Glacite Tunnels - Parse Corpses From Chat (On)
- Glacite Tunnels - Automatically Share Found Corpses In Chat (On)
- Lasso Hud - Enabled (Off)
- Hunting Mobs - Highlight Hideonleaf (On)
- The End - Ender Node Waypoint Type (Outlined Highlight)
- Chat Confirmation Prompt Helper (On)
- Dungeons - Dungeon Secret Waypoints - Adaptive Box Size (On)
- Dungeons - Door Highlight - Door Highlight Type (Outline)
- Dungeons - Dungeon Score - Enable Dungeon Score 270 Message (On)
- Slayers - Hide Slayers Miniboss Spawn Messages (Move to action bar)
- Slayer - Slayer Kill Time (Off)
- Slayer - Vampire Slayer - Enable Steak Stake Indicator (Off)
- Added Chat Rules to send notification on Hidden Jerry Spawn

### SkyHanni

- The Great Spook - Primal Fear Solvers - Math (On)
- The Great Spook - Primal Fear Solvers - Public Speaking (On)
- Ordered Waypoints - Enable Ordered Waypoints (Off)
- Corpse Locator - Enabled (Off)
- Corpse Locator - Auto Send Location (Off)
- Stereo Harmony - Hide When None (On)
- Hideonleaf Highlight - Highlight Hideonleaf (Off)
- Plot Menu Highlighting (Removed Pest from List)
- Update Stream (Full)
- Custom Scoreboard - Appearance (Move Arrows below North Stars)
- Garden Level - Display (On)
- Money Per Hour - Show Money Per Hour (On)
- Money Per Hour - Compact price (On)
- Farming Toolkit - Replace Menu Icons (Off)
- Visitor Timer - Sixth Visitor Warning (Off)
- Rare Sea Creatures - Alert (Own Sea Creatures) (Off)
- Barn Fishing Timer - Warn Personal Cap (Off)
- Barn Fishing Timer - Warn Global Cap (Off)
- Barn Fishing Timer - Time Alert (Off)
- Wormhole Finder - Departure Alert (Off)
- Bait Warnings - Bait Change Warning (Off)
- Trophy Fishing Chat Messages - Trophy Counter (On)
- Trophy Fishing Chat Messages - Trophy Counter Design (Style 3)
- Trophy Fishing Display - Enabled (On)
- Trophy Fishing Display - When Show (Rod in hand)
- Mining - Dark Monolith - Highlight - Enabled (On)
- Mining - Notifications - Enabled (On)
- Mining - Powder for 10 Levels (Off)
- Foraging - Moonglade Beacon - Alert when ready (Off)
- Foraging - Whispers for 10 Levels (Off)
- Combat - Instance Chest Profit - Instance Chest Profit (On)
- Combat - Instance Chest Profit - Croesus Chest Price Overlay (On)
- Inventory - RNG Meter - Selected Drop (On)
- Inventory - RNG Meter - Floor Names (On)
- Inventory - RNG Meter - No Drop (On)
- Inventory - Super Crafting - Presets - Enabled (On)
- Inventory - Estimated Item Value - Enabled (On)
- Inventory - Estimated Item Value - Show Always (Off)
- Inventory - Evolving Items - Time Held In Lore (On)
- Inventory - Evolving Items - Time Left In Lore (On)
- Inventory - Trade Value - Enabled (On)
- Inventory - Item Number (Removed 'New Year Cake' and 'Rancher's Boot Speed' from the list)
- Inventory - Vacuum Bag Cap (Off)
- Inventory - Anvil Combine Helper (On)
- Inventory - Bazaar - Cancelled Buy Order Clipboard (On)
- Inventory - Bazaar - Price Website (On)
- Inventory - Enchant Parsing - Stacking Enchant Progress (Off)
- Inventory - Item Abilities - Depleted Bonzo's Masks (On)
- Inventory - Chocolate Factory - Missing Location Rabbits (On)
- Inventory - Chocolate Factory - Missing Resident Rabbits (On)
- Inventory - Chocolate Factory - Missing Hotspot Rabbits (On)
- Events - Hoppity Eggs - Egg Waypoints - Enabled (Off)
- Skill Progress - Custom Goal - Display (Off)
- Skill Progress - Custom Goal - Progress Bar (Off)
- Misc - Particle Hider - Block Break Particle - Only on Garden (On)
- Misc - Colorful Item Tooltips - Add Stat Icons (On)
- Dungeon - Terminal Waypoints (Off)
- Dungeon - Creation Cooldown - Send Chat Message (On)
- Dungeon - Creation Cooldown - Block Command Send (On)
- Dungeon - Milestone Display (On)
- Dungeon - Death Counter Display (On)
- Slayer - Enderman - Hide Particles (On)
- Slayer - Miniboss Highlight (Off)
- Slayer - Slayer Cocoon Title (On)
- Slayer - Blaze - Clear View (On)
- Slayer - Blaze - Fire Pits (On)
- Slayer - Blaze - Hellion Shields - Colored Mods (On)
- Crimson Isle - Vanquisher Waypoint - Read Global Chat (On)

### Odin

- Dungeon - Better Party Finder (On)
- Dungeon - Breaker Display (On)
- Boss - Melody Message (On)
- Boss - Terracotta Timer (On)

### SBO

- General - Waypoints From Chat (Off)

### SkyOcean

- Mining - Key Announce (Off)
- Chat - Consistent Player Message Colour (On)
- Fishing - Hotspot Features - Surface (Off)
- Inventory - Highlight Undonated Museum Items (Off)
- Custom Hotkeys - Enabled (Off)
- Miscellaneous - Minister in Calendar (Off)

### Feesh

- Alerts - Sea creatures - Alert on sea creatures (On)
- Alerts - Rare drops - Alert source (Own)
- Alerts - Deployables - Alert when deployables item expires soon (Off)
- Alerts - Pets - Alert when a pet reached max level (Off)
- Alerts - Pets - Show estimated price for leveling up a pet (Off)
- Alerts - Other - Alerts when no fishing armor equipped (Off)
- Alerts - Other - Alerts when 'Lootshare!' message appears in party chat (Off)
- Alerts - Other - Alerts when a Chum / Chumcap bucket is automatically picked up (Off)
- Alerts - Other - Alerts when a Golden Fish has spawned (Off)
- Chat - Sea creatures - Send a party chat message when killed by a fishing boss (Off)
- Chat - Trophy - Share Trophy Frog discovery to the PARTY chat (Off)
- Chat - Trophy - Share Trophy Fish discovery to the PARTY chat (Off)

</details>

## Cool config options worth knowing

These aren't enabled by default, but they're handy to flip on if they suit your playstyle.

<details>
<summary>Optional config picks</summary>

### SkyOcean

- Miscellaneous - Previous Server (Send a chat message when you join a server you were just in)
- Miscellaneous - Hide Implosion Particles (Removes the wither blade implosion particles)

### SkyHanni

- Custom Keybinds (Lets you set alternative keybinds when holding a farming tool)
- Farming Lane - Lane Switch Notification (Notifies you when approaching the end of a lane so you know to switch)
- Gemstone Money Per Hour Display
- Clean Tree View (Hides the floating blocks when mining trees in Galatea)
- Prevent Hunt-trap Misclick (Prevents clicking empty traps in the Hunting Toolkit)
- Hideonleaf Finder (Shows a route to the nearest possible Hideonleaf spawn point)
- Hide Damage Splash (Hides all damage splashes anywhere in SkyBlock)
- Not Clickable Items (Grays out items that aren't clickable in the current inventory: Auction House, Bazaar, Accessory Bag, etc.)
- Protect Rarely Sold Items (Grays out items not commonly sold to NPCs in shop menus)
- Estimated Item Value (Displays an estimated value for the item you hover over)
- ETA Display (Shows your active skill with XP/hour, ETA to next level, and session time)
- Last Servers (Notifies you when you rejoin a server you were just in)

### Skyblocker

- Salvage Helper - Only Highlight Donated Items (Only highlight salvage items you've already donated to the museum)
- Rare Room Alert (Alerts when your party finds a rare room)

</details>

## Default keybinds

<details>
<summary>Full keybind list</summary>

### General

- `M` – Warp Menu
- `K` – Toggle Shaders

### Skyblocker

- `F1` – Independent Wiki
- `F4` – Hypixel Wiki
- `F6` – Item Price Lookup
- `P` – Protect Item
- `Z` – Bazaar Refresh
- `I` – Show an Item Value breakdown menu

### SkyHanni

- `F7` – Move GUI / Editor
- `X` – Chat Peek
- `Z` – Garden Home / Mining Spot
- `H` – Set Garden Home / Rep Helper
- `B` – Barn Teleport
- `V` – Warp to Pest / Trapper
- `R` – Reset Fishing Timer
- `Y` – Share Waypoint
- `K` – Accept Visitor
- `Left Shift` – Fortune Breakdown
- `Left Ctrl` – Bypass Refuse Prevention
- `V` – Campfire Hotkey
  - `Z` – Next Spot Hotkey (Tunnel Maps)
- `Z` – Show next Hideonleaf (works if the Hideonleaf Finder is on)
- `Left Shift` – Show the normal tooltip for Personal Compactor instead of the custom SkyHanni tooltip
- `F` – See the Estimated Item Value of the hovered item
- `G` – Pull the hovered item from your sacks to fill the inventory with it
- `Left Shift` – Scroll in multi-page inventories even when hovering over an item
- `C` – Copy Underbid value to clipboard (hovered item's AH value minus 1 coin)
- `V` – Warp to nearest burrow waypoint (Mythological Event)

### SkyOcean

- `O` – Item Search
- `J` – Item Value
- `C` – Set Craft Helper Item

### RRV

- `R` – See the recipe for the current hovered item
- `U` – See the usage for the current hovered item
- `A` – Pin the current hovered item to the bookmarks side panel

</details>

### 🛠 Troubleshooting & Tips
- The first launch after updating may take slightly longer than usual.
- If Minecraft appears frozen while loading, wait a moment before closing it.
- If Modrinth does not show the update, refresh the instance page.

### 💡 Need Help?
Join us on **[Fluxer](https://fluxer.gg/3jJy9cp6)** (recommended) or **[Discord](https://discord.gg/pdwxyjTta7)** for support.

Thanks for using SkyBlock Enhanced!

---

# 1 Million Downloads — and v5.0 is here!

Hey everyone! The pack has officially crossed **1 million downloads**. I honestly can't thank you all enough — when I started this I never imagined it reaching even a fraction of this many people, and knowing that so many of you load it up and find it useful is the best reward I could ask for.

To celebrate, I'm dropping one of the biggest updates the pack has ever had: **version 5.0**. (Totally not just a coincidence that this lined up with the milestone, and was definitely planned) With 5.0 have I done close to a complete pass over the whole pack, from the mod list to performance to the default configs.

## What's new

- **Updated to Minecraft 26.1**
- **Reworked Item Recipe list & view** for better browsing
- **~40% better average FPS in the Hub** with smoother frame times
- **Brand-new default configs (v5)** — with massive improvements for a cleaner first-time experience
- **Revamped mod selection** for better stability and features

Everything below is split into sections — expand whichever ones you want to know more about.

## Performance: 4.0 vs 5.0

- Average FPS in the Hub improved by **~40%**
- Noticeably fewer frametime stutters for smoother gameplay
- Game startup is **~12% faster** (roughly 2–3 seconds quicker, varies by system)

## Updating

For most people, you can simply **update as normal** and everything will be fine.

A fresh install is worth considering if:

- You haven't made major config changes and want a clean start on the new defaults, or
- You're running into issues with your current install.

On startup you'll be asked whether to apply the new default configs or keep your own. **If you've tweaked your configs to your liking, I recommend keeping your own.**

> If you've added your own mods to the pack, remember to update them to **26.1**.

## Mod & resource pack changes

<details>
<summary>Removed</summary>

**Mods**

- **Emoji Type** — not available on 26.1
- **Firmament** — no longer needed; its features are now handled by more optimized mods
- **Krypton** — can cause more issues than it solves, removed to hopefully improve stability
- **BadOptimizations** — replaced by STFU
- **Secret Routes Mod** — replaced by Stella
- **Respackopts** — no longer needed; no resource pack uses it

**Resource Packs**

- **Sophie's Hypixel Skyblock Enchants** — not available for Catharsis

</details>

<details>

<summary>Temporarily removed</summary>

These will be added back as soon as they're updated.

- **Iris** — not yet updated to support Sodium 0.9.0

- **Bazaar Utils** — not yet updated to 26.1

- **Feesh** - bug that crashes the game

</details>

<details>
<summary>Added</summary>

**Mods**

- Longview
- STFU
- Enhanced Chat
- Enhanced Storage
- Enhanced SkyRecipes
- No Chat Restrictions
- Network Protocol Disconnect
- Stella

</details>

## Default Config v5

Default configs v5 took almost **20 hours** of tediously reading every config option in every mod in the pack, then tuning each one so all the necessary QoL is on — and making sure no two mods have the same feature enabled at once. If you see something disabled, it's usually because another mod already covers it. I've also turned on a handful of options I think everyone will appreciate.

<details>
<summary>Full list of default config changes</summary>

### Minecraft

- Music & Sound Options - Music (Off)

### Skyblocker

- Update Notifications (Off)
- Inventory Search (Off)
- Show Overlay Mid Air (On)
- Smooth AOTE - Enable Wither Impact (Off)
- AH/BZ Search Overlay - Keep Previous Searches (On)
- AH/BZ Search Overlay - Open from commands (On)
- Flame Overlay - Flame Height (35%)
- Fishing Helper - Enable Fishing Helper (Off)
- Fishing Helper - Fishing Timer Notification (Off)
- Fishing Helper - Sea Creature Cap Notification (Off)
- Chivalrous Carnival - Catch a Fish Helper (Off)
- Chivalrous Carnival - Zombie Shootout Helper (Off)
- Great Spook Event - Enable Math Teacher Helper (Off)
- Glacite Tunnels - Cold Overlay (Off)
- Glacite Tunnels - Corpse Finder (On)
- Glacite Tunnels - Parse Corpses From Chat (On)
- Glacite Tunnels - Automatically Share Found Corpses In Chat (On)
- Lasso Hud - Enabled (Off)
- Hunting Mobs - Highlight Hideonleaf (On)
- The End - Ender Node Waypoint Type (Outlined Highlight)
- Chat Confirmation Prompt Helper (On)
- Dungeons - Dungeon Secret Waypoints - Adaptive Box Size (On)
- Dungeons - Door Highlight - Door Highlight Type (Outline)
- Dungeons - Dungeon Score - Enable Dungeon Score 270 Message (On)
- Slayers - Hide Slayers Miniboss Spawn Messages (Move to action bar)
- Slayer - Slayer Kill Time (Off)
- Slayer - Vampire Slayer - Enable Steak Stake Indicator (Off)
- Added Chat Rules to send notification on Hidden Jerry Spawn

### SkyHanni

- The Great Spook - Primal Fear Solvers - Math (On)
- The Great Spook - Primal Fear Solvers - Public Speaking (On)
- Ordered Waypoints - Enable Ordered Waypoints (Off)
- Corpse Locator - Enabled (Off)
- Corpse Locator - Auto Send Location (Off)
- Stereo Harmony - Hide When None (On)
- Hideonleaf Highlight - Highlight Hideonleaf (Off)
- Plot Menu Highlighting (Removed Pest from List)
- Update Stream (Full)
- Custom Scoreboard - Appearance (Move Arrows below North Stars)
- Garden Level - Display (On)
- Money Per Hour - Show Money Per Hour (On)
- Money Per Hour - Compact price (On)
- Farming Toolkit - Replace Menu Icons (Off)
- Visitor Timer - Sixth Visitor Warning (Off)
- Rare Sea Creatures - Alert (Own Sea Creatures) (Off)
- Barn Fishing Timer - Warn Personal Cap (Off)
- Barn Fishing Timer - Warn Global Cap (Off)
- Barn Fishing Timer - Time Alert (Off)
- Wormhole Finder - Departure Alert (Off)
- Bait Warnings - Bait Change Warning (Off)
- Trophy Fishing Chat Messages - Trophy Counter (On)
- Trophy Fishing Chat Messages - Trophy Counter Design (Style 3)
- Trophy Fishing Display - Enabled (On)
- Trophy Fishing Display - When Show (Rod in hand)
- Mining - Dark Monolith - Highlight - Enabled (On)
- Mining - Notifications - Enabled (On)
- Mining - Powder for 10 Levels (Off)
- Foraging - Moonglade Beacon - Alert when ready (Off)
- Foraging - Whispers for 10 Levels (Off)
- Combat - Instance Chest Profit - Instance Chest Profit (On)
- Combat - Instance Chest Profit - Croesus Chest Price Overlay (On)
- Inventory - RNG Meter - Selected Drop (On)
- Inventory - RNG Meter - Floor Names (On)
- Inventory - RNG Meter - No Drop (On)
- Inventory - Super Crafting - Presets - Enabled (On)
- Inventory - Estimated Item Value - Enabled (On)
- Inventory - Estimated Item Value - Show Always (Off)
- Inventory - Evolving Items - Time Held In Lore (On)
- Inventory - Evolving Items - Time Left In Lore (On)
- Inventory - Trade Value - Enabled (On)
- Inventory - Item Number (Removed 'New Year Cake' and 'Rancher's Boot Speed' from the list)
- Inventory - Vacuum Bag Cap (Off)
- Inventory - Anvil Combine Helper (On)
- Inventory - Bazaar - Cancelled Buy Order Clipboard (On)
- Inventory - Bazaar - Price Website (On)
- Inventory - Enchant Parsing - Stacking Enchant Progress (Off)
- Inventory - Item Abilities - Depleted Bonzo's Masks (On)
- Inventory - Chocolate Factory - Missing Location Rabbits (On)
- Inventory - Chocolate Factory - Missing Resident Rabbits (On)
- Inventory - Chocolate Factory - Missing Hotspot Rabbits (On)
- Events - Hoppity Eggs - Egg Waypoints - Enabled (Off)
- Skill Progress - Custom Goal - Display (Off)
- Skill Progress - Custom Goal - Progress Bar (Off)
- Misc - Particle Hider - Block Break Particle - Only on Garden (On)
- Misc - Colorful Item Tooltips - Add Stat Icons (On)
- Dungeon - Terminal Waypoints (Off)
- Dungeon - Creation Cooldown - Send Chat Message (On)
- Dungeon - Creation Cooldown - Block Command Send (On)
- Dungeon - Milestone Display (On)
- Dungeon - Death Counter Display (On)
- Slayer - Enderman - Hide Particles (On)
- Slayer - Miniboss Highlight (Off)
- Slayer - Slayer Cocoon Title (On)
- Slayer - Blaze - Clear View (On)
- Slayer - Blaze - Fire Pits (On)
- Slayer - Blaze - Hellion Shields - Colored Mods (On)
- Crimson Isle - Vanquisher Waypoint - Read Global Chat (On)

### Odin

- Dungeon - Better Party Finder (On)
- Dungeon - Breaker Display (On)
- Boss - Melody Message (On)
- Boss - Terracotta Timer (On)

### SBO

- General - Waypoints From Chat (Off)

### SkyOcean

- Mining - Key Announce (Off)
- Chat - Consistent Player Message Colour (On)
- Fishing - Hotspot Features - Surface (Off)
- Inventory - Highlight Undonated Museum Items (Off)
- Custom Hotkeys - Enabled (Off)
- Miscellaneous - Minister in Calendar (Off)

### Feesh

- Alerts - Sea creatures - Alert on sea creatures (On)
- Alerts - Rare drops - Alert source (Own)
- Alerts - Deployables - Alert when deployables item expires soon (Off)
- Alerts - Pets - Alert when a pet reached max level (Off)
- Alerts - Pets - Show estimated price for leveling up a pet (Off)
- Alerts - Other - Alerts when no fishing armor equipped (Off)
- Alerts - Other - Alerts when 'Lootshare!' message appears in party chat (Off)
- Alerts - Other - Alerts when a Chum / Chumcap bucket is automatically picked up (Off)
- Alerts - Other - Alerts when a Golden Fish has spawned (Off)
- Chat - Sea creatures - Send a party chat message when killed by a fishing boss (Off)
- Chat - Trophy - Share Trophy Frog discovery to the PARTY chat (Off)
- Chat - Trophy - Share Trophy Fish discovery to the PARTY chat (Off)

</details>

## Cool config options worth knowing

These aren't enabled by default, but they're handy to flip on if they suit your playstyle.

<details>
<summary>Optional config picks</summary>

### SkyOcean

- Miscellaneous - Previous Server (Send a chat message when you join a server you were just in)
- Miscellaneous - Hide Implosion Particles (Removes the wither blade implosion particles)

### SkyHanni

- Custom Keybinds (Lets you set alternative keybinds when holding a farming tool)
- Farming Lane - Lane Switch Notification (Notifies you when approaching the end of a lane so you know to switch)
- Gemstone Money Per Hour Display
- Clean Tree View (Hides the floating blocks when mining trees in Galatea)
- Prevent Hunt-trap Misclick (Prevents clicking empty traps in the Hunting Toolkit)
- Hideonleaf Finder (Shows a route to the nearest possible Hideonleaf spawn point)
- Hide Damage Splash (Hides all damage splashes anywhere in SkyBlock)
- Not Clickable Items (Grays out items that aren't clickable in the current inventory: Auction House, Bazaar, Accessory Bag, etc.)
- Protect Rarely Sold Items (Grays out items not commonly sold to NPCs in shop menus)
- Estimated Item Value (Displays an estimated value for the item you hover over)
- ETA Display (Shows your active skill with XP/hour, ETA to next level, and session time)
- Last Servers (Notifies you when you rejoin a server you were just in)

### Skyblocker

- Salvage Helper - Only Highlight Donated Items (Only highlight salvage items you've already donated to the museum)
- Rare Room Alert (Alerts when your party finds a rare room)

</details>

## Default keybinds

<details>
<summary>Full keybind list</summary>

### General

- `M` – Warp Menu
- `K` – Toggle Shaders

### Skyblocker

- `F1` – Independent Wiki
- `F4` – Hypixel Wiki
- `F6` – Item Price Lookup
- `P` – Protect Item
- `Z` – Bazaar Refresh
- `I` – Show an Item Value breakdown menu

### SkyHanni

- `F7` – Move GUI / Editor
- `X` – Chat Peek
- `Z` – Garden Home / Mining Spot
- `H` – Set Garden Home / Rep Helper
- `B` – Barn Teleport
- `V` – Warp to Pest / Trapper
- `R` – Reset Fishing Timer
- `Y` – Share Waypoint
- `K` – Accept Visitor
- `Left Shift` – Fortune Breakdown
- `Left Ctrl` – Bypass Refuse Prevention
- `V` – Campfire Hotkey
  - `Z` – Next Spot Hotkey (Tunnel Maps)
- `Z` – Show next Hideonleaf (works if the Hideonleaf Finder is on)
- `Left Shift` – Show the normal tooltip for Personal Compactor instead of the custom SkyHanni tooltip
- `F` – See the Estimated Item Value of the hovered item
- `G` – Pull the hovered item from your sacks to fill the inventory with it
- `Left Shift` – Scroll in multi-page inventories even when hovering over an item
- `C` – Copy Underbid value to clipboard (hovered item's AH value minus 1 coin)
- `V` – Warp to nearest burrow waypoint (Mythological Event)

### SkyOcean

- `O` – Item Search
- `J` – Item Value
- `C` – Set Craft Helper Item

### RRV

- `R` – See the recipe for the current hovered item
- `U` – See the usage for the current hovered item
- `A` – Pin the current hovered item to the bookmarks side panel

</details>

### 🛠 Troubleshooting & Tips
- The first launch after updating may take slightly longer than usual.
- If Minecraft appears frozen while loading, wait a moment before closing it.
- If Modrinth does not show the update, refresh the instance page.

### 💡 Need Help?
Join us on **[Fluxer](https://fluxer.gg/3jJy9cp6)** (recommended) or **[Discord](https://discord.gg/pdwxyjTta7)** for support.

Thanks for using SkyBlock Enhanced!

---

# 1 Million Downloads — and v5.0 is here!

Hey everyone! The pack has officially crossed **1 million downloads**. I honestly can't thank you all enough — when I started this I never imagined it reaching even a fraction of this many people, and knowing that so many of you load it up and find it useful is the best reward I could ask for.

To celebrate, I'm dropping one of the biggest updates the pack has ever had: **version 5.0**. (Totally not just a coincidence that this lined up with the milestone, and was definitely planned) With 5.0 have I done close to a complete pass over the whole pack, from the mod list to performance to the default configs.

## What's new

- **Updated to Minecraft 26.1**
- **Reworked Item Recipe list & view** for better browsing
- **~40% better average FPS in the Hub** with smoother frame times
- **Brand-new default configs (v5)** — with massive improvements for a cleaner first-time experience
- **Revamped mod selection** for better stability and features

Everything below is split into sections — expand whichever ones you want to know more about.

## Performance: 4.0 vs 5.0

- Average FPS in the Hub improved by **~40%**
- Noticeably fewer frametime stutters for smoother gameplay
- Game startup is **~12% faster** (roughly 2–3 seconds quicker, varies by system)

## Updating

For most people, you can simply **update as normal** and everything will be fine.

A fresh install is worth considering if:

- You haven't made major config changes and want a clean start on the new defaults, or
- You're running into issues with your current install.

On startup you'll be asked whether to apply the new default configs or keep your own. **If you've tweaked your configs to your liking, I recommend keeping your own.**

> If you've added your own mods to the pack, remember to update them to **26.1**.

## Mod & resource pack changes

<details>
<summary>Removed</summary>

**Mods**

- **Emoji Type** — not available on 26.1
- **Firmament** — no longer needed; its features are now handled by more optimized mods
- **Krypton** — can cause more issues than it solves, removed to hopefully improve stability
- **BadOptimizations** — replaced by STFU
- **Secret Routes Mod** — replaced by Stella
- **Respackopts** — no longer needed; no resource pack uses it

**Resource Packs**

- **Sophie's Hypixel Skyblock Enchants** — not available for Catharsis

</details>

<details>

<summary>Temporarily removed</summary>

These will be added back as soon as they're updated.

- **Iris** — not yet updated to support Sodium 0.9.0

- **Bazaar Utils** — not yet updated to 26.1

- **Feesh** - bug that crashes the game

</details>

<details>
<summary>Added</summary>

**Mods**

- Longview
- STFU
- Enhanced Chat
- Enhanced Storage
- Enhanced SkyRecipes
- No Chat Restrictions
- Network Protocol Disconnect
- Stella

</details>

## Default Config v5

Default configs v5 took almost **20 hours** of tediously reading every config option in every mod in the pack, then tuning each one so all the necessary QoL is on — and making sure no two mods have the same feature enabled at once. If you see something disabled, it's usually because another mod already covers it. I've also turned on a handful of options I think everyone will appreciate.

<details>
<summary>Full list of default config changes</summary>

### Minecraft

- Music & Sound Options - Music (Off)

### Skyblocker

- Update Notifications (Off)
- Inventory Search (Off)
- Show Overlay Mid Air (On)
- Smooth AOTE - Enable Wither Impact (Off)
- AH/BZ Search Overlay - Keep Previous Searches (On)
- AH/BZ Search Overlay - Open from commands (On)
- Flame Overlay - Flame Height (35%)
- Fishing Helper - Enable Fishing Helper (Off)
- Fishing Helper - Fishing Timer Notification (Off)
- Fishing Helper - Sea Creature Cap Notification (Off)
- Chivalrous Carnival - Catch a Fish Helper (Off)
- Chivalrous Carnival - Zombie Shootout Helper (Off)
- Great Spook Event - Enable Math Teacher Helper (Off)
- Glacite Tunnels - Cold Overlay (Off)
- Glacite Tunnels - Corpse Finder (On)
- Glacite Tunnels - Parse Corpses From Chat (On)
- Glacite Tunnels - Automatically Share Found Corpses In Chat (On)
- Lasso Hud - Enabled (Off)
- Hunting Mobs - Highlight Hideonleaf (On)
- The End - Ender Node Waypoint Type (Outlined Highlight)
- Chat Confirmation Prompt Helper (On)
- Dungeons - Dungeon Secret Waypoints - Adaptive Box Size (On)
- Dungeons - Door Highlight - Door Highlight Type (Outline)
- Dungeons - Dungeon Score - Enable Dungeon Score 270 Message (On)
- Slayers - Hide Slayers Miniboss Spawn Messages (Move to action bar)
- Slayer - Slayer Kill Time (Off)
- Slayer - Vampire Slayer - Enable Steak Stake Indicator (Off)
- Added Chat Rules to send notification on Hidden Jerry Spawn

### SkyHanni

- The Great Spook - Primal Fear Solvers - Math (On)
- The Great Spook - Primal Fear Solvers - Public Speaking (On)
- Ordered Waypoints - Enable Ordered Waypoints (Off)
- Corpse Locator - Enabled (Off)
- Corpse Locator - Auto Send Location (Off)
- Stereo Harmony - Hide When None (On)
- Hideonleaf Highlight - Highlight Hideonleaf (Off)
- Plot Menu Highlighting (Removed Pest from List)
- Update Stream (Full)
- Custom Scoreboard - Appearance (Move Arrows below North Stars)
- Garden Level - Display (On)
- Money Per Hour - Show Money Per Hour (On)
- Money Per Hour - Compact price (On)
- Farming Toolkit - Replace Menu Icons (Off)
- Visitor Timer - Sixth Visitor Warning (Off)
- Rare Sea Creatures - Alert (Own Sea Creatures) (Off)
- Barn Fishing Timer - Warn Personal Cap (Off)
- Barn Fishing Timer - Warn Global Cap (Off)
- Barn Fishing Timer - Time Alert (Off)
- Wormhole Finder - Departure Alert (Off)
- Bait Warnings - Bait Change Warning (Off)
- Trophy Fishing Chat Messages - Trophy Counter (On)
- Trophy Fishing Chat Messages - Trophy Counter Design (Style 3)
- Trophy Fishing Display - Enabled (On)
- Trophy Fishing Display - When Show (Rod in hand)
- Mining - Dark Monolith - Highlight - Enabled (On)
- Mining - Notifications - Enabled (On)
- Mining - Powder for 10 Levels (Off)
- Foraging - Moonglade Beacon - Alert when ready (Off)
- Foraging - Whispers for 10 Levels (Off)
- Combat - Instance Chest Profit - Instance Chest Profit (On)
- Combat - Instance Chest Profit - Croesus Chest Price Overlay (On)
- Inventory - RNG Meter - Selected Drop (On)
- Inventory - RNG Meter - Floor Names (On)
- Inventory - RNG Meter - No Drop (On)
- Inventory - Super Crafting - Presets - Enabled (On)
- Inventory - Estimated Item Value - Enabled (On)
- Inventory - Estimated Item Value - Show Always (Off)
- Inventory - Evolving Items - Time Held In Lore (On)
- Inventory - Evolving Items - Time Left In Lore (On)
- Inventory - Trade Value - Enabled (On)
- Inventory - Item Number (Removed 'New Year Cake' and 'Rancher's Boot Speed' from the list)
- Inventory - Vacuum Bag Cap (Off)
- Inventory - Anvil Combine Helper (On)
- Inventory - Bazaar - Cancelled Buy Order Clipboard (On)
- Inventory - Bazaar - Price Website (On)
- Inventory - Enchant Parsing - Stacking Enchant Progress (Off)
- Inventory - Item Abilities - Depleted Bonzo's Masks (On)
- Inventory - Chocolate Factory - Missing Location Rabbits (On)
- Inventory - Chocolate Factory - Missing Resident Rabbits (On)
- Inventory - Chocolate Factory - Missing Hotspot Rabbits (On)
- Events - Hoppity Eggs - Egg Waypoints - Enabled (Off)
- Skill Progress - Custom Goal - Display (Off)
- Skill Progress - Custom Goal - Progress Bar (Off)
- Misc - Particle Hider - Block Break Particle - Only on Garden (On)
- Misc - Colorful Item Tooltips - Add Stat Icons (On)
- Dungeon - Terminal Waypoints (Off)
- Dungeon - Creation Cooldown - Send Chat Message (On)
- Dungeon - Creation Cooldown - Block Command Send (On)
- Dungeon - Milestone Display (On)
- Dungeon - Death Counter Display (On)
- Slayer - Enderman - Hide Particles (On)
- Slayer - Miniboss Highlight (Off)
- Slayer - Slayer Cocoon Title (On)
- Slayer - Blaze - Clear View (On)
- Slayer - Blaze - Fire Pits (On)
- Slayer - Blaze - Hellion Shields - Colored Mods (On)
- Crimson Isle - Vanquisher Waypoint - Read Global Chat (On)

### Odin

- Dungeon - Better Party Finder (On)
- Dungeon - Breaker Display (On)
- Boss - Melody Message (On)
- Boss - Terracotta Timer (On)

### SBO

- General - Waypoints From Chat (Off)

### SkyOcean

- Mining - Key Announce (Off)
- Chat - Consistent Player Message Colour (On)
- Fishing - Hotspot Features - Surface (Off)
- Inventory - Highlight Undonated Museum Items (Off)
- Custom Hotkeys - Enabled (Off)
- Miscellaneous - Minister in Calendar (Off)

### Feesh

- Alerts - Sea creatures - Alert on sea creatures (On)
- Alerts - Rare drops - Alert source (Own)
- Alerts - Deployables - Alert when deployables item expires soon (Off)
- Alerts - Pets - Alert when a pet reached max level (Off)
- Alerts - Pets - Show estimated price for leveling up a pet (Off)
- Alerts - Other - Alerts when no fishing armor equipped (Off)
- Alerts - Other - Alerts when 'Lootshare!' message appears in party chat (Off)
- Alerts - Other - Alerts when a Chum / Chumcap bucket is automatically picked up (Off)
- Alerts - Other - Alerts when a Golden Fish has spawned (Off)
- Chat - Sea creatures - Send a party chat message when killed by a fishing boss (Off)
- Chat - Trophy - Share Trophy Frog discovery to the PARTY chat (Off)
- Chat - Trophy - Share Trophy Fish discovery to the PARTY chat (Off)

</details>

## Cool config options worth knowing

These aren't enabled by default, but they're handy to flip on if they suit your playstyle.

<details>
<summary>Optional config picks</summary>

### SkyOcean

- Miscellaneous - Previous Server (Send a chat message when you join a server you were just in)
- Miscellaneous - Hide Implosion Particles (Removes the wither blade implosion particles)

### SkyHanni

- Custom Keybinds (Lets you set alternative keybinds when holding a farming tool)
- Farming Lane - Lane Switch Notification (Notifies you when approaching the end of a lane so you know to switch)
- Gemstone Money Per Hour Display
- Clean Tree View (Hides the floating blocks when mining trees in Galatea)
- Prevent Hunt-trap Misclick (Prevents clicking empty traps in the Hunting Toolkit)
- Hideonleaf Finder (Shows a route to the nearest possible Hideonleaf spawn point)
- Hide Damage Splash (Hides all damage splashes anywhere in SkyBlock)
- Not Clickable Items (Grays out items that aren't clickable in the current inventory: Auction House, Bazaar, Accessory Bag, etc.)
- Protect Rarely Sold Items (Grays out items not commonly sold to NPCs in shop menus)
- Estimated Item Value (Displays an estimated value for the item you hover over)
- ETA Display (Shows your active skill with XP/hour, ETA to next level, and session time)
- Last Servers (Notifies you when you rejoin a server you were just in)

### Skyblocker

- Salvage Helper - Only Highlight Donated Items (Only highlight salvage items you've already donated to the museum)
- Rare Room Alert (Alerts when your party finds a rare room)

</details>

## Default keybinds

<details>
<summary>Full keybind list</summary>

### General

- `M` – Warp Menu
- `K` – Toggle Shaders

### Skyblocker

- `F1` – Independent Wiki
- `F4` – Hypixel Wiki
- `F6` – Item Price Lookup
- `P` – Protect Item
- `Z` – Bazaar Refresh
- `I` – Show an Item Value breakdown menu

### SkyHanni

- `F7` – Move GUI / Editor
- `X` – Chat Peek
- `Z` – Garden Home / Mining Spot
- `H` – Set Garden Home / Rep Helper
- `B` – Barn Teleport
- `V` – Warp to Pest / Trapper
- `R` – Reset Fishing Timer
- `Y` – Share Waypoint
- `K` – Accept Visitor
- `Left Shift` – Fortune Breakdown
- `Left Ctrl` – Bypass Refuse Prevention
- `V` – Campfire Hotkey
  - `Z` – Next Spot Hotkey (Tunnel Maps)
- `Z` – Show next Hideonleaf (works if the Hideonleaf Finder is on)
- `Left Shift` – Show the normal tooltip for Personal Compactor instead of the custom SkyHanni tooltip
- `F` – See the Estimated Item Value of the hovered item
- `G` – Pull the hovered item from your sacks to fill the inventory with it
- `Left Shift` – Scroll in multi-page inventories even when hovering over an item
- `C` – Copy Underbid value to clipboard (hovered item's AH value minus 1 coin)
- `V` – Warp to nearest burrow waypoint (Mythological Event)

### SkyOcean

- `O` – Item Search
- `J` – Item Value
- `C` – Set Craft Helper Item

### RRV

- `R` – See the recipe for the current hovered item
- `U` – See the usage for the current hovered item
- `A` – Pin the current hovered item to the bookmarks side panel

</details>

### 🛠 Troubleshooting & Tips
- The first launch after updating may take slightly longer than usual.
- If Minecraft appears frozen while loading, wait a moment before closing it.
- If Modrinth does not show the update, refresh the instance page.

### 💡 Need Help?
Join us on **[Fluxer](https://fluxer.gg/3jJy9cp6)** (recommended) or **[Discord](https://discord.gg/pdwxyjTta7)** for support.

Thanks for using SkyBlock Enhanced!

---

# 🛠 Update 4.0.8

## 🔄 Updated
### Mods
- **Caxton**: 0.9.0-beta.2+1.21.11-FABRIC -> **0.9.0-beta.3+1.21.11-FABRIC**
- **Ixeris**: 4.4.2+1.21.11-fabric -> **4.4.4+1.21.11-fabric**
- **Dark Skyblock V1.2**: 1.2 -> **2.0c.cats**
- **Skyblocker**: 6.5.1+1.21.11 -> **6.5.2+1.21.11**

---

### 🛠 Troubleshooting & Tips
- The first launch after updating may take slightly longer than usual.
- If Minecraft appears frozen while loading, wait a moment before closing it.
- If Modrinth does not show the update, refresh the instance page.

### 💡 Need Help?
Join us on **[Fluxer](https://fluxer.gg/3jJy9cp6)** (recommended) or **[Discord](https://discord.gg/pdwxyjTta7)** for support.

Thanks for using SkyBlock Enhanced!

---

# 🛠 Update 4.0.7

## 🔄 Updated
### Mods
- **Gnetum**: 4.3.2+1.21.11-fabric -> **4.4.0+1.21.11-fabric**
- **Ixeris**: 4.4.1+1.21.11-fabric -> **4.4.2+1.21.11-fabric**
- **SkyBlockPv**: 1.8.2-1.21.11 -> **1.8.4-1.21.11**

---

### 🛠 Troubleshooting & Tips
- The first launch after updating may take slightly longer than usual.
- If Minecraft appears frozen while loading, wait a moment before closing it.
- If Modrinth does not show the update, refresh the instance page.

### 💡 Need Help?
Join us on **[Fluxer](https://fluxer.gg/3jJy9cp6)** (recommended) or **[Discord](https://discord.gg/pdwxyjTta7)** for support.

Thanks for using SkyBlock Enhanced!

---

# 🛠 Update 4.0.6

## 🔄 Updated
### Mods
- **Caxton**: 0.9.0-beta.1+1.21.11-FABRIC -> **0.9.0-beta.2+1.21.11-FABRIC**
- **Feesh**: 1.7.1+1.21.11-fabric -> **1.8.0+1.21.11-fabric**
- **Modernwarpmenu**: 0.2.1+1.21.11 -> **0.2.2+1.21.11**
- **Odin**: 0.2.0 -> **0.2.1**
- **Skyblocker**: 6.5.0+1.21.11 -> **6.5.1+1.21.11**

### Resource Packs
- **Sophie's Enchant Books V1.7**: 1.7 -> **1.8**

---

### 🛠 Troubleshooting & Tips
- The first launch after updating may take slightly longer than usual.
- If Minecraft appears frozen while loading, wait a moment before closing it.
- If Modrinth does not show the update, refresh the instance page.

### 💡 Need Help?
Join us on **[Fluxer](https://fluxer.gg/3jJy9cp6)** (recommended) or **[Discord](https://discord.gg/pdwxyjTta7)** for support.

Thanks for using SkyBlock Enhanced!

---

# 🛠 Update 4.0.5

## 🔄 Updated
### Mods
- **Fabric Language Kotlin**: 1.13.11+kotlin.2.3.21 -> **1.13.12+kotlin.2.4.0**
- **Ixeris**: 4.4.0+1.21.11-fabric -> **4.4.1+1.21.11-fabric**
- **SkyHanni**: 7.23.0-mc1.21.11 -> **7.24.0-mc1.21.11**
- **SkyOcean**: 1.15.2-1.21.11 -> **1.16.1-1.21.11**

---

### 🛠 Troubleshooting & Tips
- The first launch after updating may take slightly longer than usual.
- If Minecraft appears frozen while loading, wait a moment before closing it.
- If Modrinth does not show the update, refresh the instance page.

### 💡 Need Help?
Join us on **[Fluxer](https://fluxer.gg/3jJy9cp6)** (recommended) or **[Discord](https://discord.gg/pdwxyjTta7)** for support.

Thanks for using SkyBlock Enhanced!

---

# 🛠 Update 4.0.4

## 🔄 Updated
### Mods
- **SecretRoutes**: 1.0.0-beta2+1.21.11-fabric -> **1.0.0-beta3+1.21.11-fabric**

---

### 🛠 Troubleshooting & Tips
- The first launch after updating may take slightly longer than usual.
- If Minecraft appears frozen while loading, wait a moment before closing it.
- If Modrinth does not show the update, refresh the instance page.

### 💡 Need Help?
Join us on **[Fluxer](https://fluxer.gg/3jJy9cp6)** (recommended) or **[Discord](https://discord.gg/pdwxyjTta7)** for support.

Thanks for using SkyBlock Enhanced!

---

# 🛠 Update 4.0.3

## 🔄 Updated
### Mods
- **Modernwarpmenu**: 0.2.0+1.21.11 -> **0.2.1+1.21.11**
- **Skyblocker**: 6.4.1+1.21.11 -> **6.5.0+1.21.11**

---

### 🛠 Troubleshooting & Tips
- The first launch after updating may take slightly longer than usual.
- If Minecraft appears frozen while loading, wait a moment before closing it.
- If Modrinth does not show the update, refresh the instance page.

### 💡 Need Help?
Join us on **[Fluxer](https://fluxer.gg/3jJy9cp6)** (recommended) or **[Discord](https://discord.gg/pdwxyjTta7)** for support.

Thanks for using SkyBlock Enhanced!

---

# 🛠 Update 4.0.2

## 🔄 Updated
### Mods
- **Bazaarutils**: 0.6.2-beta.4 -> **0.6.2-beta.4**
- **Ixeris**: 4.3.0+1.21.11-fabric -> **4.4.0+1.21.11-fabric**
- **Marketguard**: 1.2.3+1.21.11 -> **1.2.4+1.21.11**
- **Feesh**: 1.7.0+1.21.11-fabric -> **1.7.1+1.21.11-fabric**
- **Skyblock Enhancements**: 1.0.12+1.21.11 -> **1.0.13+1.21.11**

## Resource Packs
### Updates
- **Hypixel+ 0.24.5c For 26.1.cats**: 0.24.5c -> **0.25.0c**

---

### 🛠 Troubleshooting & Tips
- The first launch after updating may take slightly longer than usual.
- If Minecraft appears frozen while loading, wait a moment before closing it.
- If Modrinth does not show the update, refresh the instance page.

### 💡 Need Help?
Join us on **[Fluxer](https://fluxer.gg/3jJy9cp6)** (recommended) or **[Discord](https://discord.gg/pdwxyjTta7)** for support.

Thanks for using SkyBlock Enhanced!

---

# 🛠 Update 4.0.1

## 🔄 Updated
### Mods
- **Feesh**: 1.6.1+1.21.11-fabric -> **1.7.0+1.21.11-fabric**
- **Scamscreener**: 2.4.2+1.21.11 -> **2.4.3+1.21.11**
- **Skyblock Enhancements**: 1.0.11+1.21.11 -> **1.0.12+1.21.11**
- **SkyHanni**: 7.22.0-mc1.21.11 -> **7.23.0-mc1.21.11**

---

### 🛠 Troubleshooting & Tips
- The first launch after updating may take slightly longer than usual.
- If Minecraft appears frozen while loading, wait a moment before closing it.
- If Modrinth does not show the update, refresh the instance page.

### 💡 Need Help?
Join us on **[Fluxer](https://fluxer.gg/3jJy9cp6)** (recommended) or **[Discord](https://discord.gg/pdwxyjTta7)** for support.

Thanks for using SkyBlock Enhanced!

---

# 🛠 Update 4.0.0

After good  weeks in beta, version 4.0.0 is finally ready for full release. Below is the changelog from Beta 8 to the full 4.0.0 release.

If you want to see everything that changed between version 3.2 and 4.0.0, check the Beta 1 changelog here:
https://modrinth.com/modpack/skyblock-enhanced/version/4.0.0-beta.1

## 🔄 Updated
### Mods
- **Scamscreener**: 2.4.1+1.21.11 -> **2.4.2+1.21.11**
- **Skyblock Enhancements**: 1.0.10+1.21.11 -> **1.0.11+1.21.11**

## Readded
### Mods
- **Bazaar Utils**
---

### 🛠 Troubleshooting & Tips
- The first launch after updating may take slightly longer than usual.
- If Minecraft appears frozen while loading, wait a moment before closing it.
- If Modrinth does not show the update, refresh the instance page.

### 💡 Need Help?
Join us on **[Fluxer](https://fluxer.gg/3jJy9cp6)** (recommended) or **[Discord](https://discord.gg/pdwxyjTta7)** for support.

Thanks for using SkyBlock Enhanced!

---

# 🛠 Update 4.0.0-beta.8

## 🔄 Updated
### Mods
- **Odin**: 0.1.9 -> **0.2.0**
- **Packcore**: 4.2.9+1.21.11 -> **4.2.10+1.21.11**
- **Scaleme**: 3.1.0+1.21.11 -> **3.2.1+1.21.11**
- **Skyblock Enhancements**: 1.0.8+1.21.11 -> **1.0.10+1.21.11**

### Shaders
- **MakeUp UltraFast**: 9.5a -> **9.5b**

---

### 🛠 Troubleshooting & Tips
- The first launch after updating may take slightly longer than usual.
- If Minecraft appears frozen while loading, wait a moment before closing it.
- If Modrinth does not show the update, refresh the instance page.

### 💡 Need Help?
Join us on **[Fluxer](https://fluxer.gg/3jJy9cp6)** (recommended) or **[Discord](https://discord.gg/pdwxyjTta7)** for support.

Thanks for using SkyBlock Enhanced!

---

# 🛠 Update 4.0.0-beta.7

This update should fix the teuters bugs with fursky that could happen after you open the Recipe viewer.

## 🔄 Updated
### Mods
- **Skyblock Enhancements**: 1.0.7+1.21.11 -> **1.0.8+1.21.11**

---

### 🛠 Troubleshooting & Tips
- The first launch after updating may take slightly longer than usual.
- If Minecraft appears frozen while loading, wait a moment before closing it.
- If Modrinth does not show the update, refresh the instance page.

### 💡 Need Help?
Join us on **[Fluxer](https://fluxer.gg/3jJy9cp6)** (recommended) or **[Discord](https://discord.gg/pdwxyjTta7)** for support.

Thanks for using SkyBlock Enhanced!

---

# 🛠 Update 4.0.0-beta.6

## 🔄 Updated
### Mods
- **Skyblock Enhancements**: 1.0.6+1.21.11 -> **1.0.7+1.21.11**
- **SkyHanni**: 7.21.0-mc1.21.11 -> **7.22.0-mc1.21.11**
- **SkyOcean**: 1.15.1-1.21.11 -> **1.15.2-1.21.11**

### Shaders
- **ComplementaryUnbound R5.8**: 5.8 -> **5.8.1**

---

### 🛠 Troubleshooting & Tips
- The first launch after updating may take slightly longer than usual.
- If Minecraft appears frozen while loading, wait a moment before closing it.
- If Modrinth does not show the update, refresh the instance page.

### 💡 Need Help?
Join us on **[Fluxer](https://fluxer.gg/3jJy9cp6)** (recommended) or **[Discord](https://discord.gg/pdwxyjTta7)** for support.

Thanks for using SkyBlock Enhanced!

---

# 🛠 Update 3.2.6

This release is based on version 3.2 of the modpack and does not include any of the changes introduced in the 4.0 release. It only updates mods that were already included in the 3.2 version.

## 🔄 Updated
### Mods
- **Catharsis**: 1.0.0-beta.15-1.21.11 -> **1.0.0-beta.16-1.21.11**
- **Caxton**: 0.9.0-alpha.6+1.21.11-FABRIC -> **0.9.0-beta.1+1.21.11-FABRIC**
- **Marketguard**: 1.2.2+1.21.11 -> **1.2.3+1.21.11**
- **Packcore**: 4.2.8+1.21.11 -> **4.2.9+1.21.11**
- **Scamscreener**: 2.4.0+1.21.11 -> **2.4.1+1.21.11**
- **Skyblock Enhancements**: 1.0.0-beta.11+1.21.11 -> **1.0.7+1.21.11**
- **SkyHanni**: 7.20.0-mc1.21.11 -> **7.22.0-mc1.21.11**
- **SkyOcean**: 1.15.1-1.21.11 -> **1.15.2-1.21.11**
- **SBO**: 0.2.1-beta+1.21.11-fabric -> **0.3.0-beta+1.21.11-fabric**
- **Sodium Fabric**: 0.8.12-beta.3 -> **0.8.12**

### Shaders
- **ComplementaryUnbound R5.8**: 5.8 -> **5.8.1**

---

### 🛠 Troubleshooting & Tips
- The first launch after updating may take slightly longer than usual.
- If Minecraft appears frozen while loading, wait a moment before closing it.
- If Modrinth does not show the update, refresh the instance page.

### 💡 Need Help?
Join us on **[Fluxer](https://fluxer.gg/3jJy9cp6)** (recommended) or **[Discord](https://discord.gg/pdwxyjTta7)** for support.

Thanks for using SkyBlock Enhanced!

---

# 🛠 Update 3.2.6

This release is based on version 3.2 of the modpack and does not include any of the changes introduced in the 4.0 release. It only updates mods that were already included in the 3.2 version.

## 🔄 Updated
### Mods
- **Catharsis**: 1.0.0-beta.15-1.21.11 -> **1.0.0-beta.16-1.21.11**
- **Caxton**: 0.9.0-alpha.6+1.21.11-FABRIC -> **0.9.0-beta.1+1.21.11-FABRIC**
- **Marketguard**: 1.2.2+1.21.11 -> **1.2.3+1.21.11**
- **Packcore**: 4.2.8+1.21.11 -> **4.2.9+1.21.11**
- **Scamscreener**: 2.4.0+1.21.11 -> **2.4.1+1.21.11**
- **Skyblock Enhancements**: 1.0.0-beta.11+1.21.11 -> **1.0.7+1.21.11**
- **SkyHanni**: 7.20.0-mc1.21.11 -> **7.22.0-mc1.21.11**
- **SkyOcean**: 1.15.1-1.21.11 -> **1.15.2-1.21.11**
- **SBO**: 0.2.1-beta+1.21.11-fabric -> **0.3.0-beta+1.21.11-fabric**
- **Sodium Fabric**: 0.8.12-beta.3 -> **0.8.12**

### Shaders
- **ComplementaryUnbound R5.8**: 5.8 -> **5.8.1**

---

### 🛠 Troubleshooting & Tips
- The first launch after updating may take slightly longer than usual.
- If Minecraft appears frozen while loading, wait a moment before closing it.
- If Modrinth does not show the update, refresh the instance page.

### 💡 Need Help?
Join us on **[Fluxer](https://fluxer.gg/3jJy9cp6)** (recommended) or **[Discord](https://discord.gg/pdwxyjTta7)** for support.

Thanks for using SkyBlock Enhanced!

---

# 🛠 Update 3.2.6

This release is based on version 3.2 of the modpack and does not include any of the changes introduced in the 4.0 release. It only updates mods that were already included in the 3.2 version.

## 🔄 Updated
### Mods
- **Catharsis**: 1.0.0-beta.15-1.21.11 -> **1.0.0-beta.16-1.21.11**
- **Caxton**: 0.9.0-alpha.6+1.21.11-FABRIC -> **0.9.0-beta.1+1.21.11-FABRIC**
- **Marketguard**: 1.2.2+1.21.11 -> **1.2.3+1.21.11**
- **Packcore**: 4.2.8+1.21.11 -> **4.2.9+1.21.11**
- **Scamscreener**: 2.4.0+1.21.11 -> **2.4.1+1.21.11**
- **Skyblock Enhancements**: 1.0.0-beta.11+1.21.11 -> **1.0.7+1.21.11**
- **SkyHanni**: 7.20.0-mc1.21.11 -> **7.22.0-mc1.21.11**
- **SkyOcean**: 1.15.1-1.21.11 -> **1.15.2-1.21.11**
- **SBO**: 0.2.1-beta+1.21.11-fabric -> **0.3.0-beta+1.21.11-fabric**
- **Sodium Fabric**: 0.8.12-beta.3 -> **0.8.12**

### Shaders
- **ComplementaryUnbound R5.8**: 5.8 -> **5.8.1**

---

### 🛠 Troubleshooting & Tips
- The first launch after updating may take slightly longer than usual.
- If Minecraft appears frozen while loading, wait a moment before closing it.
- If Modrinth does not show the update, refresh the instance page.

### 💡 Need Help?
Join us on **[Fluxer](https://fluxer.gg/3jJy9cp6)** (recommended) or **[Discord](https://discord.gg/pdwxyjTta7)** for support.

Thanks for using SkyBlock Enhanced!

---

# 🛠 Update 3.2.6

This release is based on version 3.2 of the modpack and does not include any of the changes introduced in the 4.0 release. It only updates mods that were already included in the 3.2 version.

## 🔄 Updated
### Mods
- **Catharsis**: 1.0.0-beta.15-1.21.11 -> **1.0.0-beta.16-1.21.11**
- **Caxton**: 0.9.0-alpha.6+1.21.11-FABRIC -> **0.9.0-beta.1+1.21.11-FABRIC**
- **Marketguard**: 1.2.2+1.21.11 -> **1.2.3+1.21.11**
- **Packcore**: 4.2.8+1.21.11 -> **4.2.9+1.21.11**
- **Scamscreener**: 2.4.0+1.21.11 -> **2.4.1+1.21.11**
- **Skyblock Enhancements**: 1.0.0-beta.11+1.21.11 -> **1.0.7+1.21.11**
- **SkyHanni**: 7.20.0-mc1.21.11 -> **7.22.0-mc1.21.11**
- **SkyOcean**: 1.15.1-1.21.11 -> **1.15.2-1.21.11**
- **SBO**: 0.2.1-beta+1.21.11-fabric -> **0.3.0-beta+1.21.11-fabric**
- **Sodium Fabric**: 0.8.12-beta.3 -> **0.8.12**

### Shaders
- **ComplementaryUnbound R5.8**: 5.8 -> **5.8.1**

---

### 🛠 Troubleshooting & Tips
- The first launch after updating may take slightly longer than usual.
- If Minecraft appears frozen while loading, wait a moment before closing it.
- If Modrinth does not show the update, refresh the instance page.

### 💡 Need Help?
Join us on **[Fluxer](https://fluxer.gg/3jJy9cp6)** (recommended) or **[Discord](https://discord.gg/pdwxyjTta7)** for support.

Thanks for using SkyBlock Enhanced!

---

# 🛠 Update 3.2.6

This release is based on version 3.2 of the modpack and does not include any of the changes introduced in the 4.0 release. It only updates mods that were already included in the 3.2 version.

This is for users that don't want to change to the 4.0 beta yet as it is in beta and still have few small issues to iron out.

## 🔄 Updated
### Mods
- **Catharsis**: 1.0.0-beta.15-1.21.11 -> **1.0.0-beta.16-1.21.11**
- **Caxton**: 0.9.0-alpha.6+1.21.11-FABRIC -> **0.9.0-beta.1+1.21.11-FABRIC**
- **Marketguard**: 1.2.2+1.21.11 -> **1.2.3+1.21.11**
- **Packcore**: 4.2.8+1.21.11 -> **4.2.9+1.21.11**
- **Scamscreener**: 2.4.0+1.21.11 -> **2.4.1+1.21.11**
- **Skyblock Enhancements**: 1.0.0-beta.11+1.21.11 -> **1.0.7+1.21.11**
- **SkyHanni**: 7.20.0-mc1.21.11 -> **7.22.0-mc1.21.11**
- **SkyOcean**: 1.15.1-1.21.11 -> **1.15.2-1.21.11**
- **SBO**: 0.2.1-beta+1.21.11-fabric -> **0.3.0-beta+1.21.11-fabric**
- **Sodium Fabric**: 0.8.12-beta.3 -> **0.8.12**

### Shaders
- **ComplementaryUnbound R5.8**: 5.8 -> **5.8.1**

---

### 🛠 Troubleshooting & Tips
- The first launch after updating may take slightly longer than usual.
- If Minecraft appears frozen while loading, wait a moment before closing it.
- If Modrinth does not show the update, refresh the instance page.

### 💡 Need Help?
Join us on **[Fluxer](https://fluxer.gg/3jJy9cp6)** (recommended) or **[Discord](https://discord.gg/pdwxyjTta7)** for support.

Thanks for using SkyBlock Enhanced!

---

# 🛠 Update 4.0.0-beta.6

## 🔄 Updated
### Mods
- **Skyblock Enhancements**: 1.0.6+1.21.11 -> **1.0.7+1.21.11**
- **SkyHanni**: 7.21.0-mc1.21.11 -> **7.22.0-mc1.21.11**
- **SkyOcean**: 1.15.1-1.21.11 -> **1.15.2-1.21.11**

### Shaders
- **ComplementaryUnbound R5.8**: 5.8 -> **5.8.1**

---

### 🛠 Troubleshooting & Tips
- The first launch after updating may take slightly longer than usual.
- If Minecraft appears frozen while loading, wait a moment before closing it.
- If Modrinth does not show the update, refresh the instance page.

### 💡 Need Help?
Join us on **[Fluxer](https://fluxer.gg/3jJy9cp6)** (recommended) or **[Discord](https://discord.gg/pdwxyjTta7)** for support.

Thanks for using SkyBlock Enhanced!

---

# 🛠 Update 3.2.6

This release is based on version 3.2 of the modpack and does not include any of the changes introduced in the 4.0 release. It only updates mods that were already included in the 3.2 version.

This is for users that don't want to change to the 4.0 beta yet as it is in beta and still have few small issues to iron out.

## 🔄 Updated
### Mods
- **Catharsis**: 1.0.0-beta.15-1.21.11 -> **1.0.0-beta.16-1.21.11**
- **Caxton**: 0.9.0-alpha.6+1.21.11-FABRIC -> **0.9.0-beta.1+1.21.11-FABRIC**
- **Marketguard**: 1.2.2+1.21.11 -> **1.2.3+1.21.11**
- **Packcore**: 4.2.8+1.21.11 -> **4.2.9+1.21.11**
- **Scamscreener**: 2.4.0+1.21.11 -> **2.4.1+1.21.11**
- **Skyblock Enhancements**: 1.0.0-beta.11+1.21.11 -> **1.0.7+1.21.11**
- **SkyHanni**: 7.20.0-mc1.21.11 -> **7.22.0-mc1.21.11**
- **SkyOcean**: 1.15.1-1.21.11 -> **1.15.2-1.21.11**
- **SBO**: 0.2.1-beta+1.21.11-fabric -> **0.3.0-beta+1.21.11-fabric**
- **Sodium Fabric**: 0.8.12-beta.3 -> **0.8.12**

### Shaders
- **ComplementaryUnbound R5.8**: 5.8 -> **5.8.1**

---

### 🛠 Troubleshooting & Tips
- The first launch after updating may take slightly longer than usual.
- If Minecraft appears frozen while loading, wait a moment before closing it.
- If Modrinth does not show the update, refresh the instance page.

### 💡 Need Help?
Join us on **[Fluxer](https://fluxer.gg/3jJy9cp6)** (recommended) or **[Discord](https://discord.gg/pdwxyjTta7)** for support.

Thanks for using SkyBlock Enhanced!

---

# 🛠 Update 4.0.0-beta.5

## 🔄 Updated
### Mods
- **Marketguard**: 1.2.2+1.21.11 -> **1.2.3+1.21.11**
- **Scamscreener**: 2.4.0+1.21.11 -> **2.4.1+1.21.11**
- **Skyblock Enhancements**: 1.0.4+1.21.11 -> **1.0.6+1.21.11**
- **SkyHanni**: 7.20.0-mc1.21.11 -> **7.21.0-mc1.21.11**

## Added
### Resource Packs
- **Hypixel Plus**

## Removed
### Mods
- **Sciophobia** was supposed to be removed when Caxton was re-added but was forgotten
- **Bazzar Utils** temporarily removed as it have been causing some issues.

---

### 🛠 Troubleshooting & Tips
- The first launch after updating may take slightly longer than usual.
- If Minecraft appears frozen while loading, wait a moment before closing it.
- If Modrinth does not show the update, refresh the instance page.

### 💡 Need Help?
Join us on **[Fluxer](https://fluxer.gg/3jJy9cp6)** (recommended) or **[Discord](https://discord.gg/pdwxyjTta7)** for support.

Thanks for using SkyBlock Enhanced!

---

# 🛠 Update 4.0.0-beta.4

## 🔄 Updated
### Mods
- **Catharsis**: 1.0.0-beta.15-1.21.11 -> **1.0.0-beta.16-1.21.11**
- **Skyblock Enhancements**: 1.0.3+1.21.11 -> **1.0.4+1.21.11**
- **Sodium Fabric**: 0.8.12-beta.3 -> **0.8.12**

## Added
### Mods
- **Skyblock Overhaul** have been readded

### Default Configs 3.1.2
- RRV default configs to now hide the background behind items
- Firmament default configs to disable REI

---

### 🛠 Troubleshooting & Tips
- The first launch after updating may take slightly longer than usual.
- If Minecraft appears frozen while loading, wait a moment before closing it.
- If Modrinth does not show the update, refresh the instance page.

### 💡 Need Help?
Join us on **[Fluxer](https://fluxer.gg/3jJy9cp6)** (recommended) or **[Discord](https://discord.gg/pdwxyjTta7)** for support.

Thanks for using SkyBlock Enhanced!

---

# 🛠 Update 4.0.0-beta.3

## 🔄 Updated
### Mods
- **Skyblock Enhancements**: 1.0.1+1.21.11 -> **1.0.3+1.21.11**

---

### 🛠 Troubleshooting & Tips
- The first launch after updating may take slightly longer than usual.
- If Minecraft appears frozen while loading, wait a moment before closing it.
- If Modrinth does not show the update, refresh the instance page.

### 💡 Need Help?
Join us on **[Fluxer](https://fluxer.gg/3jJy9cp6)** (recommended) or **[Discord](https://discord.gg/pdwxyjTta7)** for support.

Thanks for using SkyBlock Enhanced!

---

# 🛠 Update 4.0.0-beta.2

### Fixes
- Fixed obfuscated text not working when no caxton font is active.

## 🔄 Updated
### Mods
- **Caxton**: 0.9.0-alpha.6+1.21.11-FABRIC -> **0.9.0-beta.1+1.21.11-FABRIC**
- **Skyblock Enhancements**: 1.0.0+1.21.11 -> **1.0.1+1.21.11**
- **Bazaarutils**: 0.6.2-beta.1 -> **0.6.2-beta.3**

## ⚙ Default Config Update 3.1.1
### Added
- RRV Default Settings

---

### 🛠 Troubleshooting & Tips
- The first launch after updating may take slightly longer than usual.
- If Minecraft appears frozen while loading, wait a moment before closing it.
- If Modrinth does not show the update, refresh the instance page.

### 💡 Need Help?
Join us on **[Fluxer](https://fluxer.gg/3jJy9cp6)** (recommended) or **[Discord](https://discord.gg/pdwxyjTta7)** for support.

Thanks for using SkyBlock Enhanced!

---

# 🛠 Update 4.0.0-beta.1

> This is a **beta** release. **Issues** may occur. For the most stable experience, wait for a non-beta version.

Hey everyone!

Today I have a big update for you all. 8 new mods have been added to improve your experience on Hypixel.

In addition, Roughly Enough Items has been replaced by Reliable Recipe Viewer. This change was made because RRV runs significantly better compared to REI. From my testing, you can get up to a 50% FPS increase while the inventory and item viewer is open, along with a slightly faster startup time.

RRV is only responsible for the item list and viewing items. My mod, Skyblock Enhancements, handles adding items to the list. If you run into any issues with RRV, please report them so they can be fixed as soon as possible.

Alongside that change, two new performance mods have been added that can significantly improve FPS in situations with many HUD elements on screen, such as in the Garden. In testing, FPS more than doubled in some cases while standing still with over half the screen covered in SkyHanni HUDs.

Feesh and Secret Routes Mod have also been added based on user requests.

That’s it for this update. Thank you all for using the modpack and for almost reaching 800,000 downloads! A lot of time goes into maintaining this pack, so if you want to support it, consider donating on [Ko-fi ](https://ko-fi.com/kdgaming1)or using code **KD1** at checkout when buying Hytale.

---

## 🔄 Updated Mods

- **Packcore**: 4.2.8+1.21.11 → 4.2.9+1.21.11
- **Skyblock Enhancements**: 1.0.0-beta.11+1.21.11 → 1.0.0+1.21.11

## ➕ Added Mods

- Gnetum (performance mod)
- Packet Fixer
- Reliable Recipe Viewer (replacement for REI)
- Ixeris (performance mod)
- Fast IP Ping
- Crash Assistant (adds a crash menu with Discord links, one-click upload, and clipboard copy)
- Feesh (Hypixel SkyBlock fishing improvements)
- Secret Routes Mod (Hypixel SkyBlock dungeon improvements)

## ➖ Removed Mods

- Architectury
- Roughly Enough Items
- REI Search Bar Calculations
- Skyblock Overhaul (temporarily removed due to a bug causing Hypixel API spam and potential issues when other mods try to connect to the Hypixel API)

---

## ⚙ Default Config Update 3.1.0

### 1440p
- Moved SkyHanni Sea Creature Tracker and Fishing Timer to prevent overlap
- Moved Mooshroom Cow Perk and Stereo Harmony Display to prevent overlap
- Moved Pest Leaderboard Display to prevent overlap
### 1080p (3x), 1080p (2x), 1440p ultrawide, 4K, 4K ultrawide
- Moved Mooshroom Cow Perk and Stereo Harmony Display to prevent overlap
- Moved Pest Leaderboard Display to prevent overlap
### 1080p (3x), 1080p (2x), 1440p, 1440p ultrawide, 4K, 4K ultrawide
- Disabled Secret Waypoints in Skyblocker
### Added
- Feesh default configs
### Removed
- Tooltip Scroll

---
### 💡 Need Help?  
Join us on **[Fluxer](https://fluxer.gg/3jJy9cp6)** (recommended) or **[Discord](https://discord.gg/pdwxyjTta7)** for support.  
  
Thanks for using SkyBlock Enhanced!

---

# 🛠 Update 3.2.5

## 🔄 Updated
### Mods
- **Respackopts**: 4.14.2 -> **4.14.3**
- **Scamscreener**: 2.3.4+1.21.11 -> **2.4.0+1.21.11**
- **Skyblock Enhancements**: 1.0.0-beta.9+1.21.11 -> **1.0.0-beta.11+1.21.11**
- **Sodium Fabric**: 0.8.12-beta.2 -> **0.8.12-beta.3**

### Shaders
- **ComplementaryUnbound R5.7.1**: 5.7.1 -> **5.8**

---

### 🛠 Troubleshooting & Tips
- The first launch after updating may take slightly longer than usual.
- If Minecraft appears frozen while loading, wait a moment before closing it.
- If Modrinth does not show the update, refresh the instance page.

### 💡 Need Help?
Join us on **[Fluxer](https://fluxer.gg/3jJy9cp6)** (recommended) or **[Discord](https://discord.gg/pdwxyjTta7)** for support.

Thanks for using SkyBlock Enhanced!

---

# 🛠 Update 3.2.4

## 🔄 Updated
### Mods
- **Bbe Fabric**: 1.3.3 -> **1.3.4**
- **Fabric Api**: 0.141.3+1.21.11 -> **0.141.4+1.21.11**
- **SkyHanni**: 7.19.0-mc1.21.11 -> **7.20.0-mc1.21.11**
- **Skyblock Dark UI 1.13 For 1.21.10+**: 1.13 -> **1.14**
- **Sodium Fabric**: 0.8.12-beta.1 -> **0.8.12-beta.2**

### Shaders
- **MakeUp UltraFast**: 9.5 -> **9.5a**

---

### 🛠 Troubleshooting & Tips
- The first launch after updating may take slightly longer than usual.
- If Minecraft appears frozen while loading, wait a moment before closing it.
- If Modrinth does not show the update, refresh the instance page.

### 💡 Need Help?
Join us on **[Fluxer](https://fluxer.gg/3jJy9cp6)** (recommended) or **[Discord](https://discord.gg/pdwxyjTta7)** for support.

Thanks for using SkyBlock Enhanced!

---

# 🛠 Update 3.2.3

## 🔄 Updated
### Mods
- **SkyBlockPv**: 1.8.1-1.21.11 -> **1.8.2-1.21.11**
- **Sodium Fabric**: 0.8.11 -> **0.8.12-beta.1**

---

### 🛠 Troubleshooting & Tips
- The first launch after updating may take slightly longer than usual.
- If Minecraft appears frozen while loading, wait a moment before closing it.
- If Modrinth does not show the update, refresh the instance page.

### 💡 Need Help?
Join us on **[Fluxer](https://fluxer.gg/3jJy9cp6)** (recommended) or **[Discord](https://discord.gg/pdwxyjTta7)** for support.

Thanks for using SkyBlock Enhanced!

---

# 🛠 Update 3.2.2

## 🔄 Updated
### Mods
- **Entityculling Fabric**: 1.10.1-mc1.21.11 -> **1.10.2-mc1.21.11**
- **Skyblock Enhancements**: 1.0.0-beta.8+1.21.11 -> **1.0.0-beta.9+1.21.11**
- **SkyOcean**: 1.14.1-1.21.11 -> **1.15.1-1.21.11**

---

### 🛠 Troubleshooting & Tips
- The first launch after updating may take slightly longer than usual.
- If Minecraft appears frozen while loading, wait a moment before closing it.
- If Modrinth does not show the update, refresh the instance page.

### 💡 Need Help?
Join us on **[Fluxer](https://fluxer.gg/3jJy9cp6)** (recommended) or **[Discord](https://discord.gg/pdwxyjTta7)** for support.

Thanks for using SkyBlock Enhanced!

---

# 🛠 Update 3.2.1

## 🔄 Updated
### Mods
- **Skyblock Enhancements**: 1.0.0-beta.6+1.21.11 -> **1.0.0-beta.8+1.21.11**

---

### 🛠 Troubleshooting & Tips
- The first launch after updating may take slightly longer than usual.
- If Minecraft appears frozen while loading, wait a moment before closing it.
- If Modrinth does not show the update, refresh the instance page.

### 💡 Need Help?
Join us on **[Fluxer](https://fluxer.gg/3jJy9cp6)** (recommended) or **[Discord](https://discord.gg/pdwxyjTta7)** for support.

Thanks for using SkyBlock Enhanced!

---

# 🛠 Update 3.2.0

## 🔄 Updated
### Mods
- **Catharsis**: 1.0.0-beta.14-1.21.11 -> **1.0.0-beta.15-1.21.11**
- **Firmament**: 44.0.1 -> **44.2.0**
- **Skyblock Enhancements**: 1.0.0-beta.5+1.21.11 -> **1.0.0-beta.6+1.21.11**
- **Sodium Fabric**: 0.8.7 -> **0.8.11**

### Shaders
- **MakeUp UltraFast**: 9.4e -> **9.5**

---

### 🛠 Troubleshooting & Tips
- The first launch after updating may take slightly longer than usual.
- If Minecraft appears frozen while loading, wait a moment before closing it.
- If Modrinth does not show the update, refresh the instance page.

### 💡 Need Help?
Join us on **[Fluxer](https://fluxer.gg/3jJy9cp6)** (recommended) or **[Discord](https://discord.gg/pdwxyjTta7)** for support.

Thanks for using SkyBlock Enhanced!

---

# 🛠 Update 3.2.0-beta.2

## 🔄 Updated
### Mods
- **Packcore**: 4.2.7+1.21.11 -> **4.2.8+1.21.11**

---

### 🛠 Troubleshooting & Tips
- The first launch after updating may take slightly longer than usual.
- If Minecraft appears frozen while loading, wait a moment before closing it.
- If Modrinth does not show the update, refresh the instance page.

### 💡 Need Help?
Join us on **[Fluxer](https://fluxer.gg/3jJy9cp6)** (recommended) or **[Discord](https://discord.gg/pdwxyjTta7)** for support.

Thanks for using SkyBlock Enhanced!

---

# 🛠 Update 3.2.0-beta.1
  
This update brings back Caxton and the custom Inter font. To apply it, run /packcore font thickinter or inter in the chat. The update also switches from using Firmanet to displaying AH and BIN prices in the tooltip, to use SkyBlock Enchantments instead.
Also many bug fixes for skyblock enhancements.

## Added
###Mods
- **Caxton**
  
## 🔄 Updated
### Mods
- **Marketguard**: 1.2.1+1.21.11 -> **1.2.2+1.21.11**
- **Packcore**: 4.2.5+1.21.11 -> **4.2.7+1.21.11**
- **Skyblocker**: 6.4.0+1.21.11 -> **6.4.1+1.21.11**
- **SkyBlock Enhancements**: 0.11.9 -> **1.0.0-beta.5**

---

### 🛠 Troubleshooting & Tips
- The first launch after updating may take slightly longer than usual.
- If Minecraft appears frozen while loading, wait a moment before closing it.
- If Modrinth does not show the update, refresh the instance page.
  
### 💡 Need Help?
Join us on **[Fluxer](https://fluxer.gg/3jJy9cp6)** (recommended) or **[Discord](https://discord.gg/pdwxyjTta7)** for support.
  
Thanks for using SkyBlock Enhanced!

---

# 🛠 Update 3.1.12

## 🔄 Updated
### Mods
- **BBE Fabric**: 1.3.2 -> **1.3.3**
- **Packcore**: 4.2.4+1.21.11 -> **4.2.5+1.21.11**
- **Scaleme**: 3.0.0+1.21.11 -> **3.1.0+1.21.11**
- **Scamscreener**: 2.3.3+1.21.11 -> **2.3.4+1.21.11**
- **SkyHanni**: 7.18.0-mc1.21.11 -> **7.19.0-mc1.21.11**

### Resource Packs
- **Sophie's Enchant Books V1.6**: 1.6 -> **1.7**

---

### 🛠 Troubleshooting & Tips
- The first launch after updating may take slightly longer than usual.
- If Minecraft appears frozen while loading, wait a moment before closing it.
- If Modrinth does not show the update, refresh the instance page.

### 💡 Need Help?
Join us on **[Fluxer](https://fluxer.gg/3jJy9cp6)** (recommended) or **[Discord](https://discord.gg/pdwxyjTta7)** for support.

Thanks for using SkyBlock Enhanced!

---

# 🛠 Update 3.1.11

Downgraded Bazzar Utils to fix crash.

---

### 🛠 Troubleshooting & Tips
- The first launch after updating may take slightly longer than usual.
- If Minecraft appears frozen while loading, wait a moment before closing it.
- If Modrinth does not show the update, refresh the instance page.

### 💡 Need Help?
Join us on **[Fluxer](https://fluxer.gg/3jJy9cp6)** (recommended) or **[Discord](https://discord.gg/pdwxyjTta7)** for support.

Thanks for using SkyBlock Enhanced!

---

# 🛠 Update 3.1.10

## 🔄 Updated
### Mods
- **Bazaarutils**: 0.6.2-beta.1 -> **0.6.2-beta.2**
- **Bbe**: 1.3.0+1.21.11 -> **1.3.2**
- **Fabric Language Kotlin**: 1.13.10+kotlin.2.3.20 -> **1.13.11+kotlin.2.3.21**
- **Marketguard**: 1.2.0+1.21.11 -> **1.2.1+1.21.11**
- **Scamscreener**: 2.3.2+1.21.11 -> **2.3.3+1.21.11**
- **SkyHanni**: 7.16.1-mc1.21.11 -> **7.18.0-mc1.21.11**
- **Skyblocker**: 6.3.0+1.21.11 -> **6.4.0+1.21.11**

---

### 🛠 Troubleshooting & Tips
- The first launch after updating may take slightly longer than usual.
- If Minecraft appears frozen while loading, wait a moment before closing it.
- If Modrinth does not show the update, refresh the instance page.

### 💡 Need Help?
Join us on **[Fluxer](https://fluxer.gg/3jJy9cp6)** (recommended) or **[Discord](https://discord.gg/pdwxyjTta7)** for support.

Thanks for using SkyBlock Enhanced!

---

# 🛠 Update 3.1.9

More improvements to Skyblock Enhancements RRV integrations. If no more issues or bugs are found by the end of the week, do I plan to make it the default over REI.

## 🔄 Updated
### Mods
- **Skyblock Enhancements**: 0.11.8+1.21.11 -> **0.11.9+1.21.11**
- **SkyHanni**: 7.15.0-mc1.21.11 -> **7.16.1-mc1.21.11**
- **Skyblock Dark UI 1.12 For 1.21.10+**: 1.12 -> **1.13**
- **Waveycapes Fabric**: 1.9.1-mc1.21.11 -> **1.9.2-mc1.21.11**
- **Marketguard**: 1.1.2+1.21.11 -> **1.2.0+1.21.11**
- **Scamscreener**: 2.3.1+1.21.11 -> **2.3.2+1.21.11**

---

### 🛠 Troubleshooting & Tips
- The first launch after updating may take slightly longer than usual.
- If Minecraft appears frozen while loading, wait a moment before closing it.
- If Modrinth does not show the update, refresh the instance page.

### 💡 Need Help?
Join us on **[Fluxer](https://fluxer.gg/3jJy9cp6)** (recommended) or **[Discord](https://discord.gg/pdwxyjTta7)** for support.

Thanks for using SkyBlock Enhanced!

---

  # 🛠 Update 3.1.9
  
  More improvements to Skyblock Enhancements RRV integrations. If no more issues or bugs are found by the end of the week, do I plan to make it the default over REI.
  
  ## 🔄 Updated
  ### Mods
  - **Skyblock Enhancements**: 0.11.8+1.21.11 -> **0.11.9+1.21.11**
  - **SkyHanni**: 7.15.0-mc1.21.11 -> **7.16.1-mc1.21.11**
  - **Skyblock Dark UI 1.12 For 1.21.10+**: 1.12 -> **1.13**
  - **Waveycapes Fabric**: 1.9.1-mc1.21.11 -> **1.9.2-mc1.21.11**
  
  ---
  
  ### 🛠 Troubleshooting & Tips
  - The first launch after updating may take slightly longer than usual.
  - If Minecraft appears frozen while loading, wait a moment before closing it.
  - If Modrinth does not show the update, refresh the instance page.
  
  ### 💡 Need Help?
  Join us on **[Fluxer](https://fluxer.gg/3jJy9cp6)** (recommended) or **[Discord](https://discord.gg/pdwxyjTta7)** for support.
  
  Thanks for using SkyBlock Enhanced!

---

# 🛠 Update 3.1.9

More improvements to Skyblock Enhancements RRV integrations. If no more issues or bugs are found by the end of the week, do I plan to make it the default over REI.

## 🔄 Updated
### Mods
- **Skyblock Enhancements**: 0.11.8+1.21.11 -> **0.11.9+1.21.11**
- **SkyHanni**: 7.15.0-mc1.21.11 -> **7.16.1-mc1.21.11**
- **Skyblock Dark UI 1.12 For 1.21.10+**: 1.12 -> **1.13**
- **Waveycapes Fabric**: 1.9.1-mc1.21.11 -> **1.9.2-mc1.21.11**

---

### 🛠 Troubleshooting & Tips
- The first launch after updating may take slightly longer than usual.
- If Minecraft appears frozen while loading, wait a moment before closing it.
- If Modrinth does not show the update, refresh the instance page.

### 💡 Need Help?
Join us on **[Fluxer](https://fluxer.gg/3jJy9cp6)** (recommended) or **[Discord](https://discord.gg/pdwxyjTta7)** for support.

Thanks for using SkyBlock Enhanced!

---

# 🛠 Update 3.1.9

More improvements to Skyblock Enhancements RRV integrations. If no more issues or bugs are found by the end of next week, will I make it the default over REI.

## 🔄 Updated
### Mods
- **Skyblock Enhancements**: 0.11.8+1.21.11 -> **0.11.9+1.21.11**
- **SkyHanni**: 7.15.0-mc1.21.11 -> **7.16.1-mc1.21.11**
- **Skyblock Dark UI 1.12 For 1.21.10+**: 1.12 -> **1.13**
- **Waveycapes Fabric**: 1.9.1-mc1.21.11 -> **1.9.2-mc1.21.11**

---

### 🛠 Troubleshooting & Tips
- The first launch after updating may take slightly longer than usual.
- If Minecraft appears frozen while loading, wait a moment before closing it.
- If Modrinth does not show the update, refresh the instance page.

### 💡 Need Help?
Join us on **[Fluxer](https://fluxer.gg/3jJy9cp6)** (recommended) or **[Discord](https://discord.gg/pdwxyjTta7)** for support.

Thanks for using SkyBlock Enhanced!

---

# 🛠 Update 3.1.9

More improvements to Skyblock Enhancements RRV integrations. If no more issues or bugs are found by the end of the week,do  I plan to make it the default over REI.

## 🔄 Updated
### Mods
- **Bazaarutils**: 0.6.2-beta.1 -> **0.6.2-beta.1**
- **Skyblock Enhancements**: 0.11.8+1.21.11 -> **0.11.9+1.21.11**
- **SkyHanni**: 7.15.0-mc1.21.11 -> **7.16.1-mc1.21.11**
- **Skyblock Dark UI 1.12 For 1.21.10+**: 1.12 -> **1.13**
- **Waveycapes Fabric**: 1.9.1-mc1.21.11 -> **1.9.2-mc1.21.11**
- **Zoomify**: 2.15.2+1.21.11 -> **2.15.2+1.21.9**

---

### 🛠 Troubleshooting & Tips
- The first launch after updating may take slightly longer than usual.
- If Minecraft appears frozen while loading, wait a moment before closing it.
- If Modrinth does not show the update, refresh the instance page.

### 💡 Need Help?
Join us on **[Fluxer](https://fluxer.gg/3jJy9cp6)** (recommended) or **[Discord](https://discord.gg/pdwxyjTta7)** for support.

Thanks for using SkyBlock Enhanced!

---

# 🛠 Update 3.1.8

## 🔄 Updated
### Mods
- **Marketguard**: 1.0.0-beta1+1.21.11 -> **1.1.2+1.21.11**
- **Skyblock Enhancements**: 0.11.7+1.21.11 -> **0.11.8+1.21.11**

## Added
### Mods
- Sciophobia
### Font
- Inter Font resource pack (not perfect)
---

### 🛠 Troubleshooting & Tips
- The first launch after updating may take slightly longer than usual.
- If Minecraft appears frozen while loading, wait a moment before closing it.
- If Modrinth does not show the update, refresh the instance page.

### 💡 Need Help?
Join us on **[Fluxer](https://fluxer.gg/3jJy9cp6)** (recommended) or **[Discord](https://discord.gg/pdwxyjTta7)** for support.

Thanks for using SkyBlock Enhanced!

---

# 🛠 Update 3.1.7

## 🔄 Updated
### Resource Packs
- **§dlooshy §7[§f1.21.x§7] [v0.10]**: 1.21.x§7] -> **1.21.x§7]**

- Removed Caxton (This time I am sure)

---

### 🛠 Troubleshooting & Tips
- The first launch after updating may take slightly longer than usual.
- If Minecraft appears frozen while loading, wait a moment before closing it.
- If Modrinth does not show the update, refresh the instance page.

### 💡 Need Help?
Join us on **[Fluxer](https://fluxer.gg/3jJy9cp6)** (recommended) or **[Discord](https://discord.gg/pdwxyjTta7)** for support.

Thanks for using SkyBlock Enhanced!

---

# 🛠 Update 3.1.6

## 🔄 Updated
### Mods
- **Skyblock Enhancements**: 0.11.6+1.21.11 -> **0.11.7+1.21.11**
- Removed Caxton

---

### 🛠 Troubleshooting & Tips
- The first launch after updating may take slightly longer than usual.
- If Minecraft appears frozen while loading, wait a moment before closing it.
- If Modrinth does not show the update, refresh the instance page.

### 💡 Need Help?
Join us on **[Fluxer](https://fluxer.gg/3jJy9cp6)** (recommended) or **[Discord](https://discord.gg/pdwxyjTta7)** for support.

Thanks for using SkyBlock Enhanced!

---

# 🛠 Update 3.1.5

This update comes with more improvements to the RRV integration, and it may soon be good enough to replace REI. But I would love more feedback before that happens; please join the Fluxer or Discord server to report any issues or improvements you would like to see. You can see the changelog for the current improvements here: https://modrinth.com/mod/skyblock-enhancements/changelog

## 🔄 Updated
### Mods
- **Debugify**: 1.21.11+1.0 -> **1.21.11+1.1**
- **Entityculling Fabric**: 1.10.0-mc1.21.11 -> **1.10.1-mc1.21.11**
- **Scamscreener**: 2.3.0+1.21.11 -> **2.3.1+1.21.11**
- **Skyblock Enhancements**: 0.11.5+1.21.11 -> **0.11.6+1.21.11**
- **Waveycapes Fabric**: 1.9.0-mc1.21.11 -> **1.9.1-mc1.21.11**

---

### 🛠 Troubleshooting & Tips
- The first launch after updating may take slightly longer than usual.
- If Minecraft appears frozen while loading, wait a moment before closing it.
- If Modrinth does not show the update, refresh the instance page.

### 💡 Need Help?
Join us on **[Fluxer](https://fluxer.gg/3jJy9cp6)** (recommended) or **[Discord](https://discord.gg/pdwxyjTta7)** for support.

Thanks for using SkyBlock Enhanced!

---

# 🛠 Update 3.1.4

Caxton is not included in this full release; a new beta with the mod included will come out soon. Still, a few issues with the mod that needs fixing.

## 🔄 Updated
### Mods
- **Skyblock Enhancements**: 0.11.3+1.21.11 -> **0.11.5+1.21.11**
- **SkyHanni**: 7.14.0-mc1.21.11 -> **7.15.0-mc1.21.11**

---

### 🛠 Troubleshooting & Tips
- The first launch after updating may take slightly longer than usual.
- If Minecraft appears frozen while loading, wait a moment before closing it.
- If Modrinth does not show the update, refresh the instance page.

### 💡 Need Help?
Join us on **[Fluxer](https://fluxer.gg/3jJy9cp6)** (recommended) or **[Discord](https://discord.gg/pdwxyjTta7)** for support.

Thanks for using SkyBlock Enhanced!

---

# 🛠 Update 3.1.3-beta.2

## 🔄 Updated
### Mods
- **Odin**: 0.1.8 -> **0.1.9**
- **Rei Search Bar Calculations**: 1.1.0+1.21.6-10 -> **1.1.1+1.21.6-11**
- **Skyblock Enhancements**: 0.11.1+1.21.11 -> **0.11.3+1.21.11**
- **SkyBlockPv**: 1.7.3-1.21.11 -> **1.8.1-1.21.11**
- **SkyOcean**: 1.13.2-1.21.11 -> **1.14.1-1.21.11**

---

### 🛠 Troubleshooting & Tips
- The first launch after updating may take slightly longer than usual.
- If Minecraft appears frozen while loading, wait a moment before closing it.
- If Modrinth does not show the update, refresh the instance page.

### 💡 Need Help?
Join us on **[Fluxer](https://fluxer.gg/3jJy9cp6)** (recommended) or **[Discord](https://discord.gg/pdwxyjTta7)** for support.

Thanks for using SkyBlock Enhanced!

---

# 🛠 Update 3.1.3-beta.1

## 🔄 Updated
### Mods
- **Modernwarpmenu**: 0.1.9+1.21.11 -> **0.2.0+1.21.11**
- **Packcore**: 4.2.2+1.21.11 -> **4.2.4+1.21.11**

## Added
### Mods
- **Caxton** (If you liked the modern UI Inter font can it now be  enable in the resource pack menu)

## Config v3.0.4
- Cleaned up config files (removed modern UI default configs)

---

### 🛠 Troubleshooting & Tips
- The first launch after updating may take slightly longer than usual.
- If Minecraft appears frozen while loading, wait a moment before closing it.
- If Modrinth does not show the update, refresh the instance page.

### 💡 Need Help?
Join us on **[Fluxer](https://fluxer.gg/3jJy9cp6)** (recommended) or **[Discord](https://discord.gg/pdwxyjTta7)** for support.

Thanks for using SkyBlock Enhanced!

---

# 🛠 Update 3.1.2

Hey, Skyblock Enhancements has been updated, adding many requested features and improving the in-testing RRV integration. The big one is chat search (Ctrl+F) and bug fixes.
ModernUI has also been removed, as it was unstable and buggy. If you were a big fan of the fancy tooltip and font, I will look into alternatives, and it may come back later. This update should finally stabilize the 1.21.11 version, so many of the issues users have been facing should now be gone. Thanks for the patience. Going forward, I will mark more releases as beta when larger changes are added, so if you want a stable experience, you know not to update.

## 🔄 Updated
### Mods
- **Dark Skyblock v1.1.zip**: 1.1 -> **1.2**
- **skyblock_enhancements**: 0.10.2+1.21.11 -> **0.11.1+1.21.11**

---

### 🛠 Troubleshooting & Tips
- The first launch after updating may take slightly longer than usual.
- If Minecraft appears frozen while loading, wait a moment before closing it.
- If Modrinth does not show the update, refresh the instance page.

### 💡 Need Help?
Join us on **[Fluxer](https://fluxer.gg/3jJy9cp6)** (recommended) or **[Discord](https://discord.gg/pdwxyjTta7)** for support.

Thanks for using SkyBlock Enhanced!

---

# 🛠 Update 3.1.1

## 🔄 Updated
### Mods
- **scamscreener**: 2.2.1+1.21.11 -> **2.3.0+1.21.11**
- **skyblock_enhancements**: 0.10.0+1.21.11 -> **0.10.2+1.21.11**
- **skyblocker**: 6.2.0+1.21.11 -> **6.3.0+1.21.11**

---

### 🛠 Troubleshooting & Tips
- The first launch after updating may take slightly longer than usual.
- If Minecraft appears frozen while loading, wait a moment before closing it.
- If Modrinth does not show the update, refresh the instance page.

### 💡 Need Help?
Join us on **[Fluxer](https://fluxer.gg/3jJy9cp6)** (recommended) or **[Discord](https://discord.gg/pdwxyjTta7)** for support.

Thanks for using SkyBlock Enhanced!

---

# 🛠 Update 3.1.1

## 🔄 Updated
### Mods
- **scamscreener**: 2.2.1+1.21.11 -> **2.3.0+1.21.11**
- **skyblock_enhancements**: 0.10.0+1.21.11 -> **0.10.2+1.21.11**
- **skyblocker**: 6.2.0+1.21.11 -> **6.3.0+1.21.11**

---

### 🛠 Troubleshooting & Tips
- The first launch after updating may take slightly longer than usual.
- If Minecraft appears frozen while loading, wait a moment before closing it.
- If Modrinth does not show the update, refresh the instance page.

### 💡 Need Help?
Join us on **[Fluxer](https://fluxer.gg/3jJy9cp6)** (recommended) or **[Discord](https://discord.gg/pdwxyjTta7)** for support.

Thanks for using SkyBlock Enhanced!

---

# 🛠 Update 3.1.0  

## ✨ New Features

### Chat Enhancements

- **Compact Duplicate Messages**: Merges repeated chat messages into a single line with an occurrence counter (×N).  
  - Optional setting to only compact consecutive duplicates.
- **Centered Hypixel Text**: Properly centers space-padded Hypixel messages in the chat window.
- **Smooth Separators**: Replaces dash/line separators with clean horizontal lines.
- **Chat Tabs**: Adds Hypixel channel tabs (All, Party, Guild, PM, Co-op) above the chat input.  
  - Button textures by [Bentcheesee](https://modrinth.com/user/Bentcheesee) — huge thanks!
- **Extended Chat History**: Increases the chat history limit from 100 to a configurable value (up to 2048).
- **Chat Animation**: Smooth slide-up animation when new messages appear and when opening chat.

---

## ❌ Removed

### Mods
- Chat Patches (Replaced by Skyblock Enhancements)

---

## ➕ Added

### Mods
- Catharsis

### Resource Packs
- PacksHQ

---

## 🔄 Updated  

### Mods  
- **packcore**: 4.2.1+1.21.11 → **4.2.2+1.21.11**  
- **skyblock_enhancements**: 0.9.0+1.21.11 → **0.10.0+1.21.11**  

### Resource Packs  
- **Looshy [1.21.x] (v0.9.9)** → Updated to latest version  
- **Furfsky** → Updated to latest version  

---

## 🚧 Work in Progress

### Recipe Viewer Integration

> Requires the [Reliable Recipe Viewer (RRV)](https://modrinth.com/mod/rrv)

Currently, to use the recipe viewer:
- Disable REI manually  
- Install RRV yourself  

This will be added as the main option soon, but needs more testing first.

### Features

Recipe data is sourced from the **NEU repository**, downloaded and cached on first launch.  
Use `/skyblockenhancements refresh repoData` to force a manual refresh.

- **SkyBlock Crafting**: 3×3 crafting recipes for SkyBlock items  
- **SkyBlock Forge**: Forge recipes with ingredients, result, and readable duration (e.g. "2h 30m")  
- **SkyBlock NPC Shop**: Shows up to 5 cost items + result, with an "NPC Info" button  
- **SkyBlock NPC Info**: Displays NPC head, island, coordinates, lore, and navigation support for [SkyHanni](https://modrinth.com/mod/skyhanni)  
- **SkyBlock Mob Drops**: 4×3 grid with drop chances  
- **SkyBlock Trade**: Simple 1:1 trades  
- **Kat Pet Upgrade**: Shows pet upgrades, materials, coin cost, and time  
- **SkyBlock Wiki**: Fallback info card for items with wiki links  
- **Search Calculator**:
  - Supports +, -, *, /, %, ^, and parentheses  
  - SkyBlock suffixes (k, m, b, t, st)  
  - Scientific notation (e.g. 1.5e6)  
  - Functions: sqrt(), abs(), floor(), ceil(), round()  

- **Category Filtering**: Filter items by category (e.g. armor, weapons)  

---

## ⚙️ Config Changes (33.0.2 → 3.0.3)

- Set **Background Fade-In Duration** to 0 in Modern UI  
- Removed Chat Patches config  

---

## 🛠 Troubleshooting & Tips  

 - The first launch after updating may take slightly longer than usual.  
 - If Minecraft appears frozen while loading, wait a moment before closing it.  
 - If Modrinth does not show the update, refresh the instance page.

---

## 💬 Need Help?  

Join us on **[Fluxer](https://fluxer.gg/3jJy9cp6)** (recommended) or **[Discord](https://discord.gg/pdwxyjTta7)**  

---

Thanks for using SkyBlock Enhanced!

---

# 🛠 Update 3.0.7

## 🔄 Updated
### Mods
- **libjf**: 3.19.11 -> **3.19.12**
- **scamscreener**: 2.1.3+1.21.11 -> **2.2.1+1.21.11**
- **skinlayers3d-fabric**: 1.11.0-mc1.21.11 -> **1.11.1-mc1.21.11**
- **SkyHanni**: 7.13.0-mc1.21.11 -> **7.14.0-mc1.21.11**

### Resource Packs
- **Skyblock Dark UI 1.11 for 1.21.10+.zip**: 1.11 -> **1.12**

---

### 🛠 Troubleshooting & Tips
- The first launch after updating may take slightly longer than usual.
- If Minecraft appears frozen while loading, wait a moment before closing it.
- If Modrinth does not show the update, refresh the instance page.

### 💡 Need Help?
Join us on **[Fluxer](https://fluxer.gg/3jJy9cp6)** (recommended) or **[Discord](https://discord.gg/pdwxyjTta7)** for support.

Thanks for using SkyBlock Enhanced!

---

# 🛠 Update 3.0.6
  
### Fix
- Freeze when launching the game on macOS        
- Tooltip scroll not working with modern UI custom tooltip
  
### Improvements
- The game now makes a config backup every time you update the pack. So if your config reset after an update of `/packcore modpack_configs`, go to the backup page, find the backup for the relevant version, and click restore.
  
## 🔄 Updated
### Mods
- **libjf**: 3.19.10 -> **3.19.11**
- **packcore**: 4.1.7+1.21.11 -> **4.2.1+1.21.11**
- **skyblock_enhancements**: 0.8.6+1.21.11 -> **0.9.0+1.21.11**
- **SkyHanni**: 7.12.0-mc1.21.11 -> **7.13.0-mc1.21.11**
- **waveycapes-fabric**: 1.8.2-mc1.21.11 -> **1.9.0-mc1.21.11**
  
## Removed
### Mods
- **tooltip-scroll** (Replaced by Skyblock Enhancements)
  
## Default configs (3.0.2)
- Inter font is now off by default, and users have to select it in the welcome wizard or with `/packcore modernui font inter` to use it. Vanilla font is now the default again.
  
---
  
### :tools: Troubleshooting & Tips
- The first launch after updating may take slightly longer than usual.
- If Minecraft appears frozen while loading, wait a moment before closing it. 
- If Modrinth does not show the update, refresh the instance page.
  
### :bulb: Need Help?
Join us on **[Fluxer](https://fluxer.gg/3jJy9cp6)** (recommended) or **[Discord](https://discord.gg/pdwxyjTta7)** for support.
  
Thanks for using SkyBlock Enhanced!

---

# 🛠 Update 3.0.5

Fullbright should now work again with Complementary Unbound shaders, MakeUp - Ultra Fast don't work. A freeze on startup for macOS users has also been fixed.

## 🔄 Updated
### Mods
- **chatpatches**: 8.0-alpha.7+1.21.11-fabric -> **8.0-alpha.8+1.21.11-fabric**
- **Odin**: 0.1.7 -> **0.1.8**
- **packcore**: 4.1.6+1.21.11 -> **4.1.7+1.21.11**
- **skinlayers3d-fabric**: 1.10.2-mc1.21.11 -> **1.11.0-mc1.21.11**
- **skyblock_enhancements**: 0.8.5+1.21.11 -> **0.8.6+1.21.11**
- **SkyHanni**: 7.11.0-mc1.21.11 -> **7.12.0-mc1.21.11**

---

### 🛠 Troubleshooting & Tips
- The first launch after updating may take slightly longer than usual.
- If Minecraft appears frozen while loading, wait a moment before closing it.
- If Modrinth does not show the update, refresh the instance page.

### 💡 Need Help?
Join us on **[Fluxer](https://fluxer.gg/3jJy9cp6)** (recommended) or **[Discord](https://discord.gg/pdwxyjTta7)** for support.

Thanks for using SkyBlock Enhanced!

---

# 🛠 Update 3.0.4

Fixed a crash some users were experiencing.

## 🔄 Updated
### Mods
- **packcore**: 4.1.5+1.21.11 -> **4.1.6+1.21.11**

---

### 🛠 Troubleshooting & Tips
- The first launch after updating may take slightly longer than usual.
- If Minecraft appears frozen while loading, wait a moment before closing it.
- If Modrinth does not show the update, refresh the instance page.

### 💡 Need Help?
Join us on **[Fluxer](https://fluxer.gg/3jJy9cp6)** (recommended) or **[Discord](https://discord.gg/pdwxyjTta7)** for support.

Thanks for using SkyBlock Enhanced!

---

# 🛠 Update 3.0.3

## Text Rendering issues

For users who have issues with the new font not rendering correctly, this can be fixed by running `/packcore modernui font inter` for custom font and `/packcore modernui font vanilla` for the vanilla font. Restart the game after.

## 🔄 Updated
### Mods
- **fabric-language-kotlin**: 1.13.9+kotlin.2.3.10 -> **1.13.10+kotlin.2.3.20**
- **packcore**: 4.1.4+1.21.11 -> **4.1.5+1.21.11**
- **scamscreener**: 2.1.2+1.21.11 -> **2.1.3+1.21.11**

---

### 🛠 Troubleshooting & Tips
- The first launch after updating may take slightly longer than usual.
- If Minecraft appears frozen while loading, wait a moment before closing it.
- If Modrinth does not show the update, refresh the instance page.

### 💡 Need Help?
Join us on **[Fluxer](https://fluxer.gg/3jJy9cp6)** (recommended) or **[Discord](https://discord.gg/pdwxyjTta7)** for support.

Thanks for using SkyBlock Enhanced!

---

# 🛠 Update 3.0.3

## Text Rendering issues

For users who have issues with the new font not rendering correctly, this can be fixed by running `/packcore modernui font inter` for custom font and `/packcore modernui font vanilla` for the vanilla font. Restart the game after.

## 🔄 Updated
### Mods
- **fabric-language-kotlin**: 1.13.9+kotlin.2.3.10 -> **1.13.10+kotlin.2.3.20**
- **packcore**: 4.1.4+1.21.11 -> **4.1.5+1.21.11**
- **scamscreener**: 2.1.2+1.21.11 -> **2.1.3+1.21.11**

---

### 🛠 Troubleshooting & Tips
- The first launch after updating may take slightly longer than usual.
- If Minecraft appears frozen while loading, wait a moment before closing it.
- If Modrinth does not show the update, refresh the instance page.

### 💡 Need Help?
Join us on **[Fluxer](https://fluxer.gg/3jJy9cp6)** (recommended) or **[Discord](https://discord.gg/pdwxyjTta7)** for support.

Thanks for using SkyBlock Enhanced!

---

# 🛠 Update 3.0.3

## Text Rendering issues

For users who have issues with the new font not rendering correctly, this can be fixed by running `/packcore modernui font inter` for custom font and `/packcore modernui font vanilla` for the vanilla font. Restart the game after.

## 🔄 Updated
### Mods
- **fabric-language-kotlin**: 1.13.9+kotlin.2.3.10 -> **1.13.10+kotlin.2.3.20**
- **packcore**: 4.1.4+1.21.11 -> **4.1.5+1.21.11**
- **scamscreener**: 2.1.2+1.21.11 -> **2.1.3+1.21.11**

---

### 🛠 Troubleshooting & Tips
- The first launch after updating may take slightly longer than usual.
- If Minecraft appears frozen while loading, wait a moment before closing it.
- If Modrinth does not show the update, refresh the instance page.

### 💡 Need Help?
Join us on **[Fluxer](https://fluxer.gg/3jJy9cp6)** (recommended) or **[Discord](https://discord.gg/pdwxyjTta7)** for support.

Thanks for using SkyBlock Enhanced!

---

# HOTFIX 3.0.2

- Added missing resource pack

### Updated Mod

- **entityculling-fabric**: 1.9.5-mc1.21.11 -> **1.10.0-mc1.21.11**

# HOTFIX 3.0.1

- Fixed missing default config files in the install.

![Skyblock Enhanced Modern Edition banner featuring floating island worlds with a portal structure on the left and a village settlement on the right against a cloudy sky background, with decorative golden corner frames](https://cdn.modrinth.com/data/cached_images/b23edce4018d857966c1ffe8e8192d29919ce21c.webp)

## Skyblock Enhanced — Update Notes

> **TL;DR:** New Welcome Wizard for first-launch setup, a full in-game config manager, three new resolution presets, several mods swapped out, and all mods updated to 1.21.11.

Thank you to everyone who uses the pack — we've now hit over half a million downloads on Modrinth, which is just amazing. This pack started with the goal of being an easy-to-install modpack that gave you everything you need in just a few clicks. As of version 3.0, I truly believe it does.

Skyblock Enhanced is now a general modpack that gives you everything you need for most types of gameplay on Hypixel Skyblock. If you need something extra, you can always add mods from the launcher and still receive updates for the rest of the pack. With the new Welcome Wizard, the personalised settings you can configure on first launch have changed significantly — it's now truly a modpack anyone can install and get exactly what they need out of.

If you'd like to support my work — hundreds of hours have gone into building PackCore and configuring settings across six different resolutions — you can help out by donating on Ko-fi, using code **KD1** at checkout on the Hytale store, or grabbing a server through my Bisect Hosting partnership.

> Note: Looking for Dungeon players who can help guide me on how to improve the pack in this area. I’ve never been a big dungeon player myself, so I could use some input here.

[☕ Support on Ko-fi](https://ko-fi.com/kdgaming1)
[🎮 Get 25% Off with Bisect Hosting](https://www.bisecthosting.com/SBE?r=SkyblockEnhancedModrinthPage)
CODE: **KD1** at checkout — https://hytale.com/

---

## New Modpack Features

> Previews of all the new menus can be found here: https://modrinth.com/modpack/skyblock-enhanced-modern-edition/gallery

### First-Launch Setup
- New Welcome Wizard for guided first-time setup
- Choose your default config preset on the very first page of the wizard
- Choose from three main menu styles: Modern, Modern Minimal, Minimal
- Performance profile selector now includes a performance shader option
- New wizard options for storage design, main menu style, and sword block toggle
- Updated resource pack picker during setup
- New and improved final review page showing per-setting apply status

### First-Launch Setup
- New Welcome Wizard for guided first-time setup
- Choose your default config preset on the very first page of the wizard
- Choose from three main menu styles: Modern, Modern Minimal, Minimal
- Performance profile selector now includes a performance shader option
- New wizard options for storage design, main menu style, and sword block toggle
- Updated resource pack picker during setup
- New and improved final review page showing per-setting apply status

### Config Pack System
- Improved automatic config pack detection and applying
- Tracks applied pack and version for safer updates — when a new config is available, only new files are applied (such as configs for newly added mods). Existing mod configs are left untouched to avoid overwriting any changes you've made.

### In-Game Config Manager
- New in-game config screen with tabs: Configuration, Export, Import, Backups
- Browse config pack contents before applying
- Apply individual files or an entire preset at once
- Export selected files as a reusable `.zip` config pack with metadata (name, version, author, description, target resolution, GUI scale)
- Import external config packs from the imports folder
- Create and restore backups from within the game

### Commands
- `/packcore wizard` — Reopen the Welcome Wizard
- `/packcore modpack_config` — Open the config manager
- `/packcore update check` — Check for updates
- `/packcore update reset` — Reset update state
- All options from the wizard can also be changed with commands - just do `/packcore` and it will show autocomplete suggestions

---

## Mods

### Added
- **UI Lib** — New UI library, replaces OwO-lib
- **Make Up Ultra Fast Shaders** — New shader option bundled with the pack
- **Modern UI** — UI upgrades including better text rendering, optimisations, and more
- **Forge Config API Port** — Required by Modern UI

### Removed
- **OwO-lib** — No longer needed; PackCore now uses UI Lib
- **Model Gap Fix** — Fixed in vanilla, mod is redundant
- **Reese's Sodium Options** — Sodium's updated the options menu makes this unnecessary
- **Centered Crosshair** — Removed due to a bug
- **Gamma Utils** — Replaced by Skyblock Enhancements

### Updated
- **Skyblock Enhancements**: 0.6.4 → 0.8.5
- **Skyhanni**: 7.10.0 → 7.11.0

All mods have been updated from their 1.21.10 versions to 1.21.11.

### Resource Packs
- Temporarily removed Hypixel Plus (no 1.21.11 support yet)

---

## Config Presets 3.0

Getting the default configs right is one of the less glamorous parts of maintaining a modpack, but it's one of the most important. If overlays are misaligned or settings are off out of the box, most users will never fix them — they'll just have a worse experience. This update puts a lot of that right. Three new resolution presets bring proper support to more screen setups than ever, and fixes have been applied to all existing presets too.

### New Resolution Profiles
- Added **1080p GUI Scale 2x** config preset
- Added **1440p Ultrawide** config preset
- Added **4K Ultrawide** config preset

### Chat Patches
- Enabled message formatting
- Lowered max saved chat messages from 16,000 → 2,000 (fix lag)

### SkyHanni — Path Find Fix
- Path Find Feedback overlay location
- Dina Warp Overlay

### SkyHanni — 1440p Ultrawide, 1080p (2x) & 4K Ultrawide Fixes
- Yaw and pitch overlay
- XP overlay
- Reforge overlay
- Composter overlays
- Visitor's log book stats
- Pest leaderboard display
- Skymart copper price
- Jacob's Contest crop data
- Jacob's Contest time needed
- Pest hunter profit
- Coral fish helper
- Moonglade beacon solver
- Lasso display
- Dojo rank display
- Bestiary data overlay
- Hunting box value
- Attribute shard overlay
- Powder tracker
- Powder chest timer
- Anita medal profit
- Taming 60 helper
- Chocolate factory overlays
- Sack overlay
- Ender node tracker position
- Fossil Excavator

### SkyHanni — 1440p Fixes
- Powder tracker
- Powder chest timer

### Skyblocker — 1080p (2x) Fixes
- Changed Crystal Hollow map locations and increased scale to 100% from 91%

### Skyblocker — 1440p Ultrawide, 1080p (2x) & 4K Ultrawide Fixes
- Title container location fix

### Firmament
- Disabled Shiny Pigs Tracker

### Gamma Utils
- Removed

---

## 🛠 Troubleshooting & Tips
- The first launch after updating may take slightly longer than usual.
- If Minecraft appears frozen while loading, wait a moment before closing it.
- If Modrinth does not show the update, refresh the instance page.

## 💡 Need Help?
Join us on **[Fluxer](https://fluxer.gg/3jJy9cp6)** (recommended) or **[Discord](https://discord.gg/pdwxyjTta7)** for support.

Thanks for using Skyblock Enhanced!

---

# HOTFIX 3.0.1

- Fixed missing default config files in the install.
---

![Skyblock Enhanced Modern Edition banner featuring floating island worlds with a portal structure on the left and a village settlement on the right against a cloudy sky background, with decorative golden corner frames](https://cdn.modrinth.com/data/cached_images/b23edce4018d857966c1ffe8e8192d29919ce21c.webp)

---

## Skyblock Enhanced — Update Notes

> **TL;DR:** New Welcome Wizard for first-launch setup, a full in-game config manager, three new resolution presets, several mods swapped out, and all mods updated to 1.21.11.

Thank you to everyone who uses the pack — we've now hit over half a million downloads on Modrinth, which is just amazing. This pack started with the goal of being an easy-to-install modpack that gave you everything you need in just a few clicks. As of version 3.0, I truly believe it does.

Skyblock Enhanced is now a general modpack that gives you everything you need for most types of gameplay on Hypixel Skyblock. If you need something extra, you can always add mods from the launcher and still receive updates for the rest of the pack. With the new Welcome Wizard, the personalised settings you can configure on first launch have changed significantly — it's now truly a modpack anyone can install and get exactly what they need out of.

If you'd like to support my work — hundreds of hours have gone into building PackCore and configuring settings across six different resolutions — you can help out by donating on Ko-fi, using code **KD1** at checkout on the Hytale store, or grabbing a server through my Bisect Hosting partnership.

> Note: Looking for Dungeon players who can help guide me on how to improve the pack in this area. I’ve never been a big dungeon player myself, so I could use some input here.

[☕ Support on Ko-fi](https://ko-fi.com/kdgaming1)
[🎮 Get 25% Off with Bisect Hosting](https://www.bisecthosting.com/SBE?r=SkyblockEnhancedModrinthPage)
CODE: **KD1** at checkout — https://hytale.com/

---

## New Modpack Features

> Previews of all the new menus can be found here: https://modrinth.com/modpack/skyblock-enhanced-modern-edition/gallery

### First-Launch Setup
- New Welcome Wizard for guided first-time setup
- Choose your default config preset on the very first page of the wizard
- Choose from three main menu styles: Modern, Modern Minimal, Minimal
- Performance profile selector now includes a performance shader option
- New wizard options for storage design, main menu style, and sword block toggle
- Updated resource pack picker during setup
- New and improved final review page showing per-setting apply status

### First-Launch Setup
- New Welcome Wizard for guided first-time setup
- Choose your default config preset on the very first page of the wizard
- Choose from three main menu styles: Modern, Modern Minimal, Minimal
- Performance profile selector now includes a performance shader option
- New wizard options for storage design, main menu style, and sword block toggle
- Updated resource pack picker during setup
- New and improved final review page showing per-setting apply status

### Config Pack System
- Improved automatic config pack detection and applying
- Tracks applied pack and version for safer updates — when a new config is available, only new files are applied (such as configs for newly added mods). Existing mod configs are left untouched to avoid overwriting any changes you've made.

### In-Game Config Manager
- New in-game config screen with tabs: Configuration, Export, Import, Backups
- Browse config pack contents before applying
- Apply individual files or an entire preset at once
- Export selected files as a reusable `.zip` config pack with metadata (name, version, author, description, target resolution, GUI scale)
- Import external config packs from the imports folder
- Create and restore backups from within the game

### Commands
- `/packcore wizard` — Reopen the Welcome Wizard
- `/packcore modpack_config` — Open the config manager
- `/packcore update check` — Check for updates
- `/packcore update reset` — Reset update state
- All options from the wizard can also be changed with commands - just do `/packcore` and it will show autocomplete suggestions

---

## Mods

### Added
- **UI Lib** — New UI library, replaces OwO-lib
- **Make Up Ultra Fast Shaders** — New shader option bundled with the pack
- **Modern UI** — UI upgrades including better text rendering, optimisations, and more
- **Forge Config API Port** — Required by Modern UI

### Removed
- **OwO-lib** — No longer needed; PackCore now uses UI Lib
- **Model Gap Fix** — Fixed in vanilla, mod is redundant
- **Reese's Sodium Options** — Sodium's updated the options menu makes this unnecessary
- **Centered Crosshair** — Removed due to a bug
- **Gamma Utils** — Replaced by Skyblock Enhancements

### Updated
- **Skyblock Enhancements**: 0.6.4 → 0.8.5
- **Skyhanni**: 7.10.0 → 7.11.0

All mods have been updated from their 1.21.10 versions to 1.21.11.

### Resource Packs
- Temporarily removed Hypixel Plus (no 1.21.11 support yet)

---

## Config Presets 3.0

Getting the default configs right is one of the less glamorous parts of maintaining a modpack, but it's one of the most important. If overlays are misaligned or settings are off out of the box, most users will never fix them — they'll just have a worse experience. This update puts a lot of that right. Three new resolution presets bring proper support to more screen setups than ever, and fixes have been applied to all existing presets too.

### New Resolution Profiles
- Added **1080p GUI Scale 2x** config preset
- Added **1440p Ultrawide** config preset
- Added **4K Ultrawide** config preset

### Chat Patches
- Enabled message formatting
- Lowered max saved chat messages from 16,000 → 2,000 (fix lag)

### SkyHanni — Path Find Fix
- Path Find Feedback overlay location
- Dina Warp Overlay

### SkyHanni — 1440p Ultrawide, 1080p (2x) & 4K Ultrawide Fixes
- Yaw and pitch overlay
- XP overlay
- Reforge overlay
- Composter overlays
- Visitor's log book stats
- Pest leaderboard display
- Skymart copper price
- Jacob's Contest crop data
- Jacob's Contest time needed
- Pest hunter profit
- Coral fish helper
- Moonglade beacon solver
- Lasso display
- Dojo rank display
- Bestiary data overlay
- Hunting box value
- Attribute shard overlay
- Powder tracker
- Powder chest timer
- Anita medal profit
- Taming 60 helper
- Chocolate factory overlays
- Sack overlay
- Ender node tracker position
- Fossil Excavator

### SkyHanni — 1440p Fixes
- Powder tracker
- Powder chest timer

### Skyblocker — 1080p (2x) Fixes
- Changed Crystal Hollow map locations and increased scale to 100% from 91%

### Skyblocker — 1440p Ultrawide, 1080p (2x) & 4K Ultrawide Fixes
- Title container location fix

### Firmament
- Disabled Shiny Pigs Tracker

### Gamma Utils
- Removed

---

## 🛠 Troubleshooting & Tips
- The first launch after updating may take slightly longer than usual.
- If Minecraft appears frozen while loading, wait a moment before closing it.
- If Modrinth does not show the update, refresh the instance page.

## 💡 Need Help?
Join us on **[Fluxer](https://fluxer.gg/3jJy9cp6)** (recommended) or **[Discord](https://discord.gg/pdwxyjTta7)** for support.

Thanks for using Skyblock Enhanced!

---

![Skyblock Enhanced Modern Edition banner featuring floating island worlds with a portal structure on the left and a village settlement on the right against a cloudy sky background, with decorative golden corner frames](https://cdn.modrinth.com/data/cached_images/b23edce4018d857966c1ffe8e8192d29919ce21c.webp)

---

## Skyblock Enhanced — Update Notes

> **TL;DR:** New Welcome Wizard for first-launch setup, a full in-game config manager, three new resolution presets, several mods swapped out, and all mods updated to 1.21.11.

Thank you to everyone who uses the pack — we've now hit over half a million downloads on Modrinth, which is just amazing. This pack started with the goal of being an easy-to-install modpack that gave you everything you need in just a few clicks. As of version 3.0, I truly believe it does.

Skyblock Enhanced is now a general modpack that gives you everything you need for most types of gameplay on Hypixel Skyblock. If you need something extra, you can always add mods from the launcher and still receive updates for the rest of the pack. With the new Welcome Wizard, the personalised settings you can configure on first launch have changed significantly — it's now truly a modpack anyone can install and get exactly what they need out of.

If you'd like to support my work — hundreds of hours have gone into building PackCore and configuring settings across six different resolutions — you can help out by donating on Ko-fi, using code **KD1** at checkout on the Hytale store, or grabbing a server through my Bisect Hosting partnership.

> Note: Looking for Dungeon players who can help guide me on how to improve the pack in this area. I’ve never been a big dungeon player myself, so I could use some input here.

[☕ Support on Ko-fi](https://ko-fi.com/kdgaming1)
[🎮 Get 25% Off with Bisect Hosting](https://www.bisecthosting.com/SBE?r=SkyblockEnhancedModrinthPage)
CODE: **KD1** at checkout — https://hytale.com/

---

## New Modpack Features

> Previews of all the new menus can be found here: https://modrinth.com/modpack/skyblock-enhanced-modern-edition/gallery

### First-Launch Setup
- New Welcome Wizard for guided first-time setup
- Choose your default config preset on the very first page of the wizard
- Choose from three main menu styles: Modern, Modern Minimal, Minimal
- Performance profile selector now includes a performance shader option
- New wizard options for storage design, main menu style, and sword block toggle
- Updated resource pack picker during setup
- New and improved final review page showing per-setting apply status

### First-Launch Setup
- New Welcome Wizard for guided first-time setup
- Choose your default config preset on the very first page of the wizard
- Choose from three main menu styles: Modern, Modern Minimal, Minimal
- Performance profile selector now includes a performance shader option
- New wizard options for storage design, main menu style, and sword block toggle
- Updated resource pack picker during setup
- New and improved final review page showing per-setting apply status

### Config Pack System
- Improved automatic config pack detection and applying
- Tracks applied pack and version for safer updates — when a new config is available, only new files are applied (such as configs for newly added mods). Existing mod configs are left untouched to avoid overwriting any changes you've made.

### In-Game Config Manager
- New in-game config screen with tabs: Configuration, Export, Import, Backups
- Browse config pack contents before applying
- Apply individual files or an entire preset at once
- Export selected files as a reusable `.zip` config pack with metadata (name, version, author, description, target resolution, GUI scale)
- Import external config packs from the imports folder
- Create and restore backups from within the game

### Commands
- `/packcore wizard` — Reopen the Welcome Wizard
- `/packcore modpack_config` — Open the config manager
- `/packcore update check` — Check for updates
- `/packcore update reset` — Reset update state
- All options from the wizard can also be changed with commands - just do `/packcore` and it will show autocomplete suggestions

---

## Mods

### Added
- **UI Lib** — New UI library, replaces OwO-lib
- **Make Up Ultra Fast Shaders** — New shader option bundled with the pack
- **Modern UI** — UI upgrades including better text rendering, optimisations, and more
- **Forge Config API Port** — Required by Modern UI

### Removed
- **OwO-lib** — No longer needed; PackCore now uses UI Lib
- **Model Gap Fix** — Fixed in vanilla, mod is redundant
- **Reese's Sodium Options** — Sodium's updated the options menu makes this unnecessary
- **Centered Crosshair** — Removed due to a bug
- **Gamma Utils** — Replaced by Skyblock Enhancements

### Updated
- **Skyblock Enhancements**: 0.6.4 → 0.8.5
- **Skyhanni**: 7.10.0 → 7.11.0

All mods have been updated from their 1.21.10 versions to 1.21.11.

### Resource Packs
- Temporarily removed Hypixel Plus (no 1.21.11 support yet)

---

## Config Presets 3.0

Getting the default configs right is one of the less glamorous parts of maintaining a modpack, but it's one of the most important. If overlays are misaligned or settings are off out of the box, most users will never fix them — they'll just have a worse experience. This update puts a lot of that right. Three new resolution presets bring proper support to more screen setups than ever, and fixes have been applied to all existing presets too.

### New Resolution Profiles
- Added **1080p GUI Scale 2x** config preset
- Added **1440p Ultrawide** config preset
- Added **4K Ultrawide** config preset

### Chat Patches
- Enabled message formatting
- Lowered max saved chat messages from 16,000 → 2,000 (fix lag)

### SkyHanni — Path Find Fix
- Path Find Feedback overlay location
- Dina Warp Overlay

### SkyHanni — 1440p Ultrawide, 1080p (2x) & 4K Ultrawide Fixes
- Yaw and pitch overlay
- XP overlay
- Reforge overlay
- Composter overlays
- Visitor's log book stats
- Pest leaderboard display
- Skymart copper price
- Jacob's Contest crop data
- Jacob's Contest time needed
- Pest hunter profit
- Coral fish helper
- Moonglade beacon solver
- Lasso display
- Dojo rank display
- Bestiary data overlay
- Hunting box value
- Attribute shard overlay
- Powder tracker
- Powder chest timer
- Anita medal profit
- Taming 60 helper
- Chocolate factory overlays
- Sack overlay
- Ender node tracker position
- Fossil Excavator

### SkyHanni — 1440p Fixes
- Powder tracker
- Powder chest timer

### Skyblocker — 1080p (2x) Fixes
- Changed Crystal Hollow map locations and increased scale to 100% from 91%

### Skyblocker — 1440p Ultrawide, 1080p (2x) & 4K Ultrawide Fixes
- Title container location fix

### Firmament
- Disabled Shiny Pigs Tracker

### Gamma Utils
- Removed

---

## 🛠 Troubleshooting & Tips
- The first launch after updating may take slightly longer than usual.
- If Minecraft appears frozen while loading, wait a moment before closing it.
- If Modrinth does not show the update, refresh the instance page.

## 💡 Need Help?
Join us on **[Fluxer](https://fluxer.gg/3jJy9cp6)** (recommended) or **[Discord](https://discord.gg/pdwxyjTta7)** for support.

Thanks for using Skyblock Enhanced!
