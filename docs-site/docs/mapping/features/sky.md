---
description: "A 3D sky gives your map scenery with real depth instead of a flat picture."
---

# 3D sky [[ported:spirit]]

:::warning[ReSDHLT]

ReSDHLT v0.22.2 lights the areas under a 3D sky black. If you compile with ReSDHLT, use my
[ReSDHLT v0.22.2-envsky.1](https://github.com/MisterCalvin/ReSDHLT/releases/tag/v0.22.2-envsky.1) until this note is
removed. ZHLT, VHLT and SDHLT are not affected. See
[ReSDHLT and env_sky areas](../basics/compiler-notes.md#resdhlt-and-env_sky-areas) for more details.

:::

A 3D sky gives your map scenery with real depth instead of a flat picture, such as mountains, models, and moving clouds
behind the playable area. You build this scenery in a closed room that players never reach, called the sky room, and an
[`env_sky`](../entities/env_sky.md) in that room is the camera the game shows it from.

## Building a 3D sky

3D skies only work with the special `env_sky` texture from `sbo_tools.wad`. The normal `sky` texture still shows the 2D
skybox, even while an `env_sky` is on.

1. Add `sbo_tools.wad` to your editor's texture list. See
   [Editor setup](../getting-started/editor-setup.md#textures) for more details
2. In the playable area, use the `env_sky` texture instead of `sky` on every sky brush where players should see the 3D
   sky
3. Build the sky room somewhere players can't reach, put your scenery in it, and close it with the normal `sky` texture
4. Place the `env_sky` in the sky room, at the point players should see the scenery from

Don't use both textures where players can see them at the same time, because the engine then draws the 2D skybox over
both. Any texture whose name starts with `env_sky` works too, but your compile tools need to support it. See
[Compiler notes](../basics/compiler-notes.md#the-env_sky-texture) for more details.

In `co_sbo_showcase`, the skyline you see from the courtyard comes from a sky room high above the map.

![Left, a front view of the showcase's sky room with its towers and the env_sky camera point near the floor in the middle; right, the courtyard in game with that skyline behind its walls](../../assets/img/editor/sky-room.webp)

*A sky room in the editor, and its skyline in-game*

![The 3D skyline above the showcase courtyard](../../assets/img/showcase-sky-skyline.webp)

*A 3D skyline above a courtyard*

## How it works

Each frame, the player's game first draws the sky room from the `env_sky` point, with the same angles and field of view
as the normal view, then draws the normal view on top. The compile tools leave out every face with the `env_sky`
texture, so nothing covers the sky room there. The `sky` faces in the sky room show the 2D skybox behind its scenery.
Rain and snow fall under both textures.

## Parallax

Parallax makes the sky room move a little as the player moves, as scenery far away does:

| Key | Description | Default |
|---|---|---|
| **Parallax scale**<br />`frags` | If you leave it at 0, the camera stays at the `env_sky` point, so the sky room acts like a skybox that is infinitely far away. With a value N from 1 to 255, the camera is at the `env_sky` point plus the player's eye position divided by N | 0 |

With a scale of N, the map's center at 0 0 0 matches the `env_sky` point. If the player moves 160 units in the map, the
camera moves 160 / N units in the sky room. The sky room is then a 1:N model of everything around the map's center.

![Walking sideways in the showcase courtyard: the walls and the tower slide past, the 3D skyline barely moves](../../assets/img/clips/sky-parallax.webp)

*The walls slide past while the 3D skyline barely moves*

## Sky fog

The map's fog, from [`env_fog`](../entities/env_fog.md) or an [`env_fogzone`](../entities/env_fogzone.md), never reaches
the sky room, because its distances would wash out a sky room built at a small scale. Instead, each `env_sky` can give
its sky room its own fog:

| Key | Description | Default |
|---|---|---|
| **Sky fog color**<br />`rendercolor` | The color of the sky fog, as red, green and blue from 0 up to 255. It is only used when **Sky fog density** is above 0 | 128 128 128 |
| **Sky fog density**<br />`density` | How thick the sky fog is, from 0 up to 0.01, as the density of `env_fog`. 0, or a value above 0.01, gives no sky fog | 0 |
| **Skybox fog**<br />`fogskybox` | How much the sky fog covers the 2D skybox behind the sky room: None (0) leaves it clear, Partial (1) tints it so its picture still shows, and Full (2) fogs it as if it were 2048 units away | Partial |

The brushes, entities and props in the sky room get foggier the farther they are from the `env_sky` point, measured in
the sky room's units, so a nearby hill stays almost clear while a distant one right next to it on screen can be solid
fog. With **Skybox fog** on Partial or Full, the 2D skybox behind the sky room gets the fog too, so far scenery fades
into the sky instead of standing out as solid fog-colored shapes against a clear sky. A sky room built at 1/16 scale
needs about 16 times the density that the map's fog would use for the same look. In a sky room 2048 units wide, 0.0012
gives a light haze on scenery 500 units away and fades scenery 1000 units away into the fog color.

Since every `env_sky` has its own sky fog, switching to another `env_sky` also switches to its fog, and two `env_sky`
at the same point, one with sky fog and one without, let a map turn the haze on and off. The sky fog needs OpenGL,
like `env_fog`.

## Switching skies

The `env_sky` has two flags:

- **Start off** (1) - This `env_sky` is off when the map starts
- **Activator only** (2) - Triggering this `env_sky` only changes the sky for the player who triggered it (see
  [A sky for one player](#a-sky-for-one-player))

A map can have several sky rooms, each with its own `env_sky`, but only one of them can be the map's 3D sky at a time.
The map starts with the first `env_sky` in its entity list that has neither of these flags and no zones (see
[A sky for each area](#a-sky-for-each-area)). Triggering another `env_sky` with On or Toggle switches the map to that
sky and turns off the previous one, while triggering the one that is already on changes nothing. Players who join later,
and spectators, see the current sky.

Triggering the current `env_sky` with Off turns the 3D sky off, and so does removing it with a **KillTarget**.
Triggering any other `env_sky` with Off changes nothing. Without a 3D sky, the `env_sky` faces show the map's 2D skybox,
the same as `sky` faces do.

## A sky for each area

Players in different areas can see different 3D skies at the same time.

1. Build a sky room for each area, with its own `env_sky`
2. Cover each area with one or more [`func_prop_zone`](../entities/func_prop_zone.md) brushes, and give all of an area's
   zones the same **Name**
3. Put that name in **Sky of these zones** (`zones`) on the area's `env_sky`. You can add several names, split by spaces
4. Cover every other place in the map with zones too, under any other name. Players keep the sky from the last zone they
   were in, so without this step, they would keep an area's sky after leaving it

![A player in the canyon sees red mountains under a cloudy sky, and a player on the glacier sees ice peaks under a clear sky](../../assets/img/examples/area-skies.webp)

*Two areas in the same map, each under its own sky*

You don't need a trigger, the sky switches instantly when a player walks from one zone into another. In a zone without
its own `env_sky`, players see the map's 3D sky. Triggering an `env_sky` that has zones turns it on or off for those
zones. A map can have up to 32 `env_sky` with zones. You can open a finished setup in the example map
<SdkFile path="sdk/examples/maps/co_example_propzones/" />. See [Prop zones](../../guides/prop-zones.md) for more
details.

## A sky for one player

An `env_sky` with the **Activator only** flag only changes the sky for the player who triggers it. On or Toggle shows
them this sky, and Off shows them the 2D skybox. They see it until they trigger another `env_sky` with this flag or
respawn, and nothing changes for anyone else. If they walk into a zone that has its own sky, they see that sky while
they are inside the zone. See [`env_sky`](../entities/env_sky.md#a-sky-for-one-player) for more details.

## Notes

- 3D skies are only supported on the hardware renderer. With the software renderer, the `env_sky` areas show the 2D
  skybox
- While recording or playing a demo, the `env_sky` areas show the 2D skybox
- The map needs a full compile with VIS. Without it, the entities in the sky room also show in the playable area
- The sky room shows its world brushes, its entities and the 2D skybox, so moving clouds made with a
  [`func_conveyor`](../entities/func_conveyor.md), sprites, a [`func_rotating`](../entities/func_rotating.md),
  trains, a [`func_wall`](../entities/func_wall.md) and models such as an [`env_model`](../entities/env_model.md) or
  monsters all show in the 3D sky, and never at their real position
- An [`env_static`](../entities/env_static.md) with the **In the 3D sky** flag shows in the 3D sky too, without any
  network traffic. On maps with several sky rooms, it only shows in its own room's sky
- An [`env_particle`](../entities/env_particle.md) in the sky room shows its effect in the 3D sky, and only in its own
  room's sky. The sky fog doesn't change it
- A monster that a monster maker puts into the sky room later shows in the sky within a second
- The sky doesn't show beams, lasers or [`point_worldtext`](../entities/point_worldtext.md) that are in the sky room
- Every player's game gets every entity in the sky room all the time, wherever the player is, so each entity there adds
  a little network traffic for every player
- The sky shows no players, and no monsters, weapons, weather or particle effects from the playable map
- The sky room never gets the map's fog, only its own sky fog (see [Sky fog](#sky-fog))
- The `env_sky` point must be between -4096 and 4096 on each axis

## Changes since 1.38

- `env_sky` is new in SBO 2.0.0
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

## See also

- [`env_sky`](../entities/env_sky.md) - the entity page
- [`func_prop_zone`](../entities/func_prop_zone.md) - the areas you name in **Sky of these zones**
- [Prop zones](../../guides/prop-zones.md) - a sky for each area, step by step
- [Weather and fog](weather.md) - rain and snow under the `env_sky` texture
- [Compiler notes](../basics/compiler-notes.md) - which compile tools know the `env_sky` texture
- [Editor setup](../getting-started/editor-setup.md) - the WADs to load, with the `env_sky` texture
