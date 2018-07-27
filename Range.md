A Range class with a min Float and max Float.

### Usage:

```haxe
var range = new Range(0, 50);
range.in_range(100); // false
range.get_random_in_range(); // 23
range.normalize(25); // 0.5
range.denormalize(0.25); // 12.5
```