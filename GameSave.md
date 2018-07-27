A generic class for saving your game.

### Usage:

Make sure to initialize your save, you can use whatever String you'd like for your save slot:
```haxe
GameSave.INIT('save slot');
```

Save data:
```haxe
GameSave.SAVE({
	hi_score: Game.hi_score,
	level: Game.level
});
```

Load data:
```haxe
var save_data = GameSave.LOAD();
if (save_data != null)
{
	Game.hi_score = save_data.hi_score;
	Game.level = save_data.level;
}
```