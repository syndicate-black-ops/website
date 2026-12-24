---
description: "An env_sky turns on a 3D sky: wherever your brushes have the env_sky texture from sbo_tools.wad, players see a small sky room instead."
---
An `env_sky` turns on a 3D sky. Wherever your brushes have the special `env_sky` texture from `sbo_tools.wad`, players
see a small sky room instead, drawn from the point where the `env_sky` stands and turned the way they are looking.

## Attributes

- **Name** (`targetname`) - Triggering the entity makes it the map's 3D sky, unless you set **Sky of these zones** or
  the **Activator only** flag. A trigger with the [use type](../guide/trigger-modes.md) Off turns the 3D sky off. See
  [How it works](#how-it-works) and [Common keys](common-keys.md#targetname) for more details
- **Sky of these zones** (`zones`) - Shows this sky only to players inside the zones you name. Set it to the name of one
  or more [`func_prop_zone`](func_prop_zone.md), split by spaces. See [A sky for each area](#a-sky-for-each-area) for
  more details
    - If you leave this key empty, this is the map's 3D sky while it is on, unless you set the **Activator only** flag
- **Parallax scale** (`frags`) - Sets how the sky moves when the player moves. With a number N from 1 up to 255, the
  point the sky is seen from moves 1/N of the distance between the player and the map's `0 0 0` point, so the sky room
  is a model of the area around that point at a scale of 1 to N. With 0, the sky stays in place, like a 2D skybox
- **Sky fog color** (`rendercolor`) - Sets the color of the sky fog, as red, green and blue from 0 up to 255. It is
  only used when **Sky fog density** is above 0
- **Sky fog density** (`density`) - Gives the sky room its own fog. It works like the density of
  [`env_fog`](env_fog.md), but over the sky room's distances, so a sky room built at 1/16 scale needs about 16 times the
  density of the map's fog for the same look. You can type any value from 0 up to 0.01, and 0, a negative value or a
  value above 0.01 gives no sky fog, which is the default
- **Skybox fog** (`fogskybox`) - Sets how much the sky fog covers the 2D skybox behind the sky room. Partial, the
  default, tints the skybox so its picture still shows, Full fogs it as if it were 2048 units away, so far scenery
  fades into the fog color, and None leaves it clear
    - None (0)
    - Partial (1)
    - Full (2)

## Flags

- **Start off** (1) - This sky is off when the map starts
- **Activator only** (2) - Triggering the entity only changes the 3D sky for the player who triggered it. See
  [A sky for one player](#a-sky-for-one-player) for more details

## How it works

3D skies only work with the special `env_sky` texture from `sbo_tools.wad`. The normal `sky` texture still shows the 2D
skybox, even while an `env_sky` is on.

1. Add `sbo_tools.wad` to your editor's texture list. See
   [Editor setup](../getting-started/editor-setup.md#textures) for more details
2. In the playable area, use the `env_sky` texture instead of `sky` on every sky brush where players should see the 3D
   sky
3. Build a sky room somewhere players can't reach, and close it with the normal `sky` texture
4. Place the `env_sky` in the sky room, at the point players should see the room from

Don't use both textures where players can see them at the same time, or the 2D skybox shows on both. Any texture whose
name starts with `env_sky` works too, but your compile tools need to support it. See
[Compiler notes](../basics/compiler-notes.md#the-env_sky-texture) for more details. Rain and snow fall under both
textures.

The entities in the sky room are part of the sky, so moving clouds made with a [`func_conveyor`](func_conveyor.md),
sprites, a [`func_rotating`](func_rotating.md), trains and models such as an [`env_model`](env_model.md), a
[`cycler`](cycler.md) or monsters are drawn in the 3D sky, at their scale and lit by the sky room, and never where they
really are. An entity that comes into the sky room after the start shows in the sky within a second. An
[`env_static`](env_static.md) with the **In the 3D sky** flag shows there too, without any network traffic, and on maps
with several sky rooms, it only shows in its own room's sky. The same goes for an [`env_particle`](env_particle.md):
place it in the sky room, and its effect shows in that room's sky. Beams and lasers,
[`point_worldtext`](point_worldtext.md), weather and players in the sky room are not drawn.

The map can only have one 3D sky on at a time, not counting any `env_sky` with **Activator only** or **Sky of these
zones**. It starts with the first `env_sky` that has neither of those and no **Start off** flag. Triggering another
`env_sky` switches the map to that sky, while triggering the current one with the use type Off, or removing it, turns
the 3D sky off. Players who join later see whichever sky is on.

The map's fog, from [`env_fog`](env_fog.md) or an [`env_fogzone`](env_fogzone.md), never reaches the sky room, because
its distances would wash out a sky room built at a small scale. Instead, each `env_sky` can have its own sky fog, set
with **Sky fog color** and **Sky fog density**, which fogs the brushes, entities and props in the sky room by their
distance from the `env_sky` point, and **Skybox fog** sets how much of it also covers the 2D skybox behind them, so far
scenery fades into the sky. Since every `env_sky` has its own sky fog, switching to another `env_sky` also switches to
its fog.

![Walking sideways in the showcase courtyard: the walls and the tower slide past, the 3D skyline barely moves](../../assets/img/clips/sky-parallax.webp)

*The walls slide past while the 3D skyline barely moves*

## A sky for each area

Players in different areas can see different 3D skies at the same time. Cover each area with
[`func_prop_zone`](func_prop_zone.md) brushes, and put their name in **Sky of these zones** on the `env_sky` for that
area. You don't need a trigger, players see the area's sky as soon as they walk, teleport, or spawn into it. If they are
looking through a [`trigger_camera`](trigger_camera.md), the camera counts instead of their eyes. Spectators go by the
player they are watching, or by their own camera while they fly around freely.

When a player walks from one zone into another, the sky switches instantly. In a zone without its own `env_sky`, they
see the map's 3D sky. In a gap between two zones, they keep the sky from the last zone they were in until they enter
another zone or respawn. If only one area has its own sky, cover every other place with zones too, under any other name,
or players will keep that area's sky after leaving it.

An `env_sky` with **Sky of these zones** never becomes the map's 3D sky. Triggering it turns it on or off for its zones,
and while it is off, players in those zones see the map's 3D sky. The **Activator only** flag has no effect on it. Where
the zones of two `env_sky` overlap, players see the one that comes first in the map's entity list.

See [Prop zones](../../guides/prop-zones.md) for a setup you can build step by step.

## A sky for one player

With the **Activator only** flag, triggering the `env_sky` with the use type On or Toggle shows this sky to the player
who triggered it, and Off shows them the 2D skybox. Nothing changes for anyone else. The trigger has to come from a
player, so a timer, for example, does nothing, and an `env_sky` with this flag never becomes the map's 3D sky.

The player sees this sky until they trigger another `env_sky` with the **Activator only** flag or respawn, which puts
them back on the map's 3D sky. Spectators see the same sky as the player they are watching. If the player walks into a
zone that has its own sky, they see that sky while they are inside the zone.

## Notes

- Every entity in the sky room is sent to every player in each update, as if it were in their view
- A map without an `env_sky`, or with none that is on, sends the same as a map without a 3D sky
- 3D skies are only supported on the hardware renderer. With the software renderer, the `env_sky` areas show the 2D
  skybox
- While recording or playing a demo, the `env_sky` areas show the 2D skybox
- The map needs a full compile with VIS, because without it, the game can't tell the entities in the sky room apart from
  the ones in the playable area
- If [`trigger_changevalue`](trigger_changevalue.md) or [`trigger_copyvalue`](trigger_copyvalue.md) changes the
  parallax scale, the sky fog or the position of the entity while it is the sky, every player sees the change
  immediately. See [Changing keys](../guide/changing-keys.md)
- The game only reads **Sky of these zones** when the map starts, so changing it later does nothing
- A map can have up to 32 `env_sky` with **Sky of these zones**, and the rest never show

## See also

- [3D sky](../features/sky.md) - how to build the sky room
- [Prop zones](../../guides/prop-zones.md) - a 3D sky for each area, step by step
- [`func_prop_zone`](func_prop_zone.md) - the areas you name in **Sky of these zones**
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
