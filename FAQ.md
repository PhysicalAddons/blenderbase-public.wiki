## "Where do i best contact the developers for support or feature request?"
- Please join our [Discord](https://discord.com/invite/4pseCn9pys) and post your message in any of the `blenderbase` related channels, or go to our [Website](https://www.physicaladdons.com/psa/) and see the contacts list.

## "Why don't i see any Blender versions?"
- There can be many reasons for this, but the main one might be that:
  a. You havent selected any Blender installation parent directories in the settings tab, which could have Blender versions installed in them OR the selected Blender versions are covered by restrictive permissions (such as READ-ONLY, NOT WRITEABLE or simply do not existt).
  b. These directories are correct and valid by the Blenderbase standards, but do not contain any installed Blender version, that being, a Blender versions source file directory, that contains the `blender-launcher.exe` and `blender.exe` executables.
  
  If either of the two points arennt applicable, you can try refreshing the database and seeing, 


## "Why does the database refreshing/registration take so long?"
- Blenderbase database is created by scraping for the file system (for recently used .blend files) and scraping the data held by a Blender executable (using Python code and the BPY to scrape the Blender versions metadata or the metadata of its addons). When refreshing the database, both tasks are performed, with the scraping of Blender data being the slowest, due it requiring running the specific Blender version in the background. This combined with the algorithm used since v1.0.27 takes O(n) time complexity, where n is the amount of locally installed Blender versions located in the Blender installation parent directories selected in the Settings tab. You should ideally only refresh the database if the data you were shown was:
  a. incomplete or corrupted
  b. not correct based on the versions you have currently installed
  c. have launched and used Blender outside of Blenderbase, meaning that the database currently does't have the most up to date data regarding the Blender versions.

  The functionalities in Blenderbase depend of this data registration, since its the only way to access complete data about the Blender versions, their addons and their `enable` value, that signifies, if an addon is enabled or not.

## "Why can't i delete any official addons?"
- We do not support or allow the deletion of official addons, since they come prepackaged with the specific Blender verision. This could change in regard to portable Blender versions, but isn't a highly requested feature.

## "When uninstalling an .msi installed Blender version, im prompted with this User Access Control notification? Is this normal?"
- Yes! When uninstalling an .msi installed Blender version, we access the OS registry to retrieve the Blender versions installer wizard or installation setup window, that should look like this:.
  You can either cancel, repair or remove the Blender versions, and that action will be executed and the Blenderbase data will relfect the changes.

## "Why when i launched .blend file from Blender series `x.y` in Blender version `z.m.n` it failed to open or crashed?"
- Blender versions and .blend files do not always work together, if a .blend file was created in a versions that is far removed from the version, in which you want to launch the .blend file, which can lead to incompatibility and the Blender instance crashing. Blnderbase does not check this itself, and relies on Blender executable decerning this for themselves.

## "Why, when i update Blenderbase versions, my database gets reset?"
- Currently the database will be reset whenever Blenderbase is updated, since we can't predict when the database will be changed and its structure modified. Since the database is rather simple, it was decided to simply delete it when choosing to install a new version for Blenderbase. This might change, when the database solution get more refined.

## "Why didn't my Blender download finish?"
- There can be many reasons for this:
  a. There might be a bug in the used dependencies that facilitate the download of Blender versions (please contact the development team immediately)
  b. The endpoints from which the Blender version is being downloaded from mightve gotten deleted during your download, which will most likely freeze the download in place.
  c. The Blender Foundation online download resources might be experiences heavy traffic or could be down, leading to no download.

## "Why do i have to run Blenderbase `as admin` to create a sementic link?"
- This is beccause sementic link creation is only allowed for admin users. To create one, you will have to run Blenderbase as an admin, or choose to create it yourself via PowerShell or CMD scripts - this will be also recognized by Blenderbase.

## "Why don't i see any Community addons in the addon table?"
- You most likely do not have any community addons installed. Try installing them via the addon table, and see if they appear.

## "Why does addon installation take a while to finish?"
- This is because the data for the effected Blender versions is already being refreshed. This can be improved and bypassed in the code, it just hasn't been implemented yet due to time constraints. The improved code would only register the data for 1 of the effected Blender versions, and then use its registered data to update the rest of the Blender versions data. 

## "Why, when opening a Blender instance on Windows, the taskbar icon is blank?"
- This is common and most likely related to how the OS handles opening programs. This should not pose any issues to using Blender nor indicates any issues with that specific Blender version.