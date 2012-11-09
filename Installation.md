This page will show you how to download and install QuarterBukkit for your plugin.

The Download Package
====================

Download the package from [BukkitDev](http://dev.bukkit.org/server-mods/quarterbukkit/files) and extract it.

You should get the following files:

| File              | Description                                                 |
|-------------------|-------------------------------------------------------------|
| QuarterBukkit.jar | The main jar (put this in your classpath)                   |
| /Integration      | You have to use this classes for the integration, see below |
| /Source           | The Source-Code                                             |
| /JavaDoc          | The API Documentation with JavaDoc (you'll need this!)      |
| /Build            | All compiled classes                                        |

Integrate QuarterBukkit into your plugin
========================================

Simply put all classes from /Integration into a package of your plugin (I would use a util-package) and call QuarterBukkitIntegration.integrate() in your onLoad()-method This should look like this:

    @Override
    public void onLoad() {
    
        QuarterBukkitIntegration.integrate();
    
        // Your code here
    }

Then add QuarterBukkit to your softdepend-list in the plugin.yml. If you don't have this entry, simply add this line:

    softdepend: [QuarterBukkit]

And you're done! Now you can use all amazing QuarterBukkit-functions! See JavaDoc (Download Package) and [API-Page](API Overview) for more information.