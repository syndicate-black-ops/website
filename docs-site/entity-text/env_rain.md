Place an `env_rain` anywhere in your map to make it rain outdoors. By default, raindrops only fall
under a sky texture. Set **Allow indoor** to let them fall under roofs too.

Players can adjust how much rain they see with [`cl_weather`](../../playing/options.md#player-cvars).
Rain requires the OpenGL renderer.

## Attributes

- **Name** (`targetname`) - Give the entity a name to switch the rain on or off for all players with a
  [trigger](../guide/trigger-modes.md). Leave **Name** empty to keep it on.
  See [Common keys](common-keys.md#targetname)
- **Raindrops per update** (`intensity`) [[ported:featureful]] - Sets how many raindrops appear per update, up to 1000.
  They appear within 400 units of each player's view. Default 150
- **Update period** (`update_period`) [[ported:featureful]] - Sets how many seconds pass between two batches of
  raindrops, down to 0.05. Default 0.3
- **Raindrop width** (`raindrop_width`) [[ported:featureful]] - Sets the width of a raindrop, in units. Default 2
- **Raindrop tallness** (`raindrop_height`) [[ported:featureful]] - Sets the length of a raindrop, in units.
  Default 80
- **Raindrop min falling speed** (`raindrop_min_speed`) [[ported:featureful]] - Sets the minimum speed in units per second. Each raindrop falls at a random speed between the minimum and maximum. Default 500
- **Raindrop max falling speed** (`raindrop_max_speed`) [[ported:featureful]] - Sets the maximum speed in units per second. Default 1800
- **Raindrop max life** (`raindrop_life`) [[ported:featureful]] - Sets how many seconds a raindrop can fall before it disappears. Default 1.0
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

- **Start Active** (1) [[ported:featureful]] - Starts the rain when the map loads. Without this flag, a named `env_rain` starts off
- **Allow indoor** (2) [[ported:featureful]] - Allows raindrops to fall under roofs and other surfaces
- **Raindrops not affected by wind** (4) [[ported:featureful]] - The raindrops fall straight down, with no wind and
  no spread, and only the puffs of dust still blow with the wind
- **No wind puffs** (32) [[ported:featureful]] - No puffs of dust blow across the ground
- **No rain splashes** (64) [[ported:featureful]] - Raindrops make no splashes where they hit the ground
- **No ripples on water** (128) [[ported:featureful]] - Raindrops make no ripples where they hit water
- **Raindrops go through brush entities** (256) [[ported:featureful]] - Raindrops fall through brush entities and
  only stop at the world
- **Don't stop at the water surface** (512) [[ported:featureful]] - Raindrops fall on through water instead of
  stopping at its surface

## Notes

- The default settings match those in Counter-Strike 1.6
- Rain makes no sound
- Values of 0 or less restore the defaults for count, update period, size, falling speed and lifetime.
  For wind speed and spread, 0 disables movement or spread along that axis
- Dust blows in the same direction as the wind
- SBO also accepts the original key names from Spirit of Half-Life's `rain_modify`. Use `m_flWindX` and `m_flWindY`
  for wind speed and `m_flRandX` and `m_flRandY` for spread. Faster drops fall at a steeper angle in the same wind
- Use [`trigger_changevalue`](trigger_changevalue.md) or [`trigger_copyvalue`](trigger_copyvalue.md) to change
  any key or flag while the map runs. All players see the change immediately. On a named `env_rain`,
  setting **Start Active** starts the rain and clearing it stops the rain
- Only the first unnamed `env_rain` takes effect. If you leave both an `env_rain` and an
  [`env_snow`](env_snow.md) unnamed, only the rain appears
- Named entities add to any rain or snow already falling. For example, trigger a second `env_rain` to make it rain harder

## See also

- [`func_rainvolume`](func_rainvolume.md) - rain only inside a brush
- [`env_snow`](env_snow.md) - snow over the whole map
- [`env_fog`](env_fog.md) - fog over the whole map
- [Weather and fog](../features/weather.md) - fog, rain and snow
- [Changing keys](../guide/changing-keys.md) - how `trigger_changevalue` and `trigger_copyvalue` work

## Changes since 1.38

- `env_rain` is new in SBO 2.0.0
- Since SBO 2.1.0, `env_rain` has the keys and flags of [`func_rainvolume`](func_rainvolume.md), and a name to
  switch it on and off
- Since SBO 2.1.0, `env_rain` has the wind keys **Wind X**, **Wind Y**, **Wind spread X** and **Wind spread Y**, and
  its keys can change while the map runs
