---
description: "Use env_tutor to show players a short hint with an icon and a sound."
---

# Tutor messages [[ported:cs]]

Use [`env_tutor`](../entities/env_tutor.md) to show players a short hint with an icon and a sound.
The message appears in the top right corner by default. You can move it anywhere on the screen.

SBO uses the tutor window from Counter-Strike: Condition Zero. Each player sees one hint at a time.
If you send another hint while one is still visible, the game can queue it for that player.

Each time you spawn in [`co_sbo_showcase`](../getting-started/editor-setup.md#the-showcase-map), a hint appears in the middle of your screen.

![A centered tutor message in the showcase spawn hall](../../assets/img/showcase-tutor.webp)

*A centered tutor message*

## Showing and closing

| Trigger | What happens |
|---|---|
| On or Toggle | The message shows, or it waits in the queue |
| Off | The message closes, or it leaves the queue |

By default, the message is for every player, also for dead players, players who wait for the next round and
spectators. A player who is still in the join menus and a Game Master don't get it. With the flag **Activator only**
(1), it is only for the player who triggered it, if they are alive. With **Show on player spawn** (4), it shows each
time a player spawns. With a **Master**, the message shows only while the master is on.

A player sees each message one time for each map. With the flag **Repeatable** (8), a player sees it again, up to
**Max shows per player** times. The entity triggers **Target** when the message shows to a player, and **Target when
closed** when the message closes for a player, each time with that player as the activator. Dead players and spectators
don't trigger them.

## Text

The game replaces these placeholders separately for each player:

| You write | It shows |
|---|---|
| `\n` | A new line |
| `%n` | The name of the player |
| `%+reload%` | The key bound to a command, so "Press %+reload% to reload" shows "Press R to reload", and "UNBOUND" if the player has no key for it |
| `#Token` | An entry from the translation files of the game |

The text can have up to 1023 bytes.

## Keys

| Key | Description | Default |
|---|---|---|
| **Text**<br />`message` | The text of the message | |
| **Type**<br />`type` | The colors, the icon and the sound, which the table below lists | Default (1) |
| **Icon**<br />`icon` | The icon:<br /><br />&bull;&nbsp;The type's (0) - the icon of the **Type**<br />&bull;&nbsp;None (1)<br />&bull;&nbsp;`i` (2)<br />&bull;&nbsp;`!` (3)<br />&bull;&nbsp;Skull (4)<br />&bull;&nbsp;Big `i` (5)<br />&bull;&nbsp;Big `!` (6) | The type's (0) |
| **Custom icon**<br />`iconfile` | A `.tga` file, for example `gfx/mymap/hint.tga`. If you set one, the entity ignores **Icon** | |
| **Sound**<br />`sound` | The sound:<br /><br />&bull;&nbsp;The type's (0) - the sound of the **Type**<br />&bull;&nbsp;None (1)<br />&bull;&nbsp;`events/tutor_msg.wav` (2)<br />&bull;&nbsp;`events/friend_died.wav` (3)<br />&bull;&nbsp;`events/enemy_died.wav` (4) | The type's (0) |
| **Custom sound**<br />`soundfile` | A sound file. If you set one, the entity ignores **Sound**. Only the player who sees the message hears it | |
| **Text color**<br />`color` | The color of the text. If you leave it empty, the message uses the color of its **Type** | |
| **Icon color**<br />`iconcolor` | Use `255 255 255` to keep the original colors. If you leave this empty, small icons match the text color and large and custom icons keep their own colors | |
| **Background**<br />`bgcolor` | The background as `R G B A`. If you leave it empty, it is `0 0 0 200` | |
| **Border**<br />`bordercolor` | The border as `R G B A`. If you leave it empty, the border uses the default menu color | |
| **Alignment**<br />`align` | The position of the window, which the table below lists | Top right (0) |
| **X**, **Y**<br />`x`, `y` | The position from 0 to 1, from left to right and from top to bottom, where -1 uses the position of the **Alignment** | `-1` |
| **Hold Time**<br />`holdtime` | How many seconds the message stays on the screen, where 0 keeps it until you trigger it off | `6` |
| **Priority**<br />`priority` | A message with a higher priority shows first | `0` |
| **Interrupt**<br />`interrupt` | With Yes (1), the message replaces a message on the screen that has the same or a lower priority. With No (0), it waits in the queue | No (0) |
| **Queue lifetime**<br />`lifetime` | How many seconds the message waits in the queue, where 0 means no limit and -1 means it doesn't wait | `0` |
| **Max shows per player**<br />`maxshows` | With **Repeatable**, how many times each player sees it, where 0 means no limit | `0` |
| **Target when closed**<br />`closetarget` | The entity triggers it when the message closes for a player, with that player as the activator | |

| Type | Color and icon |
|---|---|
| Default (1) | Green |
| FriendDeath (2) | Red, with a skull |
| EnemyDeath (4) | Blue, with a skull |
| Scenario (8) | Yellow |
| Buy (16), Career (32), Hint (64), InGameHint (128) | Green |
| EndGame (256) | Yellow |

| Alignment | | |
|---|---|---|
| Top right (0) | Top left (1) | Top center (2) |
| Center left (3) | Center (4) | Center right (5) |
| Bottom left (6) | Bottom center (7) | Bottom right (8) |

## The queue

A message that can't show immediately waits in the queue of the player, which holds 16 messages. When the window
closes, the waiting message with the highest priority shows next. If several messages have the same priority, the
oldest shows first. A waiting message doesn't end a message on the screen early, unless it has **Interrupt** and at
least the same priority. A player who dies or goes to spectator mode keeps the window and the queue, but loses the
messages with **Activator only**, and **Target when closed** doesn't fire then.

## Downloads

A custom icon and a custom sound go on the download list automatically.

## Changes since 1.38

- `env_tutor` is new in SBO 2.0.0

## See also

- <SdkFile path="sdk/examples/maps/co_sbo_showcase/" /> - the playable map, its source and a guide to the rooms
- [`env_tutor`](../entities/env_tutor.md) - the entity page
- [`env_hudhint`](../entities/env_hudhint.md) - a one-line key hint at the right of the screen, such as "E  Use item"
- [`game_text`](../entities/game_text.md) - text on the HUD
- [Message boxes](message-boxes.md) - a box in the middle of the screen with a Close button
- [Masters and states](../guide/masters-and-states.md) - the **Master** key
- [Custom content](../basics/custom-content.md) - how players download your icons and sounds
