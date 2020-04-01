Welcome to the VoxelSniper wiki!

## About Namespaced IDs

In older versions of Minecraft where VoxelSniper was compatible, block IDs are stored numerically. Some blocks also had a data value which could be appended to the end of the block ID to change their appearance. A good example of this is wool, with data values to change the color of the wool. For example, White Wool is `35`, Orange Wool is `35:1`, Magenta Wool is `35:2` and so on. 

In recent Minecraft versions, all block IDs have been changed to a namespaced ID system (read more [here](https://minecraft.gamepedia.com/Namespaced_ID)). Now, instead of having block IDs and data values like the above example, each and every possible block in the game has its own special ID. White Wool is now `minecraft:white_wool`, Orange Wool is `minecraft:orange_wool`, Magenta Wool is `minecraft:magenta_wool` and so on.

With that change, recent Minecraft versions have removed numerical block IDs (they still exist, but newer blocks don't have them) and deprecated data values. Instead, each and every block is now its own `Material` type in the eyes of Bukkit. `BlockData` is the implementation of the `Material`, and contains **block-specific data**. Think about the wheat crop and its growing stages; the `BlockData` of the wheat would be `minecraft:wheat[age=0]` for an ungrown crop, and `minecraft:wheat[age=7]` for a full grown one. Since it is block-specific, this means that the `age` tag can only be applied to blocks that support this tag. Attempting to apply it to a grass block, for example will restrict you from doing so.


## Mechanic Changes from the Original VoxelSniper

With numerical IDs and data values being phased out and deprecated, we will now have to move towards Material and BlockData implementations. This is highly beneficial as they do not use hardcoded values, which increases backwards and forwards compatibility on the Bukkit API.

Remember how I said that BlockData is block-specific data? That means that you cannot apply an `age` tag (which belongs to a wheat crop) to a grass block. In the Bukkit API, `Material` is also bound to `BlockData`, which enforces this block-specific data restriction. To elaborate, that simply means that if you want to assign some block data, you would need to use Bukkit APIs and **create it again** with the desired data. It is no longer possible using this convention to simply replace the data values of a block. Thus, the ink performer was removed.

In tandem with that, now when you shift-left-click or shift-right-click a block with an Arrow or Gunpowder to set the voxel or replace material, both tools will use the block in its entirety (i.e. the block type [Material] and the block's data values [BlockData]). This also works the same way when you set a voxel or replace material using the command. If you are setting a voxel or replace material using the command, and you specify a block to be used in the command (e.g. `/v minecraft:stone`), it will use the *default values of the block data*.

To illustrate this, imagine setting the voxel material to wheat (`/v minecraft:wheat`); this will set the voxel to ungrown wheat crop where `age=0`. If you were to highlight a fully-grown wheat crop and simply use the `/v` command (to use the targeted block as voxel material) or shift-left-click the fully-grown wheat crop, your voxel material will be registered as `minecraft:wheat` where `age=7`.

However, performers are still important! Material performers and combo performers will still respect the mechanic restrictions that are put in place. Imagine that you have performed the previous exercise, and now your voxel material is `minecraft:wheat` where `age=7`. If you are using a material performer, `minecraft:wheat` will be applied, **BUT** `age=7` will not be applied. Instead, the default block data values will be used (in this case, `age=0`). If you use a combo performer on the other hand, `minecraft:wheat` **AND** `age=7` will be applied.

