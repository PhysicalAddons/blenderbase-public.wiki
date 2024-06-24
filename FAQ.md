## Where can I contact Developers for Support or Feature Requests?
- Join our [Discord](https://discord.com/invite/4pseCn9pys) and post your message in any of the `blenderbase` related channels, or visit our [Website](https://www.physicaladdons.com/psa/) and see the contacts list.

## Why Don't I See Any Blender Versions?
- There can be several reasons for this:
  - You haven't selected any Blender installation parent directories in the settings tab that could contain Blender versions, or the selected directories are restricted (READ-ONLY, NOT WRITEABLE, or non-existent).
  - The directories are correct but do not contain any installed Blender versions, i.e., directories with `blender-launcher.exe` and `blender.exe` executables.

If neither point applies, try refreshing the database and checking again.

## Why Does Database Refreshing/Registration Take So Long?
- The Blenderbase database is created by scraping the file system (for recently used .blend files) and scraping data from Blender executables (using Python code and BPY to scrape Blender version metadata and add-on metadata). When refreshing the database, both tasks are performed. Scraping Blender data is the slowest of the two, because it requires running the Blender versions in the background to register their data. The algorithm has an O(n) time complexity, where n is the number of locally installed Blender versions. You should refresh the database, if:
  - The data shown is incomplete or corrupted.
  - The data is incorrect based on the currently installed Blender versions.
  - You have used Blender outside of Blenderbase, meaning the database may not have the most up-to-date data.

## Why Can't I Delete Official Add-ons?
- We do not support or allow the deletion of official add-ons since they come prepackaged with Blender versions. This policy might change for portable Blender versions, but it isn't a highly requested feature.

## Why Do I Get a `User Access Control` Notification When Uninstalling an `.msi` Installed Blender Version? Is This Normal?
- Yes, it is normal! When uninstalling an `.msi` installed Blender version, we access the OS registry to retrieve the Blender version's installer wizard or installation setup window. You can cancel, repair, or remove the Blender version, and Blenderbase will reflect the changes.

## Why Did a .blend File Fail to Open or Crash When Launched from Blender Series `x.y` in Blender Version `z.m.n`?
- Blender versions and .blend files do not always work together, especially if the .blend file was created in a version far removed from the version in which you want to launch it. This can lead to incompatibility and crashing. Blenderbase does not check this itself and relies on Blender executables to discern compatibility.

## Why Did My Database Reset After Updating to a New Blenderbase Version?
- Currently, the database is reset whenever Blenderbase is updated because we can't predict when the database structure will change. The database is simple, so it seems okey to simply delete it when installing a new Blenderbase version. This might change as the database solution is refined.

## Why Didn't My Blender Download Finish?
- Several reasons could cause this:
  - A bug in the dependencies used to facilitate the download of Blender versions (please contact the development team immediately).
  - The endpoints from which the Blender version is being downloaded might have been deleted during your download, likely freezing the download process.
  - The Blender Foundation's online resources might be experiencing heavy traffic or could be down, leading to no download.
  - The Blender Foundation's online resources might have changed their layout, which could break the Blenderbase web scraping and downloadable Blender version retrieval code.

## Why Do I Have to Run Blenderbase as Admin to Create a Symbolic Link for an Add-on?
- Symbolic link creation is only allowed for admin users, because of OS restrictions. To create one, you need to run Blenderbase as an admin or create it yourself via PowerShell or CMD scripts. Blenderbase will recognize the add-on the same way as an installed one.

## Why Don't I See Any Community Add-ons in the Add-on Table?
- You likely do not have any community add-ons installed. Try installing them via the add-on table, and see if they appear.

## Why Does Add-on Installation Take a While to Finish?
- This is because the data for the affected Blender versions is already being refreshed. This can be improved and bypassed in the code but hasn't been implemented yet due to time constraints. Improved code would register the data for one of the affected Blender versions, then use its registered data to update the rest of the Blender versions.

## Why Is the Taskbar Icon Blank When Opening a New Blender Instance on Windows?
- This is common and most likely related to how the OS handles opening programs. It should not pose any issues for using Blender or indicate any issues with that specific Blender version.
