ZMenu is a way to create a basic framework for a menu system. It consists of MenuItems, that can in turn contain more MenuItems - so a MenuItem could be a volume setting, a prompt to exit the game, or a whole other Menu! To set it up, you first need to configure your MenuItems:

```haxe
var main_menu:MenuItem = new MenuItem('Main Menu');

var sub_menu_1:MenuItem = new MenuItem('Sub Menu One');
var sub_menu_2:MenuItem = new MenuItem('Sub Menu Two');
var sub_menu_3:MenuItem = new MenuItem('Sub Menu Three');

// We can use our menu to affect variables in our game:
var value = 0;
for (i in 0...4)
{
    var m = new MenuItem('$i');
    // Whenever this menu item is selected, it will call this function:
    m.selection_callback = function(i:Int){ value = i };
    sub_menu_1.add_child(m);
}

// We can use a menu item with no children to trigger an event:
sub_menu_3.on_choose_callback = function(){ /* do whatever */ };

main_menu.add_child(sub_menu_1);
main_menu.add_child(sub_menu_2);
main_menu.add_child(sub_menu_3);
```

This will create a menu structure like this:

```
- Main Menu
    - Sub Menu One
        - 0
        - 1
        - 2
        - 3
    - Sub Menu Two
    - Sub Menu Three
```

Next, you need to create a new ZMenu passing the main MenuItem from earlier as its root menu item:

```haxe
var menu = new ZMenu(main_menu);
```

Next, set all of the callback methods for the menu:

```haxe
menu.select_minus   = function(){ return FlxG.keys.justPressed.UP; };
menu.select_plus    = function(){ return FlxG.keys.justPressed.DOWN; };
menu.back           = function(){ return FlxG.keys.justPressed.LEFT; };
menu.choose         = function(){ return FlxG.keys.justPressed.RIGHT; };
// We can also choose what happens when the player tries to go back while on the root menu item:
menu.exit           = function(){ /* do whatever here (ex: close substate) */ };
```

Finally, add the menu to the state so it actively looks for all those callbacks:

```haxe
add(menu);
```

This will just create a basic framework for your menu. To see if it's working, try adding the debug text to the state:

```haxe
add(menu.get_debug_text(10, 10));
```

You can also add the variables you're changing to Flixel's debug screen:

```haxe
FlxG.watch.add(this, 'value', 'Menu Value');
```

When creating your own visuals for the menu, you'll probably need some handy variables:

```haxe
menu.active_item                // the current menu item whose children the player is currently selecting from
menu.active_item.title          // the name of the current menu item
menu.active_item.children       // an array of the current menu item's children
menu.active_item.selected_item  // this is the menu item that should be highlighted
```