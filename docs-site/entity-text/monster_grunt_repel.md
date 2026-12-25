A `monster_grunt_repel` sends a Fed down a rope when you trigger it, and the Fed then joins the fight as a
[`monster_human_grunt`](monster_human_grunt.md). It works once, unless you set **Repeatable**.

## Attributes

- **Spawn position** (`spawnorigin`) - Sets where the Fed comes down, as a [locus position](../guide/locus.md) that
  the entity works out again for each Fed, so it can be `x y z`, an entity name or `!activator`. With an `@` before an
  entity name, such as `@roof`, the entity picks a random one of all entities with that name. It picks one without a
  monster or a player in the way if it can, and the Fed faces the way that entity does
    - If you leave this key empty, the Fed comes down at the entity
    - If the name is that of a [`calc_position`](calc_position.md), with or without the `@`, the Fed comes down at the
      point that it works out
- **Preview Sequence** (`sequence`) - Only sets the pose of the model preview in the editor, because in the game this
  entity has no model and the Fed picks its own animations

## Flags

- **Repeatable** (8) - The entity sends a Fed each time you trigger it. Without this flag, it sends one and is then
  removed

## Notes

- The Fed appears at the entity or its **Spawn position**, and the rope hangs from 112 units above that point, so it
  needs a clear drop below it
- With **Repeatable**, leave at least one second between two triggers. A Fed that appears inside the one before gets
  stuck with it, and both hang on the rope
- A monster that stands under the rope runs out of the way, up to 384 units below the Fed. It stays if it is fighting,
  in a script or has nowhere to go
- When the map has no free entity among the 2048 that players can see, the Fed comes as soon as there is one
- The Fed starts with its default keys

## See also

- [`monster_human_grunt`](monster_human_grunt.md) - the Fed it sends
- [`monster_grunt_hunter_repel`](monster_grunt_hunter_repel.md) - the same for a Fed Hunter
- [monster_grunt_repel on TWHL](https://twhl.info/wiki/page/monster_grunt_repel) - the Half-Life entity

## Changes since 1.38

- `monster_grunt_repel` and `monster_grunt_hunter_repel` have a new Repeatable flag, which sends a Fed every time they
  are triggered, and a new Spawn position key, which sets where the rope comes down
- Monsters under a rappelling Fed now move out of the way
