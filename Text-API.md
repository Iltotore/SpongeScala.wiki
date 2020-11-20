SpongeScala provides multiple features to manipulate Sponge's Text.

# Using StringContext
SpongeScala provides a custom `StringContext#c` method to create Text objects. It behaves like the `StringContext#s` method but automatically applies given colors and styles:
```scala
c"${BLUE}FR${WHITE}AN${RED}CE"

/*
Without SpongeScala:

Text.builder("FR").color(BLUE)
  .append(Text.builder("AN").color(WHITE).build)
  .append(Text.builder("CE").color(RED).build)
  .build
*/
```

# Using ScalaBuilder's DSL
To create complexe Texts, you'll need to use a builder. Here is an alternative builder more aspect-oriented:
```scala
def url(link: String): URL = try {
  new URL(link)
} catch {
  case e: MalformedURLException => throw e
}

val txt: Text = new text.Builder("[Here is a link]") {
  color = AQUA
  style = BOLD and UNDERLINE
  hoverAction = new HoverAction.ShowText(c"${AQUA}Click me <3")
  clickAction = new ClickAction.OpenUrl(url("https://github.com/Iltotore/SpongeScala"))
}
```