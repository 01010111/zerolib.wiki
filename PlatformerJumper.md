A [[Component]] to make an [[Entity]] in a platformer Jump.

It needs an object to initialize with the following info:
- **controller ([[Controller]])** what controller to use
- **jump_power (Float)** how much force to use to jump
- **jump_button (ControllerButton)** which button on the [[Controller]] to use to jump
- **coyote_time (Float)** how lenient jump input will be (in seconds) when the player is falling off a ledge or falling down to the ground

### Example:

```haxe
add_component(new PlatformerJumper(
	controller: new PlayerController(),
	jump_power: 250,
	jump_button: FACE_A,
	coyote_time: 0.07
));
```