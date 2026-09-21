## Where can I get help or request a feature?
Join the [Discord](https://discord.com/invite/4pseCn9pys) and post in any `blenderbase` channel, or open an issue on the [repository](https://github.com/PhysicalAddons/blenderbase-public/issues).

## Why did a fresh install not find my Blender?
The first start looks in the usual folders: Program Files and Steam on Windows, Applications on macOS, `/opt`, snap and Flatpak on Linux. Blender kept anywhere else is added under **Settings › Locations** with **Add location**, and **Find installed Blender versions** there runs the sweep again. Versions older than `3.0` are not registered.

## Is there a refresh button?
Not any more. Installed versions are rescanned when the window comes to the front, and a version's addons are re-read after you launched it from Blenderbase. **Rescan installed versions** and **Re-read addons from Blender** are in the right-click menus of the two lists when you want it now.

## Does Blenderbase send anything anywhere?
Nothing, unless you ask for it. The only network requests are the Blender Foundation download pages, the downloads themselves, the update check on GitHub Releases, and, when you send a transfer code from the Sync view, the encrypted setup going to and from the relay. See [9. Sync](09.-Sync#what-leaves-your-computer).

## Why can I not delete core addons?
They ship inside Blender itself. Disable them instead.

## Why does deleting an installed Blender version ask for permission?
A version installed with Blender's own installer is handed to that installer to uninstall, and Windows asks through User Account Control. Portable builds are removed without a prompt.

## Does an update reset my data?
No. The database moves along with each version. Only a damaged database is set aside, and it is rebuilt from your folders.

## Why did a `.blend` file fail to open in the version I chose?
Blender decides whether it can read a file. A file saved in a newer version may not open in an older one; the series heading in Recent Files says which version wrote it.

## Why does Symlink Addon need administrator rights on Windows?
Windows allows symbolic links to administrators, or to everyone when Developer Mode is on. Blenderbase asks for the rights when it needs them.

## Can I keep Blender versions in more than one folder?
Yes. Add every folder under **Settings › Locations**; the starred one is where downloads go.

## Can two versions with the same number be installed?
Yes, for instance a daily build and the release of the same version. The tag and the build details tell them apart.

## Where does Blenderbase keep its data?
In the app's data folder: `%APPDATA%\com.physicaladdons.blenderbase` on Windows, `~/Library/Application Support/com.physicaladdons.blenderbase` on macOS, `~/.local/share/com.physicaladdons.blenderbase` on Linux. Blender's own preferences and addons stay in Blender's user folder.

## How do I move my setup to another computer?
Open Sync from the arrows button in the title bar. Over the local network with a PIN, with a transfer code, through a sync folder in a cloud drive, or as a setup file. See [9. Sync](09.-Sync).

## Why is the taskbar icon blank when Blender starts?
That is how Windows handles a program started by another one; Blender runs normally.
