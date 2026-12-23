An `env_static` shows a model that each player's game draws by itself, so the server doesn't send it. It isn't solid,
so players and monsters walk through it.

The model takes no model precache slot, and players download it with the map, together with its texture file and its
sequence groups. An `env_static` without a name also takes no entity slot.

## Attributes

- **Name** (`targetname`) - Triggering the entity shows or hides the model for every player, as the
  [use type](../guide/trigger-modes.md) says. A **KillTarget** hides it for good. See
  [Common keys](common-keys.md#targetname)
- **Model** (`model`) - Sets the model it shows, as a path to an `.mdl` file. A new entity starts with
  `models/editor/env_static.mdl`, an editor model that only the editor has, a box 32 by 32 by 72 units labeled
  ENV STATIC whose arrow shows the yaw
    - If you leave this key empty, keep the editor model, or name a file the server doesn't have, the entity is
      removed when the map starts
- **Body** (`body`) - Sets the body group value of the model, where 0 is the first
- **Skin** (`skin`) - Sets the skin of the model, where 0 is the first
- **Animation sequence** (`sequence`) - Sets the number of the animation the model plays, where 0 is the first
- **Animation speed** (`framerate`) - Sets how fast the animation plays: 1 is its own speed, 2 is twice as fast and
  0 holds it still
- **Scale** (`scale`) - Sets the size of the model, so 0.5 is half and 2 is double, and 0 or 1 is the normal size
- **Draw only in zones** (`zones`) - Sets the areas where the model shows, as the names of one or more
  [`func_prop_zone`](func_prop_zone.md), split by spaces. The model is drawn only while the player's view is inside one
  of them, which saves frame rate and keeps the model out of the sky of the area next to it. See
  [Prop zones](../../guides/prop-zones.md) for more details
    - If you leave this key empty, or none of the zones exists, the model is drawn everywhere
- **Draw distance** (`fademaxdist`) - Sets how far from the player's view the model is drawn, in units, measured to
  the nearest part of the model. Farther away, the model isn't drawn, which saves frame rate in big maps. It disappears
  at once, without a fade. While a player zooms in, they see it from farther away. 0, the default, draws it at any
  distance
    - In the 3D sky, the distance is measured in the sky room, from the sky camera

## Flags

- **Start invisible** (2) - The model is hidden until you trigger the entity
- **In the 3D sky** (4) - The model is in the sky room of an [`env_sky`](env_sky.md), and it shows in the 3D sky.
  Without this flag, a model in the sky room never shows

## Notes

- The model is fixed when the map starts. Only its name (show, hide) and a **KillTarget** change it, so
  [`trigger_changevalue`](trigger_changevalue.md) and a parent do nothing
- Players who join later see every model as it is at that moment
- A map shows at most 1024 `env_static` models and 256 different model files. The game doesn't show the others,
  and the server console names the first of them
- A model that stands still costs players much less frame rate than one that moves. It stands still with an
  **Animation speed** of 0 or an animation of one frame, and it needs the render mode Normal and no render FX. One
  moving part makes the whole model count as moving
- An [`env_elight`](env_elight.md) that is on makes every still model it reaches cost as much as a moving one, and it
  reaches models up to 15 times its radius away. An [`env_dlight`](env_dlight.md) doesn't do that
- In the 3D sky, an `env_static` costs no network traffic, unlike an [`env_model`](env_model.md) there
- Each model in view with a render mode other than Normal counts toward the 512 entities the engine draws in a frame
- On maps with several sky rooms, an `env_static` with the **In the 3D sky** flag only shows in the sky of its own room

## See also

- [`env_model`](env_model.md) - an animated model with an on and an off state, which can be solid
- [`func_prop_zone`](func_prop_zone.md) - names an area for **Draw only in zones**
- [`env_sprite`](env_sprite.md) - a sprite or a model that you can switch on and off
- [Prop zones](../../guides/prop-zones.md) - setups for props and skies, step by step
- [Props, models and fades](../features/props-and-fades.md) - models in a map

## Changes since 1.38

- `env_static` is new in SBO 2.0.0
- `env_static` has a new In the 3D sky flag, which shows the model in the sky room of an `env_sky` without any network
  cost
- A Kill target on an `env_static` now hides its model. Before, the model stayed on screen
- `env_static` and `env_model` have a new Draw only in zones key, which shows the model only to players inside the
  `func_prop_zone` areas you name. This improves the frame rate, and models no longer show through adjacent sky areas
- `env_static` has a new Draw distance key, which allows you to set how far away players can see the model. Default is 0
  (any distance)
- Improved `env_static` performance for models without any animation. On a test map with 859 `env_static` models,
  average frame time went from 13.4 ms to 6.7 ms
- `env_static` models now load in faster after joining a map, starting with the ones in the player's own
  `func_prop_zone`
- On maps with several sky rooms, an `env_static` with the In the 3D sky flag now only shows in the sky of its own room.
  Previously, it showed in every 3D sky
- Fixed large `env_static` models disappearing when their origin was behind a wall, even though part of the model was
  still in view
- Fixed `env_static` models disappearing from the main view while the Game Master's view window or a spectator's
  picture-in-picture showed a different part of the map
