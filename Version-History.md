# Version History

## 2.1.0

Based on player feedback.

**New**
- Up to **20** team slots and up to 20 companions out at once (`max_companions_per_player`, `max_active_companions`).
- The overview scrolls: team and archive share one list, so the archive stays reachable with a big team. The archive shows all companions at once.
- **Server settings in game** for operators and the single player host: **Server** button in the overview. See [Configuration](Configuration).
- **Own controls** per companion for mobs from other mods with their own menus, and `native_controls_mobs` to switch it on for whole mods. See [Compatibility](Compatibility-and-API#animals-from-other-mods).
- Twelve new languages: Spanish, French, Italian, Brazilian Portuguese, Polish, Turkish, Russian, Ukrainian, Simplified and Traditional Chinese, Japanese and Korean, plus regional variants.

**Fixes**
- Mobs whose own mod sets their health (for example humanoid dragons) dropped back to 20 health. Companion health, armor, toughness and damage are now added on top of the mob's own values. Companions from 2.0 get their own values back once.
- Chinese and Japanese text wraps cleanly in the menus.

## 2.0.1

A patch based on player feedback.

**New**
- Bleeding and infection can be switched off with `bleeding_enabled`.
- The size of companions can be set with `companion_scale` and `enhanced_companion_scale` (not on Minecraft 1.20.1, which has no size attribute).
- `keep_natural_stats` and `minimum_base_health` control the health, damage and armor companions start from. See [Configuration](Configuration#stats-and-size).

**Changes**
- Mobs that are naturally stronger than the base values keep their own health, damage and armor. This also makes some vanilla companions stronger, such as wolves, horses and iron golems. `keep_natural_stats=false` brings the old balance back.
- The **G** key is now called **Open Command Wheel (hold)**, and the wheel shows its key and where to change it.

**Fixes**
- Binding a strong mob, for example from another mod, could drop it to about 20 health.
- Mobs that reset their own attributes after spawning or while loading lost their companion values. They now get them back within two seconds, and summoning restores the health they were stored with.
- New gear, skill points and level-ups raised the maximum health but left the extra health empty.

## 2.0.0

The biggest update so far. Available for Fabric, Forge and NeoForge on Minecraft 26.3, 26.2, 26.1.2, 1.21.11, 1.21.1 and 1.20.1, with the same features everywhere.

**Team and archive**
- Up to six team slots (3 by default) and a new [archive](Team-and-Archive#the-archive) with 12 places for companions you do not need right now.
- **Store**, **Recall** and **Archive** work from any distance and dimension, also when the companion waits in an unloaded chunk. No more letting companions die to free a slot.
- Several companions can be out at once (`max_active_companions`, 1 by default).
- New companions go to a free slot or the archive automatically.
- Release companions from the archive with a Release Token.

**New menus**
- New [overview](Companion-Menu#the-overview) with team cards and archive, opens with **J** – no whistle needed, and it works without any companion, so HUD and theme can always be changed.
- The companion menu has tabs: Overview, Inventory, Ability, Statistics, Settings.
- The inventory is a real inventory now: drag and drop, shift-click, number keys.
- Reworked look in the silver and obsidian style, six themes, fits every window size and GUI scale.
- New [HUD](HUD) with its own editor: Full, Compact and Icons style, ornate, simple or no frame, 50–200 % size, background opacity, vertical or side by side, single parts on or off, its own theme and custom colors for accent, health, XP and names. Eight anchors, drag it anywhere with the mouse. Everything is also in `config/loyalcompanions-client.json`, a personal client setting that works on every server.

**New features**
- [Command wheel](Behavior-and-Orders#the-command-wheel) (hold **G**): orders for all companions, attack the mob you look at, come here, store all.
- [Species abilities](Species-Abilities) from level 10, e.g. night vision from cats, slow falling from chickens, water breathing from turtles.
- [Item collecting](Inventory-and-Equipment#collecting-items) into the companion inventory.
- Companions eat from their food slot on their own when hurt.
- Rename companions in the menu and reset skill points.
- [Statistics](Companion-Menu#statistics) per companion.
- Per companion follow distance, teleport distance and teleport rules. Companions only teleport to safe spots.
- [Advancements](Advancements): 16 in their own tab.
- Pack a companion into a Companion Totem at the shrine to keep it in a chest or give it away.
- New commands: `points`, `bind`, `list`, `recall`.
- Recipes for the Companion Amulet and Companion Gem.
- Three new [gear tiers](Inventory-and-Equipment#gear-tiers) with special effects: Shulker Plating, Echo Plating and Dragon Scale Plating. The Ender Dragon drops Dragon Scales.
- [Visible armor](Inventory-and-Equipment#visible-armor) on 30 vanilla animals, with its own pieces for every tier and many animals.
- New Companion Shrine: two blocks tall, a new model in the style of the menus, the totem and heart float above it, and revived companions appear in front of it.
- Own creative tab with every item.
- Messages of the mod are shown inside the menus, where the chat is hidden.
- Every config setting is explained in the config files.
- New command: `showcase`.

**Fixes**
- Items in the companion inventory kept only their type and count; now every enchantment, name, durability and content is kept.
- Items placed in a Companion Shrine were lost on a restart or when the shrine was broken; the shrine now saves and drops its contents.
- A broken Companion Shrine dropped nothing; it drops itself now.
- Stored companions now keep their exact appearance, saddle and armor and data from other mods.
- Companions could be duplicated when an old copy of a chunk loaded again; stale copies are removed now.
- Released companions dropped nothing; now they drop everything they carried.
- **Follow** and **Protect** behaved the same; Protect now also attacks monsters hunting near you, and waiting companions only defend themselves.
- Companions could be teleported into walls, lava or the air.
- Admin commands could be used by every player in single player without cheats.

**Performance**
- Companions are found through their team slot instead of searching the whole world every second.
- Path finding and target searches run a few times per second instead of every tick.
- Injury timers no longer send an update to every player every tick.

**Updating**
- Worlds from 1.x are converted automatically, see [Installation](Installation#updating-from-1x).

## 1.7.0

- Bleeding in three tiers, infection and the wounded state.
- Small, medium and large bandages.
- Reworked companion menu, pet selection and HUD.

## 1.6.0 and earlier

- Companion levels, skill points, rarities, enhanced companions, gear, amulets, gems, candies, the Companion Shrine and the team slots.
