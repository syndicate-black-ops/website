---
description: "Props, models and fades fill your map with scenery models and let you fade any entity in or out."
---

# Props, models and fades

Props, models and fades fill your map with scenery models and let you fade any entity in or out. An
[`env_static`](../entities/env_static.md) shows a model at almost no cost to the server, and an
[`env_model`](../entities/env_model.md) gives a model two animated states that a trigger switches between. An
[`env_render`](../entities/env_render.md) changes how the game draws other entities, immediately or with a smooth
fade.

| Entity | What it is |
|---|---|
| `env_static` | A model that each player's game draws, without an entity on the server |
| `env_model` | A model with an "on" animation and an "off" animation |
| `env_render` | Copies render settings to its targets, immediately or with a smooth fade |

## `env_static`

An `env_static` is a model that costs the server almost nothing. It doesn't count toward the engine's limit on
models in a map, because players download the model file as a plain file. It uses no network traffic while the map
runs, and a prop without a name doesn't count toward the engine's limit on entities in a map. An `env_static` isn't
solid, so players, monsters and bullets go through it.

When you trigger a named prop, it shows or hides for every player, and the [use types](../guide/trigger-modes.md) On
and Off set that state. The flag **Start invisible** (2) makes it start hidden, and players who join later see each
prop in its current state. With the flag **In the 3D sky** (4), the prop shows in the sky room of an `env_sky`. See
[3D sky](sky.md) for more details.

| Key | Description | Default |
|---|---|---|
| **Model**<br />`model` | The model. The default is a placeholder box for the editor only. If you don't replace it, the game removes the entity when the map starts | `models/editor/env_static.mdl` |
| **Body**, **Skin**<br />`body`, `skin` | The body group and the skin of the model | `0` |
| **Animation sequence**<br />`sequence` | The animation the model plays | `0` |
| **Animation speed**<br />`framerate` | How fast the animation plays, where 0 keeps the model still | `1.0` |
| **Scale**<br />`scale` | The size of the model, where 0 or 1 is the normal size | `1.0` |
| **Draw only in zones**<br />`zones` | The names of one or more [`func_prop_zone`](../entities/func_prop_zone.md), split by spaces. Only players inside one of these zones see the model. If you leave it empty, the model shows everywhere. See [Props for one area](#props-for-one-area) for more details | |
| **Draw distance**<br />`fademaxdist` | How far away players can see the model, in units, measured to the nearest part of the model. Farther away, the model isn't drawn. While a player zooms in, they see it from farther away. 0 draws it at any distance | `0` |

A map can have up to 1024 props and 256 different prop models. The game leaves out the others, and the server console
names the first one it left out.

A prop that stands still costs players much less frame rate than one that moves. A prop stands still when its
**Animation speed** is 0 or its animation has one frame, and it needs the render mode Normal and no render FX. One moving
part makes the whole prop count as moving.

## `env_model`

An `env_model` is a model with two states. A trigger with On, Off or Toggle switches the model between its on state
and its off state. Each state has its own sequence, behavior and frame rate.

| Key | Description | Default |
|---|---|---|
| **Sequence when on**, **Sequence when off**<br />`m_iszSequence_On`, `m_iszSequence_Off` | The name of the animation for each state | |
| **Behavior when on**, **Behavior when off**<br />`m_iAction_On`, `m_iAction_Off` | What happens when the animation ends:<br /><br />&bull;&nbsp;Freeze when sequence ends (0) - it stops on the last frame<br />&bull;&nbsp;Loop (1) - it starts again<br />&bull;&nbsp;Change state when sequence ends (2) - the model changes to the other state | Freeze when sequence ends (0) |
| **Framerate when on**, **Framerate when off**<br />`m_flFramerate_On`, `m_flFramerate_Off` | How fast each animation plays, where 1 is its normal speed | `1` |
| **Starting frame**<br />`frame` | The frame that the animation starts on, from 0 to 255, where -1 picks a random frame | `0` |
| **Material**<br />`material` | With **Solid (model hitboxes)**, the hit sound and impact effects of bullets on the model, which the table below lists | Cinder Block (4) |
| **Reset at round start**<br />`round_reset` | If you set Yes, the model goes back to the state it had when the map loaded at each round start. See [Round hooks](../guide/round-hooks.md) for more details | No (0) |
| **Draw only in zones**<br />`zones` | The same key as on an `env_static`. See [Props for one area](#props-for-one-area) for more details | |

It has these flags:

- **Initially Off** (1) - The model starts in its off state
- **Drop to Floor** (2) - The game puts the model on the floor when the map starts
- **Solid (20 unit box)** (4) - The model is a solid box of 20 units
- **Solid (model hitboxes)** (8) - The model is solid in the shape of its hitboxes
- **Client-side animation** (16) - Each player's game runs the animation
- **Always send to clients** (32) - Every player's game gets the model all the time, also when the player can't see it.
  With **Draw only in zones**, only the players inside the zones get it

**Solid (model hitboxes)** works with a model that has 1 to 128 hitboxes and was compiled with the model flag 512.
You write this flag as `$flags 512` in the QC file of the model. See
[the QC guide on the303.org](https://the303.org/tutorials/gold_qc.htm) for more details, and
[Useful tools](../getting-started/useful-tools.md) for the tools that compile models. Players, monsters, bullets,
rockets and grenades then hit the hitboxes. Other models give the results in this table:

| The model | Result |
|---|---|
| `$flags 512` and 1 to 128 hitboxes | Collision with the hitboxes |
| No `$flags 512` | The 20-unit box of flag 4 |
| `$flags 512` and 0 or more than 128 hitboxes | Not solid |
| A `scale` other than 1 | Collision at the unscaled size |

While it is off, a model with this flag isn't solid. With `developer 1` set in the console, each of these cases
prints a line in the console. The key **Material** sets the sound and look of bullet hits on such a model:

| Material | Sounds and looks like |
|---|---|
| Glass (0), Unbreakable Glass (7) | Glass |
| Wood (1) | Wood |
| Metal (2) | Metal, with sparks |
| Flesh (3) | Flesh |
| Cinder Block (4) | Concrete |
| Ceiling Tile (5) | Tile |
| Computer (6) | Computer, with sparks |
| Rocks (8) | Gravel |

Bullet hits on a model leave no decal. See [Materials](materials.md) for the materials of the world.

## Props for one area

A big map can show the props of an area only to the players in that area, which saves frame rate. It also keeps the
models out of the sky of the area next to it, because the game draws a model even when it stands behind `sky` or
`env_sky` faces.

1. Cover the area with a brush and turn it into a [`func_prop_zone`](../entities/func_prop_zone.md)
2. Set the **Name** of the zone, for example `street`
3. Set **Draw only in zones** to `street` on each `env_static` and `env_model` of the area
4. Cover the other areas of the map with zones that have other names

A player who leaves a zone keeps seeing its props until they enter another zone, so without step 4, the props of the
street never disappear. When a player crosses the border between two zones, the props change at once, without a fade.
Where two zones overlap, the props of both show. See [Prop zones](../../guides/prop-zones.md) for more setups, the limits
and the console messages.

## `env_render`

When you trigger an `env_render`, it copies its FX, FX Amount, Render Mode and FX Color to every entity named in
**Target**. **Target** also accepts [`!activator`](../guide/entity-triggering.md#target-selectors) and `*player`.
Each of the flags 1 to 8 leaves out one setting, and with a **Fade Time**, the change is smooth.

| Key | Description | Default |
|---|---|---|
| **FX Amount factor**<br />`message` | The targets get the FX Amount of the entity times this factor. It can be a number, a range `a..b` or a [locus number](../guide/locus.md). If you leave it empty, it is 1 | |
| **Scale**<br />`m_fScale` | The model or sprite scale that the targets get, where 0 doesn't change it | `0` |
| **Fade Time**<br />`frags` | How many seconds the FX Amount, the color and the scale take to change, where 0 changes them immediately | `0` |
| **Trigger after fading**<br />`netname` | The entity triggers it one time when the change is done, with the first target as the activator | |

It has these flags:

- **No Renderfx** (1) - It doesn't copy the FX
- **No Renderamt** (2) - It doesn't copy the FX Amount
- **No Rendermode** (4) - It doesn't copy the Render Mode
- **No Rendercolor** (8) - It doesn't copy the FX Color
- **Remove target** (32) - It removes the targets after the fade, but only with a **Fade Time**. It never removes
  players
- **Remove self** (64) - The `env_render` removes itself after it is used

The Render Mode and the FX change immediately, at the start of a fade. The FX Amount, the color and the scale change
smoothly. A fade starts from what the target shows at that moment, also in the middle of an earlier fade. A new
change replaces a fade that is still running. A target with the Render Mode Normal and an FX Amount of 0 counts as
255 when a fade starts. Each player's game draws the fade smoothly, and players who join during a fade see the
end state. A scale fade grows or shrinks the model smoothly, and its collision box and hitboxes follow it step by
step. See [Model scale](model-scale.md) for more details.

Up to 256 fades can run at the same time. If there are more, an entity gets its end values immediately. A fade lasts
one hour at most.

`co_sbo_showcase` has a crate that fades out, fades in and fades to an additive ghost over 3
seconds.

![The showcase crate solid, half way through its fade, and as an additive ghost](../../assets/img/screens/fades.webp)

*A crate solid, half faded and as an additive ghost*

## Changes since 1.38

- `env_static` and `env_model` are new
- New entity `func_prop_zone`: a special brush entity used with `env_static`, `env_model` and `env_sky` to show only to
  players inside the area
- `env_static` and `env_model` have a new Draw only in zones key, which shows the model only to players inside the
  `func_prop_zone` areas you name. This improves the frame rate, and models no longer show through adjacent sky areas
- `env_static` has a new Draw distance key, which allows you to set how far away players can see the model. Default is 0
  (any distance)
- Improved `env_static` performance for models without any animation. On a test map with 859 `env_static` models,
  average frame time went from 13.4 ms to 6.7 ms
- `env_static` models now load in faster after joining a map, starting with the ones in the player's own
  `func_prop_zone`
- The server console now names the first `env_static` left out when a map goes over the limit (1024 `env_static` models,
  or 256 different model files). Previously, this message only showed with `developer 1` set in the console
- Fixed large `env_static` models disappearing when their origin was behind a wall, even though part of the model was
  still in view
- Fixed `env_static` models disappearing from the main view while the Game Master's view window or a spectator's
  picture-in-picture showed a different part of the map
- `env_render` has the keys **FX Amount factor**, **Scale**, **Fade Time** and **Trigger after fading**, and the
  flags **Remove target** and **Remove self**. In SBO 1.38, it could only copy the render settings immediately

## See also

- [`env_static`](../entities/env_static.md), [`env_model`](../entities/env_model.md) and
  [`env_render`](../entities/env_render.md) - the entity pages
- [Prop zones](../../guides/prop-zones.md) - props and skies for each area, step by step
- [Model scale](model-scale.md) - the `scale` key on models
- [Materials](materials.md) - the materials of the world's textures
- [Round hooks](../guide/round-hooks.md) - putting an `env_model` back at each round start
- [Entity keyvalues](../guide/entity-keyvalues.md) - the render keys
