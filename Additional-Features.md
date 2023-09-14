### Corners and Sides Match Modes

[[/media/additional_features/cs_full_mode.png|Drop-down Corners and Sides mode selection menu]]

#### Minimal
Default 47-tile mode. Works exactly the same as Corners and Sides mode in the engine.

#### Full
A 256-tile mode that matches diagonals. 

[[/media/additional_features/cs_full_mode.gif|GIF depicting drawing in Corners and Sides - Full mode]]

*This video features Echo in a Void's TilePipe2 template from the excellent tutorial below.*

Create a full tileset using a tool such as [TilePipe2](https://github.com/aleksandrbazhin/TilePipe) or set an [ignore terrain](#ignore-terrain) to use a custom subset of the 256 tiles.

If you're working with full 256-tiles for the first time, check out Echo in a Void's [Diagonal Autotiles in Godot 3.5 - TilePipe Tutorial](https://youtu.be/6YWbSjnG4oI). The steps are the same in Godot 4 with Terrain Autotiler except for the following:
* In TilePipe2, instead of exporting to Godot 3, export as a texture.
* Create the tileset in Godot 4 
* Create a Terrain Set with a mode of `Corners and Sides`, and select the `Full (256-tile)` option in the second drop-down menu.
* Add foreground and background terrains to the terrain set.
* Set the tile size of 32px x 32px. 
* Add the exported texture as a source texture, and say "no" to automatically create tiles.
* Set the source texture size to 48px x 48px, then automatically create tiles.
* Use the [TileBitTools](https://github.com/dandeliondino/tile_bit_tools) plugin to apply the bitmask with template: `3x3 Full 16x16` (***coming soon***)
* TilePipe2 does not export a background tile in this template, but you can create it separately. Set the z-index of the background tile to -1.


### Alternative terrains
Any terrain with a name starting with '@' will be treated as an `alternative terrain`. By default, alternative terrains function like ignore bits in Godot 3, matching any other terrain. However, in the "Advanced" section in the TileSet inspector, you can instead give an alternative terrain a list of terrains to match.

Note that you can only use alternative terrains for peering bits. The matching algorithm will ignore any tile whose center bit is assigned to an alternative terrain and it will not be placed. In addition, the matching list for alternative terrains can only contain regular terrains. It cannot contain other alternative terrains.


### Primary Peering Terrains

In Godot 3, merging autotiles was accomplished by overriding a TileSet's `_is_tile_bound` function. This was used in Godot 3 to create complex sidescroller slopes, and can also be used to create [Celeste-style tilemaps](https://aran.ink/posts/celeste-tilesets).

Because of the increased complexity of the terrains system in Godot 4, a similar function override isn't logistically possible. 

However, a similar effect can be achieved if multiple terrains share the same peering terrain. The base engine does not choose peering terrains consistently enough to do this, but Terrain Autotiler will. And if you set this shared peering terrain as the "primary peering terrain" for a terrain, it will have the same efficiency and prioritization as using the terrain's own terrain for peering bits.

[[/media/additional_features/primary_peering_terrains.gif|GIF demonstrating setting up and using primary peering terrains]]


### Locked Cells

Cells can be locked to preserve individual tiles or Path mode painting.

[[/media/additional_features/lock.gif|GIF demonstrating the effects of locking and unlocking cells]]