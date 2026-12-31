---
description: "A func_particlevolume emits particles at random points inside a brush of any shape."
---
A `func_particlevolume` emits particles at random points inside a brush of any shape. It uses the same
Aurora scripts as an [`env_particle`](env_particle.md). The script controls how the particles move once
they appear, so they can leave the brush.

The brush is invisible and doesn't block anything. Players using OpenGL see the effect while the brush
is in view. Spectators, players who join later and anyone watching a demo see the current effect.

## Attributes

- **Name** (`targetname`) - The [use type](../guide/trigger-modes.md) determines whether a trigger
  turns the effect on or off. Without a name, the entity is always on. See
  [Common keys](common-keys.md#targetname)
- **Particle script** (`message`) - Sets the script, as a path from the game folder, such as `aurora/fireflies.aur`,
  at most 63 characters long. Players download the script and the sprites it names with the map
- **Density** (`density`) - Multiplies the main type's `sprayrate` by a factor from 0.01 to 100. The default
  is 1. The rate applies to the whole brush. Increase **Density** for larger brushes to keep the same
  spacing. Values above 1 also raise the script's `particles` limit, up to 2048

## Flags

- **Start On** (1) - An entity with a **Name** is on when the map starts. An entity without a name is always on

## Notes

- With **Move with**, the brush follows its parent. New particles inherit the brush's speed. Particles
  already in the air don't follow the brush
- The main particle stays at the brush's center. It's only visible if the main type has a `sprite`
- You can change **Particle script** and **Density** while the map runs with a
  [`trigger_changevalue`](trigger_changevalue.md) or a [`trigger_copyvalue`](trigger_copyvalue.md). With a new script,
  the effect starts again for every player. Players don't download a script that only the trigger names

## See also

- [Particles](../features/particles.md) - Aurora scripts and how to make them
- [`env_particle`](env_particle.md) - a particle effect that starts at one point

## Changes since 1.38

- `func_particlevolume` is new in SBO 2.4.3
