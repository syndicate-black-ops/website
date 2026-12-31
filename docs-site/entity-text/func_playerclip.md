---
description: "A func_playerclip is an invisible brush that only blocks players. Monsters, shots, grenades, and everything else pass through it."
---
A `func_playerclip` is an invisible brush that only blocks players. Monsters, corpses, shots, grenades, and pushable
objects pass through it, and monsters can see and find a path through it.

Use the `CLIP` texture on every side of the brush. With any other texture, the brush also stops players' shots.

## Attributes

- **Name** (`targetname`) - Triggering the entity switches the brush on or off: the
  [use type](../guide/trigger-modes.md) On makes it block players, Off lets them through, and Toggle switches it. See
  [Common keys](common-keys.md#targetname)

## Flags

- **Start Off** (1) - The brush doesn't block players until you trigger it

## Examples

- To close a passage until players finish an objective, put a `func_playerclip` named `passage_clip` across it, and
  trigger `passage_clip` with the use type Off when the objective is done. Monsters can use the passage all the time
- To put an invisible railing on a moving train, place `func_playerclip` brushes along the train's edge, and set
  **Move with** to the train's name. The railing stops players who walk against it, and shots pass through it

## Notes

- Game Masters pass through it, and so do spectators while they fly around freely
- A moving brush, such as a [`func_train`](func_train.md), can't push a player through it
- With **Move with**, it pushes players it runs into, and carries players who stand on it
- If it turns on around a player, they are stuck until it turns off again. On a parent that is moving, the player is
  moved out next to the brush instead
- The compiler warns about "No visible brushes in solid entity", which is normal for a brush that only has the `CLIP`
  texture
- Each one takes one of the map's [511 model slots](../basics/custom-content.md#precache-limits), like any other brush
  entity

## See also

- [`func_monsterclip`](func_monsterclip.md) - a brush that only blocks monsters with the **MonsterClip** flag
- [`func_wall`](func_wall.md) - a brush that blocks everything

## Changes since 1.38

- New entity `func_playerclip`
