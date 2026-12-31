---
description: "You can add rain, snow or fog to the whole map or limit it to a specific area."
---

# Weather and fog

You can add rain, snow or fog to the whole map or limit it to a specific area. For example, you can make it
rain in a courtyard and fill a tunnel with fog without affecting nearby streets.

Visit the courtyard in [`co_sbo_showcase`](../getting-started/editor-setup.md#the-showcase-map) to see rain and snow. Use the buttons on the
west wall to switch the map's fog and a fog zone on and off.

![Rain in the showcase courtyard, with ripples on the pool](../../assets/img/clips/courtyard-rain.webp)

*Rain with ripples on a pool*

## Rain and snow

Place an [`env_rain`](../entities/env_rain.md) or [`env_snow`](../entities/env_snow.md) anywhere in your map
and leave **Name** empty. The defaults match the rain and snow settings in Counter-Strike 1.6. You can adjust
the number of raindrops or snowflakes, their size, how fast they fall and how long they last.

By default, rain and snow only fall under a sky texture. The game checks for a texture whose name starts with
`sky` or the [`env_sky`](sky.md) texture. Rooms, tunnels and areas under overhangs stay dry unless you set
**Allow indoor**. Raindrops splash on solid ground and make ripples on water.

If you place both entities without names, only the rain appears. Give an entity a name to control it separately.
Named entities start off unless you set **Start Active**. Triggering one affects every player. For example, leave
one `env_rain` unnamed for light rain and trigger a second, named `env_rain` to make it rain harder during a storm.

The game draws rain and snow around each player. Players can adjust how much they see with
[`cl_weather`](../../playing/options.md#player-cvars). Rain and snow are silent. To add the sound of rain, use an
[`ambient_generic`](../entities/ambient_generic.md) to loop `ambience/rain.wav`.

### Wind

By default, the wind changes direction every 15 to 30 seconds. Set **Wind X** or **Wind Y** [[ported:spirit]]
to keep the wind steady. These values control how fast the wind moves raindrops, snowflakes and dust along
the map's X and Y axes, in units per second.

Use **Wind spread X** and **Wind spread Y** to vary the speed of individual drops or flakes. For example, a
spread of 150 along X adds a random speed between −150 and 150 units per second along that axis.

- Set **Wind X** to 100 and **Wind Y** to 200 to make the rain blow in one direction
- Set both wind speeds to 0 and both spreads to 150 to scatter the drops in different directions
- Set **Not affected by wind** to make rain or snow fall straight down, regardless of wind speed or spread

![Rain with Wind X 100 and Wind Y 200: every drop slants in the same direction](../../assets/img/clips/rain-fixed-wind.webp)

*Rain with **Wind X** set to 100 and **Wind Y** set to 200*

SBO also accepts Spirit of Half-Life's original key names, `m_flWindX`, `m_flWindY`, `m_flRandX` and `m_flRandY`.
The same wind speed can look different in the two games because faster drops fall at a steeper angle. Raindrops
fall at 900 units per second in Spirit of Half-Life and between 500 and 1800 by default in SBO.

### Changing the weather while the map runs

Use [`trigger_changevalue`](../entities/trigger_changevalue.md) or
[`trigger_copyvalue`](../entities/trigger_copyvalue.md) to change any rain or snow key or flag, including those
on brush entities. Every player sees the changes immediately. For example, you can double the wind speed,
increase the number of drops per update or set **Start Active** to turn on a named entity.

Setting the count, update period, size, falling speed or lifetime to 0 or less restores its default.
See [Changing keys](../guide/changing-keys.md) for more details.

Try the STORM and CALM buttons in <SdkFile path="sdk/examples/maps/co_example_weather/" /> to see how
the rain changes while the map runs.

### Rain or snow in one area

Cover the area with a brush and turn it into a [`func_rainvolume`](../entities/func_rainvolume.md) or
[`func_snowvolume`](../entities/func_snowvolume.md). Set **Allow indoor** if you want rain or snow under a roof.

**Raindrops per update** and **Snowflakes per update** apply to the whole brush. Increase the count for a larger
brush to keep the same density. If you already have rain or snow across the map, players inside the brush see both.

Leave **Name** empty to keep the volume on. Give it a name to switch it on and off with a trigger. Named volumes
start off unless you set **Start Active**.

## Map fog: `env_fog`

Place an [`env_fog`](../entities/env_fog.md) anywhere in your map. The farther away a wall, player or object is,
the more it blends into the fog.

![The same hall without fog, with red fog at Hazy (0.001) and Moderate (0.003), and with blue fog at Hazy (0.001): color and density are the env_fog's keys](../../assets/img/map-fog.webp)

*One hall without fog and with three env_fog settings*

| Key | Description | Default |
|---|---|---|
| **Fog color**<br />`rendercolor` | The color of the fog | `128 128 128` |
| **Density**<br />`density` | How thick the fog is, from 0 for no fog up to 0.01 for very thick fog. A value below 0 or above 0.01 means no fog. The editor gives these choices: Misty (0.0005), Thin (0.0007), Hazy (0.001), Moderate (0.003), Dense (0.005) and Thick (0.01). You can also type a different value | Misty (0.0005) |

Leave **Name** empty to keep the fog on. To switch it on and off with a trigger, give the entity a name.
Named entities start off unless you set **Start active** (1). Use the [trigger modes](../guide/trigger-modes.md)
On and Off to enable or disable the fog.

If more than one `env_fog` is active, the game uses the first one. Changes fade in over about a second.

## Fog volumes: `env_fogzone`

Turn a brush into an [`env_fogzone`](../entities/env_fogzone.md) to set a different fog color or density in
one area. The fog fills the box around the brush. Set **Density** to **None** (`0`) to keep a room clear on a foggy map.

Players can see the fog from outside. The farther they look through it, the thicker it appears. Where the fog meets open air,
it thins out over the last 64 units or a quarter of the zone's width in that direction, whichever is less.
It stays thick against walls, floors and ceilings.

As players walk into the zone, its fog gradually replaces the map's fog. Walls, floors and players inside the
zone also fade into the fog.

![Walking into a green env_fogzone: the fog shows from outside the room and surrounds the view inside it](../../assets/img/clips/fogzone-walk.webp)

*Walking into a green fog zone*

An unnamed zone is always on. Give it a name to control it with a trigger. Named zones start on by default.
Clear **Active** (1) to start with the zone off. Spectators using the free camera see the same fog a player
would see at the camera's position.

![Side view of a fog zone: map fog outside, the zone's fog deeper inside | 480](../../assets/img/diagram-fogzone.webp)

*A fog zone inside map fog, seen from the side*

## Notes

- Rain, snow and fog require the OpenGL renderer
- Underwater, the game uses its own water fog
- The map's fog doesn't affect the 2D skybox or the [3D sky](sky.md). You can give the sky room its own
  [sky fog](sky.md#sky-fog)
- Fog only affects what players see. Monsters can still see through it

## Changes since 1.38

- `env_rain`, `env_snow`, `func_rainvolume`, `func_snowvolume`, `env_fog` and `env_fogzone` are new in SBO 2.0.0
- SBO 2.0.0 replaced the weather entity in [old maps](../basics/old-maps.md#sbo-138-entities) with `env_rain` or
  `env_snow` because the original entity could crash the game
- `env_rain` and `env_snow` get the keys of the rain and snow volumes (amount, drop size, speed and more), and all four get wind keys to blow the rain or snow in a set direction

## See also

- <SdkFile path="sdk/examples/maps/co_sbo_showcase/" /> - the playable map, its source and a guide to the rooms
- [`env_rain`](../entities/env_rain.md) and [`env_snow`](../entities/env_snow.md) - rain or snow on the whole map
- [`func_rainvolume`](../entities/func_rainvolume.md) and [`func_snowvolume`](../entities/func_snowvolume.md) - rain
  or snow in one area
- [`env_fog`](../entities/env_fog.md) and [`env_fogzone`](../entities/env_fogzone.md) - map fog and fog volumes
- [Changing keys](../guide/changing-keys.md) - `trigger_changevalue` and `trigger_copyvalue`
- [3D sky](sky.md) - the sky room and the `env_sky` texture
- [Old maps](../basics/old-maps.md) - what happens to the removed SBO 1.38 weather entity
