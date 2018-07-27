A class for loading json levels created with [ZOME](https://01010111.itch.io/zome).

[ZOME](https://01010111.itch.io/zome) creates level files using JSON, this class parses that data and can generate tilemaps from it!

Create a new instance of the class and parses level data. You can optionally pass through a location to find all of your tileset images (defaults to `assets/images/`):
```haxe
var loader = new ZomeLoader(AssetPaths.level__json, 'assets/images/tiles/');
```
After initializing the loader, you can use it to make tilemaps:
```haxe
var tilemap:FlxTilemap;
tilemap = loader.get_tilemap();
```
You can pass through an object with optional info, but if you don't, ZomeLoader will assume a bunch of stuff!
```haxe
tilemap = loader.get_tilemap({
	tile_width: 8,
	tile_height: 8,
	collide_index: 64
});
```
You can also create a FlxTilemapExt tilemap with slopes!
```haxe
tilemap = loader.get_tilemap_ext({
	tilemap_options: {
		tile_width: 8,
		tile_height: 8,
		collide_index: 64
	},
	northeast_slopes = [60, 61],
	northwest_slopes = [62, 63]
});
```
If you'd like, you can get the tilemap's data as a 2D array:
```haxe
loader.get_level_array();
```
Or, you could get the tileset referenced in the level JSON:
```haxe
loader.get_tileset();
```