## What is this?

In Epic Loot v0.9.3 we've added a new system to allow users to patch individual parts of the config files. This eliminates the need to overwrite files entirely for your particular mod as well as creates an easily distributable way to add things to Epic Loot without having to re-do them every time the base config files change.

Our hope is that mod and modpack authors can use this system to simply and easily create amazing custom content and configurations for Epic Loot without as much hassle.

## Add Patch Files

All Epic Loot config patches live in "patch files", which are json files. All these files must be placed in a folder called "patches" that is in the same folder as the EpicLoot.dll file.

![image](https://user-images.githubusercontent.com/3331569/209408399-af18f0ba-d58d-4862-9f71-315461209b28.png)

### Patch Folders

Within the "patches" folder, there can be any number of sub-folders and it is recommended that your patch files are put in folders with distinct and unique names related to the author or modpack that created them. For example, if Epic Loot were to release a set of optional patches that changed the loottables just for Meadows creatures, we might install those patch files in folder structure something like: `<Epic Loot Directory>\patches\randyknapp\meadowsoverhaul`. That way, if we release a similar set of patches for a different biome, we could install the new patches in a folder of a different name, but within the `randyknapp` folder.

## Setup Patch File

## Setup Patches