A [[Component]] that kills an [[Entity]] once a timer is completed. To start the timer, use `reset()` and pass the timer duration (in seconds).

### Example:

```haxe
var kill_timer = new KillAfterTimer();
add_component(kill_timer);
kill_timer.reset(1); // after one second the entity is killed
```