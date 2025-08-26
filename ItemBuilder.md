# ItemBuilder
*A powerful item stack creator, with click support.*

---

### Basic Item Creation

```java
// Create a basic diamond
new ItemBuilder(Material.DIAMOND).build();
```


```java
// Create a fancier diamond
new ItemBuilder(Material.DIAMOND)
        .setName("Fancy Diamond")
        .addLore("A shiny rock.")
        .build();
```

> [!TIP]
> You can use '&' as an alternative color code character.

```java
// Create an emerald with green name
new ItemBuilder(Material.EMERALD)
        .setName("&aEmerald")
        .addLore("A green emerald!")
        .build();
```

> [!NOTE]
> The default name color is `ChatColor.DARK_GREEN`, while the default color for lore is `ChatColor.GRAY`.


---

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
