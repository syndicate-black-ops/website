Place an `env_snow` anywhere in your map to make it snow outdoors. By default, snowflakes only fall
under a sky texture. Set **Allow indoor** to let them fall under roofs too.

Players can adjust how much snow they see with [`cl_weather`](../../playing/options.md#player-cvars).
Snow requires the OpenGL renderer.

## Attributes

- **Name** (`targetname`) - Give the entity a name to switch the snow on or off for all players with a
  [trigger](../guide/trigger-modes.md). Leave **Name** empty to keep it on.
  See [Common keys](common-keys.md#targetname)
- **Snowflakes per update** (`intensity`) [[ported:featureful]] - Sets how many snowflakes appear per update, up to 1000.
  They appear within 1024 units of each player's view. Default 512
- **Update period** (`update_period`) [[ported:featureful]] - Sets how many seconds pass between two batches of
  snowflakes, down to 0.05. Default 0.5
- **Snowflake min size** (`snowflake_min_size`) [[ported:featureful]] - Sets the size of the smallest snowflakes, in
  units, and each snowflake gets a random size between this and **Snowflake max size**. Default 2.1
- **Snowflake max size** (`snowflake_max_size`) [[ported:featureful]] - Sets the size of the biggest snowflakes, in
  units. Default 2.6
- **Snowflake min falling speed** (`snowflake_min_speed`) [[ported:featureful]] - Sets the minimum speed in units per second. Each snowflake falls at a random speed between the minimum and maximum. Default 131
- **Snowflake max falling speed** (`snowflake_max_speed`) [[ported:featureful]] - Sets the maximum speed in units per second. Default 210
- **Snowflake max life** (`snowflake_life`) [[ported:featureful]] - Sets how many seconds a snowflake can fall before it disappears. Default 3.0
- **Wind X** (`wind_x`) [[ported:spirit]] - Sets the wind speed along the map's X axis in units per second.
  A negative value reverses the direction. Set either **Wind X** or **Wind Y** for a steady wind
    - If you leave both keys empty, the wind changes direction every 15 to 30 seconds
- **Wind Y** (`wind_y`) [[ported:spirit]] - Sets the wind speed along the map's Y axis in units per second.
  A negative value reverses the direction
- **Wind spread X** (`wind_rand_x`) [[ported:spirit]] - Varies how fast each snowflake moves along the X axis.
  For example, 50 adds a random speed between -50 and 50 units per second to the wind speed
    - If you leave this key empty, there is no spread
- **Wind spread Y** (`wind_rand_y`) [[ported:spirit]] - Varies how fast each snowflake moves along the Y axis.
  It works the same way as **Wind spread X**
    - If you leave this key empty, there is no spread

## Flags

- **Start Active** (1) [[ported:featureful]] - Starts the snow when the map loads. Without this flag, a named `env_snow` starts off
- **Allow indoor** (2) [[ported:featureful]] - Allows snowflakes to fall under roofs and other surfaces
- **Snowflakes not affected by wind** (4) [[ported:featureful]] - The snowflakes fall straight down, with no wind and
  no spread
- **Snowflakes go through brush entities** (256) [[ported:featureful]] - Snowflakes fall through doors, walls and
  other brush entities, and only land on the world
- **Don't dissolve in water** (512) [[ported:featureful]] - Snowflakes fall into water instead of melting on its
  surface

## Notes

- The default settings match those in Counter-Strike 1.6
- Values of 0 or less restore the defaults for count, update period, size, falling speed and lifetime.
  For wind speed and spread, 0 disables movement or spread along that axis
- In variable wind, some snowflakes drift at half the wind speed. In steady wind, all snowflakes drift at the
  same speed unless you set a spread
- SBO also accepts the original key names from Spirit of Half-Life's `rain_modify`. Use `m_flWindX` and `m_flWindY`
  for wind speed and `m_flRandX` and `m_flRandY` for spread
- Use [`trigger_changevalue`](trigger_changevalue.md) or [`trigger_copyvalue`](trigger_copyvalue.md) to change
  any key or flag while the map runs. All players see the change immediately. On a named `env_snow`,
  setting **Start Active** starts the snow and clearing it stops the snow
- Only the first unnamed `env_snow` takes effect. If you leave both an [`env_rain`](env_rain.md) and an
  `env_snow` unnamed, only the rain appears
- Named entities add to any rain or snow already falling. You can trigger a named `env_snow` to start a snowfall later

## See also

- [`func_snowvolume`](func_snowvolume.md) - snow only inside a brush
- [`env_rain`](env_rain.md) - rain over the whole map
- [`env_fog`](env_fog.md) - fog over the whole map
- [Weather and fog](../features/weather.md) - fog, rain and snow
- [Changing keys](../guide/changing-keys.md) - how `trigger_changevalue` and `trigger_copyvalue` work

## Changes since 1.38

- `env_snow` is new in SBO 2.0.0
- Since SBO 2.1.0, `env_snow` has the keys and flags of [`func_snowvolume`](func_snowvolume.md), and a name to
  switch it on and off
- Since SBO 2.1.0, `env_snow` has the wind keys **Wind X**, **Wind Y**, **Wind spread X** and **Wind spread Y**, and
  its keys can change while the map runs
