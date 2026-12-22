---
description: "A func_prop_zone names an area of the map, where env_static and env_model props can show and an env_sky can have its own 3D sky."
---
A `func_prop_zone` gives an area of the map a name that three other entities can use. An [`env_static`](env_static.md)
or an [`env_model`](env_model.md) with this name in **Draw only in zones** shows only to players whose view is inside
the area. An [`env_sky`](env_sky.md) with this name in **Sky of these zones** is the 3D sky of the players there.

The zone isn't solid, and players never see it.

## Attributes

- **Name** (`targetname`) - Sets the name of the area. All `func_prop_zone` with the same name make one area, and a
  zone without a name does nothing

## Notes

- A zone is one box around all the brushes of the entity, so an area with another shape needs several
  `func_prop_zone` with the same name
- In a place without any zone, a player still sees the props and the 3D sky of the zones they were last in, so nothing
  changes in a small gap between two zones
- The view of a jumping player reaches 110 units above the floor, so a zone that ends lower has a gap above it
- A map can have 256 zones, and a prop can use up to 64 of them. A prop over these limits shows everywhere, and the
  server console says so
- Each zone takes one of the 512 model slots of the map, as every brush entity does
- The game removes the entity when the map starts, so you can't trigger or move a zone

## See also

- [`env_static`](env_static.md) - a model that each player's game draws by itself
- [`env_model`](env_model.md) - an animated model with an on and an off state
- [`env_sky`](env_sky.md) - the 3D sky of the map or of an area
- [3D sky](../features/sky.md) - how to give each area its own sky
