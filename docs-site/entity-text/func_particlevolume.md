---
description: "A func_particlevolume fills a brush of any shape with the particles of an Aurora script."
---
A `func_particlevolume` fills a brush of any shape with the particles of an Aurora script. It plays the same scripts
as an [`env_particle`](env_particle.md), but each new particle starts at a random place inside the brush. After that,
the particle moves as the script says, and it can leave the brush.

Each player's game draws the particles while the brush is in view, but only with the OpenGL renderer. Players who join
later, spectators and demos see the entity as it is at that moment. The brush itself is invisible and doesn't block
anything.

## Attributes

- **Name** (`targetname`) - Triggering the entity turns the particles on or off, as the
  [use type](../guide/trigger-modes.md) says. Without a name, the entity is always on. See
  [Common keys](common-keys.md#targetname)
- **Particle script** (`message`) - Sets the script, as a path from the game folder, such as `aurora/fireflies.aur`,
  at most 63 characters long. Players download the script and the sprites it names with the map
- **Density** (`density`) - Multiplies the `sprayrate` of the script's main type, from 0.01 to 100. The spray rate
  counts for the whole brush, so a bigger brush needs a higher density to look the same. Above 1, the script's particle
  limit (`particles`) grows with it, up to 2048. Default 1

## Flags

- **Start On** (1) - An entity with a **Name** is on when the map starts. An entity without a name is always on

## Notes

- If the entity moves with a parent (**Move with**), new particles start inside the moved and turned brush, with its
  speed. The particles that are already in the air don't follow it
- The particle of the main type stays in the middle of the brush, and it only shows if the main type has a `sprite`
- You can change **Particle script** and **Density** while the map runs with a
  [`trigger_changevalue`](trigger_changevalue.md) or a [`trigger_copyvalue`](trigger_copyvalue.md). With a new script,
  the effect starts again for every player. Players don't download a script that only the trigger names

## See also

- [Particles](../features/particles.md) - Aurora scripts and how to make them
- [`env_particle`](env_particle.md) - a particle effect that starts at one point

## Changes since 1.38

- `func_particlevolume` is new in SBO 2.4.3
