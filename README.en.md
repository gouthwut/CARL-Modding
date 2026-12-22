<p align="center">
  <img src="media/carl-modding.png" width="100%" alt="CARL Modding for Project C.A.R.L.">
</p>

<p align="center">
  <strong>English</strong> &nbsp;·&nbsp; <a href="README.ru.md">Русский</a>
</p>

<p align="center">
  Install mods for <strong>Project C.A.R.L.</strong>, switch between profiles and build your own mods in C#.
</p>

<p align="center">
  <a href="https://github.com/gouthwut/CARL-Modding/releases/latest/download/CarlModdingSetup.exe"><img src="media/buttons/launcher-en.svg" alt="Download CARL Modding 0.4.0 for Windows x64"></a>
  &nbsp;
  <a href="https://github.com/gouthwut/CARL-Modding/releases/download/sdk-v0.7.0/sdk.zip"><img src="media/buttons/sdk-en.svg" alt="Download SDK 0.7.0 as a ZIP archive"></a>
</p>

<p align="center">
  <a href="https://github.com/gouthwut/CARL-Modding/releases/tag/v0.4.0"><img src="media/buttons/launcher.svg" alt="Launcher 0.4.0 release notes"></a>
  <a href="https://github.com/gouthwut/CARL-Modding/releases/tag/sdk-v0.7.0"><img src="media/buttons/sdk.svg" alt="SDK 0.7.0 release notes"></a>
  <img src="media/buttons/windows.svg" alt="Windows x64">
  <img src="media/buttons/api.svg" alt="Target game API 0.10.148">
</p>

<p align="center">
  <a href="#quick-start">Quick start</a> &nbsp; / &nbsp;
  <a href="#profiles-and-updates">Profiles and updates</a> &nbsp; / &nbsp;
  <a href="#mod-development">Mod development</a> &nbsp; / &nbsp;
  <a href="#troubleshooting">Troubleshooting</a>
</p>

**New in [0.4.0](https://github.com/gouthwut/CARL-Modding/releases/tag/v0.4.0)** · A redesigned launcher, built-in Mods menu, Workshop collections, versioned modpacks and profile recovery.

## Quick start

Start with Project C.A.R.L. installed on Windows x64. **You only need the launcher to play with mods.** The SDK is for mod development.

1. Close the game and run [CarlModdingSetup.exe](https://github.com/gouthwut/CARL-Modding/releases/latest/download/CarlModdingSetup.exe).
2. Select the game folder containing `CARL.exe`. Choose a separate folder **outside the game folder** for CARL Modding and click **Install**.
3. In the launcher, open **Mod catalog → Air Cannon → Install**. If you selected Air Cannon during setup, check that it is enabled in **My mods**.
4. Choose **Play → Launch game**. Equip the Air Cannon, hold the left mouse button to charge it and release to push characters and objects away.

| Find a mod in the catalog | Check active mods before launch |
| :---: | :---: |
| [![Catalog cards for Air Cannon, Flux Spool and Sledgehammer](media/ui/en-catalog.png)](media/ui/en-catalog.png) | [![Play screen with the game version and available weapon slots](media/ui/en-play.png)](media/ui/en-play.png) |

*Screenshots show an example library. The live catalog may differ.*

In **Mod catalog**, switch between cards and a list with a details pane. In **Workshop**, find collections and author pages or save your own collection as a profile.

**Already have a package?** Drag one or more `.carlmod` or `.zip` files into **My mods**, or choose **Install from file**. Use **Configure** to adjust settings. Use the switch beside a mod to disable it for the next launch. Only install mods you trust. Their DLLs run inside the game.

## Mods in game

Choose **Mods** in the game menu or press **F10**. The tab shows which plugins loaded. **Configure** opens the settings a mod exposes. **Enable** and **Disable** apply on the next world for supporting mods, or the next launch through CARL Modding for other mods. The menu ships with the launcher.

## Profiles and updates

Keep a working setup while you try a new mod. In **Profiles**, click **Mark as working**, then **Duplicate** and **Activate** the copy. Switch back to restore the original selection, settings and versions from local history or the catalog. See previous setups in **My mods → History**. Use **Import** and **Export** to share a `.carlpack` file. Leave out `.cfg` files to share just the mod list.

| Save a working setup | Manage updates separately |
| :---: | :---: |
| [![Profiles with duplicate, activate, import and export controls](media/ui/en-profiles.png)](media/ui/en-profiles.png) | [![Stable channel with separate launcher, SDK and mod controls](media/ui/en-updates.png)](media/ui/en-updates.png) |

| Component | How to update |
| --- | --- |
| [Launcher 0.4.0](https://github.com/gouthwut/CARL-Modding/releases/tag/v0.4.0) | In **Updates**, select **Stable** and click **Check**. If an update is available, choose **Download launcher**, then **Restart**. For background downloads, enable startup checks and **Auto-download launcher**. The launcher verifies the size, SHA-256 and version before applying the update. |
| [SDK 0.7.0](https://github.com/gouthwut/CARL-Modding/releases/tag/sdk-v0.7.0) | Use **Update SDK** or enable **Auto-update SDK**. **Keep previous SDK** makes rollback available. Restoring it turns off automatic SDK updates. |
| Mods | In **My mods → More**, pin a version, enable automatic updates or restore a previous version when one is available. Updates preserve settings and the enabled state. |

## Mod development

1. Enable **Diagnostics → Developer mode**. Choose **Mod SDK → Install SDK** and install **.NET SDK 8 or later**.
2. Check **Diagnostics → Interop / Game API**. If it is missing, launch the game once through CARL Modding and exit. BepInEx generates the local assemblies. The SDK targets Project C.A.R.L. **0.10.148**.
3. In **Projects**, choose **New project** and pick a template, or **Open** an existing project. Edit `Plugin.cs` in VS Code, Visual Studio or Rider. Set a unique ID and a three-part version in `mod.json`.
4. **Build** and **Validate**, then **Install** to try the mod locally. **Pack** creates a `.carlmod` in `dist/`. To submit it for review, open **Publish a mod** and sign in with GitHub.

| Projects | Diagnostics |
| :---: | :---: |
| [![Project commands for building, validation, packaging and AI context](media/ui/en-projects.png)](media/ui/en-projects.png) | [![Developer mode and checks for Interop, the SDK and dependencies](media/ui/en-health.png)](media/ui/en-health.png) |

### SDK templates

| Template | Starting point |
| --- | --- |
| `ranged` | A firearm with adjustable magazine size and recoil |
| `melee` | A club with a custom hit profile |
| `tool` | A push tool with adjustable force and effects |
| `prop` | A crate you can spawn with `F7` |
| `gameplay` | A physics action that lifts props with `F8` |
| `ui` | A HUD overlay showing elapsed time |
| `npc` | An example of placing an NPC |
| `empty` | A minimal BepInEx plugin that logs when loaded |

<details>
<summary><strong>PowerShell walkthrough · Build a tool and inspect the package</strong></summary>

Add the installed `sdk` folder containing `carlmod.exe` to your `PATH`. Open PowerShell in a writable workspace. The `--dir .` option creates the project here.

```powershell
carlmod init Magnet --template tool --dir .
Set-Location Magnet
carlmod build
carlmod validate
carlmod api RagdollBody
carlmod context
carlmod pack
carlmod inspect dist/local.magnet.carlmod
```

Validating source code runs a build. Use trusted projects. To check a packaged mod without running its DLL, use `carlmod validate dist/local.magnet.carlmod`.

</details>

### Blender and GLB

Install `sdk/blender/carl_export.py` in **Blender 4.5**. In the **CARL** sidebar, place `Grip_R`, `Grip_L` and `Muzzle` at the 3D cursor. Model in metres, with +Y forward and Z up. Export to `assets/model.glb` and call `SetModel("assets/model.glb")`. The build generates the `.carlmesh` file.

GLB supports solid base colors, metallic and roughness values, and animation of rigid parts. Texture maps, skeletal animation and morph targets are unsupported. See `sdk/docs/MODEL_IMPORT.md` for the export settings.

### API and AI assistants

**Projects → Browse API** searches signatures in your local game assemblies. Try `carlmod api RagdollBody` to find a type by name. See `sdk/docs/API_REFERENCE.md` for weapon and tool registration, physics, NPCs, hand placement, HUD, input, sound and effects.

Use ConstructionKit for custom parts in Construction Tool. RegisterParts lets one mod offer several parts. See sdk/docs/CONSTRUCTION.md for an example and API options.

**AI context** (`carlmod context`) writes `PROJECT_CONTEXT.md`, `SDK_REFERENCE.md`, `AGENTS.md`, `CLAUDE.md` and `GAME_API_INDEX.json` locally for your coding assistant. Run it again after a game update to see added and removed signatures in `API_DIFF.txt`. Keep game assemblies and the generated API index out of public packages.

## Troubleshooting

**“Wait for the current operation or close the game” even after exiting?** [Launcher 0.3.2](https://github.com/gouthwut/CARL-Modding/releases/tag/v0.3.2) ignores exited processes and copies of `CARL.exe` in other folders. A real block shows the running game's PID or the pending operation. If 0.3.0 blocks its own update, close the launcher and run the [installer](https://github.com/gouthwut/CARL-Modding/releases/latest/download/CarlModdingSetup.exe) with your existing CARL Modding folder.

- **Crash after a mod change.** Open the arrow next to **Launch game** and choose **Without mods**, **Last working profile** or **Verbose logging** for one launch. Leave the launcher open until the game exits so it can restore your setup.
- **Missing files or a mod conflict.** Run **Diagnostics → Check** to review components and weapon slots. **Check dependencies** can install missing mods from the catalog. **Restore files** replaces missing runtime files.
- **Still stuck?** [Open an issue](https://github.com/gouthwut/CARL-Modding/issues/new) with steps to reproduce and the report from **Diagnostics → Export summary**. It omits paths and log lines. If you add excerpts from **Settings and logs**, remove personal details first.
