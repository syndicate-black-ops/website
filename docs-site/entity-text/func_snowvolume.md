Use `func_snowvolume` to make it snow inside a brush. Set **Allow indoor** if the area has a roof.
Players see the snow when the brush is in view. Where volumes overlap, players see more snow.

If you also use [`env_rain`](env_rain.md) or [`env_snow`](env_snow.md), players see both effects.

Players can adjust how much snow they see with [`cl_weather`](../../playing/options.md#player-cvars).
Snow requires the OpenGL renderer.

## Attributes

- **Name** (`targetname`) - Give the entity a name to switch the snow on or off for all players with a
  [trigger](../guide/trigger-modes.md). Leave **Name** empty to keep it on.
  See [Common keys](common-keys.md#targetname)
- **Snowflakes per update** (`intensity`) - Sets how many snowflakes appear per update, up to 1000.
  The count applies to the whole brush. Increase it for larger brushes to keep the same density. Default 150
- **Update period** (`update_period`) - Sets how many seconds pass between two batches of snowflakes, down to 0.05. Default 0.5
- **Snowflake min size** (`snowflake_min_size`) - Sets the size of the smallest snowflakes, in units, and each
  snowflake gets a random size between this and **Snowflake max size**. Default 2.1
- **Snowflake max size** (`snowflake_max_size`) - Sets the size of the biggest snowflakes, in units. Default 2.6
- **Snowflake min falling speed** (`snowflake_min_speed`) - Sets the minimum speed in units per second. Each snowflake falls at a random speed between the minimum and maximum. Default 131
- **Snowflake max falling speed** (`snowflake_max_speed`) - Sets the maximum speed in units per second. Default 210
- **Snowflake max life** (`snowflake_life`) - Sets how many seconds a snowflake can fall before it disappears. Default 3.0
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

- **Start Active** (1) - Starts the snow when the map loads. Without this flag, a named `func_snowvolume` starts off
- **Allow indoor** (2) - Allows snowflakes to fall under roofs and other surfaces
- **Snowflakes not affected by wind** (4) - The snowflakes fall straight down, with no wind and no spread
- **Snowflakes go through brush entities** (256) - Snowflakes fall through doors and other brush entities, and only
  land on the world
- **Don't dissolve in water** (512) - Snowflakes fall into water instead of melting on its surface

## Notes

- Values of 0 or less restore the defaults for count, update period, size, falling speed and lifetime.
  For wind speed and spread, 0 disables movement or spread along that axis
- SBO also accepts the original key names from Spirit of Half-Life's `rain_modify`. Use `m_flWindX` and `m_flWindY`
  for wind speed and `m_flRandX` and `m_flRandY` for spread
- Use [`trigger_changevalue`](trigger_changevalue.md) or [`trigger_copyvalue`](trigger_copyvalue.md) to change
  any key or flag while the map runs. All players see the change immediately. On a named `func_snowvolume`,
  setting **Start Active** starts the snow and clearing it stops the snow
- The volume can't follow another entity. Changing its `origin` with `trigger_changevalue` moves the snow to
  the new position

## See also

- [`func_rainvolume`](func_rainvolume.md) - rain inside a brush
- [`env_snow`](env_snow.md) - snow over the whole map
- [Weather and fog](../features/weather.md) - fog, rain and snow
- [Changing keys](../guide/changing-keys.md) - how `trigger_changevalue` and `trigger_copyvalue` work

## Changes since 1.38

- `func_snowvolume` is new in SBO 2.0.0
- Since SBO 2.1.0, `func_snowvolume` has the wind keys **Wind X**, **Wind Y**, **Wind spread X** and **Wind
  spread Y**, and its keys can change while the map runs
