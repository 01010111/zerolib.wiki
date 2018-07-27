A SubState that creates a swirl effect then closes - a dramatic way to switch to a new state!

### Example:

```haxe
function switch_level(next_level:FlxState)
{
	openSubState(new SwirlOut(() -> FlxG.switchState(next_level)));
}
```