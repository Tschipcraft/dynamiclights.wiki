1. Clone the repo
2. Replace dynamic values
   - `${file_name}` with the build output file name - used by the uninstall function to properly disable the right pack
   - `${version}` with the current version (e.g. `1.0`) - used in various messages and in the mod version metadata
   - `${mc_human_version_range}` with the supported Minecraft version range in a human-readable format (e.g. `1.17x-1.21x`) - only used in the pack.mcmeta file
   - `${mc_version_range_fabric}` with the supported Minecraft version range in the Fabric format (e.g. `>=1.17 <=1.21.5`) - fabric.mod.json
   - `${mc_version_range_forge}` with the supported Minecraft version range in the Forge format (e.g. `[1.17,1.21.5]`) - META-INF/mods.toml
   - `${mc_version_range_neoforge}` with the supported Minecraft version range in the Forge format with a lower bound no earlier than 1.20.5 (e.g. `[1.20.5,1.21.5]`) - META-INF/neoforge.mods.toml
3. Zip the files
   - For the data pack version, include all files and folders _except_: assets, net, META-INF, fabric.mod.json, unused, src, wiki, CHANGES.md, ".*"
   - For the mod version, include all files and folders _except_: unused, src, wiki, CHANGES.md, ".*"  
     Make sure to change the extension from <kbd>.zip</kbd> to <kbd>.jar</kbd> for the mod version to be recognized

> [!Note]
> All <kbd>.java</kbd> files in the _src_ folder for the mod version have been precompiled into the _net_ folder. Changing them will have no effect unless you go through the hassle of importing them into a Fabric/Quilt/Forge/NeoForge Development Environment and compiling them yourself. This may change in the future if my GitHub workflow skills improve.

<sub>[For v1.8.5 and earlier, take a look at this page](https://github.com/Tschipcraft/dynamiclights/wiki/Building-from-Source/b0e39ac68e6e770c1dffc4c5877a0f53983bf369)</sub>