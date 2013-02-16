The updater is a simple class for creating updaters which keep your plugins up to date.
You have to create a class which extends Updater.

The Updater
===========

You simply can create a class whioch extends Updater. Here's an example for QuarterBukkit:

    public class QuarterBukkitUpdater extends Updater {
    
        public QuarterBukkitUpdater(Plugin plugin) {
        
            super(plugin, plugin, "quarterbukkit");
        }
    
        @Override
        protected String parseVersion(String title) {
        
            return title.replaceAll("QuarterBukkit ", "");
        }
    
        @Override
        protected void doInstall(File downloadedFile, CommandSender causer) throws IOException {
        
            extract(downloadedFile, "QuarterBukkit.jar", new File("plugins", "QuarterBukkit.jar"));
            downloadedFile.delete();
        }
    
    }

You can see three componets:
* In the super constructor, you define your plugin, the plugin for updating and the slug (say we have the url http://dev.bukkit.org/server-mods/quarterbukkit for the plugin for updating, "quarterbukkit" is the slug). You can update foreign plugins by using your plugin as first and the foreign plugin as second argument. If you want to install a plugin which isn't, simply use null for the update plugin (second argument).
* You implement a parseVersion()-method where your parse your plugin-title (the one you input as name when you upload a file to BukkitDev) to a version number which format equals the one of the `version:` in your plugin.yml. In this case, we only have to remove "QuarterBukkit " from the title. You should keep your versions simple!
* You implement a doInstall()-method where you have to do some after-download work. You may can extract files from a zip or rename them. In this case, we will extract a file in the downloaded zip (extract(), a useful method) and delete the zip after that. If you upload only JARs on BukkitDev, you maybe don't have to extract something and can use an empty doInstall(), but you can do everything in this method.

Get the Plugins
===============

You can also read the stored plugins:

    public Plugin getPlugin()

    public Plugin getUpdatePlugin()

Install
=======

Then you can create a new object of your class and call the following method (e.g. in onEnable()) to try an update/installation. An InstallException is thrown to the ExceptionHandler on fail. The method returns if the update was successful.

    public boolean tryInstall()

    public boolean tryInstall(CommandSender causer)

Get Latest Version
==================

You can get the latest published version of the update plugin on BukkitDev:

    public String getLatestVersion() throws IOException, XMLStreamException

    public String getLatestVersion(CommandSender causer) throws IOException, XMLStreamException

Check if new Version is avaiable
================================

You can also check if a new version of the update plugin is avaiable:

    public boolean isNewVersionAvaiable() throws IOException, XMLStreamException

    public boolean isNewVersionAvaiable(CommandSender causer) throws IOException, XMLStreamException

Post-Installation-Acitivity
===========================

You can define what should happen after the installation in this abstract method:

    protected boolean doInstall(File downloadedFile, CommandSender causer) throws IOException

You can throw an IOException if anything goes wrong (will go into an InstallException).

You can also use a useful method of the Updater: The extract()-method extracts a zip easily. For more information, see the JavaDoc.

    public void extract(File zip, String zipPath, File destinationFile) throws ZipException, IOException