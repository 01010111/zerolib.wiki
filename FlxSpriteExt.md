## Added functionality for FlxSprites

This is an Extension! Learn about using Extensions [here](Extensions)!

### get_anchor():FlxPoint
Returns a bottom center point of a FlxSprite

### set_position(point:FlxPoint)
Sets the position of a FlxSprite using a FlxPoint

### set_anchor_position(point:FlxPoint)
Sets the anchor (bottom center) position of a FlxSprite using a FlxPoint

### set_midpoint_position(point:FlxPoint)
Sets the midpoint position of a FlxSprite using a FlxPoint

### make_and_center_hitbox(width:Float, height:Float)
Creates a hitbox and centers it on a FlxSprite's frame

### make_anchored_hitbox(width:Float, height:Float)
Creates a hitbox and aligns it to the bottom center point of a FlxSprite's frame

### set_facing_flip_horizontal(graphic_facing_right:Bool = true)
Sets both right and left facing flip

### add_animations_from_json(json:String)
Ability to load animations from JSON file.

Example JSON:
```json
[
	{ "name": "idle", "frames": [0, 1, 2, 3], "speed": 15, "loop": true },
	{ "name": "walk", "frames": [4, 5, 6, 7], "speed": 24, "loop": true },
	{ "name": "fall", "frames": [8, 9, 10], "speed": 12, "loop": false },
]
```

## Example:
```haxe
var sprite:FlxSprite = new FlxSprite(0, 0);
sprite.loadGraphic('assets/images/hero.png', 100, 100)
var anchor = sprite.get_anchor(); // FlxPoint with x: 50, y: 100
sprite.set_position(anchor); // sets sprite position x: 50, y: 100
sprite.set_anchor_position(anchor); // sets sprite position x: 0, y: 0
sprite.set_midpoint_position(anchor); // sets sprite position x: 0, y: 50
sprite.make_anchored_hitbox(50, 75); // sets hitbox to size x: 50, y: 75, anchored on sprite's graphic
sprite.set_facing_flip_horizontal(); // flips sprite if sprite.facing == LEFT
sprite.add_animations_from_json(openfl.Assets.getText(path_to_json_file)); // Adds animations to sprite from JSON
```