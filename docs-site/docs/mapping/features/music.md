---
description: "Use ambient_music to play an MP3 for everyone on the map."
---

# Music and sound [[ported:sevenkewp svencoop]]

Use [`ambient_music`](../entities/ambient_music.md) to play an MP3 for everyone on the map.
For a sound that gets quieter as players move away, use [`ambient_generic`](../entities/ambient_generic.md)
with one of the two linear falloff modes. You can also play a WAV file once or loop it regardless of the
loop points in the file.

## `ambient_music`

| Key | Description | Default |
|---|---|---|
| **MP3 file**<br />`message` | The file, as a path from `sound/`, for example `mymap/theme.mp3` | |

It has these flags:

- **Start Silent** (1) - The music doesn't start when the map loads
- **Loop** (2) - The music starts again when it ends

Players control the volume with the MP3 volume setting in their options. Music starts when the map loads unless
you set **Start Silent**. Trigger the entity to start or stop playback.

Only one track can play at a time. Starting a second `ambient_music` replaces the current track. Stopping the
first entity won't interrupt the second track. Players who join later hear the current track from the beginning.
The game adds the MP3 to the download list automatically.

An `ambient_generic` with an `.mp3` file plays it in the same way, as music for every player. If you set its **Play
Mode** to "Loop", it loops.

If the path is invalid, the game removes the entity when the map loads. Set `developer 1` in the console to see
the error. Check the following before loading the map:

- It is a path inside `sound/`, and it ends in `.mp3`
- It has only letters, digits and `/ _ - .`, and no `..`
- It has up to 57 characters

## `ambient_generic` play modes

These keys of `ambient_generic` choose how a sound plays:

| Key | Description | Default |
|---|---|---|
| **Play Mode**<br />`playmode` | How the sound plays, which the table below lists | Default (0) |
| **Linear Min**<br />`linearmin` | Up to this distance, the sound plays at full volume. The distance is in steps of 256 units, so 1 is 256 units | `0` |
| **Linear Max**<br />`linearmax` | From this distance, the sound is silent. The distance is in steps of 256 units, and 0 makes the sound silent at all positions | `0` |

| Value | Mode | What it does |
|---|---|---|
| 0 | Default | The flag **Not Toggled** and the loop points of the WAV file decide |
| 1 | Play once | The sound plays once for each trigger, even a WAV file that has loop points |
| 2 | Loop | The sound loops, even a WAV file that has no loop points |
| 5 | Play once, linear falloff | Like "Play once", with a linear falloff |
| 6 | Loop, linear falloff | Like "Loop", with a linear falloff |

A linear falloff sets the volume for each player by their distance to the entity. The sound is at full volume up to
**Linear Min** and silent from **Linear Max**, and the entity ignores its radius flags. With **Play Everywhere**, the
two falloff modes, "Play once, linear falloff" and "Loop, linear falloff", play like "Play once" and "Loop", without
a falloff.

The lounge music in [`co_sbo_showcase`](../getting-started/editor-setup.md#the-showcase-map) uses "Loop, linear falloff" with **Linear Min**
set to 1 and **Linear Max** set to 3. You hear it at full volume within 256 units and it fades to silence
at 768 units.

![A top view of the lounge music with Linear Min 1 and Linear Max 3: full volume up to 256 units from the ambient_generic, half volume at 512 units and silent from 768 units | 480](../../assets/img/diagram-music-falloff.webp)

*How the music volume falls off with distance, seen from above*

In modes 1 to 6, the server starts playback for each player separately. Players who join later hear the sound
one second after joining.

For a smooth loop, use a WAV file with loop points. Without them, the sound restarts each time a player comes
into range. If the game can't read the file's duration, it uses the **Default** play mode. Set `developer 1`
in the console to see warnings about missing loop points or an unreadable duration.
See [Looping a sound](https://developer.valvesoftware.com/wiki/Looping_a_sound) for more details.

## Changes since 1.38

- `ambient_music` and the `ambient_generic` keys **Play Mode**, **Linear Min** and **Linear Max** are new in SBO 2.0.0

## See also

- <SdkFile path="sdk/examples/maps/co_sbo_showcase/" /> - the playable map, its source and a guide to the rooms
- [`ambient_music`](../entities/ambient_music.md) - the music entity
- [`ambient_generic`](../entities/ambient_generic.md) - every key of the sound entity
- [Custom content](../basics/custom-content.md) - how players download your sounds
