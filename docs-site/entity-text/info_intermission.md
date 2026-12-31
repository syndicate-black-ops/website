---
description: "An info_intermission sets the camera position for spectators when there's nobody to watch."
---
An `info_intermission` sets the camera position for spectators when there's nobody to watch. Players who
join at that point see the same view. Bounty Killer also uses this entity for the death camera.
Set **Look at** to aim the camera at another entity.

## Attributes

- **Look at** (`target`) - Names the entity the view looks at
    - If you leave this key empty, the spectator view looks along the **Pitch Yaw Roll** of the point, and the death
      camera looks east

## Notes

- A player who joins, or starts to spectate, while there is nobody to watch sees the map from one of these points,
  picked at random. When there is a player to watch, or the map has no point, spectating starts as usual
- Until the first round of the map starts, players who have chosen their loadout keep watching from the same place.
  After that, they wait for the next round as usual
- The death camera of Bounty Killer uses one of the first four points

## See also

- [Spectating](../../playing/spectating.md) - how spectating works
- [info_intermission on TWHL](https://twhl.info/wiki/page/info_intermission) - the Half-Life entity

## Changes since 1.38

- A player who joins, or a new spectator, with nobody to watch starts at one of these points
- On maps with intermission points, your view stays in the same place after you choose your loadout, until the first
  round starts
