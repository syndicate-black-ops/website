---
description: "Your compiled map runs like any map on a server, with its briefing, loadout menu, rounds and monsters, and started with one player slot it also gives you the engine's debug views."
---

# Testing a map

Your compiled map runs like any map on a server, with its briefing, loadout menu, rounds and monsters, and started
with one player slot it also gives you the engine's debug views and the cheat commands.

## Starting the map

Type these commands in the console:

```
maxplayers 1
map co_mymap
```

To test with more players, start the map from **Create Server**.

With `maxplayers 1`, the map plays its normal game mode for one player, with the briefing, the loadout menu, the spawn,
the rounds, the monsters and the mission end, so Co-op and Bounty Killer maps run as they do for one player on a server.
A Battle Royale round needs two players, so on a `br_` map you spawn once and no round starts. The prefix in the map's
name sets the game mode, see [Map names and spawns](../basics/map-names-and-spawns.md) for more details.

SBO has no saved games, even though the engine's save and load commands exist in this session. If you load a save,
the map starts again from the beginning, and with `developer 1` set in the console, the console shows `Saved games
are not supported: restarting <map>`.

### Debug views

These engine commands only work with `maxplayers 1`:

| Command | What it shows |
|---|---|
| `r_speeds 1` | At the top left: the frames per second, the time of a frame, `wpoly` (the world polygons drawn) and `epoly` (the polygons of the models drawn). Set `con_notifytime` above 0 to see it |
| `gl_wireframe 1` | The edges of the world's polygons |
| `gl_wireframe 2` | The same edges, also through walls |
| `r_drawentities 2` to `5` | Models as their bones, hitboxes or hulls |

Brush entities are only drawn while they are in view, based on the VIS step from your
[compile](compiling.md#the-four-steps). The exception is a large brush entity that is moving or has turned, such as an
open [`func_door_rotating`](../entities/func_door_rotating.md), which the game draws as soon as any area around it is in
view.

`epoly` doesn't include [`env_static`](../entities/env_static.md) models without any animation.

TWHL's guide [Total Map Optimisation](https://twhl.info/wiki/page/Tutorial:_Total_Map_Optimisation_Part_1_(wpoly,_epoly))
explains `wpoly` and `epoly` in detail.

![The model scale room of co_sbo_showcase with r_speeds 1: the readout at the top left shows 123fps, 3 ms, 408 wpoly and 5002 epoly](../../assets/img/r-speeds.webp)

*The r_speeds readout at the top left*

![The dark dynamic lights room of co_sbo_showcase with gl_wireframe 1, lines on the edges of the visible faces, and gl_wireframe 2, which also draws the edges of the room behind the wall](../../assets/img/wireframe-1-2.webp)

*gl_wireframe 1 and gl_wireframe 2*

### Cheat commands

With `sv_cheats 1` set in the console, the [cheat commands](cheat-commands.md) let you become invulnerable, move
fast and fly through walls, and you can create, trigger, list, remove and show the map's entities from the console.

## Console messages

With `developer 1` set in the console, the console shows the game's messages about your map. These are the ones you
will see most often:

| Message | When you see it |
|---|---|
| `map_compat: ...` | The [compatibility file](../basics/old-maps.md) changes a key on the map, with one line for each entity |
| `materials: ...` | The map's [materials file](../features/materials.md) has an error or goes over a limit |
| `Master was null or not a master!` | An entity's **Master** names no entity, or an entity that isn't a master. See [Masters and states](../guide/masters-and-states.md) for more details |
| `Bad or missing [LR] value ...` | A [locus](../guide/locus.md) number can't be worked out |
| `vgui_screen "...": the server has no ...` | A [world screen](../features/world-screens.md) layout file is missing |
| `vgui_screen "...": "camera" "..." is no point_camera's name` | A world screen's **Camera** key names no [camera](../features/world-screens.md#a-live-camera) in the map |
| `point_camera "...": more than 8 cameras ...` | The map's screens show more than 8 different [cameras](../features/world-screens.md#a-live-camera), so this camera's screens stay black |
| `env_overlay: ...`, `point_worldtext: ...`, `env_static: ...`, `env_mirror: ...` | One of the map's pictures, fonts or models is missing or can't be used, or the map has more than the limit |
| `...: no func_prop_zone named "..."` | A prop or an `env_sky` is set to a [zone](../../guides/prop-zones.md) that doesn't exist |
| `Aurora: ...` | A [particle script](../features/particles.md) is missing or has a mistake |
| `Video: ...`, `worldscreen: ...` | A video, movie or world screen file is missing, refused or can't be read |
| `color_correction: ...` | A [color correction](../features/color-correction.md) file can't be read |
| `Error parsing overview file ...`, `Couldn't load overview image ...` | The map's [overview](../basics/overviews.md) file has a mistake, or a layer's image doesn't load |

The server console always shows these messages, even without `developer 1`:

| Message | When you see it |
|---|---|
| `Map ...: more than 1024 env_static props: the one at (...), "...", and the props after it are left out` | The map has too many [`env_static`](../entities/env_static.md) models |
| `Map ...: more than 256 different env_static models: "..." and the models after it are left out` | The map's `env_static` entities use too many different model files |
| `Map ...: more than 256 func_prop_zone boxes: "..." at (...) and the boxes after it are left out: ...` | The map has too many [`func_prop_zone`](../entities/func_prop_zone.md) entities |
| `Map ...: ...: its zones "..." have more than 64 func_prop_zone boxes: ...` | A prop uses too many `func_prop_zone` entities, so it shows everywhere |

If a [sequence file](../features/sequences.md) has errors, the console shows them when the map loads, with the file
name and the line number. If your logic doesn't do what you expect, give an [`env_state`](../entities/env_state.md) or
a [`calc_state`](../entities/calc_state.md) the flag **Debug Mode** (2), and with `developer 1` set in the console,
the entity prints each trigger it gets and each result it works out.

## Changes since 1.38

- Fixed a map started with `maxplayers 1` restarting when you pressed Go in the loadout menu. SBO 1.38 treated
  a one-player game as Half-Life single player, which reloads the map when you spawn. You can now test a map alone
  with commands that only work in single player, such as `gl_wireframe`. This was a bug in SBO 1.38
- Large brush entities are no longer drawn while they are out of sight, improving frame rate on big maps. Previously,
  the game drew one as soon as any part of the map around it was in view
- The server console now names the first `env_static` left out when a map goes over the limit (1024 `env_static` models,
  or 256 different model files). Previously, this message only showed with `developer 1` set in the console

## See also

- [Compiling](compiling.md) - the compile tools and their settings
- [Cheat commands](cheat-commands.md) - the console commands for testing
- [Map names and spawns](../basics/map-names-and-spawns.md) - how the map name sets the game mode
- [Old maps](../basics/old-maps.md) - how SBO keeps older custom maps working
- [`env_state`](../entities/env_state.md) and [`calc_state`](../entities/calc_state.md) - the entities with **Debug Mode**
