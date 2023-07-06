## Corners and Sides Match Modes
### Minimal
Default 47-tile mode. Works exactly the same as Corners and Sides mode in the engine.

### Full
256-tile mode. Matches diagonals.

You can create this full tileset using [TilePipe2](https://github.com/aleksandrbazhin/TilePipe). Or you can set an [ignore terrain](#ignore-terrain) to use a custom subset of the 256 tiles.

If you're working with full 256-tiles for the first time, I highly recommend following Echo in a Void's [Diagonal Autotiles in Godot 3.5 - TilePipe Tutorial](https://youtu.be/6YWbSjnG4oI). The steps are the same in Godot 4 with Terrain Autotiler except for the following:
* In TilePipe2, instead of exporting to Godot 3, export as a texture.
* Create the tileset in Godot 4 
* Create a Terrain Set with a mode of `Corners and Sides`, and select the `Full (256-tile)` option in the second drop-down menu.
* Add foreground and background terrains to the terrain set.
* Set the tile size of 32px x 32px. 
* Add the exported texture as a source texture, and say "no" to automatically create tiles.
* Set the source texture size to 48px x 48px, then automatically create tiles.
* Use the [TileBitTools](https://github.com/dandeliondino/tile_bit_tools) plugin to apply the bitmask with template: `3x3 Full 16x16`
* TilePipe2 does not export a background tile in this template, but you can create it separately. Set the z-index of the background tile to -1. 



## Ignore Terrain


## Primary Peering Terrains
