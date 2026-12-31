---
description: "Prop zones split a big map into areas, so players only see the props and the 3D sky for the area they are in."
---

# Prop zones

Prop zones split a big map into areas, so players only see the props and the 3D sky for the area they are in. This
improves the frame rate, since the game skips the props in every other area, and keeps models from showing through
adjacent sky areas. The game draws a model even when it is behind `sky` or `env_sky` faces, so without zones, a tall rock
in one area can show up in the sky above the next one.

To make a zone, cover an area with a brush, turn it into a
[`func_prop_zone`](../mapping/entities/func_prop_zone.md) and give it a name. Put that name in **Draw only in zones** on
an [`env_static`](../mapping/entities/env_static.md) or [`env_model`](../mapping/entities/env_model.md), and the model
only shows to players inside the zone. Put it in **Sky of these zones** on an
[`env_sky`](../mapping/entities/env_sky.md), and players inside the zone see that 3D sky.

This works separately for each player, so two players in different zones see different props and different skies at the
same time. Zones aren't solid, players can't see them, and they don't need a trigger.

You can open setups 1, 2 and 4 in the example map <SdkFile path="sdk/examples/maps/co_example_propzones/" />.

## What players see

A player is in a zone while their eyes are inside its box. If they are looking through a
[`trigger_camera`](../mapping/entities/trigger_camera.md), the camera counts instead of their eyes. Spectators go by the
player they are watching, or by their own camera while they fly around freely. It doesn't matter where the prop stands,
so a prop can be outside its own zone.

| Where the player is | Props with **Draw only in zones** | 3D sky |
|---|---|---|
| In a zone | Props set to that zone | The `env_sky` set to that zone, or the map's 3D sky if there isn't one |
| In two overlapping zones | Props set to either zone | The `env_sky` set to either zone. If both zones have one, the game uses the one that comes first in the map's entity list |
| Outside every zone, after leaving one | Props from the last zone they were in | The same sky they had in that zone |
| Outside every zone, before entering one | Every prop | The map's 3D sky |

Props without **Draw only in zones** show everywhere.

When a player walks from one zone into another, the props and the sky switch instantly, without a fade. Until then, they
can't see the next zone's props, even when looking straight at them.

A player who leaves a zone without entering another one keeps its props and its sky, regardless of how far they go, so
nothing changes while they cross a gap between two zones. If they respawn outside every zone, they go back to the map's
3D sky, but still only see the props from the last zone they were in.

## Setup 1: props that only show in one area

The plants and crates in a canyon only show to players inside that canyon.

1. Make a brush that covers the whole canyon, from the floor up to the sky. You can use any texture, such as
   `AAATRIGGER`, because the game never draws it
2. Turn the brush into a `func_prop_zone` and set **Name** to `canyon`
3. Set **Draw only in zones** to `canyon` on every `env_static` and `env_model` in the canyon
4. Make a second `func_prop_zone` that covers the area next to the canyon, and set **Name** to `glacier`

Players in the canyon see its props, and when they walk onto the glacier, the canyon's props disappear. Without the
`glacier` zone, they would keep seeing the canyon's props after leaving it.

A jumping player's eyes reach about 110 units above the floor, so make each zone taller than that, or players can jump
out of it.

## Setup 2: seeing two areas at the same time {#setup-2-seeing-two-areas-at-once}

Players in the cave passage between the canyon and the glacier see the props from both.

1. Make the `canyon` and `glacier` zones as in setup 1
2. Make both brushes bigger, so they overlap inside the passage

![A top view of the example map: the canyon zone on the left and the glacier zone on the right, both reaching into the passage between them, where they overlap](../assets/img/editor/prop-zones-overlap.webp)

*The two zones from above in the editor, overlapping in the passage*

A player in the passage is in both zones, so they see the props from both. When they come out on the glacier side, they
are only in `glacier`, and the canyon's props disappear.

![Three views into the same passage: from the canyon only the crates show, inside the passage the crates and the ice needles show, and from the glacier only the ice needles show](../assets/img/examples/prop-zones-passage.webp)

*The crates belong to the canyon, the ice needles to the glacier*

You can also put a single prop in several zones. Set its **Draw only in zones** to `canyon glacier`, with a space between
the names, and players in either zone see it.

## Setup 3: an area that isn't a box

A zone is always a single box around all of the entity's brushes, so an L-shaped canyon needs two zones.

1. Make a `func_prop_zone` that covers the first part of the canyon, and set **Name** to `canyon`
2. Make another `func_prop_zone` that covers the second part, and set its **Name** to `canyon` too

Zones with the same name count as one area, so the canyon's props show in both parts. If you turn both brushes into a
single entity instead, you get one big box that also covers the corner between them.

## Setup 4: a 3D sky for each area

The canyon has red mountains around it, the glacier has ice peaks, and everywhere else has a third sky.

1. Build three sky rooms, each with its own `env_sky`, and use the `env_sky` texture from `sbo_tools.wad` instead of
   `sky` in all three areas. See [3D sky](../mapping/features/sky.md#building-a-3d-sky) for more details
2. Set **Sky of these zones** to `canyon` on the first room's `env_sky`
3. Set **Sky of these zones** to `glacier` on the second room's `env_sky`
4. Leave **Sky of these zones** empty on the third room's `env_sky`, which makes it the map's 3D sky
5. Make the `canyon` and `glacier` zones as in setup 1
6. Cover every other place in the map with zones named `rest`

![Two sky rooms in a front view: one with red mountains, one with ice peaks, each with its env_sky near the floor in the middle](../assets/img/editor/area-sky-rooms.webp)

*The canyon's and the glacier's sky rooms in the editor*

![A player in the canyon sees red mountains under a cloudy sky, and a player on the glacier sees ice peaks under a clear sky](../assets/img/examples/area-skies.webp)

*The canyon and the glacier, each under its own sky*

Players see the sky for the area they are in, whether they walk, teleport, or spawn into it. No `env_sky` is set to
`rest`, so players there see the map's 3D sky. Without the `rest` zones, players would keep the canyon's sky after
leaving it.

Models inside a sky room don't need zones. An `env_static` with the **In the 3D sky** flag only shows in its own room's
sky.

If you trigger an `env_sky` that has **Sky of these zones** set, it turns on or off for its zones. While it is off,
players in those zones see the map's 3D sky.

## Setup 5: a 3D sky for one player

A player who walks through a portal sees a different sky, and nothing changes for anyone else. You don't need a zone for
this.

1. Build a sky room and use the `env_sky` texture as in setup 4, then set **Name** to `portal_sky` on its `env_sky`
2. Set the flag **Activator only** on this `env_sky`
3. Make a [`trigger_multiple`](../mapping/entities/trigger_multiple.md) in the portal, and set its **Target** to
   `portal_sky`

The player who touches the trigger sees this sky until they trigger another `env_sky` with the **Activator only** flag or
respawn. If they walk into a zone that has its own sky, they see that sky while they are inside the zone.

## Limits

| What | Limit | What happens above it |
|---|---|---|
| `func_prop_zone` entities in a map | 256 | The game ignores the rest. Props set to those zones show everywhere, and an `env_sky` set to them doesn't show there |
| `func_prop_zone` entities on a single prop | 64 | The prop shows everywhere |
| `env_sky` entities with **Sky of these zones** | 32 | The rest never show |

Zones that share a name still count separately. The server console tells you when a map goes over one of the first two
limits.

Zones are fixed once the map starts, so you can't trigger, move, or rename them while the map is running.

## Props showing in the wrong place

With `developer 1` set in the console, the game reports these mistakes when the map starts:

| Message | What it means |
|---|---|
| `env_static at (...): no func_prop_zone named "..."` | **Draw only in zones** has a name that no zone uses |
| `env_static at (...): none of its zones "..." exists, shown everywhere` | None of the prop's zones exist, so every player sees it |
| `env_sky "...": none of its zones "..." exists, never shown` | None of the zones in **Sky of these zones** exist, so no player sees this sky |
| `func_prop_zone at (...) without a name: not used` | The zone has no **Name**, so it does nothing |

An `env_model` prints the same messages as an `env_static`.

## Further reading

- [`func_prop_zone`](../mapping/entities/func_prop_zone.md) - the entity page
- [Props, models and fades](../mapping/features/props-and-fades.md) - the keys for `env_static` and `env_model`
- [3D sky](../mapping/features/sky.md) - how to build a sky room
- [Testing a map](../mapping/getting-started/testing.md) - the console and the debug views
