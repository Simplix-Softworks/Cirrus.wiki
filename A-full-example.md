# A full example
This example is written for the BungeeCord platform, but things are similar on Spigot.
## Creating the project
Set up your project as described in [Project setup](https://github.com/Simplix-Softworks/Cirrus/wiki/Project-setup). After that you will have a Maven (or Gradle) project and a plugin main class (and an plugin.yml file of course) annotated with `SimplixApplication`. Just like that:
```java
@SimplixApplication(name = "CirrusExample", version = "1.0", authors = "Exceptionflug", dependencies = {"SimplixCore", "Cirrus"})  
public class CirrusExamplePlugin extends Plugin {  
  
  @Override  
  public void onEnable() {  
    SimplixInstaller.instance().register(CirrusExamplePlugin.class, new DynamicCommandsSimplixModule(this), new DynamicListenersSimplixModule(this));
  }  
}
```
In this example I'm using SimplixCore's dynamic command registration for our test command.

## Our simple menu
Let's create our menu class from scratch. Our menu will be a simple single page menu that will be configurable. We will add an `ActionHandler` called `tnt`. To learn more about `ActionHandler`s check out: [Action Handlers](https://github.com/Simplix-Softworks/Cirrus/wiki/Action-Handlers).

The class should look like this:
```java
public class ExampleMenu extends AbstractConfigurableMenu<MenuConfiguration> {  
  
  public ExampleMenu(PlayerWrapper player, MenuConfiguration configuration) {  
    super(player, configuration, Locale.ENGLISH);  
  
    registerActionHandler("tnt", click -> {  
      topContainer().itemMap().remove(click.slot());  
      title("Hello, {viewer}");  
      build();  
      player().sendMessage("It simply works :)");  
      return CallResult.DENY_GRABBING;  
   });
 }  
}
```

## Opening our menu
We will use a command to show our freshly created menu. We will create a new command class for that and annotate it with `Component`. Our module for the command needs to be the `DynamicCommandsSimplixModule`. It is necessary to use dependency injection here because we need to obtain the instances of `MenuBuilder` and `ConfigurationFactory`. Our class should look like this:
```java
@Component(DynamicCommandsSimplixModule.class)  
public class TestCommand extends Command {  
  
  private final MenuBuilder menuBuilder;  
  private final ConfigurationFactory configurationFactory;  
  
  @Inject
  public TestCommand(MenuBuilder menuBuilder, ConfigurationFactory configurationFactory) {  
    super("test");  
    this.menuBuilder = menuBuilder;  
    this.configurationFactory = configurationFactory;  
  }  
 
  public void execute(CommandSender sender, String[] args) {  
    if (sender instanceof ProxiedPlayer) {  
      ProxiedPlayer p = (ProxiedPlayer) sender;  
      new ExampleMenu(Converters.convert(p, PlayerWrapper.class), configurationFactory.loadFile("plugins/Cirrus/example.json")).open(menuBuilder);  
    } 
  }  
}
```
After that you can compile and package your plugin to test it on the server. When executing the `/test` command on your server, you will see the generated default configuration of the menu. Close the menu and let's get started to configure the menu.

## Configuration
Open the freshly created plugins/Cirrus/example.json in IntelliJ or any other text editor. If you are using the Cirrus Tooling plugin for IntelliJ, this will look like that: ![IntelliJ Cirrus Tooling](https://img.exceptionflug.de/idea64_3HwA1ZZM1E.png)

Let's move to the `items` section of the json file. Let's change the default item to a TNT block by setting it's `itemType` to `TNT`. After that we will also set the `actionHandler` to `tnt`. The item should now look like this:
```json
{  
  "itemType": "TNT",  
  "displayName": {  
    "en": "§6Example Item",  
    "de": "§6Beispielitem"  
  },  
  "lore": {  
    "en": [  
      "§7Hello §6{viewer}§7,",  
      "§7this is an example item to show",  
      "§7how Cirrus menus and items are configured."  
    ],  
    "de": [  
      "§7Hallo §6{viewer}§7,",  
      "§7das ist ein Beispiel, um zu zeigen",  
      "§7wie man Cirrus Menüs und Items konfiguriert."  
    ]  
  },  
  "amount": 1,  
  "actionHandler": "tnt",  
  "actionArguments": [],  
  "slots": [13],  
  "nbt": {  
  "SkullOwner": "Exceptionflug"  
  }  
}
```

After saving the file reopen the menu ingame. You will see that our skull is now a TNT block. By clicking the TNT block, our menu title changes to greet you.

Congratulations. You have created your first own menu using Cirrus.
