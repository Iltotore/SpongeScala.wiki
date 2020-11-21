SpongeScala provides a micro-DSL to make Sponge tasks look like scala statements. It also provides support for FiniteDurations.

Here is an example of custom task:
```scala
runnableTask {
  //Code
} after 5.seconds each 1.second submit plugin

/*
Without SpongeScala:

Task.builder()
  .execute(() => code)
  .delay(100) //5 seconds = 100 ticks
  .interval(20) //1 second = 20 ticks
  .submit(plugin)
*/
```

The SpongeTask object also provides some pre-made statements like `synchronize` a vanilla-synchronized task with 1 tick delay:
```scala
synchronize {
  //Code
}
```
It requires an implicit instance of your Main class to run the task.