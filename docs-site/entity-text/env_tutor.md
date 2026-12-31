Use `env_tutor` to show a short hint without interrupting play. For example, type `Press %+reload% to reload`
in **Text** and each player will see their own reload key. The hint appears in the top right corner by
default. You can change its position, icon, border color and sound.

Each player sees one hint at a time. The [use type](../guide/trigger-modes.md) controls what happens when
you trigger the entity.

- On, Toggle or Set shows the hint. If another hint is on screen, the new one normally waits in the queue
- Off closes the hint or removes it from the queue

## Attributes

- **Name** (`targetname`) - Triggering the entity shows or closes the message. See
  [Common keys](common-keys.md#targetname)
- **Target** (`target`) - Fires when a living player sees the hint. That player is the
  [activator](../guide/entity-triggering.md#target-selectors)
- **Master** (`master`) - Names a [master](../guide/masters-and-states.md#masters), and while the master is off,
  triggering the entity does nothing. **Show on player spawn** doesn't check the master
- **Text** (`message`) - Sets the text. `\n` starts a new line, `%n` is the player's name, `%+command%` is the key
  the player has bound to a command, such as `%+reload%`. A command with no key shows as "UNBOUND".
  Use `#Token` to look up a message in the game's language files. The limit is 1023 bytes
- **Type** (`type`) - Sets the text color and the default icon and sound. Leave **Icon** and **Sound**
  on "Type's" to use those defaults
    - Default (1) - Green
    - FriendDeath (2) - Red, with a skull and its own sound
    - EnemyDeath (4) - Blue, with a skull and its own sound
    - Scenario (8) - Yellow
    - Buy (16) - Green
    - Career (32) - Green
    - Hint (64) - Green
    - InGameHint (128) - Green
    - EndGame (256) - Yellow
- **Icon** (`icon`) - Picks the icon shown in the window, and a **Custom icon .tga** replaces it
    - Type's (0) - The icon of the **Type**, an "i", or a skull for the two death types
    - None (1) - No icon
    - i (2) - An "i"
    - ! (3) - A "!"
    - Skull (4) - A skull
    - i (bigger, colored) (5) - A bigger "i" in color
    - ! (bigger, colored) (6) - A bigger "!" in color
- **Custom icon .tga** (`iconfile`) - Sets a `.tga` image as the icon, as a path from the game folder, such as
  `gfx/mymap/hint.tga`, and players download it with the map
- **Sound** (`sound`) - Picks the sound played when the message appears, and a **Custom sound** replaces it
    - Type's (0) - The sound of the **Type**
    - None (1) - No sound
    - events/tutor_msg.wav (2)
    - events/friend_died.wav (3)
    - events/enemy_died.wav (4)
- **Custom sound** (`soundfile`) - Sets a sound file played instead of **Sound**, and players download it with the
  map
- **Text color** (`color`) - Sets the color of the text, as red, green and blue from 0 up to 255
    - If you leave this key empty, it is the color of the **Type**
- **Icon color** (`iconcolor`) - Tints the icon, and `255 255 255` keeps the icon's own colors
    - If you leave this key empty, the gray icons take the text color, and the bigger and custom icons keep their
      own colors
- **Background R G B A** (`bgcolor`) - Sets the background of the window, as red, green, blue and opacity, where an
  opacity of 0 is see-through and 255 is opaque
    - If you leave this key empty, it is `0 0 0 200`
- **Border R G B A** (`bordercolor`) - Sets the outline of the window, and `0 0 0 0` gives no outline
    - If you leave this key empty, the window uses the default green border
- **Alignment** (`align`) - Picks where on the screen the window appears, when **X** and **Y** are -1
    - Top right (0)
    - Top left (1)
    - Top center (2)
    - Center left (3)
    - Center (4)
    - Center right (5)
    - Bottom left (6)
    - Bottom center (7)
    - Bottom right (8)
- **X** (`x`) - Sets the horizontal position from 0 (left) to 1 (right).
  **Alignment** determines which edge or midpoint of the window sits at that position. Use -1 to follow
  **Alignment**, either centered or 10 pixels from the edge
- **Y** (`y`) - Works like **X**, from 0 (top) to 1 (bottom)
- **Hold Time** (`holdtime`) - Sets how many seconds the hint stays on screen. Use 0 to keep it open
  until you trigger the entity with Off
- **Priority** (`priority`) - The hint with the highest priority appears next. If priorities match, the
  oldest hint appears first
- **Interrupt** (`interrupt`) - Sets whether the hint can replace one already on screen
    - No (0) - The hint waits its turn
    - Yes (1) - The hint immediately replaces one with the same or a lower priority
- **Queue lifetime** (`lifetime`) - Sets how many seconds the hint can wait in the queue. Use 0 for no
  limit or -1 to discard the hint if it can't appear immediately
- **Max shows per player** (`maxshows`) - With **Repeatable**, limits how often each player can see the
  hint. Use 0 for no limit
- **Target when closed** (`closetarget`) - Fires when the hint closes for a living player. That player
  is the activator

## Flags

- **Activator only** (1) - Shows the hint only to the player who triggered it. The player must be alive
- **Show on player spawn** (4) - Shows the hint when a player spawns, subject to the repeat limit
- **Repeatable** (8) - A player can see the message more than once, as **Max shows per player** sets. Without this
  flag, each player sees it once

## Notes

- By default, hints also reach spectators, dead players and players waiting for the next round. Game Masters
  and players still in the join menus don't receive hints
- When players die or start spectating, they keep the hint on screen and any queued hints, except those
  marked **Activator only**
- For spectators, the window moves clear of the spectator bars and the picture-in-picture view
- A higher priority alone won't replace a hint that's already on screen. Set **Interrupt** as well

## See also

- [Tutor messages](../features/tutor.md) - how to use the tutor window from Counter-Strike: Condition Zero
- [`env_hudhint`](env_hudhint.md) - a one-line key hint at the right of the screen
- [`game_text`](game_text.md) - a message on the HUD
- [`game_messagebox`](game_messagebox.md) - a message players can scroll through and close

## Changes since 1.38

- `env_tutor` is new in SBO 2.0.0
