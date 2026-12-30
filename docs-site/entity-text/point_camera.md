---
description: "A point_camera is a camera in the map, and world screens show what it sees, live."
---
A `point_camera` is a camera in the map, and each [`vgui_screen`](vgui_screen.md) with its name in the **Camera** key
shows what it sees, live. See [World screens](../features/world-screens.md#a-live-camera) for how to set one up.

![Four screens in a security room: a corridor with two Feds, a lift, a yard with a helicopter, and the room itself with the player in it](../../assets/img/camera-screens.webp)

*Four screens that each show a different camera*

## Attributes

- **Name** (`targetname`) - The name you enter in the **Camera** key of a screen. Triggering the camera turns it on or
  off
- **Field of view** (`FOV`) - Sets how wide the camera sees, in degrees, from 5 for a narrow view that makes distant
  things look large up to 140 for a very wide view
    - If you leave this key empty, it is 90

## Flags

- **Start Off** (1) - The camera is off until you trigger it

## Notes

- The camera looks in the direction of its **Pitch Yaw Roll**
- On turns the camera on, Off turns it off, and Toggle switches between the two. While the camera is off, its screens
  are black
- Several screens can show the same camera, and a map's screens can show up to 8 different cameras
- See [A live camera](../features/world-screens.md#a-live-camera) for what the pictures show and what they leave out

## See also

- [`vgui_screen`](vgui_screen.md) - the screen that shows the picture
- [`trigger_changevalue`](trigger_changevalue.md) - switches a screen to another camera
- [`trigger_camera`](trigger_camera.md) - shows a camera view on a player's full screen

## Changes since 1.38

- `point_camera` is new
