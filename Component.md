From [Wikipedia](https://en.wikipedia.org/wiki/Entity%E2%80%93component%E2%80%93system): 
> Entity–component–system (ECS) is an architectural pattern that is mostly used in game development. An ECS follows the Composition over inheritance principle that allows greater flexibility in defining entities where every object in a game's scene is an entity (e.g. enemies, bullets, vehicles, etc.). Every Entity consists of one or more components which add additional behavior or functionality.

Zerolib adds some ECS-like capabilities to FlxSprites. By extending the zero.flxutil.ecs.Entity class, you are able to add components that can modify and extend that Entity.

The Component class is capable of a few cool things, setting a Component Object's x, y, angle, velocity, acceleration, drag, or scale, will automatically set it's parent Entity's transform.

Components are updated once per frame by their parent Entity.

Each component class should have a unique name!

See the [[Entity]] page for more info!