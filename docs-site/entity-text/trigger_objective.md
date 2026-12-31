---
description: "A trigger_objective shows a mission objective on every player's HUD."
---
A `trigger_objective` shows a mission objective on every player's HUD. Players see their objectives in
the upper left and at the bottom of the scoreboard. A short notice slides in when an objective becomes
active or players complete it.

![The objective panel at the top left: the group "Open Door A" with its three parts, one of them a
counter](../../assets/img/screens/objectives-short.webp)

*The objective panel with a group of three parts*

Each trigger moves the objective to its next step, so the buttons, relays and monster deaths that run your map also
run its objectives. A hidden objective becomes active on its first trigger and is completed on the next one. With a
**Counter target**, each trigger adds one to the count (`1/10`, `2/10` and so on), and the objective is completed when
the count is reached. When the objective is completed, it fires its **Target**.

## Attributes

- **Objective text** (`message`) - Sets the text in the panel, with up to 127 characters. You can also use `#NAME`
  for the message NAME in `titles.txt`, and its line breaks become spaces
- **State at map start** (`state`) - Sets how the objective starts
    - Hidden (0, default) - It doesn't show until its first trigger
    - Active (1) - It shows from the start
    - Completed (2) - It shows as done
- **List position** (`order`) - Objectives with a number show first, in the order of their numbers. Objectives with 0
  show after them, in the order they became active. Parts under a group use the same order
- **Part of** (`partof`) - Names another `trigger_objective`, so this one becomes a part of that group. See
  [Groups](#groups) for more details
- **Counter target** (`count`) - Sets a count, up to 255, and each trigger adds one to it. The objective is
  completed when it reaches this count, and 0 means no counter. A group ignores this key
- **Target when completed** (`target`) - Fires when the objective is completed, with the activator of the trigger that
  completed it

## Flags

- **Silent** (1) - No notice and no sound when the objective becomes active or is completed
- **Reset on new round** (2) - Each new round resets the objective to the state it had when the map started, with its
  counter at 0. Without this flag, an objective keeps its state through Co-op round restarts, like everything else in
  the map
- **Stay hidden until triggered** (4) - Keeps a part off the list until it is triggered, even while its group shows. See
  [Groups](#groups) for more details

## How a trigger moves it on

Any trigger works, such as a button, a [`trigger_relay`](trigger_relay.md), a [`multi_manager`](multi_manager.md) or a
monster's **TriggerTarget**.

| State | What a trigger does |
|---|---|
| Hidden, without a counter | It makes it active, with the notice NEW OBJECTIVE |
| Hidden, with a counter | It makes it active and counts this trigger, as `1/N` |
| Active, without a counter | It completes it, with the notice OBJECTIVE COMPLETE, and fires its target |
| Active, with a counter | It counts one up, and at the count, the objective is completed and fires its target |
| Completed | Nothing |

## Groups

To group several objectives, set **Part of** on each one to the name of the same `trigger_objective`.
The HUD lists them under the group and shows how many are complete, for example `1/3`.

When the group becomes active, its hidden objectives appear. If you activate an objective first, the
hidden group appears with it and players see one NEW OBJECTIVE notice.

Once the group is active, triggering it does nothing. When players complete the last objective, the group
shows its own completion notice and fires its target.

A part with the **Stay hidden until triggered** flag stays off the list when its group appears. The first trigger on the
part shows it, with its own NEW OBJECTIVE notice. Until then, the group's number leaves it out, but the group still
can't complete without it, so the group can read `1/1` for a while.

Groups have only one level. If a part names another part, or names something that isn't a `trigger_objective`, the
game lists it by itself and writes a line in the console.

## What players see

The panel has three modes, and each player switches between them with the objectives key (Default: ++h++):

![The panel short, full, and hidden with a notice in its place](../../assets/img/screens/objectives-modes.webp)

*The objective panel short, full, and hidden with a notice*

- **Short**, the default, shows the active objectives with their parts on up to five lines, and the rest as `+N more`.
  A completed objective stays ticked for four seconds and then fades out
- **Full** shows every active objective with all its parts, and then the completed ones
- **Hidden** shows no panel, but the notices still appear

When an objective becomes active or is completed, a notice slides in under the panel for about three seconds, with the
tutor message sound. NEW OBJECTIVE has an amber edge and OBJECTIVE COMPLETE has a teal edge. A completed line is
ticked, struck through and grayed, and then it fades out of the short panel:

![OBJECTIVE COMPLETE "Find the fuse" under the panel; the part is ticked and the group shows 1/3](../../assets/img/clips/objectives-notice.gif)

*An objective complete notice under the panel*

On the scoreboard, a line under the players shows how many objectives are done and which one is next. If the
scoreboard's mouse is on, a click on the line opens the full list over the players.

![The scoreboard's objective line: a click opens the full list, a second click closes it](../../assets/img/clips/objectives-scoreboard.webp)

*The objective line of the scoreboard*

Everyone sees the same list, and players who join later, spectators and demos get the list as it is at that moment.
The panel and the notices hide with the rest of the HUD, for example during a [`trigger_camera`](trigger_camera.md)
with **Hide HUD and crosshair**. Players set the panel with the setting
[`hud_objectives`](../../playing/options.md#player-cvars).

## Notes

- While the **Master** is locked, the entity ignores triggers
- A map can have up to 32 objectives, parts included. When the map starts, the game removes the objectives above 32
  and writes a line in the console for each
- A [`func_button`](func_button.md) that feeds a [`multisource`](multisource.md) master only unlocks it while the
  button is pressed in, as in Half-Life

## See also

- [`sdk/examples/maps/co_example_objectives/`](../getting-started/editor-setup.md#the-files) - turn on the power,
  pick up a keycard and open a security door
- [`game_timer`](game_timer.md) - a countdown on the HUD
- [`env_tutor`](env_tutor.md) and [`game_text`](game_text.md) - messages to the players

## Changes since 1.38

- `trigger_objective`: shows mission objectives in a panel on the player's screen, which players can switch between
  short, full and hidden with H. On maps that use it, the scoreboard also gets an objectives section that players can
  expand and collapse
- `trigger_objective` has a new **Stay hidden until triggered** flag, which keeps a step of a group off the list until it
  is triggered
