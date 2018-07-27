A [[Component]] that kills an [[Entity]] after it plays an animation (perfect for animated particles!)

### Example:

```haxe
add_component(new KillAfterAnimation());
animation.play('fire'); // When this animation finishes, the entity will be killed.
```