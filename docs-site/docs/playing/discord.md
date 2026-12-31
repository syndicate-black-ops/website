---
description: "Discord Rich Presence shows what you're doing in SBO on your Discord profile."
---

# Discord [[ported:openag discordrpc]]

Discord Rich Presence shows what you're doing in SBO on your Discord profile. SBO sends your game details to the
Discord desktop app on your computer.

## What Discord shows

| Field | In the main menu | In a game |
|---|---|---|
| First line | "In the main menu" | The server's name, or "Playing online" for a server without a name |
| Second line | The game's version, for example "Version 2.3.0" | The game mode and the map, for example `Co-op \| co_aemos`. While you spectate, `\| Spectating` is added |
| Party | Nothing | The number of players on the server and its number of slots |
| Time | Nothing | How long you have been on the current map |
| Image | The SBO logo, with the game's name and version as its tooltip, for example "Syndicate Black Ops 2.3.0" | The same |

The game mode is taken from the map name: `co_` maps show **Co-op**, `br_` maps show **Battle Royale** and `bk_`
maps show **Bounty Killer**.

## Joining a friend

When you play on a multiplayer server someone else hosts, you can invite friends through Discord. Depending on their
privacy settings, friends may also see **Join** or **Ask to Join** on your profile. Discord hides **Join** when
the server is full.

When a friend joins you, Discord starts SBO if it isn't running and connects them to your server.

## Settings {#turning-it-off}

| Cvar | Default | Effect |
|---|---|---|
| `cl_discord_rpc` | 1 | Shows your current game details in your Discord profile. Setting it to 0 turns Rich Presence off, and Discord stops showing your game right away. The same setting can be found in **Advanced > General > Discord Rich Presence** |

## Changes since 1.38

- Discord shows your game status

## See also

- [Options](options.md) - the Advanced options, where you turn it off
- [Menus](menus.md) - the game's menus and windows
