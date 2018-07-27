A SubState that Fades in and closes, perfect for an intro transition for a level!

### Example:

In `create()` of `PlayState.hx`
```haxe
add(player);
add(level);
openSubState(new FadeIn());
```