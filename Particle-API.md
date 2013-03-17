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

There are also many methods for setting up