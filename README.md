# Project Viewpoint on Apple Silicon Macs (Project Zomboid 42.22)

> 🇫🇷 Vous préférez une version Française ? [README.fr.md](README.fr.md)

A step-by-step guide to running **Project Viewpoint** (first-person mode) for **Project Zomboid Build 42.22** on an **Apple Silicon Mac** (M1 or newer).

> This guide only explains how to combine existing Steam Workshop mods. It does not include or redistribute any mod files. All credit goes to the mod authors listed in [Credits](#credits).

---

## Why Viewpoint crashes on a Mac

Viewpoint draws with modern OpenGL (4.3 to 4.5, including compute shaders and shader storage buffers). macOS stops at **OpenGL 4.1**, so with Viewpoint alone the game crashes when a save loads. The log shows:

```
[Viewpoint] settings window off after an error: java.lang.IllegalStateException: Failed to compile shader:
ERROR: 0:1: '' :  version '130' is not supported
```

**Viewpoint on Metal** solves this by running Viewpoint's renderer on Apple's **Metal** API instead of OpenGL. Viewpoint 0.1.7 broke it, and an unofficial **compatibility patch** makes it work again.

### Known-good setup

| Component | Version |
|---|---|
| Mac | Apple Silicon (tested on M3, macOS 26.5.1) |
| Project Zomboid | 42.22.2 |
| Project Viewpoint | 0.1.7 |
| Viewpoint on Metal | 0.1.3 |
| Viewpoint 0.1.7 compatibility patch | latest (1.0.1 at time of writing) |
| ZombieBuddy | 2.3.4 |

Intel Macs are not supported.

---

## 1. Remove older Mac fixes (important)

If you tried other Mac fixes before, **unsubscribe from them**. They also patch Viewpoint and will conflict with Viewpoint on Metal, which shows up as flickering, black screens or crashes:

- **VPMac - Project Viewpoint for Mac** (Workshop `3827015893`)
- **Project Viewpoint - Patch for Mac** by xiveboy (Workshop `3812168749`)

If you never ran the Patch for Mac installer, unsubscribing is enough. If you did run it, use its restore option first.

Unsubscribing from VPMac is not enough on its own, because ZombieBuddy may still preload it at every launch. See [Clean up a leftover VPMac preload](#clean-up-a-leftover-vpmac-preload).

---

## 2. Subscribe to the mods

Subscribe to all four on the Steam Workshop:

| Mod | Workshop ID | Link |
|---|---|---|
| ZombieBuddy | `3619862853` | [Workshop page](https://steamcommunity.com/sharedfiles/filedetails/?id=3619862853) |
| Project Viewpoint | `3809306528` | [Workshop page](https://steamcommunity.com/sharedfiles/filedetails/?id=3809306528) |
| Viewpoint on Metal (macOS, Apple Silicon) | `3823866661` | [Workshop page](https://steamcommunity.com/sharedfiles/filedetails/?id=3823866661) |
| Viewpoint on Metal - Viewpoint 0.1.7 compatibility patch | `3843535120` | [Workshop page](https://steamcommunity.com/sharedfiles/filedetails/?id=3843535120) |

Wait until Steam has finished downloading them.

---

## 3. Install ZombieBuddy by hand (one-time macOS setup)

ZombieBuddy has to run as a Java agent, which takes two manual steps on macOS.

### 3.1 Copy `ZombieBuddy.jar` into the game folder

Run this in Terminal:

```bash
cp "$HOME/Library/Application Support/Steam/steamapps/workshop/content/108600/3619862853/mods/ZombieBuddy/libs/ZombieBuddy.jar" "$HOME/Library/Application Support/Steam/steamapps/common/ProjectZomboid/Project Zomboid.app/Contents/Java/"
```

### 3.2 Add the launch options

In Steam, right-click **Project Zomboid** > **Properties** > **General** > **Launch Options**, and enter:

```
-javaagent:ZombieBuddy.jar -Dvpshim.overlay=sync --
```

- `-javaagent:ZombieBuddy.jar` loads ZombieBuddy.
- `-Dvpshim.overlay=sync` prevents a common **black screen** in first person (see [Troubleshooting](#troubleshooting)).
- The trailing `--` is required.

> A Steam update or **Verify integrity of game files** can delete `ZombieBuddy.jar`. If the mods stop loading, repeat step 3.1.

---

## 4. Enable the mods and set the load order

1. Start Project Zomboid.
2. Create a **new game**, or open the mod list of your save, and enable these four mods:
   - ZombieBuddy
   - Project Viewpoint
   - Viewpoint on Metal
   - Viewpoint on Metal - Viewpoint 0.1.7 compatibility patch
3. Go to **Mods** > **Load order** and press **Auto sort**. The **compatibility patch must load above Viewpoint on Metal**. If the order is wrong, a warning appears on the main menu and Viewpoint on Metal runs unpatched.

---

## 5. Approve the Java code in ZombieBuddy

The first time, and after each mod update, ZombieBuddy asks you to approve each mod's Java code. Tick **Allow** for Viewpoint, Viewpoint on Metal and the patch, then **Save decisions**. This is expected.

---

## 6. Play

1. Load your game. **Try a new save first.**
2. On first launch, Viewpoint opens its setup window. Go through it.
3. Press **O** to switch to first person.
4. To open Viewpoint's settings window, press **Delete** (**fn + Delete** on a MacBook keyboard).

The setup window only appears once. To change settings later, use the Delete key.

### Recommended settings

- **Motion blur**: off
- **MetalFX upscaling**: on (in the **Metal** tab). It can be switched while playing.

---

## 7. Check that everything loaded

After a launch, open `~/Zomboid/console.txt` and look for:

```
[VPMetalPatch] applied: 66 patched classes ahead of Viewpoint on Metal 0.1.3
```

You can search it from Terminal:

```bash
grep -E "VPMetalPatch|vpshim|VPMac|PZMac41Bridge" ~/Zomboid/console.txt
```

- `[VPMetalPatch] applied` → the patch is active. ✅
- `vpshim.overlay=sync` → your launch option is active. ✅
- Any line with `VPMac` or `PZMac41Bridge` → an old Mac fix is still loading. ❌ See [Clean up a leftover VPMac preload](#clean-up-a-leftover-vpmac-preload).

You can ignore `[ZB] [!] class viewpoint.Main: error invoking main(): java.lang.reflect.InvocationTargetException`. It appears on every launch and other players report it too.

---

## 8. Optional: Viewpoint add-ons (example setup)

These are the Viewpoint add-ons I run on top of the four required mods, with this exact setup (M3, PZ 42.22.2, Viewpoint on Metal + patch). None of them is required. Add them one at a time, so that if one misbehaves on Metal you know which.

| Mod | Workshop ID | What it does |
|---|---|---|
| [6301 3D models for Viewpoint](https://steamcommunity.com/sharedfiles/filedetails/?id=3810302175) | `3810302175` | Voxel Studio 3D models for the first-person view. Required by *3D Fences and Gates*. |
| [3D Curtains & Blinds for Viewpoint](https://steamcommunity.com/sharedfiles/filedetails/?id=3818873810) | `3818873810` | Curtains, blinds, bedsheets, tent flaps and awnings as real 3D pieces. |
| [3D Windows for Viewpoint](https://steamcommunity.com/sharedfiles/filedetails/?id=3820833348) | `3820833348` | The base game's windows as real 3D windows. |
| [Project Viewpoint: TREE in 3D](https://steamcommunity.com/sharedfiles/filedetails/?id=3813172420) | `3813172420` | 3D trees near the player: 11 species, seasons, wind, snow, falling leaves. |
| [Viewpoint 3D Fences and Gates - Beta](https://steamcommunity.com/sharedfiles/filedetails/?id=3813723091) | `3813723091` | 3D fences, gates and railings. F8 switches between the original and new models. |
| [[Viewpoint] Low Poly Bushes & Plants](https://steamcommunity.com/sharedfiles/filedetails/?id=3834579552) | `3834579552` | Community low-poly models for bushes and plants. |
| [Viewpoint - Roofs (WIP)](https://steamcommunity.com/sharedfiles/filedetails/?id=3817294484) | `3817294484` | An alternative set of 3D roofs (work in progress). |
| [OldPoint](https://steamcommunity.com/sharedfiles/filedetails/?id=3815999052) | `3815999052` | Viewpoint add-on, listed as compatible with PZ 42.22 and Viewpoint 0.1.7. |
| [Viewpoint: Living Props](https://steamcommunity.com/sharedfiles/filedetails/?id=3840916373) | `3840916373` | Objects whose sprite changes with their state (road cones, etc.) now change in 3D too. |
| [Viewpoint Compass](https://steamcommunity.com/sharedfiles/filedetails/?id=3815014026) | `3815014026` | A customizable compass aligned with the camera. |

My save also runs two mods that have nothing to do with Viewpoint: [Survivor Briefing](https://steamcommunity.com/sharedfiles/filedetails/?id=3808944882) (`3808944882`) and [Proper Ragdolls](https://steamcommunity.com/sharedfiles/filedetails/?id=3821280085) (`3821280085`).

---

## Troubleshooting

### Everything Viewpoint draws is black

The HUD and isometric view look fine, but first person, third person and Viewpoint's windows are solid black.

→ Make sure `-Dvpshim.overlay=sync` is in your launch options (step 3.2). With it, the log reports `overlay mode 1` instead of `overlay mode 2`.

### Zombies flicker, stretch or cover the screen / the far view flickers

1. **Make sure no old Mac fix is loading** (section 7). Running VPMac and Viewpoint on Metal together causes rendering glitches.
2. In Viewpoint's settings (**Delete**) > **Advanced** > **World**, turn off:
   - **Far zombies drawn from baked clips, their skeletons not evaluated**
   - **Near zombies posed on the graphics card**

   You can also make this change with the game closed, in `~/Zomboid/viewpoint-live.properties`:
   ```
   lod.bakedPoses=false
   lod.livePoses=false
   ```

### Clean up a leftover VPMac preload

ZombieBuddy remembers mods it has to load early in `~/.zombie_buddy/config.json`. If VPMac is still listed there, it starts at every launch even when it isn't in your mod list.

1. Quit the game.
2. Back up the file:
   ```bash
   cp ~/.zombie_buddy/config.json ~/.zombie_buddy/config.json.bak
   ```
3. Open `~/.zombie_buddy/config.json` in a text editor and remove the `"VPMac": { ... }` entry from `preload_mods`, so it becomes:
   ```json
   "preload_mods": {},
   ```
   Keep any other entries you added on purpose.
4. Unsubscribe from VPMac and Patch for Mac (section 1).

### The game still crashes with `version '130' is not supported`

Viewpoint is loading without Viewpoint on Metal. Check that:
- `ZombieBuddy.jar` is in the game folder (step 3.1) and the launch options are set (step 3.2);
- all four mods are enabled in **your save's** mod list, not only on the main menu;
- you approved the mods in ZombieBuddy (step 5).

### The patch stopped working after an update

The compatibility patch only activates with **Viewpoint on Metal 0.1.3**. If Viewpoint on Metal updates, the patch switches itself off (look for `[VPMetalPatch]` in `console.txt`) until a matching update is released. If Viewpoint on Metal ships official 0.1.7 support, use that instead of the patch.

---

## Known limitations

- **Grass, GPU particles, glass drops and contact shadows stay off.** They need GPU compute, which Viewpoint on Metal does not support.
- Performance depends on the chip. Players report about 55 FPS on an M5, about 60 FPS on an M1 Pro, and "okay" on an M3 Pro.
- These are **unofficial** mods that run Java code. Use them at your own risk, and keep backups of your saves.
- **Viewpoint - Visible Loot** is a resource pack that starts switched off. Enable it in **Delete** > **Graphics** > **Resource Packs**.

---

## Uninstall

1. Disable or unsubscribe from Viewpoint on Metal and the compatibility patch.
2. To remove ZombieBuddy completely, delete `ZombieBuddy.jar` from `Project Zomboid.app/Contents/Java/` and clear the launch options.

---

## Credits

- **Project Viewpoint**: by its author ([Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3809306528))
- **Viewpoint on Metal**: by Chipi Barijho ([Workshop](https://steamcommunity.com/workshop/filedetails/?id=3823866661))
- **Viewpoint 0.1.7 compatibility patch**: by Hanuman ([Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3843535120))
- **ZombieBuddy**: by its author ([Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3619862853))
- The `-Dvpshim.overlay=sync` black-screen fix and the zombie flicker settings come from player comments on the patch's Workshop page.

This guide is not affiliated with any of these authors or with The Indie Stone. Report bugs in the mods on their own Workshop pages.
