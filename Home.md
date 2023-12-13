<h2 align="center">Welcome to the Dynamic Lights wiki!</h2>

### Wiki Pages
- [[Supported Items|Supported-Items]]
- [[Supported Entities|Supported-Entities]]
- [[Planned Features|Planned-Features]]

### Menu
![Menu](https://raw.githubusercontent.com/Tschipcraft/dynamiclights/master/wiki/menu.svg)
<br>
This menu can be accessed with the command `/trigger tschipcraft.menu` or `/function #tschipcraft:menu`.

### Available Settings
![Settings](https://raw.githubusercontent.com/Tschipcraft/dynamiclights/master/wiki/settings.svg)
<br>
This menu can be accessed with the command `/function dynamiclights:settings` or via the menu mentioned above.

* **Water Sensitivity Check:** If enabled, some items will turn off while others turn on inside water.
  * **Sound Cues:** If enabled, plays sounds when items turn on or off inside water. Also affects sound cues from Riptide and Channeling enchanted tridents.
  * **Rain Check:** If enabled, touching rain counts as being inside water.

> <picture>
>   <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Mqxx/GitHub-Markdown/main/blockquotes/badge/light-theme/warning.svg">
>   <img alt="Warning" src="https://raw.githubusercontent.com/Mqxx/GitHub-Markdown/main/blockquotes/badge/dark-theme/warning.svg">
> </picture><br>
>
> Enabling light emitting from enchanted items could lead to decreased performance of mob farms.

This data pack features a version checker which notifies you, if you are playing with an (to the data pack) unknown version. If the data pack works fine on a newer Minecraft version, and I'm just too lazy to update it in time, you can turn it off with the command `/scoreboard players set $global tvc_ignore 1`.

### Compatibility
This data pack implements the [Smithed](https://wiki.smithed.dev/conventions/) and essential [MC Datapacks Discord Server](https://mc-datapacks.github.io/en/conventions/index.html) Conventions to ensure data pack compatibility.

If you still however encounter an issue, feel free to [open one here in GitHub](https://github.com/Tschipcraft/dynamiclights/issues).

### Notice
Since this data pack uses the light block, the seen light is considered a placed light source by the game. 
This has some advantages and drawbacks:
- Some mobs will not spawn around dynamic lights (e.g. Zombies will not spawn around a torch item)
- Snow and Ice melts around dynamic lights
- Dynamic lights may block explosion damage to other blocks
- Light updates may cause block updates (e.g. Falling Sand/Gravel may be triggered)
- After uninstallation, some light blocks may remain in - at the time of uninstallation - unloaded chunks

<details>
<summary>Help, I've spotted a light block after uninstallation!</summary>
If you encounter stray light blocks after uninstallation (explained above), try running these three commands in order.

```mcfunction
execute as @e[type=minecraft:marker,tag=ts.dl.light] at @s if block ~ ~ ~ minecraft:light[waterlogged=true] run fill ~ ~ ~ ~ ~ ~ minecraft:water replace light
execute as @e[type=minecraft:marker,tag=ts.dl.light] at @s if block ~ ~ ~ minecraft:light[waterlogged=false] run fill ~ ~ ~ ~ ~ ~ minecraft:air replace light
kill @e[type=minecraft:marker,tag=ts.dl.light]
```

</details>


***

![Thumbnail](https://img.youtube.com/vi/bzmqpgfQ7jo/maxresdefault.jpg)