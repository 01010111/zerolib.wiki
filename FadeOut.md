A SubState that Fades out and closes, perfect to transition to another state! You should pass it a callback function for when it's done fading.

### Example:

```haxe
function switch_level(next_level:FlxState)
{
	openSubState(new FadeOut(() -> FlxG.switchState(next_level)));
}
```