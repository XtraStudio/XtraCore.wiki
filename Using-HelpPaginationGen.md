## Using HelpPaginationGen

NOTICE: Page is outdated and will be moved to XtraCore-Docs later on.

HelpPaginationGen is designed to automate the generation of a help command list for your plugin. What this does, is it
searches the classpath for classes annotated with `@RegisterCommand` and gathers information from them such as their
aliases and their descriptions.

A typical class use of this would look like this:

```java
private HelpPaginationGen hpg;

@Listener
public void onInit(GameInitializationEvent event) {
    HelpPaginationGen hpg = new HelpPaginationGen(plugin);
    hpg.initializeList();
}

public HelpPaginationGen getPaginationGen() {
    return hpg;
}
```

Note that you __need__ to call the `HelpPaginationGen#initializeList()` method before you may do anything else with that
class.

This will generate a `PaginationList` with the default settings. Note that the `plugin` argument refers to the plugin
object itself, not the `PluginContainer`. If we want to get more custom, we can specify the title or the padding
into the constructor:

```java
HelpPaginationGen hpg = new HelpPaginationGen(plugin, Text.of(TextColors.GOLD, "My Plugin"), Text.of("="));
```

The first argument is the plugin object again. The second argument is the title of the `PaginationList`. The third
argument is the padding for the `PaginationList`. This should satisfy most needs, however if you want to get more custom,
the `PaginationList.Builder` is provided through the `HelpPaginationGen#paginationBuilder()` method.

### Defaults

The defaults for the `PaginationList` are as follows:

__Title:__ `Text.of(TextColors.GOLD, "Command List");`

__Padding:__ `Text.of("-=");`

__Contents:__
```java
String commandString = parentCommandAlias != null ? "/" + parentCommandAlias + " " + command.aliases()[0] : "/" + command.aliases()[0];
contents.add(Text.of(TextColors.GREEN, commandString, " - ", TextColors.GOLD, command.description()));
```
`parentCommandAlias` being the alias retrieved from the parent command, if this command was a child command. If this
command is not a child command, it is not used.

### Customizing

If you really want to get custom, the default contents are provided through the `HelpPaginationGen#contents()` method.
You may modify individual contents or append your own. If you wish to overwrite the default contents, the commands
that are used in the contents is provided through the `HelpPaginationGen#commands()` method. Through the set provided,
you can iterate through for the command aliases and descriptions.

### Building and Sending

Once the `HelpPaginationGen` class has been initialized and any custom settings (if desired) have been set, then you may
build the `PaginationList.Builder` using the `HelpPaginationGen#generateList()` method. If you wish to send the list
to a `MessageReceiver` instead of just building it, just use the `HelpPaginationGen#generateList(MessageReceiver)` method
instead.