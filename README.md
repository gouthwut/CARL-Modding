<p align="center">
  <img src="media/carl-modding.png" width="100%" alt="CARL Modding · Project C.A.R.L.">
</p>

<p align="center">
  Install mods for <strong>Project C.A.R.L.</strong> from the catalog, choose which ones to enable and launch the game from one window.
</p>

<p align="center">
  <strong><a href="https://github.com/gouthwut/CARL-Modding/releases/latest/download/CarlModdingSetup.exe">Download CARL Modding 0.2.2 for Windows x64</a></strong>
</p>

<p align="center">
  <strong>English</strong> · <a href="README.ru.md">Русский</a>
  &nbsp; / &nbsp; <a href="https://github.com/gouthwut/CARL-Modding/issues/new">Report an issue</a>
</p>

[![CARL Modding 0.1.3 home screen with Air Cannon enabled](media/home-en.png)](media/home-en.png)

Run the installer and select the folder containing `CARL.exe`. The SDK and Air Cannon are optional. Sign in with GitHub in the manager to submit a mod or moderate the catalog. [Release notes and files](https://github.com/gouthwut/CARL-Modding/releases/tag/v0.2.2)

## Your first mod · Air Cannon

Choose **Mod catalog → Air Cannon → Install**, then **Play → Launch game**. Equip the Air Cannon, hold the left mouse button to charge it and release to fire. A longer charge pushes characters and objects farther away.

| In the mod catalog | Fully charged in game |
| :---: | :---: |
| [![Air Cannon in the manager](media/catalog-en.png)](media/catalog-en.png) | [![First-person view with the Air Cannon fully charged](media/air-cannon.png)](media/air-cannon.png) |

Already have a `.carlmod` or `.zip` package? Choose **My mods → Install from file**. Uncheck a mod to disable it. Changes take effect the next time you launch the game.

## Creating mods

Update the SDK independently of the manager using the [SDK release](https://github.com/gouthwut/CARL-Modding/releases/tag/sdk-v0.2.0).

Open **Mod SDK** and click **Install SDK**. Building mods requires .NET SDK 8 or later. If a compatible version is missing, the manager offers to install it through WinGet.

| Task | Manager action |
| --- | --- |
| Start a weapon mod from the WeaponMod template | **Create project** |
| Build and test a mod in the game | **Choose project and install** |
| Package a mod for other players | **Build .carlmod** |

## Troubleshooting

During testing of 0.1.2, the first launch failed with `0xC0000005`. Later launches succeeded both with and without Air Cannon. The cause of the initial crash is still unknown.

If the problem recurs, [open an issue](https://github.com/gouthwut/CARL-Modding/issues/new). Include your game and manager versions, active mods and steps to reproduce the crash. Find the log in **Settings and logs**. Remove personal information and paths containing your username before posting.
