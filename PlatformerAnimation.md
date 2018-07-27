When making platformers I generally have characters who do four things:
- stand idle
- walk
- jump up
- fall down

This [[Component]] finds the state of a character and plays a corresponding animation. In order for this to work:
- make sure your character has animations for all four states (idle, walk, jump, fall)
- if those animations aren't named thus, be sure to pass through the names of the animations in the constructor.

To add extended functionality, you can extend this class and override `animate()`:
```haxe
override function animate():String
{
	var anim_state:String = super.animate(); // get animation state (ex: 'walk')
	var weapon_state:String = character.has_gun ? 'armed' : 'unarmed'; // extend functionality however you'd like!
	return '$anim_state-$weapon_state'// ex: 'walk-unarmed'
}
```