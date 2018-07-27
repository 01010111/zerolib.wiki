A [[Component]] to make an [[Entity]] in a platformer Walk.

It needs an object to initialize with the following info:
- **controller ([[Controller]])** what controller to use
- **walk_speed (Float)** how fast to walk
- **acceleration_force (Float)** how quickly to accelerate
- **drag_force (Float)** how quickly to decelerate

**warning ⚠️ an acceleration_force and drag_force too low will make your platformer very slippery!**

### Example:

```haxe
add_component(new PlatformerJumper(
	controller: new PlayerController(),
	walk_speed: 200,
	acceleration_force: 600,
	drag_force: 800
));
```