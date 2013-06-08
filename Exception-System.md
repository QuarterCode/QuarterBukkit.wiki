This page should show you the integrated exception-system in QuarterBukkit.
It's for catching exceptions like a command sender hasn't enough permissions to execute a command. The system sends an event to the handler which can e.g. print an error message.

The Handler
===========

The exceptions are handled by exception listeners. Here's an example:

    public class TestExceptionHandler implements Listener {

        public TestExceptionHandler(Plugin plugin) {
        
            Bukkit.getPluginManager().registerEvents(this, pathbreaking.getPlugin());
        }

        @EventHandler
        public void internalException(final InternalException exception) {

            exception.getCause().printStackTrace();
        }

    }

This is only one example how to use the listener system. You should catch every exception (if you use the component) and handle it. You see: It's highly customizable. You can do everything, like in a real catch()-block.

Every exception extends from the class GameException. There are many possible exceptions, and we'll add more in every new component.

Those are all game exeptions (the `---` means it extends from the class above it):

| Exception                          | Description                                                                  |
|------------------------------------|------------------------------------------------------------------------------|
| InternalException                  | Something very internal (like reflection) went wrong.                        |
| NoPermissionException              | A CommandSender hasn't enough permissions to do something.                   |
| --- NoCommandPermissionException   | A CommandSender hasn't enough permissions to execute a command.              |
| NoCommandFoundException            | A command wasn't found after a CommandSender typed it in.                    |
| --- NoDefaultCommandFoundException | The default command wasn't found after a CommandSender tried to use it.      |
| InstallException                   | Something goes wrong while using the Updater (contains getCause()).          |
| NoConfigDatatpyeFoundException     | A datatype which is used in an HDL-decument wasn't found.                    |
| ConfigLoadException                | An error occurred while loading a config.                                    |
| ConfigSaveException                | An error occurred while saving a config.                                     |
| ConfigParseException               | A value from the config which should be parsed isn't valid.                  |
| ParseException                     | Something went wrong while installing a plugin via Updater (for Developers). |