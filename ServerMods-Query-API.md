The ServerMods Query API (package `com.quartercode.quarterbukkit.api.query`) is a powerful tool for accessing the [Bukkit ServerMods API](http://wiki.bukkit.org/ServerMods_API) without having to worry about JSON or parsing.

Let's start with the most abstract classes.

Object Queries
==============

Object queries are queries which return an entire dto (data object) without much effort. Data objects are objects which only store other fields and don't provide any interactivity. You will see, using the object queries is extremely simple.

SearchQuery
-----------

The search query can be used to search for BukkitDev projects whose **slug** contains a given string (just normal search). The slug is the part in the BukkitDev url of a project which specifies the project (if your BukkitDev url is `http://dev.bukkit.org/server-mods/quarterbukkit`, `quarterbukkit` would be the slug).

A basic example of listing all projects with the slug `quarterbukkit` would be:

    List<Project> projects = new SearchQuery("quarterbukkit").execute();

If you don't like oneliners, you can also write the same thing on two lines:

    SearchQuery query = new SearchQuery("quarterbukkit");
    List<Project> projects = query.execute();

That's it! `projects` now contains all projects whose slug contains `quarterbukkit`. You could iterate over the list and access the properties of the projects by using the following methods:

    public int getId()
    public String getName()
    public String getSlug()
    public ProjectStage getStage()

Using the search query is equivalent to using the following server mods api call:

    https://api.curseforge.com/servermods/projects?search=<slug>