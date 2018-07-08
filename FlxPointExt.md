## Added functionality for FlxPoints

This is an Extension! Learn about using Extensions [here](Extensions)!

### Examples:

Get the length of a vector:
```haxe
var sprite_speed = sprite.velocity.vector_length();
```

Get the distance between two sprites:
```haxe
var distance = sprite1.getMidpoint().distance(sprite2.getMidpoint);
```

Get the angle of a vector in degrees:
```haxe
var player.angle = player.velocity.vector_angle();
```

Get the angle between two points:
```haxe
var angle_between_target = sprite.getMidpoint().get_angle_between(target.getMidpoint());
```

Place a point on the circumference of a circle:
```haxe
var revolution_angle = 45;
var dist_from_star = 128;
planet_pos = star.getMidpoint().place_on_circumference(revolution_angle, dist_from_star);
planet.setPosition(planet_pos.x, planet_pos.y);
```

Get a point between two other points:
```haxe
var mid_point = point1.get_point_between(point2);
```

Get a point at the anchor of a tile position:
```haxe
var player_pos = FlxPoint.get(64, 64);
player_pos.place_on_tile_anchor(16);
// player_pos.x = 72 (halfway between tiles)
// player_pos.y = 80 (at the bottom of the selected tile)
```

Get a point at the midpoint of a tile position:
```haxe
var bat_pos = FlxPoint.get(80, 32);
bat_pos.place_on_tile_anchor(16);
// bat_pos.x = 88 (halfway between tiles)
// bat_pos.y = 40 (halfway between tiles)
```

Translate to Vector or IntPoint
```haxe
var point = FlxPoint.get(16, 16.2);
var vector = point.to_vector();
var int_point = point.to_int_point(); // x: 16, y: 16
```