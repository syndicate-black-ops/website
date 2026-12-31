A `func_monsterclip` blocks only monsters with the flag **MonsterClip**, and lets players, other monsters and shots
through. The brush isn't drawn.

## Attributes

- **Name** (`targetname`) - Triggering the entity switches the brush on or off: the
  [use type](../guide/trigger-modes.md) On makes it block monsters, Off lets them through, and Toggle switches it. See
  [Common keys](common-keys.md#targetname)

## Flags

- **Start Off** (1) - The brush doesn't block monsters until you trigger it

## Notes

- With **Move with**, it pushes the monsters it blocks, and goes through everything else
- If it turns on around a monster it blocks, the monster is stuck until it turns off again. On a parent that is
  moving, the monster also blocks the parent until then

## See also

- [Monster keys](common-keys.md#monsterclip) - the flag **MonsterClip** of the monsters
- [`func_playerclip`](func_playerclip.md) - a brush that only blocks players
- [`func_wall`](func_wall.md) - a brush that blocks everything
- [func_monsterclip on TWHL](https://twhl.info/wiki/page/func_monsterclip) - the Half-Life entity
