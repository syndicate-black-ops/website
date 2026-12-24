---
description: "A prop zone is a box in your map that decides which props and which 3D sky a player sees, so each area of a big map can show only its own props under its own sky."
---

# Prop zones

A prop zone is a box in your map that decides which props and which 3D sky a player sees, so each area of a big map can
show only its own props under its own sky. You make a zone from a brush, as a
[`func_prop_zone`](../mapping/entities/func_prop_zone.md), and give it a name. Three other entities can then use this
name:

- An [`env_static`](../mapping/entities/env_static.md) or an [`env_model`](../mapping/entities/env_model.md) with the
  name in **Draw only in zones** shows only to players inside the zone
- An [`env_sky`](../mapping/entities/env_sky.md) with the name in **Sky of these zones** is the 3D sky of the players
  inside the zone

Zones save frame rate, because each player's game draws only the props of the area the player is in. They also keep the
models of one area out of the sky of another one. The game draws a model even when it stands behind `sky` or `env_sky`
faces, so without zones, a tall rock can show through the sky of the area next to it.

The game picks the zone for each player, so two players in different zones see different props and different skies at the
same time. A zone isn't solid, players never see it, and nothing has to be triggered.

The first section explains what players see inside and outside of the zones, followed by five small setups you can build.
The example map <SdkFile path="sdk/examples/maps/co_example_propzones/" /> has setups 1, 2 and 4.

## What players see

A player is inside a zone while the point they see from is inside it. This point is normally the player's own eyes.
While they look through a [`trigger_camera`](../mapping/entities/trigger_camera.md), it is the camera, and for a
spectator, it is the view of the player they watch, or their own free camera. The place of the prop doesn't matter, so a
prop can stand outside of its own zone.

| Where the player is | Props with **Draw only in zones** | 3D sky |
|---|---|---|
| In a zone | The props that name this zone | The sky that names this zone. If no `env_sky` names it, the 3D sky of the map |
| Where two zones overlap | The props of both zones | The sky of either zone. If both have one, the `env_sky` that comes first in the entity list of the map |
| Outside of every zone, after leaving one | The props of the zone they were last in | The sky they had in that zone |
| Outside of every zone, before entering one | Every prop | The 3D sky of the map |

Props without **Draw only in zones** show in every place.

At the border between two zones, the props and the sky change at once, without a fade. A player in the first zone doesn't
see the props of the second zone, even when they look straight at them.

A player who leaves a zone without entering another one keeps seeing its props and its sky, however far they go, until
they enter the next zone. So nothing changes in a gap between two zones. A player who spawns again outside of every zone
sees the 3D sky of the map.

## Setup 1: props that show only in one area

The plants and crates of a canyon show only to players in that canyon.

1. Make a brush that covers the whole canyon, from the floor up to the sky. It can have any texture, such
   as `AAATRIGGER`, because the game never draws it
2. Turn the brush into a `func_prop_zone` and set **Name** to `canyon`
3. Set **Draw only in zones** to `canyon` on every `env_static` and `env_model` of the canyon
4. Make a second `func_prop_zone` that covers the area next to the canyon, and set **Name** to `glacier`

Players in the canyon see its props. When they walk into the glacier, the props of the canyon disappear, because the
players are now in another zone. Without the zone `glacier`, they would keep seeing the props of the canyon.

The height of a zone counts too. The eyes of a jumping player reach about 110 units above the floor, so a zone that ends
lower than that has a gap above it.

## Setup 2: a place where players see two areas

From a cave passage between the canyon and the glacier, players see the props of both.

1. Make the zones `canyon` and `glacier` as in setup 1
2. Make both brushes bigger, so that they overlap in the passage

![A top view of the example map: the box of the zone canyon on the left and the box of the zone glacier on the right, both reaching through the passage between them, where they overlap](../assets/img/editor/prop-zones-overlap.webp)

*The two zones from above in the editor, overlapping in the passage*

A player in the passage is in both zones, so they see the props of both. Once they have walked through the passage, they
are only in `glacier`, and the props of the canyon disappear.

![Three views into the same passage: from the canyon only the crates show, inside the passage the crates and the ice needles show, and from the glacier only the ice needles show](../assets/img/examples/prop-zones-passage.webp)

*The crates belong to the canyon, the ice needles to the glacier*

A single prop can also belong to several zones. Set **Draw only in zones** to `canyon glacier` on a prop, with a space
between the names, and it shows to the players in either zone.

## Setup 3: an area that isn't a box

A zone is always one box around all the brushes of the entity, so an L-shaped canyon needs two zones.

1. Make a `func_prop_zone` that covers the first part of the canyon, and set **Name** to `canyon`
2. Make another `func_prop_zone` that covers the second part, and set its **Name** to `canyon` too

Zones with the same name make one area, so the props with `canyon` in **Draw only in zones** show in both parts. If you
turn both brushes into one entity instead, you get one big box that also covers the corner between them.

## Setup 4: a 3D sky for each area

The canyon has red mountains around it, the glacier has ice peaks, and the rest of the map has a third sky.

1. Build three sky rooms, each with its own `env_sky`. See [3D sky](../mapping/features/sky.md) for how to build one
2. Set **Sky of these zones** to `canyon` on the `env_sky` of the first room
3. Set **Sky of these zones** to `glacier` on the `env_sky` of the second room
4. Leave **Sky of these zones** empty on the `env_sky` of the third room, which makes it the 3D sky of the map
5. Make the zones `canyon` and `glacier` as in setup 1
6. Cover all other places of the map with zones named `rest`

![Two sky rooms in a front view: one with red mountains, one with ice peaks, each with its env_sky near the floor in the middle](../assets/img/editor/area-sky-rooms.webp)

*The sky rooms of the canyon and of the glacier in the editor*

![A player in the canyon sees red mountains under a cloudy sky, and a player on the glacier sees ice peaks under a clear sky](../assets/img/examples/area-skies.webp)

*The canyon and the glacier, each under its own sky*

Players see the sky of the area they are in, however they get there: they can walk, teleport or spawn into it. No
`env_sky` names the zone `rest`, so players in it see the 3D sky of the map. Without the zones named `rest`, players who
leave the canyon would keep its sky.

The models inside a sky room don't need zones. An `env_static` with the **In the 3D sky** flag shows only in the sky of
its own room.

If you trigger an `env_sky` with **Sky of these zones**, it turns on or off for its zones. While it is off, players there
see the 3D sky of the map.

## Setup 5: a 3D sky for one player

A player who walks through a portal sees another sky, and nothing changes for the other players. This needs no zone.

1. Build a sky room with an `env_sky`, and set its **Name** to `portal_sky`
2. Set the flag **Activator only** on this `env_sky`
3. Make a [`trigger_multiple`](../mapping/entities/trigger_multiple.md) in the portal, with **Target** set to
   `portal_sky`

The player who touches the trigger gets this sky. They keep it until they trigger another `env_sky` with the **Activator
only** flag or spawn again. If this player walks into a zone that has a sky of its own, they see the sky of the zone while
they are in it.

## Limits

| What | Limit | What happens with more |
|---|---|---|
| `func_prop_zone` entities in a map | 256 | The game leaves out the others. Props with their names show everywhere, and an `env_sky` doesn't show in them |
| `func_prop_zone` entities that one prop uses | 64 | The prop shows everywhere |
| `env_sky` entities with **Sky of these zones** | 32 | The others never show |

Several `func_prop_zone` with the same name count one by one. The server console says when a map goes over one of the
first two limits.

A zone is fixed when the map starts, so you can't trigger it, move it or rename it while the map runs.

## Finding out why a prop shows in the wrong place

With `developer 1` set in the console, the console shows these messages when the map starts:

| Message | What it means |
|---|---|
| `env_static at (...): no func_prop_zone named "..."` | **Draw only in zones** has a name that no zone has |
| `env_static at (...): none of its zones "..." exists, shown everywhere` | The prop has no zone at all, so every player sees it |
| `env_sky "...": none of its zones "..." exists, never shown` | No zone has a name from **Sky of these zones**, so no player sees this sky |
| `func_prop_zone at (...) without a name: not used` | The zone has no **Name**, so it does nothing |

An `env_model` prints the same messages as an `env_static`.

## Further reading

- [`func_prop_zone`](../mapping/entities/func_prop_zone.md) - the entity page
- [Props, models and fades](../mapping/features/props-and-fades.md) - the keys of `env_static` and `env_model`
- [3D sky](../mapping/features/sky.md) - how to build a sky room
- [Testing a map](../mapping/getting-started/testing.md) - the console and the debug views
