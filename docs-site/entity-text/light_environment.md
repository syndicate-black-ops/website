A `light_environment` sets the angle, color and brightness of sunlight. The map compiler lights surfaces
that face the sky. The game uses the same settings to light models.

## Attributes

- **Name** (`targetname`) - Triggering the entity switches the sunlight on or off, and the map compiler gives a sun
  with a name its own light style. See [Common keys](common-keys.md#targetname)
- **Pitch** (`pitch`) - Sets the up and down angle of the sun, where a negative number points the sun down, and -90
  points straight down
    - If you leave this key empty, it is the pitch of **Pitch Yaw Roll**, and 0 puts the sun level with the horizon
- **Brightness** (`_light`) - Sets the sun's color as R G B and its brightness. The game uses this color
  for `sv_skycolor`, so models stay lit even when you switch off a named sun
- **Sun Spread Angle** (`_spread`) - Sets how far the compiler spreads the sunlight, in degrees. Increase the
  angle for softer shadows or use 0 for sharp shadows. ZHLT ignores this key
- **Ambient Color** (`_diffuse_light`) - Sets the color and brightness of the sky around the sun
    - If you leave this key empty, the compiler uses the sunlight settings
- **Sun Diffuse** (`_diffuse_light2`) - Sets the sky color and brightness opposite the sun. The compiler
  blends from **Ambient Color** near the sun to this color on the opposite side. ZHLT ignores this key
    - If you leave this key empty, the compiler uses **Ambient Color**
- **Only Dynamic** (`_fake`) - Sets whether the map compiler lets the sun light the map's faces. ZHLT doesn't read it
    - No (empty) - The sun lights the faces and the models
    - Yes (1) - The sun only sets the light of the models
- **Appearance** (`style`) - Picks the pattern the brightness of the sunlight follows, because the map compiler puts
  the light in that light style and the game plays the pattern. A sun with a **Name** ignores it
- **Custom Appearance** (`pattern`) - For a sun with a **Name**, sets its own pattern of brightness, as letters from
  `a` for dark through `m` for normal up to `z` for the brightest, played at 10 letters a second, up to 63 letters.
  It replaces **Appearance**

## Flags

- **Initially dark** (1) - The sun starts off and turns on when you trigger it. It only works on a sun with a
  **Name**

## See also

- [`light`](light.md) - a light that shines in every direction
- [`env_sky`](env_sky.md) - a 3D sky
- [Light styles](../features/light-styles.md) - how light patterns work
- [light_environment on TWHL](https://twhl.info/wiki/page/light_environment) - the Half-Life entity
