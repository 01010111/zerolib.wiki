## Added functionality for FlxObjects

This is an Extension! Learn about using Extensions [here](Extensions)!

### Examples:

```haxe
var object:FlxObject = new FlxObject(0, 0, 100, 100);
var anchor = object.get_anchor(); // FlxPoint with x: 50, y: 100
object.set_position(anchor); // sets object position x: 50, y: 100
object.set_anchor_position(anchor); // sets object position x: 0, y: 0
object.set_midpoint_position(anchor); // sets object position x: 0, y: 50
```