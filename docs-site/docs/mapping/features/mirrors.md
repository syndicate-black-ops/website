---
description: "Use env_mirror to make a wall mirror or a reflective floor."
---

# Mirrors [[ported:spirit]]

Use [`env_mirror`](../entities/env_mirror.md) to make a wall mirror or a reflective floor.
The mirror reflects monsters, items and props. Set **Draw Player** to reflect players too.
To show the room in the reflection, build a mirrored copy behind the brush.

The washroom in [`co_sbo_showcase`](../getting-started/editor-setup.md#the-showcase-map) has a wall mirror and a reflective floor.

![The washroom wall mirror reflecting scientists and a fire](../../assets/img/showcase-mirror-wall.webp)

*A wall mirror reflecting scientists and a fire*

## How it works

The game draws each model within **Radius** of the brush's center a second time, flipped across the mirror.
With **Draw Player**, players can see their own reflection in first person.
Mirrors also reflect [sprites](../entities/env_sprite.md), [world text](world-text.md) and
[rain and snow](weather.md).

The mirror doesn't reflect the world. You build the room behind the mirror as a mirrored copy of the real room, and
you close it off. The mirror brush is see-through, so the copy shows through it. A player sees a reflection only
while they are on the reflecting side, and only of models on that same side. The reflection ends at the glass, so if
a part of a model goes through the glass, that part isn't in the reflection.

![Top view of the washroom of co_sbo_showcase: the env_mirror brush on the north wall, the mirrored copy of the washroom behind it, and the shiny floor room with its own mirrored copy](../../assets/img/editor/mirror-room.webp)

*Two mirror rooms and their mirrored copies, seen from above*

## Keys

| Key | Description | Default |
|---|---|---|
| **Radius**<br />`radius` | How far from the brush's center a model can be and still appear in the mirror | 330 |
| **Mirror axis**<br />`frags` | The direction that the mirror faces:<br /><br />&bull;&nbsp;X or automatic (0) - the thinnest side of the brush, such as a wall facing east or west<br />&bull;&nbsp;Y (1) - a wall facing north or south<br />&bull;&nbsp;Z (2) - a shiny floor, with the mirrored room below it | X (0) |
| **Reflecting side**<br />`side` | Which side of the brush reflects:<br /><br />&bull;&nbsp;Both (0) - both sides, with the plane in the middle of the brush, but a floor mirror on the Z axis only reflects on its top face<br />&bull;&nbsp;Positive (1) - only the east, north or top face<br />&bull;&nbsp;Negative (2) - only the west, south or bottom face | Both (0) |
| **Render Mode**<br />`rendermode` | How the game draws the mirror brush. Normal (0) makes the mirror opaque and hides the mirrored room | Texture (2) |
| **FX Amount**<br />`renderamt` | The opacity of the mirror, from 1 for almost clear up to 255 for solid | 100 |

## Flags

- **Draw Player** (1) - The mirror reflects players too
- **Start Off** (2) - The mirror starts off

## On and off

A trigger switches the mirror on or off, and the [use types](../guide/trigger-modes.md) On and Off set that state.
While a mirror is off, the game draws its brush with the Render Mode Normal, so it is opaque and reflects nothing.
Players who join later see the current state of each mirror.

## Notes

- A map can have up to 32 active mirrors, and the game ignores the others. With `developer 1` set in the console,
  the console reports this
- Mirrors line up with the X, Y or Z axis
- Each mirror draws each model in its radius one more time, so a large radius costs more performance
- All mirrors together show up to 16 sprite entities and 16 sprite effects in each frame
- Mirrors don't show the particles of an [`env_particle`](particles.md)

## Changes since 1.38

- `env_mirror` is new in SBO 2.0.0

## See also

- <SdkFile path="sdk/examples/maps/co_sbo_showcase/" /> - the playable map, its source and a guide to the rooms
- [`env_mirror`](../entities/env_mirror.md) - the entity page
- [World text](world-text.md) - text in the world, which mirrors show
- [Entity keyvalues](../guide/entity-keyvalues.md) - the render keys
