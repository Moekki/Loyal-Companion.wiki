# Installation

## Versions

Loyal Companions 2.0.0 is made for **Minecraft 26.3** on **Fabric** first. Builds for the older Minecraft versions and for Forge and NeoForge follow with the same features.

| Loader | Needs |
|---|---|
| Fabric | Fabric Loader 0.19.5 or newer, [Fabric API](https://modrinth.com/mod/fabric-api), Java 25 |

## Single player

1. Install the Fabric Loader for your Minecraft version.
2. Put the Loyal Companions jar and Fabric API into your `mods` folder.
3. Start the game.

## Servers

Loyal Companions has to be installed on the **server and on every client**. The server owns all companion data; the client draws the menus and the HUD.

- Server settings are in `config/loyalcompanions-server.properties`, see [Configuration](Configuration).
- When a player leaves a dedicated server, their companions are stored in their team slots automatically, so nothing can happen to them while nobody looks after them. They come back with one click.

## Updating from 1.x

Worlds from Loyal Companions 1.x keep working. The first time a companion or a player is loaded, their old data is converted:

- Companions out in the world keep their level, skills, rarity, behavior, injuries and items.
- Stored companions of a player move into their team slots, or into the archive when the team is full.
- Old Companion Totems are converted when you use them at the shrine.

Your HUD position and theme are new personal client settings, so set them once again under **HUD & Theme**.

## Removing the mod

Removing the mod removes all companion data. Companions out in the world turn back into normal animals; stored and archived companions and Companion Totems are gone.
