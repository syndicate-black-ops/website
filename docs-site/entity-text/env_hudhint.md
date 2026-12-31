An `env_hudhint` shows a key hint at the right of the screen when you trigger it: the key a player has bound to a
command and what it does, such as "E  Use item".

The hint has the colors of the game timer, green text in a dark green box, and each player sees their own key.
Several hints stack down from the middle of the screen.

## Attributes

- **Name** (`targetname`) - Triggering the entity shows or hides the hint. See
  [Common keys](common-keys.md#targetname)
- **Master** (`master`) - Names a [master](../guide/masters-and-states.md#masters), and while the master is off,
  triggering the entity does nothing. **Show on player spawn** doesn't check the master
- **Command** (`command`) - Sets the command whose key the hint shows, such as `+use`, `+reload` or `impulse 100`.
  The key is the one the player bound to it in the Keyboard options, and a command with no key shows as
  "UNBOUND"
    - If you leave **Message** empty, the text next to the key is the command's description from the Keyboard
      options, such as "Use item (buttons, scientists, ...)" for `+use`
    - If you leave this key empty, the hint shows only the message
- **Message** (`message`) - Sets the text next to the key. `%n` is the player's name, `%+command%` is the key the
  player has bound to a command, such as `%+reload%`, and `#Token` is text from the game's language files. The
  hint is one line, and the text can be at most 127 bytes long
    - If you leave both **Command** and **Message** empty, the entity shows nothing
- **Hold Time** (`holdtime`) - Sets how many seconds the hint stays, and 0 keeps it until you trigger the entity off.
  Default 5

## Flags

- **All Players** (1) - Every alive player gets the hint. Without this flag, only the player who started the chain of
  triggers gets it
- **Once per player** (2) - Each player sees the hint one time for each map. Without this flag, the hint shows each
  time you trigger the entity
- **Show on player spawn** (4) - Each player gets the hint when they spawn

## Notes

- A trigger with the [use type](../guide/trigger-modes.md) On or Toggle shows the hint, and Off hides it for the same
  players
- Triggering a hint that is already shown keeps it on the screen for another **Hold Time**
- Only alive players get hints. A player who dies or goes into spectator mode loses their hints
- A player sees at most 4 hints at the same time, and a fifth one replaces the oldest
- Bots get no hints

## See also

- [env_hudhint on the Valve Developer Wiki](https://developer.valvesoftware.com/wiki/Env_hudhint) - the Source
  entity this one follows
- [`env_tutor`](env_tutor.md) - a small message window with an icon and a sound, which can show keys in its text too
- [`game_timer`](game_timer.md) - the HUD countdown whose colors the hint shares
- [`game_text`](game_text.md) - text on the HUD

## Changes since 1.38

- `env_hudhint` is new in SBO 2.3.0
