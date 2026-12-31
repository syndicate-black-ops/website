---
description: "A func_playerclip is an invisible brush that only blocks players. Monsters, shots, grenades, and everything else pass through it."
---
A `func_playerclip` is an invisible brush that only blocks players. Monsters, corpses, shots, grenades, and pushable
objects pass through it, and monsters can see and find a path through it.

Use the `CLIP` texture on every side of the brush. With any other texture, the brush also stops players' shots.

## Attributes

- **Name** (`targetname`) - Triggering the entity turns the brush on or off. The
  [use type](../guide/trigger-modes.md) On makes it block players, Off lets them through, and Toggle changes it from
  one to the other. See [Common keys](common-keys.md#targetname)

## Flags

- **Start Off** (1) - The brush doesn't block players until you trigger it

## Notes

- A moving brush, such as a [`func_train`](func_train.md), can't push a player through it
- If it moves with a parent (**Move with**), it pushes players who are in its way, and carries players who stand on it
- If a player is inside the brush when it turns on, they are stuck until the brush turns off. If the brush's parent is
  moving, the player is moved out of the brush instead
- The compiler warns about "No visible brushes in solid entity", which is normal for a brush that only has the `CLIP`
  texture
- Each one takes one of the map's [511 model slots](../basics/custom-content.md#precache-limits), like any other brush
  entity

## See also

- [`func_monsterclip`](func_monsterclip.md) - a brush that only blocks monsters
- [`func_wall`](func_wall.md) - a brush that blocks everything

## Changes since 1.38

- `func_playerclip` is new in SBO 2.4.0
- Added `Start Off` flag to `func_playerclip` and `func_monsterclip`
- Added `movewith` support to `func_playerclip` and `func_monsterclip`
