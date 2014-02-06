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

FilesQuery
----------

The files query can be used to list all files of a BukkitDev project which are currently avaiable and not deleted. In order to create a files query, you need to provide the id of the project whose files you want to retrieve.

A basic example of listing all files of a project whose project id is `47006` (QuarterBukkit):

    List<ProjectFile> files = new FilesQuery(47006).execute();

Or the longer version:

    FilesQuery query = new FilesQuery(47006);
    List<ProjectFile> files = query.execute();

The resulting `ProjectFile` objects have the following properties:

    public int getName()
    public ReleaseType getReleaseType()
    public URL getLocation()
    public String getFileName()

    public String getVersion()

Using the search query is equivalent to using the following server mods api call:

    https://api.curseforge.com/servermods/files?projectids=<projectId>

### Parsing the Version

As you may have noticed, we emphasized the `version` property somehow. The reason is that the files query doesn't automatically retrieve the version because it simply isn't possible. There is no version field or something like that when uploading a file to BukkitDev. That means that the version field is `null` if you don't parse the version yourself.

You can do that by writing a simple `VersionParser` which takes an uncompleted `ProjectFile` objects without the version property and returns the version that file would have. You can then pass the version parser to the files query which uses its information in order to set the version field.

Here's an example of a simple version parser which uses the file title for parsing the version. As you probably now, the files of QuarterBukkit have a title like `QuarterBukkit <version>` (e.g. `QuarterBukkit 1.1.2`). The parser takes that title and just removes the `QuarterBukkit` in front of it (notice the space after `QuarterBukkit`):

    List<ProjectFile> files = new FilesQuery(47006, new VersionParser() {

        @Override
        public String parseVersion(ProjectFile file) {

            return file.getName().replace("QuarterBukkit ", "");
        }
    }).execute();

Or the longer version:

    VersionParser versionParser = new VersionParser() { ... };
    FilesQuery query = new FilesQuery(47006, versionParser);
    List<ProjectFile> files = query.execute();