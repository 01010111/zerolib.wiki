A generic class for logging events, logs to flixels debugger window, console, and an internal string that can be grabbed at any point.

### Usage:

I like to import this class in `import.hx` so it's available project-wide:
```haxe
import zero.flxutil.util.GameLog.*;
```
Then at any point you can call `LOG()` to log a new message:
```haxe
LOG('uh oh', ERROR);
```
GameLog expects two things, a message, and the severity of that message. Here's how I use the severity:
- **INFO** Nothing is wrong, but I want to get some information
- **WARNING** Something is wrong, but things should still operate normally
- **ERROR** Something is terrible!