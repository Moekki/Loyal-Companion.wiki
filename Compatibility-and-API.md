# Compatibility and API

## Animals from other mods

Every mob from another mod that is not a monster can be bound, and it keeps all of its own data when it is stored, archived or packed. It gets the **Loyal Heart** ability unless the mod says otherwise. Server owners can allow or forbid single mobs and set their food, see [Configuration](Configuration#which-mobs-can-be-bound).

The mob keeps the health, armor and damage its own mod gives it; companion levels, skill points and gear are added on top.

Many modded mobs have their own menus, inventories and follow/sit commands. Switch on **Own controls** in the Settings tab of the companion menu (or for whole mods with `native_controls_mobs`), and sneak + right click goes to the mob again. The companion then does not steer the mob, but levels, skills, abilities and the HUD keep working, and the companion menu opens with **J**.

## PartyLink

With **PartyLink** installed, companions never fight party members or the companions of party members, and companion attacks on players follow PartyLink's friendly fire setting.

## For mod developers

`com.mki.loyalcompanions.api.LoyalCompanionsApi` is the public API. Call it during your mod initialization.

```java
// Allow or forbid your mobs as companions
LoyalCompanionsApi.allowCompanionEntity(Identifier.fromNamespaceAndPath("examplemod", "deer"));
LoyalCompanionsApi.blockCompanionEntity(Identifier.fromNamespaceAndPath("examplemod", "boss_wolf"));

// Set the food (the text is a translation key shown in the menu)
LoyalCompanionsApi.setCompanionFood("examplemod:deer", "food.examplemod.deer", "minecraft:apple", "minecraft:carrot");
```

Read-only queries:

| Method | Returns |
|---|---|
| `isCompanion(Entity)` | Whether the entity is a companion. |
| `isOwnedCompanion(Entity, UUID)` / `isOwnedByPlayer(Entity, ServerPlayer)` | Whether it belongs to that player. |
| `getCompanionOwner(Entity)` | The owner's UUID. |
| `getCompanionLevel(Entity)` | The level, 0 for other entities. |
| `getCompanionStrength/Defense/Attack/Vitality(Entity)` | The attribute including rarity and accessories. |
| `isStoredCompanion(ItemStack)` | Whether the stack is a Companion Totem holding a companion. |
| `isCompanionDamageSource(DamageSource)` / `getCompanionAttacker(DamageSource)` | Whether a companion caused the damage, and which one. |
