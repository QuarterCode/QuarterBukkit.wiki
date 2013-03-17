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

What this does is simple: You define a new ScheduleTask for the plugin `plugin`.

Then you can run your ScheduleTask. There are two methods:

    public ScheduleTask run(boolean sync, long delay)
    
    public ScheduleTask run(boolean sync, long delay, long period)

The sync-argument controls if the ScheduleTask should run in the Bukkit-Main-Thread (may interrupt the game) or in an other thread.
The delay and the period must be milliseconds.

You can also cancel a task with `cancel()` and check if a task is running with `boolean isRunning()`.
Furthermore, you can add a task to a ScheduleTask-Collection (maybe to a ScheduleGroup) by using:

    public ScheduleTask add(Collection<ScheduleTask> collection)

ScheduleGroup
=============

The ScheduleGroup extends from ArrayList<ScheduleTask> and adds the new method `cancel()` to cancel all ScheduleTasks.

You can add ScheduleTasks directly to a ScheduleGroup by using this method in ScheduleTask:

    public static ScheduleTask add(Collection<ScheduleTask> collection)