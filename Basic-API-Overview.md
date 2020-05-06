Fluency uses a fluent-builder pattern for most of its classes (hence the name).

The main endpoint to Fluency is the class `me.bristermitten.fluency.Fluency`.
This provides the static factory method `Fluency.create(Plugin)`, which takes your Plugin class.

Only 1 Fluency instance should exist per plugin.


The Fluency class then provides multiple methods for creating Menus, Buttons, Templates, and Handlers:

* `buildMenu()`
* `buildButton(MenuBuilder parent)`
* `buildButton()` (a button without a parent that can be added to menus manually)
* `buildHandler(FluentBuilder parent)`
* `buildTemplate(MenuBuilder parent)`
* `buildViewerTemplate(MenuBuilder parent)` (a template specific to the Player viewing the menu)


These provide builders to the different fundamental types of Fluency - Menus, Buttons, Templates, and Handlers.