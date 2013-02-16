This page should show you the integrated exception-system in QuarterBukkit.
It's for catching exceptions like a command sender hasn't enough permissions to execute a command. The system sent an event to the handler which can maybe print an error message.

The Handler
===========

The exceptions are handled by an ExceptionHandler. It's recommended to create a new class `extends ExceptionHandler` and put the system into it. Here's an example:

    public class TestExceptionHandler extends ExceptionHandler {
    
        public TestExceptionHandler(Plugin plugin) {
        
            super(plugin);
        }
    
        @Override
        public void handle(GameException exception) {
        
            if (exception instanceof NoCommandPermissionException) {
                NoCommandPermissionException npException = (NoCommandPermissionException) exception;
                npException.getCauser().sendMessage("You need the permission " + npException.getPermission() + "!");
            }
        }

    }

This is only one example how to use the handler. You should catch every exception (if you use the component) and handle it. You see: It's highly customizable. You can do everything, like in a real catch()-block.

Every exception extends from the class GameException. There are many possible exceptions, and we add more in every component.

There are all game exeptions (the `---` means it extends from the class above it):

| Exception                          | Description                                                                  |
|------------------------------------|------------------------------------------------------------------------------|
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

How to register it
==================

The registration or unregistration of the ExceptionHandler is simple:

    QuarterBukkit.setExceptionHandler(ExceptionHandler exceptionHandler)
    
    QuarterBukkit.removeExceptionHandler(ExceptionHandler exceptionHandler)

Keep in mindn that you can only have one ExceptionHandler for every plugin. If you call setExceptionHandler(), you will override the old one.

Of course you can create your own GameExceptions and call them with the follwing method:

    QuarterBukkit.exception(GameException exception)

You should use it to make your plugin source more readable.