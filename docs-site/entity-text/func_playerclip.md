---
description: "A func_playerclip blocks only players: monsters, shots, grenades and everything else pass through it."
---
A `func_playerclip` blocks only players, and lets monsters, corpses, shots, grenades and pushable objects through. Monsters
see through it and find their way through it too. The brush isn't drawn.

Texture the whole brush with `CLIP`. With another texture, players' shots stop at it.

## Notes

- Game Masters and spectators who fly freely pass through it
- A moving brush, such as a [`func_train`](func_train.md), can't push a player through it
- The compiler warns about "No visible brushes in solid entity". That is normal for a brush with only `CLIP`
- You can't trigger or move it
- Each one takes one of the [511 model slots](../basics/custom-content.md#precache-limits) of the map, as every brush entity
  does

## See also

- [`func_monsterclip`](func_monsterclip.md) - a brush that blocks only monsters with the flag **MonsterClip**
- [`func_wall`](func_wall.md) - a brush that blocks everything

## Changes since 1.38

- New entity `func_playerclip`
