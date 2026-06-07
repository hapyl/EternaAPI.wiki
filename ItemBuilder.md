# ItemBuilder

> A builder for `ItemStack` with great customization.


## Creating a simple item stack

```java
final ItemBuilder builder = new ItemBuilder(Material.DIAMOND);
builder.setName(Component.text("Shiny Diamond", NamedTextColor.AQUA));
builder.addLore(Component.text("It's a shiny diamond!"));
            
final ItemStack itemStack = builder.build();
```

<img width="378" height="84" alt="item_builder_1" src="https://github.com/user-attachments/assets/d7507ad6-db27-40bd-83b2-4ac49f5caa6d" />


---

## Different build operations

By default, a simple `ItemBuilder#build()` will suffice, but there are multiple useful operations.

* `ItemBuilder#asItemStack()` - creates an item stack copy of the underlying item stack, does not register functions.
* `ItemBuilder#asIcon()` - unsets all item components and creates an item stack copy of the underlying item stack, does not register functions.
* `ItemBuilder#build(true)` - finalized the item stack and **overrides** any existing functions with given `Key`.