This page references some miscellanous features that can't be placed in a category.

# SpongePlugin
This is a simple trait that main classes should extend, allowing them to be used as implicit reference (like in the Task API). To use it, just make your main class extend from this trait.

# DataHolders
You can now update DataHolders (like ItemStack, Entity, Block etc...) like a Map:
```scala
val item = ...
item(Keys.AMOUNT) //item.get(Keys.AMOUNT).toScala
item(Keys.DISPLAY_NAME) = Text.of("Hello") //item.offer(Keys.DISPLAY_NAME, Text.of("Hello"))
