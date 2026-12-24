---
description: "A func_playerclip is an invisible brush that only blocks players. Monsters, shots, grenades, and everything else pass through it."
---
A `func_playerclip` is an invisible brush that only blocks players. Monsters, corpses, shots, grenades, and pushable
objects pass through it, and monsters can see and find a path through it.

Use the `CLIP` texture on every side of the brush. With any other texture, the brush also stops players' shots.

## Notes

- Game Masters pass through it, and so do spectators while they fly around freely
- A moving brush, such as a [`func_train`](func_train.md), can't push a player through it
- The compiler warns about "No visible brushes in solid entity", which is normal for a brush that only has the `CLIP`
  texture
- You can't trigger or move it
- Each one takes one of the map's [511 model slots](../basics/custom-content.md#precache-limits), like any other brush
  entity

## See also

- [`func_monsterclip`](func_monsterclip.md) - a brush that only blocks monsters with the **MonsterClip** flag
- [`func_wall`](func_wall.md) - a brush that blocks everything

## Changes since 1.38

- New entity `func_playerclip`
