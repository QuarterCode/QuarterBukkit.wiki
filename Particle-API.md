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

There are also many methods for configuring your particle system:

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