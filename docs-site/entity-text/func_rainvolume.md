Use `func_rainvolume` to make it rain inside a brush. Set **Allow indoor** if the area has a roof.
Players see the rain when the brush is in view. Where volumes overlap, players see more rain.

If you also use [`env_rain`](env_rain.md) or [`env_snow`](env_snow.md), players see both effects.

Players can adjust how much rain they see with [`cl_weather`](../../playing/options.md#player-cvars).
Rain requires the OpenGL renderer.

## Attributes

- **Name** (`targetname`) - Give the entity a name to switch the rain on or off for all players with a
  [trigger](../guide/trigger-modes.md). Leave **Name** empty to keep it on.
  See [Common keys](common-keys.md#targetname)
- **Raindrops per update** (`intensity`) - Sets how many raindrops appear per update, up to 1000.
  The count applies to the whole brush. Increase it for larger brushes to keep the same density. Default 150
- **Update period** (`update_period`) - Sets how many seconds pass between two batches of raindrops, down to 0.05. Default 0.3
- **Raindrop width** (`raindrop_width`) - Sets the width of a raindrop, in units. Default 2
- **Raindrop tallness** (`raindrop_height`) - Sets the length of a raindrop, in units. Default 80
- **Raindrop min falling speed** (`raindrop_min_speed`) - Sets the minimum speed in units per second. Each raindrop falls at a random speed between the minimum and maximum. Default 500
- **Raindrop max falling speed** (`raindrop_max_speed`) - Sets the maximum speed in units per second. Default 1800
- **Raindrop max life** (`raindrop_life`) - Sets how many seconds a raindrop can fall before it disappears. Default 1.0
- **Wind X** (`wind_x`) [[ported:spirit]] - Sets the wind speed along the map's X axis in units per second.
  A negative value reverses the direction. Set either **Wind X** or **Wind Y** for a steady wind
    - If you leave both keys empty, the wind changes direction every 15 to 30 seconds
- **Wind Y** (`wind_y`) [[ported:spirit]] - Sets the wind speed along the map's Y axis in units per second.
  A negative value reverses the direction
- **Wind spread X** (`wind_rand_x`) [[ported:spirit]] - Varies how fast each raindrop moves along the X axis.
  For example, 50 adds a random speed between -50 and 50 units per second to the wind speed
    - If you leave this key empty, there is no spread
- **Wind spread Y** (`wind_rand_y`) [[ported:spirit]] - Varies how fast each raindrop moves along the Y axis.
  It works the same way as **Wind spread X**
    - If you leave this key empty, there is no spread

## Flags

- **Start Active** (1) - Starts the rain when the map loads. Without this flag, a named `func_rainvolume` starts off
- **Allow indoor** (2) - Allows raindrops to fall under roofs and other surfaces
- **Raindrops not affected by wind** (4) - The raindrops fall straight down, with no wind and no spread, and only
  the puffs of dust still blow with the wind
- **No wind puffs** (32) - No puffs of dust blow across the ground
- **No rain splashes** (64) - Raindrops make no splashes where they hit the ground
- **No ripples on water** (128) - Raindrops make no ripples where they hit water
- **Raindrops go through brush entities** (256) - Raindrops fall through brush entities and only stop at the world
- **Don't stop at the water surface** (512) - Raindrops fall on through water instead of stopping at its surface

## Notes

- Rain makes no sound
- Values of 0 or less restore the defaults for count, update period, size, falling speed and lifetime.
  For wind speed and spread, 0 disables movement or spread along that axis
- SBO also accepts the original key names from Spirit of Half-Life's `rain_modify`. Use `m_flWindX` and `m_flWindY`
  for wind speed and `m_flRandX` and `m_flRandY` for spread
- Use [`trigger_changevalue`](trigger_changevalue.md) or [`trigger_copyvalue`](trigger_copyvalue.md) to change
  any key or flag while the map runs. All players see the change immediately. On a named `func_rainvolume`,
  setting **Start Active** starts the rain and clearing it stops the rain
- The volume can't follow another entity. Changing its `origin` with `trigger_changevalue` moves the rain to
  the new position

## See also

- [`func_snowvolume`](func_snowvolume.md) - snow inside a brush
- [`env_rain`](env_rain.md) - rain over the whole map
- [Weather and fog](../features/weather.md) - fog, rain and snow
- [Changing keys](../guide/changing-keys.md) - how `trigger_changevalue` and `trigger_copyvalue` work

## Changes since 1.38

- `func_rainvolume` is new in SBO 2.0.0
- Since SBO 2.1.0, `func_rainvolume` has the wind keys **Wind X**, **Wind Y**, **Wind spread X** and **Wind
  spread Y**, and its keys can change while the map runs
