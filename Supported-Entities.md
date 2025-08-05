All except some ignored entities (e.g. area effect clouds, markers, leash knots, [... - view ignored entities](https://github.com/Tschipcraft/dynamiclights/blob/master/data/dynamiclights/tags/entity_type/dyn_ignore.json)) will emit light if they are holding or wearing a [[supported item|Supported-Items]] or light level 15 if they are burning.

<details>
<summary>⚙️ Technical details</summary>

***

All light checks including item checking is done via [predicates](https://minecraft.wiki/w/Predicate) for performance reasons.

Items configured in the [[easily editable tag lists|Edit-Supported-Items]] are checked on all not ignored entities in the `armor.head`, `weapon.mainhand`, `weapon.offhand` and since 1.20.5 `contents` slot.  
Before 1.20.5, item, item frame, item display entities and in all versions falling block, block display and upcoming 1.21 ominous item spawner entities are checked by copying their item into the `weapon.mainhand` slot of an invisible armor stand with the static UUID `c295ddee-4c15-4e5b-83ba-2fbce873a1d5`. This helper entity is summoned and killed on demand and will not be stored in the world for simplicity reasons (e.g. in a force loaded chunk).  
You can check out the responsible code [here (for Minecraft 1.17-1.20.4 (precisely until 24w11a))](https://github.com/Tschipcraft/dynamiclights/tree/master/data/dynamiclights/functions/internal/sources/parse), [here (for Minecraft 1.20.5-1.20.6 using an overlay)](https://github.com/Tschipcraft/dynamiclights/tree/master/overlay_35/data/dynamiclights/functions/internal/sources/parse) and [here (for Minecraft 1.21+ using the new folder names)](https://github.com/Tschipcraft/dynamiclights/tree/master/data/dynamiclights/function/internal/sources/parse).

All other item checks for e.g. enchanted or amethyst trimmed armor items are done on all armor and weapon slots, including the `armor.body` and `contents` slot since 1.20.5.  
Before 1.20.5, item, item frame and item display entities are again checked using the helper entity.

***

</details>

<details>
<summary>🔎 In game screenshot</summary>
<img alt="Screenshot" src="https://cdn-raw.modrinth.com/data/7YjclEGc/images/0a07da1ad61bcb7ecfb19da43ea12c1b4b9f43c6.png">
</details>

***

Additionally, the following entities will always emit light.

If you want these entities to be changed, let me know [by opening an issue here on GitHub](https://github.com/Tschipcraft/dynamiclights/issues/new?assignees=&labels=enhancement&projects=&template=enhancement.yml) or [[change it yourself|Edit-Supported-Entities]].

## Light Level 15 Entities
<img width="160px" alt="End Crystal" title="End Crystal" src="https://minecraft.wiki/images/End_Crystal_JE2.gif">
<img width="120px" style="image-rendering: pixelated;" alt="Fire Ball" title="Fire Ball" src="https://minecraft.wiki/images/Fire_Charge_JE2_BE2.png">
<img width="230px" alt="Shooting Ghast" title="Shooting Ghast" src="https://minecraft.wiki/images/Ghast_shooting_JE3_BE4.png">

## Light Level 12 Entities
<img width="120px" style="image-rendering: pixelated;" alt="Dragon Fire Ball" title="Dragon Fire Ball" src="https://minecraft.wiki/images/Dragon_Fireball_JE2.png">

## Light Level 9 Entities
<img width="130px" alt="Blaze" title="Blaze" src="https://minecraft.wiki/images/Blaze.gif">
<img width="150px" alt="Glow Squid" title="Glow Squid" src="https://minecraft.wiki/images/Glow_Squid_JE1.gif">
<img width="110px" alt="Glow Item Frame" title="Glow Item Frame" src="https://minecraft.wiki/images/Glow_Item_Frame_JE1_BE3.png">
<img width="90px" alt="Spectral Arrow" title="Spectral Arrow" src="https://minecraft.wiki/images/Spectral_Arrow_JE3.png">
<img width="80px" style="image-rendering: pixelated;" alt="Firework Rocket" title="Firework Rocket" src="https://raw.githubusercontent.com/Owen1212055/mc-assets/main/item-assets/FIREWORK_ROCKET.png">
<img width="130px" alt="Flying Wither Skull" title="Flying Wither Skull" src="https://minecraft.wiki/images/Wither_Skull_JE3.png">

## Light Level 6 Entities
<img width="110px" alt="Primed TNT" title="Primed TNT" src="https://raw.githubusercontent.com/Owen1212055/mc-assets/main/item-assets/TNT.png">
<img width="110px" alt="Allay" title="Allay" src="https://minecraft.wiki/images/Allay_JE2_BE2.gif">
<img width="65px" alt="Shulker Bullet" title="Shulker Bullet" src="https://minecraft.wiki/images/Shulker_Bullet.png">

## Light Level 3 Entities
<img width="110px" alt="Magma Cube" title="Magma Cube" src="https://minecraft.wiki/images/Magma_Cube_JE2_BE2.png">
