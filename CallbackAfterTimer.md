A [[Component]] that performs a function once a timer is completed. To start the timer, use `reset()` and pass the timer duration (in seconds).

### Example:

```haxe
var hello_timer = new CallbackAfterTimer(() -> trace('hello'));
add_component(hello_timer);
hello_timer.reset(1); // after one second... hello
```