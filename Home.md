# Blenderbase

[Download](https://github.com/PhysicalAddons/blenderbase-public/releases/latest) | [Changelog](https://github.com/PhysicalAddons/blenderbase-public/blob/main/CHANGELOG.md) | [Get Help](https://discord.com/invite/4pseCn9pys)

Blenderbase is a free desktop app that manages your Blender installations, their addons and your recent `.blend` files from one window. Install any stable, LTS, daily or patch build of Blender, switch between versions, enable or disable addons without opening Blender, launch the right version for the right file, and share your whole Blender setup with your other computers. It was first built as an internal tool for the [Physical Addons](https://www.physicaladdons.com) team and has proven useful for everyday Blender work as well.

![Blenderbase](images/ui.png)

Blenderbase runs on **Windows 10/11** (x64), **macOS** (Apple Silicon) and **Linux** (x64). It is built with the Tauri framework: a Rust backend and a small web front end, so the app is fast, lightweight and native on every platform. For work inside a Blender instance it drives Blender headlessly through Python and `bpy`; nothing has to be open.

The name comes from `Blender` + `database`: the app keeps a local SQLite database with the metadata it needs, and everything in it can be rebuilt from your disk.

## The window

- **Left column, Blender**: every installed Blender version, with the **Install Blender** band above the list. See [5. Installed Blender Tab](05.-Installed-Blender-Tab) and [7. Downloadable Blender Tab](07.-Downloadable-Blender-Tab).
- **Middle column**: the addons of the selected version, or one of the views that take its place: Install Blender, Settings, Sync, Stats, What to share and Restore setup. Each has **Back to Addons** at the top right, and a click on the dimmed Blender list returns as well. See [4. Add‐ons Tab](04.-Add‐ons-Tab), [3. Settings Tab](03.-Settings-Tab), [9. Sync](09.-Sync) and [11. Stats](11.-Stats).
- **Right column, Recent Files**: the `.blend` files recently opened in each Blender version, shown or hidden with the **Recent Files** block. See [8. Recent Files Panel](08.-Recent-Files-Panel).
- **Title bar**: Home, Sync (arrows), Stats (trophy), Settings (gear) and the Discord community.
- **Launcher bar** at the bottom: the status line on the left and the **Launch** button for the selected version on the right. See [6. Launcher Bar](06.-Launcher-Bar).

## Blenderbase can:

- Run on `Windows 10/11` (x64), `macOS` (Apple Silicon) and `Linux` (x64),
- Update itself: it checks GitHub Releases on launch and offers new versions,
- Register Blender versions you already have (`3.0` and newer) from any number of folders, including the Blender Foundation folder and app bundles on macOS,
- Download and install portable Blender versions from the Blender Foundation: `Stable` and `LTS` releases, `Daily` and `Patch` builds, with search; every archive is checked against its published SHA-256 before it is unpacked,
- Mark one version as the default, delete versions, and open a version's folder from the right-click menu,
- Launch any version, optionally with its console visible for Python output and script errors,
- List the addons and extensions of a version with their version, type and enabled state, enable or disable them outside Blender, install them from a `.zip` or a `.py`, link a development folder in place (symlink), delete them, and open their folder,
- List recently opened `.blend` files by Blender version and open any of them in any installed version that can read it,
- Share your Blender setup (Blender versions and, per series, preferences, theme, keymap and addons) across other computers over the local network, with a transfer code, through a sync folder or as a setup file; see [9. Sync](09.-Sync),
- Count the time you spend in each Blender version, what you do there, and turn the numbers into achievements, all on your own computer; see [11. Stats](11.-Stats),
- Keep its lists current on its own: installed versions are rescanned when the window comes to the front, and a version's addons are re-read after you launched it from Blenderbase,
- Recover from a damaged database: the file is set aside and a fresh one is created, and installed versions are found again by rescanning.

## Notice

Blenderbase is the property of Physical Software SIA (Physical Addons) and has no legal binding to the Blender Foundation, unless further specified. There is no formal agreement between Physical Addons and the Blender Foundation regarding the use of their online resources; all Blender Foundation resources are used in good faith and with care, so as not to strain, slow down or misuse them.

Downloadable Blender versions are read from:

- https://ftp.nluug.nl/pub/graphics/blender/release/ (Stable and LTS, the European mirror)
- https://builder.blender.org/download/daily/
- https://builder.blender.org/download/patch/

Only versions from `3.1` onwards are listed, to keep the load on Blender Foundation servers small. The list is read with a light touch: one small index request tells which series changed, only those are read again, and the result is kept on disk between runs.

Blenderbase is free and may be used in any project involving Blender, addon development or Blender project management, whether for hobby, educational or commercial reasons.
