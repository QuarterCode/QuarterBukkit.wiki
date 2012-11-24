============================================================
This Feature is currently PAUSED (Broken), you can't use it!
============================================================

QuarterBukkit contains a lot of stuff to fix the problem that you only use the Bukkit-API from the Bukkit-Main-Thread. If you want to execute API methods that uses that stuff in external threads, this page will help you!

WrongThreadAction
=================

You can choose what to do if the current thread isn't the Bukkit-Main-Thread:

| WrongThreadAction | Description                                      |
|-------------------|--------------------------------------------------|
| EXCEPTION         | Throw an exception.                              |
| WAIT              | Call the method later in the Bukkit-Main-Thread. |
| IGNORE            | Ignore the problem and continue running.         |

QuarterBukkit-Methods
=====================

If you call QuarterBukkit-API-Methods, you may notice the WrongThreadAction-parameter. You can let the method know what to do if the current thread isn't the Bukkit-Main-Thread. You can use all WrongThreadActions here.

Your Methods
============

It's easy to use the QuarterBukkit-Thread-Fix in your own methods. Here's an example:

    private void doThis(String arg1, int arg2) {
    
         ThreadUtil.check(WrongThreadAction.WAIT, ThreadUtil.getMethod(getClass(), "doThis", String.class, int.class), this, arg1, arg2);
    
        // Your code here
    }

To understand what this does, here's a more abstract snippet:

     ThreadUtil.check(WRONG_THREAD_ACTION, ThreadUtil.getMethod(CLASS, "METHOD_NAME", PARAMETER_CLASSES), REFLECTION_OBJECT, PARAMETERS);

| Parameter           | Description                                               |
|---------------------|-----------------------------------------------------------|
| WRONG_THREAD_ACTION | What do to if the thread isn't the Bukkit-Main-Thread.    |
| CLASS               | The class where the method is in.                         |
| METHOD_NAME         | The name of the method.                                   |
| PARAMETER_CLASSES   | The classes of the parameters in the right order.         |
| REFLECTION_OBJECT   | The reflection object (this for object, null for static). |
| PARAMETERS          | The parameters in the right order.                        |

You see, you need an own method for the Thread-Fix. If you don't wnat that and also don't want to use the `WAIT`-Action, you can simply write:

    ThreadUtil.check(WRONG_THREAD_ACTION);

But if you try to use `WAIT` with this method, you will get an exception.