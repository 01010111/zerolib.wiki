## Added functionality for FlxSprites

This is an Extension! Learn about using Extensions [here](Extensions)!

### Example:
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
Example JSON for add_animations_from_json():
```json
[
	{ "name": "idle", "frames": [0, 1, 2, 3], "speed": 15, "loop": true },
	{ "name": "walk", "frames": [4, 5, 6, 7], "speed": 24, "loop": true },
	{ "name": "fall", "frames": [8, 9, 10], "speed": 12, "loop": false },
]
```