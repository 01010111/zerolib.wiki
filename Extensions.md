## Usage - Part 1 - The Basics:

The `zero.ext` library can be used in two ways:

### 1) A collection of helpful functions

Step One: import

```haxe
import zero.math.FloatExt;
```

Step Two: use the functions!

```haxe
value = 12;
value = FloatExt.clamp(value, 0, 10);
// value is now equal to 10!
```

### 2) A collection of extensions!

Haxe has a cool feature called [Extensions](https://haxe.org/manual/lf-static-extension.html). Learn more by clicking on that link, but in short, we can use the functions in these classes as if they were functions build in to the types we're working on!

Step One: import? NO! We'll be *USING* these classes!

```haxe
using zero.math.FloatExt;
```

Step Two: use the functions!

```haxe
value = 12;
value = value.clamp(0, 10);
// value is now equal to 10!
```

See the difference? I personally think it looks way cleaner and it's also way easier to chain multiple functions:

**First method:**

```haxe
// Getting a relative degree (0 - 360) from a given radian:
var radian = Math.PI;
var degree = FloatExt.get_relative_degree(FloatExt.rad_to_deg(radian));
// degree = 180
```

**Second method:**

```haxe
// Getting a relative degree (0 - 360) from a given radian:
var radian = Math.PI;
var degree = radian.rad_to_deg().get_relative_degree();
// degree = 180
```

I think that looks *way* better!

## Usage - Part 2 - Which classes to use:

The names of the classes in this library describe the Types or Classes that are augmented by it as an extension, not the returned values of the functions.

For instance:

`FloatExt.vector_from_angle()`

returns a Vector, even though it's in the FloatExt class.

`FlxPointExt.vector_length()`

returns a Float, even though it's in the FlxPointExt class.