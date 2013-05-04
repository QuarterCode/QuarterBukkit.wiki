The cuboid class represents a cuboid between to different locations saved as vectors.

The cuboid can't get modified after construction, so it's final. You can only read values in different ways.

All constructors delivers their cooridnates to `Cuboid(double x1, double y1, double z1, double x2, double y2, double z2)` which sorts them to a larger and a smaller vector. This will lose the original locations, but you can work better with the data later on.

Here's an example how the sorting works: We have two locations with the coordinates `5, 10, 7` and `12, 6, 18`, the vectors will be the larger one `12, 10, 18` and the smaller one `5, 6, 7`.

Constructors
============

You can create a new cuboid with three constrcutors which are all using the same technique: They are sorting the two given locations them to a larger and a smaller vector. This will lose the original locations, but you can work better with the data later on.

    public Cuboid(double x1, double y1, double z1, double x2, double y2, double z2)
    public Cuboid(Vector vector1, Vector vector2)
    public Cuboid(Location location1, Location location2)

Getters
=======

The object is final, so there're only getters and some utility-methods. Let's begin with the getters:

    public Vector getVector1()
    public Vector getVector2()

Those methods will return the larger vector (1) and the smaller one (2).

    public double getX1()
    public double getY1()
    public double getZ1()
    public double getX2()
    public double getY2()
    public double getZ2()

Those methods will return the x-, y- and z-coordinates for the larger vector (1) and the smaller one (2).

    public double getBlockX1()
    public double getBlockY1()
    public double getBlockZ1()
    public double getBlockX2()
    public double getBlockY2()
    public double getBlockZ2()

Those methods will return the x-, y- and z-coordinates rounded to block-values for the larger vector (1) and the smaller one (2).

    public double getXDistance()
    public double getYDistance()
    public double getZDistance()

Those methods will return the distance between the two coordinates (you can use this to get the distance between the two walls).

    public double getBlockXDistance()
    public double getBlockYDistance()
    public double getBlockZDistance()

Those methods will return the distance between the two coordinates rounded to block-values (you can use this to get the distance between the two walls).

    public Vector getCenter()
    public Vector getBlockCenter()

Those methods will return the center point of the cuboid, also rounded to a block location.

Utility
=======

However, there're also some avaiable utility methods for the cuboid.

    public boolean intersects(double x, double y, double z)
    public boolean intersects(Vector vector)
    public boolean intersects(Location location)

This will return if a given point is inside the cuboid.