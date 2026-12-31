---
description: "Use env_fogzone to change the fog color or density in one area."
---
Use `env_fogzone` to change the fog color or density in one area. The fog fills the box around the brushes.
Players can see the haze from outside. As they walk in, the local fog gradually replaces the map's
[`env_fog`](env_fog.md) settings.

## Attributes

- **Name** (`targetname`) - Triggering the entity switches the zone on or off. Without a name, the zone is always on.
  See [Common keys](common-keys.md#targetname)
- **Fog color** (`rendercolor`) - Sets the color of the fog inside the zone, as red, green and blue from 0 up to 255
- **Density** (`density`) - Higher values make objects fade into the fog at shorter distances. You can enter any
  value from 0 to 0.01. Values outside this range disable the fog
    - None (0) - No fog inside the zone, even when the map has fog
    - Misty (0.0005)
    - Thin (0.0007)
    - Hazy (0.001)
    - Moderate (0.003)
    - Dense (0.005)
    - Thick (0.01)

## Flags

- **Active** (1) - A zone with a **Name** is on when the map starts. Without this flag, a named zone starts off. This
  flag is set by default

## Notes

- In free view, spectators see the fog at their camera's position
- The game draws only the first 32 fog zones
- If [`trigger_changevalue`](trigger_changevalue.md) or [`trigger_copyvalue`](trigger_copyvalue.md) changes **Fog
  color**, **Density** or the zone's position, the zone updates immediately for all players. See [Changing
  keys](../guide/changing-keys.md)

## See also

- [`env_fog`](env_fog.md) - fog over the whole map
- [`color_correction_volume`](color_correction_volume.md) - changes the colors of the view inside a brush
- [Weather and fog](../features/weather.md) - fog, rain and snow

## Changes since 1.38

- `env_fogzone` is new in SBO 2.0.0
