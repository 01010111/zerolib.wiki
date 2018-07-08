A Controller class using standard controller buttons (XBox360 Controller)

You can extend this class to create your own controller classes - I like to use it as a mediator between an AI script and an enemy/npc!

You should override `set()` to set the controls (instead of `update()`):
```haxe
override function set(elapsed:Float)
{
	set_button(DPAD_LEFT, parent.facing == LEFT);
	set_button(DPAD_LEFT, parent.facing == RIGHT);
}
```

Add the controller to your game state by using `Controller.add()` instead of `FlxState.add()`:
```haxe
override public function create()
{
	var controller:Controller = new Controller();
	controller.add() // Correct!
	// add(controller); Incorrect!
}
```

Check the controller's state with `get_pressed`, `get_just_pressed`, and `get_just_released`:
```haxe
if (controller.get_pressed(DPAD_LEFT)) velocity.x = -100;
if (controller.get_pressed(DPAD_RIGHT)) velocity.x = 100;
if (controller.get_just_pressed(FACE_A)) jump();
```