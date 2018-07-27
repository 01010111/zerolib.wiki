A [[Component]] to make an [[Entity]] in a platformer Jump.

It needs an object to initialize with the following info:
- **controller:[[Controller]]** what controller to use
- **jump_power:Float** how much force to use to jump
- **jump_button:ControllerButton** which button on the [[Controller]] to use to jump
- **coyote_time:Float** how lenient jump input will be (in seconds) when the player is falling off a ledge or falling down to the ground