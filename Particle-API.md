We created the first particle system API in the Bukkit history! It's using fireworks for displaying the particles and it's not as customizable as regulary engine-tools, but: Particles on Bukkit without any client-modifications!

Particle System
===============

The ParticleSystem-class is the core of the API. There are many constructors for creating the system and filling it with values in one line:

    public ParticleSystem();

    public ParticleSystem(Location location);

    public ParticleSystem(ParticleDescription... descriptions);

    public ParticleSystem(List<ParticleDescription> descriptions);

    public ParticleSystem(Location location, ParticleDescription... descriptions);

    public ParticleSystem(Location location, List<ParticleDescription> descriptions);

We're going into the arguments later on.

There are also many methods for configuring your particle system. You can also change the properties in real-time while your animation is running!

Particle Description
--------------------

    public List<ParticleDescription> getDescriptions()
    public ParticleSystem setDescriptions(final ParticleDescription... descriptions)
    public ParticleSystem setDescriptions(final List<ParticleDescription> descriptions)
    public ParticleSystem addDescription(final ParticleDescription description)
    public ParticleSystem removeDescription(final ParticleDescription description)

You can mofify the particle description list with those methods.

There are also many constructors for the description as well:

    public ParticleDescription()

    public ParticleDescription(final ParticleShape shape)

    public ParticleDescription(final Color... colors)

    public ParticleDescription(final List<Color> colors)

    public ParticleDescription(final ParticleShape shape, final Color... colors)

    public ParticleDescription(final ParticleShape shape, final List<Color> colors)

ParticleDescriptions describe your particles. You can set colors, fade colors, shapes etc. There are getters, setters, add- and remove-methods for all of those properties, so this part will only explain the different ones.

### Shape

    public ParticleShape getShape()
    public ParticleDescription setShape(final ParticleShape shape)

The shape defines the arrangement of the particles in the world. There are currently 5 possible shapes:

| Shape      | Description                |
|------------|----------------------------|
| BALL_SMALL | A small default-like ball. |
| BALL_LARGE | A large default-like ball. |
| STAR       | A 3D-star.                 |
| BURST      | A bursty shape.            |
| CREEPER    | A creeper face.            |

### Colors

    public List<Color> getColors()
    public ParticleDescription setColors(final Color... colors)
    public ParticleDescription setColors(final List<Color> colors)
    public ParticleDescription addColor(final Color color)
    public ParticleDescription removeColor(final Color color)

The colors define the ... well ... colors of the particles. You can't control which color every particle has, but you can define as many as you want and they will mix nicely together.

### Fade Colors

    public List<Color> getFadeColors()
    public ParticleDescription setFadeColors(final Color... colors)
    public ParticleDescription setFadeColors(final List<Color> colors)
    public ParticleDescription addFadeColor(final Color color)
    public ParticleDescription removeFadeColor(final Color color)

The particles will fade to another colors after some seconds (not configurable). Here you can define those colors.

Start Location
--------------

    public Location getLocation()
    public ParticleSystem setLocation(final Location location)

The start location defines where the animation will start. If you don't create an animation, your particles will always spawn around this location.

Runs
----

    public int getRuns()
    public ParticleSystem setRuns(final int runs)

The run property defines the count of runs the particle system should emit particles. If you set it to -1 or lower, your animation will go on forever (until you cancel it).

Rate/Delay
----------

    public int getRate()
    public ParticleSystem setRate(final int rate)

The rate defines the delay between two runs in milliseconds. You can set it to any value you want (of course, 0 is not recommended for a large amount of runs).

Animation
---------

    public Vector getAnimation()
    public ParticleSystem setAnimation(final Vector animation)

The animation is a simple vector which defines the movement direction of the source location. The default value is 0, 0, 0, so your animation wont move.

Particle Spawner
----------------

    public ParticleSpawner getSpawner()
    public ParticleSystem setSpawner(final ParticleSpawner spawner)

The particle spawner is kind of the renderer for the particles. The default one is the `Default`