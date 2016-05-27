# Using HelpPaginationGen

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