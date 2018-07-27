![](https://raw.githubusercontent.com/01010111/zerolib/storage/Mar-29-2018-17-58-40.gif)

ZPlatformerDolly is a one-step camera configuration tool for 2D Platformers in HaxeFlixel. Normally, when creating a platformer in flixel, unless you wanted to create custom camera behavior, you would do the following:

```haxe
FlxG.camera.follow(player_sprite, FlxCameraFollowStyle.PLATFORMER);
```

this is pretty nice off the bat, but inspired by Itay Keren's [talk about 2D cameras](https://www.youtube.com/watch?v=pdvCO97jOQk), I wanted some more features.

Specifically, I wanted my games' platformer cameras to operate more like Super Mario World's - which has several cool functions:
- **Camera Window** - similar to flixel's camera's deadzone, if the focused object is outside of the camera window, the camera will move to get it back inside.
- **Platform Snapping** - the camera doesn't move if the focused object is jumping (as long as the focused object is within the camera window), but will instead vertically track the last height of a platform that the focused object touched last.
- **Dual Forward Focus** - a player wants to see what is ahead of their character more so than what is behind them, so the camera focuses ahead of the player.
- **Dual Forward Focus Directional Triggers** - avoid jerky camera movement by incorporating triggers to switch the camera's facing direction, allowing players to make small movements within the threshold without moving the camera.
- **Edge Snapping** - constrain the camera to the borders of the game world.

All of these are possible with flixel's camera system, but it can be a bear to set up. So with ZPlatformerDolly, the pain is mitigated! Just initiate the dolly and let it do it's work!

```haxe
var dolly = new ZPlatformerDolly(player, {
	window_size: FlxPoint.get(FlxG.width * 0.5, FlxG.height * 0.6),
	lerp: FlxPoint.get(0.25, 0.5),
	platform_snapping: {
		platform_offset: 32,
		lerp: 0.1,
		max_delta: 1.5
	},
	forward_focus: {
		offset: 16,
		trigger_offset: 32,
		lerp: 0.5,
		max_delta: 3
	},
	edge_snapping: {
		tilemap: map
	}
});
```

The amount of options can be a little overwhelming, so I'll go through them bit by bit.

- **window_size** _(FlxPoint) (**required**)_ - The size of the window. If the target sprite leaves the window, the dolly will move to catch up.
- **lerp** _(FlxPoint) (optional)_ - This determines the rate of change in position the dolly may take when catching up to the target sprite. You can set the axes independently so the camera can catch up to a falling object faster than a running object, or vice versa.
- **platform_snapping** _(PlatformSnapOptions) (optional)_ - This is an object containing options for platform snapping.
  - **platform_offset** _(Float) (**required**)_ - The distance from the center of the dolly on which to focus (allows for more visible headroom)
  - **lerp** (Float) (optional) - the rate of change in the vertical position of the dolly when snapping to a platform.
  - **max_delta** (Float) (optional) - the maximum rate of change in the position of the dolly when snapping to a platform.
- **forward_focus** _(ForwardFocusOptions) (optional)_ - This is an object containing options for dual forward focusing.
  - **offset** _(Float) (**required**)_ - The distance from the center of the dolly to shift the horizontal position of the dolly.
  - **trigger_offset** _(Float) (optional)_ - The distance from the center of the dolly to trigger a change in the forward facing direction of the dolly.
  - **lerp** _(Float) (optional)_ - the rate of change in the horizontal position of the dolly when following a target.
  - **max_delta** _(Float) (optional)_ - the maximum rate of change in the horizontal position of the dolly when following a target.
- **edge_snapping** _(EdgeSnapOptions) (optional)_ - This is an object containing options for edge snapping.
  - **tilemap** _(FlxTilemap) (optional)_ - a tilemap to constrain the camera.
  - **rect** _(FlxRect) (optional)_ - a rectangle to constrain the camera. (defaults to tilemap if both are provided)

Notice that a bunch of these are optional, so maybe your game doesn't _need_ platform snapping or forward focus, just don't include it in the options object!

All of those options might be difficult to visualize in your mind while you're making your game, so just _visualize it in game!_

```haxe
add(dolly.get_debug_sprite());
```

This sprite will show you exactly how your dolly is set up, and should clarify things immediately!

Don't want the dolly to follow anything? Want to control it for yourself for a while? try:

```haxe
dolly.switch_target(null);
```