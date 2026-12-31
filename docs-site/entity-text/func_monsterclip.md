A `func_monsterclip` is an invisible wall for monsters. Players and shots pass through it.

It only blocks monsters that have **MonsterClip** checked in their own flags. To block every monster, check
**All monsters** on the `func_monsterclip` instead.

## Attributes

- **Name** (`targetname`) - Triggering the entity turns the brush on or off. The
  [use type](../guide/trigger-modes.md) On makes it block monsters, Off lets them through, and Toggle changes it from
  one to the other. See [Common keys](common-keys.md#targetname)

## Flags

- **Start Off** (1) - The brush doesn't block monsters until you trigger it
- **All monsters** (4) - The brush also blocks monsters that don't have the **MonsterClip** flag

## Notes

- Helicopters (`monster_apache` and `monster_osprey`) and Pitbulls always pass through it
- If it moves with a parent (**Move with**), it pushes the monsters that it blocks, and passes through everything else
- If a monster gets caught inside the brush when it turns on, the monster and the brush's parent can't move until the
  brush turns off

## See also

- [Monster keys](common-keys.md#monsterclip) - the **MonsterClip** flag of the monsters
- [`func_playerclip`](func_playerclip.md) - a brush that only blocks players
- [`func_wall`](func_wall.md) - a brush that blocks everything
- [func_monsterclip on TWHL](https://twhl.info/wiki/page/func_monsterclip) - the Half-Life entity

## Changes since 1.38

- Added `Start Off` flag to `func_playerclip` and `func_monsterclip`
- Added `movewith` support to `func_playerclip` and `func_monsterclip`
- Added `All monsters` flag to `func_monsterclip`
