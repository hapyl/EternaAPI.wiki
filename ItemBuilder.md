### Read JavaDocs [here](https://hapyl.github.io/javadocs/eternaapi/me/hapyl/spigotutils/module/inventory/ItemStackBuilder.html).

## Examples of how to use this module:

### Create Item Builder:

```java
new ItemBuilder(Material.DIAMOND).build();
```

or use static method:

```java
ItemBuilder.of(Material.DIAMOND).build();
```

### Add name or lore to an item:

```java
ItemBuilder.of(Material.DIAMOND)
        .name("Diamond")
        .lore("A shiny rock")
        .build();
```

Both name and lore supports '&' as color char.
> Name color defaults to GREEN (&a) and lore to GRAY (&7)

### Add click events to an item:

> In order for click events to work, an item must have unique ID. These items should also be a constant.

```java
final ItemStack MAGIC_STICK = new ItemBuilder(Material.STICK, "magic_stick")
        .setName("Magic Stick")
        .addLore("Click to cast a spell!")
        .addClickEvent(player -> {
            player.sendMessage("You clicked the stick!");
        })
        .build();

player.getInventory().addItem(MAGIC_STICK);
```

This will send "You clicked the stick!" to the player when they click with the stick.
