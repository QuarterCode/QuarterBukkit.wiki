The command system is simple, but you can create complex commands and use advanced features.
It's for creating commands like `/yourplg` which should maybe show the help page, or even complex ones like `/yourplg help 3` to show the third help page.

Commands
========

The structure of the commands is simple:

    /command label argument1 argument2 ...

We will call the parts how they're written above.
Of course there are other possibilities to call commands:

    /command
    /command label

In the first case, the command would be called without a label or arguments ("default command"). I the second case, there is a label, but no arguments. This is also possible.

The CommandExecutor
===================

The command system is using the CommandExecutor-interface from bukkit, so it's easy to understand. You can create how many CommandExecutors you want (they're independent objects) for every command.
Let's start with two examples how to register the CommandExecutor from your onEnable()-method in your main plugin class. Of course you have to define a command in the plugin.yml before:

    commands:
        testcommand:
            usage: /<command>
            description: Here's some command description ...

You can create a normal Bukkit-Command, so you can use aliases etc.

After that you have to insert some code into your onEnable()-method. There is this way to do it:
    
    CommandExecutor commandExecutor = new CommandExecutor(this, "testcommand");

The second argument is a vararg. You can define unlimited commands. If you want to use setCommandExecutor in PluginCommand, you have to use it like this:

    CommandExecutor commandExecutor = new CommandExecutor(this);
    Bukkit.getPluginCommand("testcommand").setExecutor(commandExecutor);
    Bukkit.getPluginCommand("testcommand").setTabCompleter(commandExecutor);

See JavaDoc for more information about it.

The CommandHandler
==================

The CommandHandler is a simple interface you have to implement. A CommandHandler represents a command after /testcommand (e.g.) and can only execute that one command.

It is recommended to create a new class for every command.
If you implemented CommandHandler into a class, you have to create the following methods:

    public CommandInfo getInfo()
    
    public void execute(Command command)

The getInfo()-method should return a CommandInfo-object. Here's the constructor:

    public CommandInfo(boolean ignoreCase, String parameterUsage, String description, String permission, String... labels)

| Parameter      | Description                                                                             |
|----------------|-----------------------------------------------------------------------------------------|
| ignoreCase     | Should the CommandExecutor ignore the case of the label.                                |
| parameterUsage | How to use the parameters of the command (null if you can't use parameters).            |
| description    | A short description what the command does.                                              |
| permission     | The permission you need to execute the command.                                         |
| labels         | All labels a user can use for the command (use <empty> if you want the command can be executed with no label, e.g. /command). You can define unltimited labels via vararg.                       |

The Command-object while executing can return the following informations (they should be self-explanatory):

    public CommandSender getSender()
    public String getGlobalLabel()
    public String getLabel()
    public String[] getArguments()

You can manage the CommandHandlers of a CommandExecutor with the following methods (in CommandExecutor):

    public List<CommandHandler> getCommandHandlers()
    public CommandHandler getCommandHandler(String label)
    public boolean containsCommandHandler(CommandHandler commandHandler)
    public boolean containsCommandHandler(String label)
    public void addCommandHandler(CommandHandler commandHandler)
    public void removeCommandHandler(CommandHandler commandHandler)
    public void removeCommandHandler(String label)

For more information use the JavaDoc.