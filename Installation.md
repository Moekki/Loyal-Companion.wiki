# Installation

## Versions

Loyal Companions 2.0.0 is available for Fabric, Forge and NeoForge on every supported Minecraft version, all with the same features.

| Minecraft | Fabric | Forge | NeoForge | Java |
|---|---|---|---|---|
| 26.3 | Loader 0.19.5+ | 66+ | 26.3.0.1-beta+ | 25 |
| 26.2 | Loader 0.19.3+ | 65+ | 26.2.0.0+ | 25 |
| 26.1.2 | Loader 0.19.2+ | 64+ | 26.1.2.0+ | 25 |
| 1.21.11 | Loader 0.18.1+ | 61+ | 21.11.0+ | 21 |
| 1.21.1 | Loader 0.16.14+ | 52+ | 21.1.200+ | 21 |
| 1.20.1 | Loader 0.16.14+ | 47+ | 47.1+ (the 1.20.1 NeoForge, a Forge fork) | 17 |

On Fabric, [Fabric API](https://modrinth.com/mod/fabric-api) is needed as well. Forge and NeoForge need nothing else.

Use the jar built for your loader and Minecraft version.

## Single player

**Fabric**
1. Install the Fabric Loader for your Minecraft version.
2. Put the Loyal Companions jar and Fabric API into your `mods` folder.
3. Start the game.

**Forge / NeoForge**
1. Install Forge or NeoForge for your Minecraft version.
2. Put the Loyal Companions jar for that loader into your `mods` folder.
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
