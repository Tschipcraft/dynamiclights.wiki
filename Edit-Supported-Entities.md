This project supports editing light levels for any entity in the game.

Since Mojang decided to rename the registries for Minecraft 1.21, there are two locations for light levels:

| Minecraft 1.17x-1.20.6                                   | Minecraft 1.21+                                         |
| -------------------------------------------------------- | ------------------------------------------------------- |
| _/data/dynamiclights/tags/**entity_types**/light_level/_ | _/data/dynamiclights/tags/**entity_type**/light_level/_ |


## Data Pack version

1. To edit the light level of an entity, unzip the data pack and navigate to the directory.  
   Here you will find the files `3.json`, `6.json`, `9.json`, `12.json` and `15.json`, each corresponding to the desired light level.

2. Simply add the entity ID to the correct file. Make sure that the entity is only mentioned once in any of the files and that the file is [properly formatted according to the JSON specifications](https://jsonformatter.curiousconcept.com/?template=twospace).

3. Re-zip the data pack if needed.

[Take a look at the files here on GitHub](https://github.com/Tschipcraft/dynamiclights/tree/master/data/dynamiclights/tags/entity_type/light_level).

## Mod version

1. To edit the light level of an entity, unzip the mod using tools like [7-zip](https://github.com/ip7z/7zip) (or forks of it like [NanaZip](https://github.com/M2Team/NanaZip)) and navigate to the directory.  
   Here you will find the files `3.json`, `6.json`, `9.json`, `12.json` and `15.json`, each corresponding to the desired light level.

2. Simply add the entity ID to the correct file. Make sure that the entity is only mentioned once in any of the files and that the file is [properly formatted according to the JSON specifications](https://jsonformatter.curiousconcept.com/?template=twospace).

3. Re-zip the mod and change the file extension back to <kbd>.jar</kbd>.

[Take a look at the files here on GitHub](https://github.com/Tschipcraft/dynamiclights/tree/master/data/dynamiclights/tags/entity_type/light_level).

> [!Tip]
> If you want to add a failsafe (e.g. when adding modded or version dependent entities), wrap the entries inside a `{"id": "<id>", "required": false}` block.

As an alternative to installing third-party tools for unpacking the mod version, you can also [[build the project from source|Building-from-Source]].

***

If you have any questions, need help or want to suggest changes, feel free to [open an issue here on GitHub](https://github.com/Tschipcraft/dynamiclights/issues).
