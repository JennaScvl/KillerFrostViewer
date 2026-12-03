# Killer Frost

Killer Frost is a viewer for Second Life and OpenSim grids.

Underneath, it runs [Crystal Frost](https://github.com/JennaScvl/libCrystalFrost), a library built from the Firestorm viewer's own code. Logins, chat, inventory, RLVa and the rest work the way you already know. The world is drawn by a new renderer built on Unity's High Definition Render Pipeline.

> **Killer Frost is in testing.** Things will break. When they do, please tell us on [Discord](https://discord.gg/6arHmnaCxR).

**Water prims:** any prim can become real water, with no server changes, while people on other viewers still see an ordinary prim.

▶ **[Watch the water prim demonstration on YouTube](https://www.youtube.com/watch?v=D9tl_uAHatg)** (click the picture below to open the video):

[![Water prim demonstration: opens on YouTube](https://img.youtube.com/vi/D9tl_uAHatg/hqdefault.jpg)](https://www.youtube.com/watch?v=D9tl_uAHatg)

## Performance

Killer Frost is built to use your whole CPU. Viewers built on Linden Lab's code do their rendering and most of their world logic on a single main thread. Killer Frost splits that work up:

- The network, protocol and world simulation (Crystal Frost) run on their own thread, so a busy region never stalls drawing.
- Rendering never waits on the network or on loading: each frame draws with the newest data available and carries on.
- Animation, culling and other per-frame work run across all your cores through Unity's job system.
- Skinning, particles and culling run on the graphics card.

On the developer's own PC, Killer Frost runs at higher frame rates than Firestorm in the same scene, with ray tracing turned off (ray tracing looks great but costs frame rate). That's one machine, so your mileage may vary with your hardware and the scene.

This repository holds the viewer's release downloads. The viewer's source is not published here (see [Open source](#open-source) for the parts that are).

## Download

Get the latest build from the **[Releases page](https://github.com/JennaScvl/KillerFrostViewer/releases/latest)**. Each release has two downloads:

| File | Use it if |
|---|---|
| `KillerFrost-Setup-<version>.exe` | You want the usual installer: Start Menu shortcut, uninstaller, automatic Visual C++ runtime. **Recommended.** |
| `KillerFrost-<version>.zip` | You'd rather run it from a folder without installing. |

### Installer

1. Run `KillerFrost-Setup-<version>.exe`.
2. Choose **Install for me only** (no administrator rights needed) or **Install for all users** (installs to Program Files, asks for administrator rights).
3. Finish the setup and start Killer Frost from the Start Menu.

To update, run the newer installer. It replaces the old version in place and keeps your settings.

### Zip

1. Extract the zip anywhere you like.
2. If Killer Frost doesn't start, run `vc_redist.x64.exe` from the folder once. It installs Microsoft's Visual C++ runtime.
3. Run `KillerFrost.exe`.

### "Windows protected your PC"

The downloads aren't code-signed yet, so Windows SmartScreen may warn about an unknown publisher. Click **More info**, then **Run anyway**. If your antivirus blocks the viewer or slows it down, see [antivirus exclusions](https://moonbunny.foo/KillerFrost/help/?topic=antivirus_whitelisting).

## What you need

- Windows 10 or 11, 64-bit. There are no macOS or Linux builds yet.
- A graphics card that runs Direct3D 12.
- Ray tracing (optional, in Preferences > Graphics > Ray Tracing) needs a card with DirectX Raytracing support.

See the [system requirements](https://moonbunny.foo/KillerFrost/help/?topic=fs_system_requirements) for details.

## Getting started

- New to Second Life? [Make an account first](https://moonbunny.foo/KillerFrost/join-secondlife/).
- Using an OpenSim grid? [Add it on the login screen](https://moonbunny.foo/KillerFrost/grid-builder/).
- Something not working? [Start with troubleshooting](https://moonbunny.foo/KillerFrost/help/?topic=firestorm_troubleshooting).

## Reporting bugs

Bugs are reported on our [Discord](https://discord.gg/6arHmnaCxR). Please include:

- What you were doing, step by step, and how often it happens.
- What you expected, and what happened instead. A screenshot helps.
- The grid and region, if it happened in the world.
- The logs from that session.

The logs are here (paste the paths into File Explorer's address bar):

- The library's log: `%LOCALAPPDATA%\CrystalFrost\logs\libcrystalfrost.log`
- The renderer's log: `%USERPROFILE%\AppData\LocalLow\Moon Bunny Games\Killer Frost\Player.log`

Both are rewritten each time Killer Frost starts, so copy them before you start it again. Send them privately if you prefer: they can name the regions you visited and the people you met.

## Your settings

Your settings and cache are kept in `%APPDATA%\CrystalFrost`. Uninstalling Killer Frost leaves them in place, so a reinstall picks up where you left off. Delete that folder yourself if you want a clean start.

## Open source

Killer Frost uses **libCrystalFrost**, which is derived from the Firestorm viewer and licensed under the [GNU Lesser General Public License, version 2.1](https://github.com/JennaScvl/libCrystalFrost/blob/main/LICENSE).

- Source: <https://github.com/JennaScvl/libCrystalFrost>
- Each Killer Frost release links the libCrystalFrost commit it was built from. That commit is the source for the library files shipped in the download (`libcrystalfrost.dll`, `libcrystalfrost_core.dll` and their data).
- You may replace those library files with your own build of libCrystalFrost, as the LGPL allows.

The licences of the other components that ship with Killer Frost are listed in `THIRD-PARTY-NOTICES.txt` in the install folder.

## Credits

Killer Frost is made by Moon Bunny Games. It would not exist without the [Firestorm](https://www.firestormviewer.org/) team and Linden Lab's open-source viewer code that Crystal Frost is built from.

Killer Frost is a third-party viewer. It is not made, endorsed or supported by Linden Lab, The Phoenix Firestorm Project, or the OpenSimulator project. Second Life is a trademark of Linden Research, Inc.

- Website: <https://moonbunny.foo/KillerFrost/>
- Discord: <https://discord.gg/6arHmnaCxR>
