A simple pseudo random number generator!

Usage:
```haxe
// set seed from integer:
PRNG.set_seed(42069);

// set seed from string:
PRNG.set_seed_from_string('hello');

// get a random integer between 0 - 2,147,483,647:
var random_int = PRNG.int();

// get a random float between 0 - 1:
var random_float = PRNG.float();

// get a random integer between 0 - 64:
random_int = PRNG.int_range(0, 64);

// get a random float between 0 - 64:
random_float = PRNG.float_range(0, 64);
```