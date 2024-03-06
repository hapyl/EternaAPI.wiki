### Read JavaDocs [here](https://hapyl.github.io/javadocs/eternaapi/me/hapyl/spigotutils/module/command/SimpleCommand.html).

## Examples of how to use this module:

### Create SimpleCommand:

```java
public class MyCommand extends SimpleCommand {
    public MyCommand() {
        super("mycommand");
    }

    @Override
    protected void execute(CommandSender sender, String[] args) {

    }
}
```

### Register command:

> In you main class, in onEnable() method.

```java
final CommandProcessor processor = new CommandProcessor(this);

processor.registerCommand(new MyCommand());
```

That it, basic command is done!

### Add tab-completer:

```java
public class MyCommand extends SimpleCommand {
    public MyCommand() {
        super("mycommand");
    }

    @Override
    protected void execute(CommandSender sender, String[] args) {

    }

    @Nullable
    @Override
    protected List<String> tabComplete(CommandSender sender, String[] args) {
        return List.of("foo", "bar");
    }
}
```

There is no need to register tab-completer, it is done automatically.

### Player Command

```java
public class MyPlayerCommand extends SimplePlayerCommand {
    public MyPlayerCommand() {
        super("myplayercommand");
    }

    @Override
    protected void execute(Player player, String[] args) {
        player.sendMessage("You're a player! :O");
    }
}
```

Player Command is, well, a command that only players can execute.


### Completer Values

Completer Values automatically adds tab-completer for you. It is a simple way to add tab-completer to your command.

> In constructor of you command:

```java
addCompleterValues(1, "foo", "bar");
```

This will add 'foo' and 'bar' as tab-completer for the first argument.

**Keep in mind index index starts at 1.** 

So 1 here will be first argument after /mycommand (HERE)**

### Completer Handler

Completer Handler is sort of reactive argument completer. As example:

```java
addCompleterHandler(1, (player, arg) -> {
                if (arg.equalsIgnoreCase("foo")) {
                    return "&aFoo yourself!";
                }
                else if (arg.equalsIgnoreCase("bar")) {
                    return "&9Bar yourself!";
                }

                return "&cInvalid argument!";
            });
```

The code below will append "Foo yourself!" or "Bar yourself!" to the first argument if it is "foo" or "bar". If it is not, it will append "Invalid argument!".

![image](https://user-images.githubusercontent.com/23381135/230162886-f76700c7-8b7c-44eb-a304-97e7c1979b34.png)

![image](https://user-images.githubusercontent.com/23381135/230163035-48a412cb-ea8d-4592-80ed-3710ec29aea3.png)

![image](https://user-images.githubusercontent.com/23381135/230163136-8ceab54b-b6a9-4995-ac26-b51477249c55.png)

Keep in mind though, this is still a completer, so if player tabs it and sends in chat, they will be kicked from the server.

Still, a cool way to add some extra info to your command.

Real life example (From MapMakerUtilitiesReloaded):

![image](https://user-images.githubusercontent.com/23381135/230163349-5980b852-c928-4095-bf79-ace665c6db7e.png)
