Trigger a `func_breakable_effect` to play the sound of something breaking and scatter pieces (gibs).
For example, choose Glass to hear glass shatter and see shards fly. The brush is invisible and you can
walk through it. Use a [`func_breakable`](func_breakable.md) if you want the brush itself to break.

## Attributes

- **Name** (`targetname`) - Triggering the entity plays the sound and scatters the gibs. See
  [Common keys](common-keys.md#targetname)
- **Material type** (`material`) - Sets the sound and the default gibs. Unbreakable Glass uses the same
  sound and gibs as Glass
    - Glass (0)
    - Wood (1)
    - Metal (2)
    - Flesh (3)
    - Cinder Block (4)
    - Ceiling Tile (5)
    - Computer (6)
    - Unbreakable Glass (7)
    - Rocks (8)
- **Gib Model** (`gibmodel`) - Sets a custom model for the gibs
- **Custom number of gibs** (`m_iGibs`) - Sets how many gibs to scatter, up to 255. Use 0 to let the game
  choose or -1 to play only the sound
- **At position** (`position`) - Sets where the gibs appear. The sound still comes from the brush. Enter a
  [locus position](../guide/locus.md), such as `0 0 64`, an entity's name or `!activator` for the entity
  that started the trigger chain
    - If you leave this key empty, the gibs appear at the brush's center

## Flags

- **Repeatable** (1) - Lets you trigger the effect again. Without this flag, the game removes the entity
  after one use
- **Smoke trails on gibs** (8192) - The gibs leave trails of smoke
- **Transparent gibs** (16384) - Makes the gibs see-through

## Notes

- If the game can't find the position you set in **At position**, it skips both the sound and the gibs
- Players who join after you trigger the effect won't see the gibs from that trigger

## See also

- [`func_breakable`](func_breakable.md) - a brush that breaks
- [`env_shooter`](env_shooter.md) - shoots a model or a sprite of your choice

## Changes since 1.38

- `func_breakable_effect` is new in SBO 2.0.0
