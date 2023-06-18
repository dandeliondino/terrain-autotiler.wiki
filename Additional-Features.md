## Corners and Sides Match Modes
### Minimal
Default.

### Full
256-tile mode. Matches diagonals.

You can create this full tileset using [TilePipe2](https://github.com/aleksandrbazhin/TilePipe).

If you're working with full 256-tiles for the first time, I highly recommend following Echo in a Void's [Diagonal Autotiles in Godot 3.5 - TilePipe Tutorial](https://youtu.be/6YWbSjnG4oI). Instead of exporting to Godot 3, export as texture. And then create the tileset in Godot 4 (tileset tile size 32x32px, source texture size 48x48px). You can use the TileBitTools 3x3 Full 16x16 to apply the bitmask. TilePipe2 does not export a background tile in this template, but you can create it separately. Because the tiles are overlapping, set the z-index of the background tile to -1. 

You can also set an [ignore terrain](#ignore-terrain) to use a smaller subset of the 256 tiles.

## Ignore Terrain


## Primary Peering Terrains


## Peering Terrain Priorities