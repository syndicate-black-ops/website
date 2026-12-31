Place an `env_fog` anywhere in your map to add fog outdoors and indoors. If several `env_fog` entities
are active, the game uses the first one.

## Attributes

- **Name** (`targetname`) - Triggering the entity switches the fog on or off, and the fog fades to its new state
  over about a second. Without a name, the fog is always on. See [Common keys](common-keys.md#targetname)
- **Fog color** (`rendercolor`) - Sets the color of the fog, as red, green and blue from 0 up to 255
- **Density** (`density`) - Higher values make objects fade into the fog at shorter distances. You can enter any
  value from 0 to 0.01. Values outside this range disable the fog
    - Misty (0.0005)
    - Thin (0.0007)
    - Hazy (0.001)
    - Moderate (0.003)
    - Dense (0.005)
    - Thick (0.01)

## Flags

- **Start active** (1) - Enables fog when the map loads. Without this flag, a named `env_fog` starts off

## Notes

- The fog is off while the player's view is in water, slime or lava
- Players who join later get the fog as it is at that moment
- If [`trigger_changevalue`](trigger_changevalue.md) or [`trigger_copyvalue`](trigger_copyvalue.md) changes **Fog
  color** or **Density** while the fog is on, every player sees the new fog immediately. See [Changing
  keys](../guide/changing-keys.md)

## See also

- [`env_fogzone`](env_fogzone.md) - fog inside a brush
- [`env_rain`](env_rain.md) - rain over the map
- [`env_snow`](env_snow.md) - snow over the map
- [Weather and fog](../features/weather.md) - fog, rain and snow

## Changes since 1.38

- `env_fog` is new in SBO 2.0.0
