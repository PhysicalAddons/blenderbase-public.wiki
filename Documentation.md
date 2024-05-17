This documentation is up to date to Blenderbase v1.0.21.

## Settings

### Blender installation directories

Blender installation parent directories are used to store installed Blender versions, which will then be registered to the Blenderbase local database documents, which includes the Blender version metadata, their official and community addons.

![image](https://github.com/PhysicalAddons/blenderbase-public-repo/assets/60788469/91d10c76-e5a7-4863-ab76-5579ce932930)

Blender installation directories are directories, that contain Blender version source file directories (i.e. if the directory to a Blender exe is `.../ParentDir/Blender 4.0/blender-launcher.exe`, then the path thats needs to be specified is `.../ParentDir`).

By default, the `Default Blender installation directory` leads to a `Blender Foundation` directory (on `Windows`) if such a path exists. The `Custom Blender installation directory` is left empty, but the `Downloaded Blender installation directory` leads to a auto-generated directory (on Windows it is located in the main drive), where the archive files for downloaded Blender versions will be downloaded to, unzipped and registered in.

All of the paths can be changed, but they cannot lead to a directory that:
- Does not exist or cannot be located in the file system,
- Is set to read-only, meaning the data registration will break and throw an OS error,
- Is not writable, meaning Blender versions cannot be installed or deleted via Blenderbase,
- Matches at least one of the other specified paths,
- Or, for an unspecified reason, cannot be validated and therefore cannot be accepted.

### Save

All of this is validated and it will be forbidden to save `invalid paths` to the database. If a path becomes invalid after it has been saved, it will be ignored during registration processes and Blender download will be forbidden to start, in the case that the `Downloaded Blender installation directory` is an invalid one. 

### Restore Default

To make any changes to the settings database, you will have to sort out the affected path, either by restoring the default paths or by choosing a different path.

![image](https://github.com/PhysicalAddons/blenderbase-public-repo/assets/60788469/4439296c-27be-49c7-8290-ed726fe40956)


## Launcher Bar

### Active Blender version selector

### Launch Active Blender version

![image](https://github.com/PhysicalAddons/blenderbase-public-repo/assets/60788469/57ec6037-7b0a-4c1c-a5b5-1632a7b72e73)

The installed Blender version selector can be used to change the active Blender version, which is saved to the local database between instances.

## Addon table

### Refresh database

### 




