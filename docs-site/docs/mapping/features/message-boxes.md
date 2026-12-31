---
description: "Trigger a game_messagebox to show a message in the center of a player's screen."
---

# Message boxes [[ported:featureful]]

Trigger a [`game_messagebox`](../entities/game_messagebox.md) to show a message in the center of a player's screen.
The window has a **Close** button and an optional title. Set **Autoclose distance** to close it automatically
when the player walks away.

In [`co_sbo_showcase`](../getting-started/editor-setup.md#the-showcase-map), you can open the "about" box in the spawn hall.

![The about box in the spawn hall on co_sbo_showcase](../../assets/img/screens/message-box.webp)

*A message box in-game*

## Keys

| Key | Description | Default |
|---|---|---|
| **Title**<br />`title` | One line of text in the title bar of the box. If you leave it empty, the box has no title bar. Use `#Token` to look up the title in `titles.txt` or in the game's language files | |
| **Text**<br />`message` | The text in the box, up to 1023 bytes. Write `\n` to start a new line, or use `#Token` to look up the message in `titles.txt` or in the game's language files. If you leave it empty, the box never opens | |
| **Autoclose distance**<br />`distance` | How far, in units, a player can be from **Autoclose position** before the box closes. If you leave it at 0, the box closes only when the player closes it | 0 |
| **Autoclose position**<br />`position` | The point that **Autoclose distance** is measured from, as `x y z` map coordinates or as the name of an entity. If you leave it empty, it is the `game_messagebox` itself | |

## Flags

- **All Players** (1) - The box opens for every alive player, not only for the activator

## Who sees the box

When you trigger the entity, the box opens for the [activator](../guide/entity-triggering.md), which is the player
who started the chain of triggers. If you set **All Players**, it opens for every alive player. A box that is already
open for a player doesn't open a second time for that player, and bots never get boxes.

If you set an **Autoclose distance**, the box belongs to a place. It doesn't open for a player who is farther than
that distance from the position, and it closes when the player walks farther away. Set `developer 1` in the console to see a message
when a player is too far away to open the box.

## While a box is open

The player closes the box and scrolls its text with these keys:

| Key | What it does |
|---|---|
| The Close button, <kbd>Enter</kbd> or primary attack | Closes the newest box |
| Mouse wheel | Scrolls the text by one line |
| <kbd>Page Up</kbd> or <kbd>Page Down</kbd> | Scrolls the text by one page |

While a box is open, the player can walk and use the mouse cursor, but can't aim, change weapons or use
secondary attack. A scroll bar appears if the text doesn't fit. Boxes stay open when the player respawns
or a new round starts.

## Notes

- A player can have up to 8 boxes open at the same time, and a ninth box closes the oldest
- Boxes stack with the newest box on top, and the newest box closes first

## Changes since 1.38

- `game_messagebox` is new in SBO 2.0.0

## See also

- <SdkFile path="sdk/examples/maps/co_sbo_showcase/" /> - the playable map, its source and a guide to the rooms
- [`game_messagebox`](../entities/game_messagebox.md) - the entity page
- [Tutor messages](tutor.md) - short hints in a corner of the screen
- [`game_text`](../entities/game_text.md) - text on the HUD that fades out automatically
