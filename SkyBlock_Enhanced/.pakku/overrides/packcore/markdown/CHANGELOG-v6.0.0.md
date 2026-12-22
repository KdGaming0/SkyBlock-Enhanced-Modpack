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
