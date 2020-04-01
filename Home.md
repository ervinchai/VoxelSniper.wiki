Welcome to the VoxelSniper wiki!

## Changes from the original VoxelSniper

In older versions of Minecraft where VoxelSniper was compatible, block IDs are stored numerically. Some blocks also had a data value which could be appended to the end of the block ID to change their appearance. A good example of this is wool, with data values to change the color of the wool. For example, White Wool is `35`, Orange Wool is `35:1`, Magenta Wool is `35:2` and so on. 

In recent Minecraft versions, all block IDs have been changed to a namespaced ID system (read more [here](https://minecraft.gamepedia.com/Namespaced_ID)). Now, instead of having block IDs and data values like the above example, each and every possible block in the game has its own special ID. White Wool is now `minecraft:white_wool`, Orange Wool is `minecraft:orange_wool`, Magenta Wool is `minecraft:magenta_wool` and so on.

With that change, recent Minecraft versions have removed numerical block IDs (they still exist, but newer blocks don't have them) and deprecated data values. Instead, each and every block is now its own `Material` type in the eyes of Bukkit. `BlockData` is the implementation of the `Material`, and contains **block-specific data**. Think about the wheat crop and its growing stages; the `BlockData` of the wheat would be `minecraft:wheat[age=0]` for an ungrown crop, and `minecraft:wheat[age=7]` for a full grown one. Since it is block-specific, this means that the `age` tag can only be applied to blocks that support this tag. Attempting to apply it to a grass block, for example will restrict you from doing so.


