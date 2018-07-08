From [Wikipedia](https://en.wikipedia.org/wiki/Entity%E2%80%93component%E2%80%93system): 
> Entity–component–system (ECS) is an architectural pattern that is mostly used in game development. An ECS follows the Composition over inheritance principle that allows greater flexibility in defining entities where every object in a game's scene is an entity (e.g. enemies, bullets, vehicles, etc.). Every Entity consists of one or more components which add additional behavior or functionality.

Zerolib adds some ECS-like capabilities to FlxSprites. By extending the zero.flxutil.ecs.Entity class, you are able to add components that can modify and extend that Entity.

The Entity class has some unique things you should know:
- [[Components]] - Components add behavior or functionality to an Entity
- Tags - Entities have tags so they can be recalled by other Entities
- Name - Every Entity should have a name

### Examples:
```haxe
Entity.add_component(new Component); // Adds a component to an entity
Entity.remove_component('component name'); // Removes a component from an entity by name
Entity.get_component('component name'); // Returns a component by name
Entity.add_tag('tag name'); // Adds a tag to this Entity
Entity.has_tag('tag name'); // returns whether or not this Entity has a tag
Entity.get_name(); // returns the name of this entity
```

For more info, see the [[Component]] page!