---
description: "Use env_tutor to show a hint without interrupting a player's aim."
---

# Tutor messages [[ported:cs]]

Use [`env_tutor`](../entities/env_tutor.md) to show a hint without interrupting a player's aim.
The hint appears in the top right corner by default. You can move it anywhere on the screen and choose
an icon, a border color and a sound.

SBO uses the tutor window from Counter-Strike: Condition Zero. The window shows one hint at a time.

Each time you spawn in [`co_sbo_showcase`](../getting-started/editor-setup.md#the-showcase-map), a hint appears in the middle of your screen.

![A centered tutor message in the showcase spawn hall](../../assets/img/showcase-tutor.webp)

*A centered tutor message*

## Showing and closing

| [Use type](../guide/trigger-modes.md) | What happens |
|---|---|
| On, Toggle or Set | Shows the hint or adds it to the player's queue |
| Off | Closes the hint or removes it from the queue |

By default, hints go to all players, including spectators, dead players and players waiting for the next
round. Game Masters and players still in the join menus don't see them.

- Set **Activator only** (1) to show the hint only to the player who triggered it. The player must be alive
- Set **Show on player spawn** (4) to show the hint when a player spawns. This bypasses the **Master** check.
  While the master is off, the entity ignores triggers
- Set **Repeatable** (8) to let each player see the hint more than once per map. **Max shows per player**
  sets the limit

When a living player sees the hint, the entity fires **Target**. When the hint closes, it fires **Target
when closed**. In both cases that player is the activator. Dead players and spectators don't fire either
target.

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

Each player can have up to 16 hints waiting in their queue. If the queue is full, a new hint replaces
the oldest waiting hint. When the current hint closes, the one with the highest priority appears next.
If priorities match, the oldest hint goes first.

To replace a hint that's still on screen, set **Interrupt** and give the new hint at least the same
priority. Set **Queue lifetime** to -1 to discard a hint if it can't appear immediately.

When players die or start spectating, they keep the current hint and any queued hints, except those
marked **Activator only**. Removing those hints doesn't fire **Target when closed**.

## Downloads

A custom icon and a custom sound go on the download list automatically.

## Changes since 1.38

- `env_tutor` is new in SBO 2.0.0

## See also

- <SdkFile path="sdk/examples/maps/co_sbo_showcase/" /> - the playable map, its source and a guide to the rooms
- [`env_tutor`](../entities/env_tutor.md) - shows a hint while players keep moving and aiming
- [`env_hudhint`](../entities/env_hudhint.md) - a one-line key hint at the right of the screen, such as "E  Use item"
- [`game_text`](../entities/game_text.md) - text on the HUD
- [Message boxes](message-boxes.md) - a box in the middle of the screen with a Close button
- [Masters and states](../guide/masters-and-states.md) - the **Master** key
- [Custom content](../basics/custom-content.md) - how players download your icons and sounds
