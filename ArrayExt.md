## Added functionality for Arrays!

This is an Extension! Learn about using Extensions [here](Extensions)!

### Examples:

```haxe
["0", "1", "2", "3"].strings_to_ints(); // [0, 1, 2, 3]
["apple", "orange", "banana"].contains("apple"); // true
[0, 1, 2, 3].last(); // 3
[0, 1, 2, 3].get_random(); // 2
[0, 1, 2, 3].shuffle(); // [2, 1, 3, 0]
[0, 1].merge([2, 3]); // [0, 1, 2, 3]
[[0, 1], [2, 3]].flatten(); // [0, 1, 2, 3]
[0, 1, 0, 0].flood_fill_1D(2, 8); // [0, 1, 8, 8]
```
Flood fill a 2D Array:
```haxe
[
	[0, 0, 1, 0],	// [8, 8, 1, 0]
	[0, 0, 1, 0],	// [8, 8, 1, 0]
	[1, 1, 1, 0],	// [1, 1, 1, 0]
	[0, 0, 0, 0]	// [0, 0, 0, 0]
].flood_fill_2D(1, 1, 8);
```
Generate a heatmap from a 2D Array:
```haxe
[
	[0, 0, 1, 0],	// [1, 2, 0, 0]
	[0, 0, 1, 0],	// [2, 3, 0, 0]
	[1, 1, 1, 0],	// [0, 0, 0, 0]
	[0, 0, 0, 0]	// [0, 0, 0, 0]
].heat_map(1, 1);
```
