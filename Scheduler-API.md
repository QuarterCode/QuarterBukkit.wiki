This page should explain the improved Scheduler-API of QuarterBukkit.

ScheduleTask
=============

The ScheduleTask is a simple abstract class implements Runnable. It's for running, stopping and managing a Scheduler Task. Here's an example:

    new ScheduleTask(plugin) {
    
        @Override
        public void run() {
        
            // Your code here
        }
    }.run(true, 0, 100);

What this does is simple: You define a new ScheduleTask for the plugin `plugin` (there's also an empty constructor if you want to create a ScheduleTask binded to the QuarterCode-plugin, but that's not recommended).

Then you can run your ScheduleTask. There are two methods:

    public static ScheduleTask run(boolean sync, long delay)
    
    public static ScheduleTask run(boolean sync, long delay, long period)

The sync parameter means: Should the task being scheduled in the Bukkit-Main-Thread (true, recommended) or in another thread (false). The delay and the period must milliseconds.

You can also cancel a task with `cancel()` and check if a task is running with `boolean isRunning()`.
Furthemore, you can add a task to a ScheduleTask-Collection (maybe to a ScheduleGroup) by using:

    public static ScheduleTask add(Collection<ScheduleTask> collection)

ScheduleGroup
==============

The ScheduleGroup extends from ArrayList<ScheduleTask> and adds the new method `cancel()` to cancel all ScheduleTasks.

You can add ScheduleTasks directly to a ScheduleGroup by using this method in ScheduleTask:

    public static ScheduleTask add(Collection<ScheduleTask> collection)