---
description: "A point_camera shows a live view of your map on a vgui_screen, like a security camera."
---
A `point_camera` shows a live view of your map on a [`vgui_screen`](vgui_screen.md), like a security camera. Put the
camera's name in **Camera** on the screen, and players can watch what happens in front of the camera, including
monsters, doors, and other players. See [World screens](../features/world-screens.md#a-live-camera) for how to set one
up.

![Four screens in a security room: a corridor with two Feds, a lift, a yard with a helicopter, and the room itself with the player in it](../../assets/img/camera-screens.webp)

*Four screens, each showing a different camera*

## Attributes

- **Name** (`targetname`) - Sets the camera's name, which you put in **Camera** on a `vgui_screen`. Triggering the
  camera turns it on or off, and its screens are black while it is off
- **Field of view** (`FOV`) - Sets how wide the camera's view is in degrees, from 5 for a narrow, zoomed-in view up to
  140 for a very wide one. This is the width on a 4:3 screen, so a wider screen shows more to the left and right

## Flags

- **Start Off** (1) - The camera is off when the map starts

## Notes

- The camera looks in the direction you set in **Pitch Yaw Roll**
- Several screens can show the same camera, and a map can show up to 8 different cameras on its screens. A screen set to
  a ninth camera stays black, and with `developer 1` set in the console, the console tells you about it
- The picture updates up to 15 times per second, and less often on a screen that looks small to the player
- The game draws your map a second time for each new picture, so cameras cost performance while players can see their
  screens
- Cameras can show a player up to 96 entities that aren't already near them, such as monsters and doors. If there are
  more, other players are shown first
- The picture shows the fog where the camera is, for example inside an [`env_fogzone`](env_fogzone.md), instead of the
  fog around the player
- Explosions, sparks, and gunfire only show on the screen if they happen near the player
- [Grass](worldspawn.md) only grows around the player, so a camera far away from them doesn't show any
- While a player is under water, the screens stay on their last picture
- Cameras are only supported on the hardware renderer. With the software renderer, players don't see the screens

## See also

- [World screens](../features/world-screens.md#a-live-camera) - how to set up a camera and its screen
- [`vgui_screen`](vgui_screen.md) - the screen that shows the camera
- [`trigger_changevalue`](trigger_changevalue.md) - switches a screen to another camera
- [`trigger_camera`](trigger_camera.md) - moves a player's own view to a camera

## Changes since 1.38

- New entity `point_camera`: shows a live view of your map on a `vgui_screen`
