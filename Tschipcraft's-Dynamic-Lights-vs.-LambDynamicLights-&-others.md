
|                                | LambDynamicLights                                                                                                                                | Tschipcraft's Dynamic Lights                                                                                                                                                                                                               |
| ------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Works on                       | Fabric, Quilt  (Unofficial (Neo)Forge ports are available but may not be up to date)<sup>[1](#ports)</sup>                                       | Vanilla (yes, also on Realms), Fabric, Quilt, NeoForge (data pack only atm), Forge, Bukkit, Spigot, Paper<sup>[2](#paper)</sup>, any forks of Paper<sup>[2](#paper)</sup> and any combination in between as long as it supports data packs |
| Side                           | Client-side<sup>[3](#side)</sup>                                                                                                                 | Server-side<sup>[3](#side)</sup>                                                                                                                                                                                                           |
| Technique                      | Rendering changes, [for more details check out this wiki page](https://github.com/LambdAurora/LambDynamicLights/blob/1.21.4/HOW_DOES_IT_WORK.md) | Vanilla Light Block<sup>[4](#lightblock)</sup>                                                                                                                                                                                             |
| Mod compatibility              | Might cause some issues with other rendering changing mods, but generally good support out of the box                                            | No rendering changes, issues - if any - will relate to block updates/properties (e.g. [#17](https://github.com/Tschipcraft/dynamiclights/issues/17))                                                                                       |
| Mod support                    | Yes, amazing mod support with the ability to deduce item light levels from their block counterpart on the fly                                    | No, some mods might get hardcoded support in the future, see [#38](https://github.com/Tschipcraft/dynamiclights/issues/38)                                                                                                                 |
| Curios/Trinkets support        | Only when installed alongside [Radiant Gear](https://modrinth.com/mod/radiant-gear)                                                              | Curios is supported, Trinkets might come in the future                                                                                                                                                                                     |
| Smooth blending between blocks | Yes                                                                                                                                              | No, restricted to the block grid due to using the light *block*                                                                                                                                                                            |
| Performance                    | Good, actual impact depends on the client                                                                                                        | Could be better, on a vanilla server setup 1 tick takes around 2-3ms more (1 tick has to finish in 50ms for 20 TPS)                                                                                                                       |
| Standout feature               | Attention to detail, even firefly particles will get a tiny light source attached to them                                                        | Condition based items like water sensitive items will play sounds                                                                                                                                                                          |

<a name="ports">1</a>: The ports (or multiloader forks) I've found so far are: [RyoamicLights](https://modrinth.com/mod/ryoamiclights) (Multiloader), [Sodium/Embeddium Dynamic Lights](https://www.curseforge.com/minecraft/mc-mods/dynamiclights-reforged) (Multiloader), [LambDynamicLights [Unofficial NeoForge]](https://modrinth.com/mod/lambdynamiclights-unofficial-neoforge) (NeoForge only), [DynamicLightsReforged](https://github.com/txnimc/DynamicLightsReforged) (Forge)

Honorable mentions of client-side mods that are not affiliated with LambDynamicLights: [Lucent](https://modrinth.com/mod/lucent), [Chloride](https://modrinth.com/mod/chloride)

Comparable to server-side: [Atomicstrykergrumpy's Dynamic Lights](https://www.curseforge.com/minecraft/mc-mods/dynamic-lights)

***

<a name="paper">2</a>: There have been minor problems with Paper in the past, see [#45](https://github.com/Tschipcraft/dynamiclights/issues/45). Please report any issues you might encounter.

***

<a name="side">3</a>: Client-side vs. Server-side?

### **Client-side**

- Each player needs to install the mod on their own game.
- Works on any server, even if the server doesn’t have the mod.
- Other players won’t see your lights unless they have the mod too.

### **Server-side:**

- Only the server needs to have the mod installed.
- Works for all players who join the server, even if they don’t have the mod themselves.
- If a server doesn’t have the mod, it won’t work—even if you have it installed on your game.

What about singleplayer or LAN worlds?

When you play singleplayer or host a world for friends (like over LAN or with mods like [e4mc](https://modrinth.com/mod/e4mc)), your game acts as the server. So if _you_ have Dynamic Lights installed, everyone who joins will automatically see the effects.

***

<a name="lightblock">4</a>: Vanilla Light Block Technique:

In Minecraft 1.17, the light block has been added to the game. Tschipcraft's Dynamic Lights places it in appropriate locations in your world to simulate dynamic lights.  
Unfortunately, even though the block looks like air, in some cases it behaves like bedrock. It will block pistons and explosion damage if placed unluckily. Tschipcraft's Dynamic Lights has some checks in place to prevent this, but they are not exhaustive and may miss special cases, as each additional check degrades performance.

If you encounter issues, please report them, I try to prevent common cases.

***

# Conclusion

For heavily modded setups, client-side modpacks and for playing on external servers, I recommend [LambDynamicLights](https://modrinth.com/mod/lambdynamiclights).  
For server owners, realm players and casual vanilla+ modpacks feel free to use Tschipcraft's Dynamic Lights