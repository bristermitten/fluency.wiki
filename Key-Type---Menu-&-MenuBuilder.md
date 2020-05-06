A Menu encapsulates the logic of Inventory management into 1 class. This keeps track of buttons, pages, and everything else.

It also has its **Fluent Builder** counterpart, MenuBuilder. Generally, we prefer to interact on the MenuBuilder as it does more for us and encapsulates the logic into the implementation. For instance, initial creation of a Menu should almost always be done with a MenuBuilder.

The most useful method of Menu is `Menu#open(Player)`. This should always be preferred to `Player#openInventory` as it ensures that templates are resolved before opening the Menu.

Otherwise, MenuBuilder should usually be used. 