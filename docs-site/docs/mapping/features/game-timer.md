---
description: "A game_timer shows a countdown on every player's HUD."
---

# HUD timer

A [`game_timer`](../entities/game_timer.md) shows a countdown on every player's HUD. You can trigger one target
when the warning starts and another when time runs out.

The timer looks and works like the one in the Source version of SBO. It uses the same keys and defaults.
In GoldSrc, you control it with triggers and targets in place of Source's inputs and outputs.

By default, the timer appears at the top center of the HUD. The progress bar runs across the top of the
timer. If you add a caption, it appears between the bar and the time.
The countdown turns red when the warning starts. In [`co_sbo_showcase`](../getting-started/editor-setup.md#the-showcase-map),
press the END button on the tower to start the 10-second countdown.

![The tower timer shows 0:07, then turns red with 0:03 left](../../assets/img/screens/game-timer.webp)

*The countdown before and after the warning starts*

## Turning it on and off

A timer with **Start Disabled** set to Yes, which is the default, stays hidden until you trigger it. With No, it runs as
soon as the map starts. The [use type](../guide/trigger-modes.md) of the trigger decides what happens:

| Trigger | What happens |
|---|---|
| On | The timer shows and runs. A timer with no time left starts again from **Timer Length**. A timer that you turned off before the end continues from where it stopped |
| Off | The timer stops and hides, and it keeps its time left |
| Toggle | Works like On when the timer is off, and like Off when it is on |
| Set, from a [`game_counter_set`](../entities/game_counter_set.md) | The time left becomes the value, in seconds |

With **Start Paused** set to Yes, an On shows the timer but doesn't start it, and the time flashes while the timer
is paused. When **Warn Time** seconds are left, the timer triggers **Target when warned**, turns red and flashes. When the time is up, it triggers **Target when
finished**. Then, with **Disable On Finish** set to Yes, the timer hides, and with No, it stays on the HUD at `0:00`.

## Keys

| Key | Description | Default |
|---|---|---|
| **Timer Length**<br />`timer_length` | How many seconds the timer runs | `0` |
| **Max Length**<br />`max_length` | The highest time left, in seconds, that a change can set or add. With 0, there is no limit, and the bar, the time gone by and the default warning use **Timer Length** | `0` |
| **Warn Time**<br />`warn_time` | How many seconds are left when the warning comes, where -1 means a quarter of the length | `-1` |
| **Start Disabled**<br />`StartDisabled` | With Yes, the timer stays hidden until you trigger it. With No, it runs as soon as the map starts | Yes (1) |
| **Start Paused**<br />`start_paused` | With Yes, an On shows the timer but doesn't start it | No (0) |
| **Show Time Remaining**<br />`show_time_remaining` | With "Show remaining time" (1), the timer shows the time left. With "Show elapsed time" (0), it shows the time gone by | Show remaining time (1) |
| **Disable On Finish**<br />`disable_on_finish` | With Yes, the timer hides when the time is up, and with No, it stays on the HUD at `0:00` | Yes (1) |
| **Show In HUD**<br />`show_in_hud` | With No, the timer runs and triggers its targets, but it doesn't show | Yes (1) |
| **Progress Bar Max Segments**<br />`progress_bar_max` | How many segments to draw in the progress bar. Use -1 for one segment per second, up to 15. Use 0 to hide the bar | `-1` |
| **Progress Bar Override**<br />`progress_bar_override` | How many segments the bar shows. -1 follows the progress of the timer | `-1` |
| **HUD X Override**, **HUD Y Override**<br />`x`, `y` | The position from 0 to 1, from left to right and from top to bottom, where -1 centers the timer at the top | `-1` |
| **Timer Caption**<br />`timer_caption` | The text above the time. `\n` starts a new line, and a `#Token` shows translated text | |
| **Caption Width**<br />`caption_width` | How many pixels wide the caption can be on a 1080p screen before it wraps, where 0 means it never wraps | `260` |
| **Caption Lines**<br />`caption_lines` | How many lines the caption can have, from 1 to 4 | `2` |
| **Target when finished**<br />`target` | The timer triggers it when the time is up | |
| **Target when warned**<br />`warntarget` | The timer triggers it once, when the time left gets to **Warn Time** | |
| **Target when paused**<br />`pausetarget` | The timer triggers it when the timer pauses, and also when a running timer finishes or you turn it off | |
| **Target when resumed**<br />`resumetarget` | The timer triggers it when the timer starts to run | |

## Changing a running timer

A [`trigger_changevalue`](../entities/trigger_changevalue.md) or a
[`trigger_copyvalue`](../entities/trigger_copyvalue.md) can set every key above on a running timer, and the HUD
changes immediately for every player. Four more keys are only for this:

| Key | What it does |
|---|---|
| `time_remaining` | Sets the time left, in seconds |
| `add_time` | Adds seconds, but not on a timer that is off |
| `remove_time` | Takes seconds away, but not on a timer that is off |
| `paused` | 1 pauses the timer, and 0 lets it run again |

**Max Length** limits every change. A `trigger_copyvalue` that reads `time_remaining` copies the time left into a
key of another entity.

## Notes

- Only one timer shows at a time: the first timer in the map's entity list that is on
- A player who joins sees the current time
- A timer keeps running through a new round, because nothing resets it between rounds
- The timer triggers its targets after it has changed its state. So a target that triggers the timer again finds it
  in that new state, for example finished and hidden

## Changes since 1.38

- `game_timer` is new in SBO 2.0.0

## See also

- <SdkFile path="sdk/examples/maps/co_sbo_showcase/" /> - the playable map, its source and a guide to the rooms
- [`game_timer`](../entities/game_timer.md) - the entity page
- [`game_counter_set`](../entities/game_counter_set.md) - sets the time left with Set
- [Changing keys](../guide/changing-keys.md) - how to change the keys of a running timer
- [Round hooks](../guide/round-hooks.md) - what happens at each round start
