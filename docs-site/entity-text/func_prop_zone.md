---
description: "A func_prop_zone marks an area in your map, so the props and the 3D sky you set for it only show to the players inside it."
---
A `func_prop_zone` marks an area in your map, so the props and the 3D sky you set for it only show to the players inside
it. Put the zone's name in **Draw only in zones** on an [`env_static`](env_static.md) or [`env_model`](env_model.md) to
only show the model inside the area, or in **Sky of these zones** on an [`env_sky`](env_sky.md) to give the area its own
3D sky. See [Prop zones](../../guides/prop-zones.md) for setups you can build step by step.

The zone isn't solid, and players can't see it.

## Attributes

- **Name** (`targetname`) - Sets the zone's name, which you put in **Draw only in zones** or **Sky of these zones**.
  Every `func_prop_zone` with the same name counts as one area, and a zone without a name does nothing

## Notes

- A zone is always a single box around all of its brushes, so an area with a different shape needs several
  `func_prop_zone` with the same name
- When a player walks from one zone into another, the props and the 3D sky switch instantly, without a fade. Where two
  zones overlap, players see the props from both
- In a gap between two zones, players keep the props and the 3D sky from the last zone they were in. Before they enter
  their first zone, they see every prop and the map's 3D sky
- A jumping player's eyes reach about 110 units above the floor, so players can jump out of a zone that is lower than
  that
- You can use any texture on the brush, such as `AAATRIGGER`, because the game never draws it
- A map can have up to 256 zones, and a single prop can use up to 64 of them. Props over these limits show everywhere,
  and the server console tells you
- With `developer 1` set in the console, the console tells you when **Draw only in zones** or **Sky of these zones** has
  a name that no zone uses. If none of a prop's zones exist, it shows everywhere, and if none of an `env_sky`'s zones
  exist, it never shows
- Each zone takes one of the map's [511 model slots](../basics/custom-content.md#precache-limits), like any other brush
  entity
- The game removes the entity when the map starts, so you can't trigger or move a zone

## See also

- [`env_static`](env_static.md) - a model that each player's game draws by itself
- [`env_model`](env_model.md) - an animated model with an on and an off state
- [`env_sky`](env_sky.md) - a 3D sky for the whole map or a single area
- [Prop zones](../../guides/prop-zones.md) - setups for props and skies, step by step
- [3D sky](../features/sky.md) - how to build a sky room

## Changes since 1.38

- New entity `func_prop_zone`: a special brush entity used with `env_static`, `env_model` and `env_sky` to show only to players inside the area
