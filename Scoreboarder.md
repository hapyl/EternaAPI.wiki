### Read JavaDocs [here](https://hapyl.github.io/javadocs/eternaapi/me/hapyl/spigotutils/module/scoreboard/Scoreboarder.html).

## Examples of how to use this module:

### Create Scoreboarder:

```java
new Scoreboarder("My Scoreboard");
```

### Add lines:

```java
scoreboarder.addLine("First Line");
scoreboarder.addLine("Second Line");
```

You can also add lines in bulk:

```java
scoreboarder.addLines("First Line", "Second Line", "Third Line");
```

After modifying lines, you **must** update them to recalculate positions.

### Update lines:
```java
scoreboarder.updateLines();
```

Finally, show scoreboard to a player:

```java
scoreboarder.addPlayer(player);
```