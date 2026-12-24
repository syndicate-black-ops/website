---
description: "An env_sky turns on a 3D sky: where the map's sky brushes use the env_sky texture, players see a small sky room of the map instead."
---
An `env_sky` turns on a 3D sky. Where the sky brushes of the map use the `env_sky` tool texture, every player sees a
small sky room of the map instead, drawn from the point where the `env_sky` stands and turned the way the player
looks.

## Attributes

- **Name** (`targetname`) - Triggering the entity makes it the 3D sky of the map, and a trigger with the
  [use type](../guide/trigger-modes.md) Off turns the 3D sky off. See [How it works](#how-it-works) and
  [Common keys](common-keys.md#targetname) for more details
- **Sky of these zones** (`zones`) - Makes the entity the 3D sky of an area instead of the whole map. Set the names of
  one or more [`func_prop_zone`](func_prop_zone.md), split by spaces, and every player whose view is inside one of them
  sees this sky. See [A sky for each area](#a-sky-for-each-area) for more details
    - If you leave this key empty, the entity is the 3D sky of the whole map while it is on
- **Parallax scale** (`frags`) - Sets how the sky moves when the player moves. With a number N from 1 up to 255, the
  point the sky is seen from moves 1/N of the distance between the player and the point `0 0 0` of the map, so the
  sky room is a model of the map around that point at a scale of 1 to N. With 0, the sky stays in place, like a 2D
  skybox
- **Sky fog color** (`rendercolor`) - Sets the color of the sky fog, as red, green and blue from 0 up to 255. It is
  only used when **Sky fog density** is above 0
- **Sky fog density** (`density`) - Gives the sky room a fog of its own, which works like the density of
  [`env_fog`](env_fog.md) but over the distances of the sky room, so a sky room built at 1/16 scale needs about 16
  times the density of the map for the same look. You can type any value from 0 up to 0.01, and 0, a negative value
  or a value above 0.01 gives no sky fog, which is the default
- **Skybox fog** (`fogskybox`) - Sets how much the sky fog covers the 2D skybox behind the sky room. Partial, the
  default, tints the skybox so its picture still shows, Full fogs it as if it were 2048 units away, so far scenery
  fades into the fog color, and None leaves it clear
    - None (0)
    - Partial (1)
    - Full (2)

## Flags

- **Start off** (1) - The entity isn't the 3D sky of the map, or of its zones, when the map starts
- **Activator only** (2) - Triggering the entity changes the 3D sky only for the player who triggered it. See
  [A sky for one player](#a-sky-for-one-player) for more details

## How it works

You put the `env_sky` in a sky room that you close with `sky` brushes, and you give the sky faces of the playable
map the `env_sky` tool texture. Faces with the normal `sky` texture still show the 2D skybox. Rain and snow fall
under `env_sky` faces as they do under `sky`.

The entities in the sky room are part of the sky, so moving clouds made with a
[`func_conveyor`](func_conveyor.md), sprites, a [`func_rotating`](func_rotating.md), trains and models such as an
[`env_model`](env_model.md), a [`cycler`](cycler.md) or monsters are drawn in the 3D sky, at their scale and lit by
the sky room, and never where they really are. An entity that comes into the sky room after the start shows in the
sky within a second. An [`env_static`](env_static.md) with the **In the 3D sky** flag is drawn there too, with no
network traffic, and on maps with several sky rooms, it only shows in the sky of its own room. Beams and lasers,
[`point_worldtext`](point_worldtext.md), [`env_particle`](env_particle.md) effects, weather and players in the sky room
are not drawn.

Only one `env_sky` at a time is the 3D sky of the whole map, and when the map starts, it is the first one without
**Start off**, **Activator only** and **Sky of these zones**. Triggering another `env_sky` makes it the 3D sky of the
map and turns off the one that was on, while triggering the one that is on with the use type Off, or removing it, turns
the 3D sky off. Players who join later get the 3D sky that is on.

The fog of the map, from [`env_fog`](env_fog.md) or an [`env_fogzone`](env_fogzone.md), never reaches the sky room,
because its distances would wash out a sky room built at a small scale. Instead, each `env_sky` can have a sky fog of
its own, set with **Sky fog color** and **Sky fog density**, which fogs the brushes, entities and props of the sky
room by their distance from the `env_sky` point, and **Skybox fog** sets how much of it also covers the 2D skybox
behind them, so far scenery fades into the sky. Since every `env_sky`
has its own sky fog, switching to another `env_sky` also switches to its fog.

![Walking sideways in the showcase courtyard: the walls and the tower slide past, the 3D skyline barely moves](../../assets/img/clips/sky-parallax.webp)

*The walls slide past while the 3D skyline barely moves*

## A sky for each area

With **Sky of these zones**, players in different areas of the map see different 3D skies at the same time. Each area is
covered by [`func_prop_zone`](func_prop_zone.md) brushes, and its `env_sky` has their names. Nothing has to be
triggered, so a player who walks, teleports or spawns into the area sees its sky at once. The view that counts is the
player's own, or the one of a [`trigger_camera`](trigger_camera.md) while they look through it. For a spectator, it is
the view of the player they watch, or their own camera.

At the border between two zones, the sky changes at once. In a zone that no `env_sky` names, a player sees the 3D sky of
the map. In a place without any zone, a player keeps the sky of the zone they were last in until they enter another zone
or spawn again, so the sky doesn't change in a gap between two zones. If only one area of a map has its own sky, all
other places need zones too, with any other name. Without them, players keep the sky of the area after they leave it.

An `env_sky` with **Sky of these zones** is never the 3D sky of the whole map. Triggering it turns it on or off for its
zones, and while it is off, players there see the 3D sky of the map. The flag **Activator only** has no effect on it.
Where the zones of two `env_sky` overlap, players see the one that comes first in the entity list of the map.

See [Prop zones](../../guides/prop-zones.md) for a setup you can build step by step.

## A sky for one player

With the **Activator only** flag, triggering the `env_sky` with the use type On or Toggle gives this sky to the player
who triggered it, and Off gives them the 2D skybox. Nothing changes for the other players. A trigger from something
that isn't a player, such as a timer, does nothing, and such an `env_sky` is never the 3D sky of the whole map.

A player keeps this sky until they trigger another `env_sky` with the **Activator only** flag or spawn again, because
every spawn starts with the 3D sky of the map. Spectators see the sky of the player they watch. While a player is in a
zone with its own sky, they see the sky of the zone.

## Notes

- Every entity in the sky room is sent to every player in each update, as if it were in their view
- A map without an `env_sky`, or with none that is on, sends the same as a map without a 3D sky
- 3D skies are only supported on the hardware renderer. With the software renderer, the `env_sky` areas show the 2D
  skybox
- While a player records a demo or plays one, the `env_sky` areas show the 2D skybox
- The map needs a full compile with VIS, because without it the game can't tell the entities of the sky room from the
  entities of the playable map
- If [`trigger_changevalue`](trigger_changevalue.md) or [`trigger_copyvalue`](trigger_copyvalue.md) changes the
  parallax scale, the sky fog or the position of the entity while it is the sky, every player sees the change at
  once. See [Changing keys](../guide/changing-keys.md)
- **Sky of these zones** is read when the map starts, so changing it later does nothing
- A map can have 32 `env_sky` with **Sky of these zones**, and any others never show

## See also

- [3D sky](../features/sky.md) - how to build the sky room
- [Prop zones](../../guides/prop-zones.md) - a 3D sky for each area, step by step
- [`func_prop_zone`](func_prop_zone.md) - names an area for **Sky of these zones**
- [`env_fog`](env_fog.md) - fog over the whole map

## Changes since 1.38

- `env_sky` is new in SBO 2.0.0
- New in SBO 2.1.0: the entities in the sky room are drawn in the 3D sky
- `env_static` has a new In the 3D sky flag, which shows the model in the sky room of an `env_sky` without any network
  cost
- `env_sky` has new Sky fog color, Sky fog density and Skybox fog keys, which give the sky room of a 3D sky its own fog, while the map's fog stays out of it
- `env_sky` has a new Sky of these zones key, which gives each `func_prop_zone` area its own 3D sky. Players see the 3D
  sky of the area they are in, no trigger needed
- `env_sky` has a new Activator only flag, which changes the 3D sky only for the player who triggered it, until they
  trigger another Activator only `env_sky` or respawn
- On maps with several sky rooms, an `env_static` with the In the 3D sky flag now only shows in the sky of its own room.
  Previously, it showed in every 3D sky
- Fixed explosions, sprites, and beams showing a second time in the 3D sky
- Fixed sprites and moving objects in the 3D sky showing above the map while a bullet shell, gib, or an explosion was in
  view
- Fixed maps with a 3D sky showing only the inside of the sky room, and never the map itself, when using the software
  renderer. The map now shows, with its 2D skybox in place of the 3D sky (3D skies are only supported on the hardware
  renderer)
