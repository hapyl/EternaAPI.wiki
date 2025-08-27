# **ItemBuilder**
***A powerful item stack, with name, lore, enchants, and even clicks support!***

---

## Basic Item Creation
The most common use of ItemBuilder is creating custom items with a fancy name and lore to display something to a player.

> Create a basic diamond using:
```java
new ItemBuilder(Material.DIAMOND).build();
```

> Create a fancier diamond, with a custom name and lore:
```java
new ItemBuilder(Material.DIAMOND)
        .setName("Fancy Diamond")
        .addLore("A shiny rock.")
        .build();
```

> Crate an emerald with a green name and lore:
```java
new ItemBuilder(Material.EMERALD)
        .setName(ChatColor.GREEN + "Emerald")
        .addLore("A green emerald!")
        .build();
```

> [!TIP]
> You can use '&' as an alternative color code character.

> [!NOTE]
> The default name color is `ChatColor.DARK_GREEN`, while the default color for lore is `ChatColor.GRAY`.

---

## Special Lore Modes
Adding lore is cool and all, but doing so line by line is boring. Worry not, the ItemBuilder has built-in support for adding fancy lore!

### Smart Lore
Smart lore automatically wraps onto new line after reaching a certain number of characters, carrying the last color.

> Add a smart lore.
```java
new ItemBuilder(Material.DIAMOND)
        .addSmartLore("The is a smart lore, which will be automatically wrapped after a certain number of characters.")
        .build();
```

> Add a smart lore with a custom character limit, which is 10 in this example.
```java
new ItemBuilder(Material.DIAMOND)
        .addSmartLore("This is a smart lore with a custom character limit.", 10)
        .build();
```

> Add a smart lore with a custom character limit and a prefix.
> In this example each line will start with gold italic text appended bu one space.
```java
new ItemBuilder(Material.DIAMOND)
        .addSmartLore("This is a smart lore with a custom character limit and line prefix.", "&6&o ", 15)
        .build();
```

> [!WARNING]
> When prefix is used, it will be prepended to each new line (including the first line), and will override the last color.

### Text Block Lore
It is what is sounds like, you add text block string, where each new line will a new lore line.

> Add a text block lore, where the first line is gray `First line!` and the second line is red `Second red line, scary!`
```java
new ItemBuilder(Material.DIAMOND)
        .addTextBlockLore("""
                          First line!
                          &cSecond red line, scary!
                          """)
        .build();
```

> Add a text block line with a custom prefix and a character limit.
```java
new ItemBuilder(Material.DIAMOND)
        .addTextBlockLore("""
                          Text block lore example.
                          
                          &9Below the empty line!
                          """, "|", 15)
        .build();
```

> [!TIP]
> Text block also supports per-line prefixes via `;;` prefix.

> Add a text block, where the first line will be gray, the second line is empty and the third line is red italic.
```java
new ItemBuilder(Material.DIAMOND)
        .addTextBlockLore("""
                          &7;;This part will be gray on each wrapped line.
                          
                          &c&o;;This part will be red and italicised on each wrapper line.
                          """)
        .build();
```

> [!NOTE]
> Each text block line is internally rendered as "smart lore", so new text block lines will indicate manual `newline`.

---

## General Operations
General operations include adding enchants, changing the item amount, item mode, etc.

> Add a Sharpness III enchant to a Iron Sword:
```java
new ItemBuilder(Material.IRON_SWORD)
        .addEnchant(Enchantment.SHARPNESS, 3)
        .build();
```

> Changes the item amount to 32:
```java
new ItemBuilder(Material.IRON_SWORD)
                .setAmount(32)
                .build();
```

> Create an Item Sword with End Rod model:
```java
new ItemBuilder(Material.IRON_SWORD)
        .setItemModel(Material.END_ROD)
        .build();
```

> Create an edible Dirt:
```java
new ItemBuilder(Material.DIRT)
        .setData(
                DataComponentTypes.FOOD, FoodProperties.food()
                                                       .canAlwaysEat(true)
                                                       .nutrition(1)
                                                       .saturation(2.0f)
                                                       .build()
        );
```

> [!WARNING]
> Data uses Experimental features which might change or break in the future.

### Click Events
The builder also supports clicks, allowing adding fun abilities.

> [!NOTE]
> The events are stored based on `Key`, not the actual item. Meaning the key is required in the constructor, and items that share a key also share the click events.

> Create a Stick that will display aqua `You clicked!` message to the clicked player:
```java
new ItemBuilder(Material.STICK, Key.ofString("super_stick"))
        .addClickEvent(
                player -> player.sendMessage(ChatColor.AQUA + "You clicked!"),
                Action.RIGHT_CLICK_AIR, Action.RIGHT_CLICK_BLOCK
        )
        .build();
```

> Create a Diamond Block that cannot be placed:
```java
new ItemBuilder(Material.DIAMOND_BLOCK, Key.ofString("super_diamond"))
        .setName("Super Diamond")
        .setEventHandler(new ItemEventHandler() {
            @Override
            public void onBlockPlace(@Nonnull Player player, @Nonnull BlockPlaceEvent ev) {
                player.sendMessage(ChatColor.RED + "You cannot place super diamond!");
                
                ev.setCancelled(true);
            }
        })
        .build();
```

## Player Heads
Player heads are used for displaying a texture for... anything really, from GUI textures to custom item textures.

> Create a player head with Quartz texture and name:
```java
ItemBuilder.playerHeadUrl("658c8b56eb96c38702ca4a4d94a57cf815a231ba069c5259f4a5ce21a187cf26")
           .setName("Quartz")
           .build();
```

> [!IMPORTANT]
> The string used in the factory method is a direct link to `textures.minecraft.net`.

## Build Methods
Apart from `build()`, there are different build methods, based on your needs.

* `build()`
  * A general building method, applying click events (if they exist) and returning the `ItemStack`.
* `build(true)`
  * A general building method, with a boolean signaling to override the click events if they already exist for the same `Key`.
* `asIcon()`
  * Hides all the item flags, like `Can Place On` and `When In Main Hand` before calling `build()`.
* `toItemStack()`
  * Gets the `ItemStack` object without applying clicks events.
* `cleanToItemSack()`
  * Hides all the item flags, clears the name and lore and makes the item unbreakable before calling `toItemStack()`.