# Mod.Call Features
Some minions are special and require a `Mod.Call` to properly display and work for various things Summoners' Association adds (such as the Summoners' Association Card or the Minion Loadout Book). These include minions composed of multiple projectile types (Twins) and minions where the projectile count doesn't necessarily match up with the number of minions (Stardust Dragon).

**Note:** _If your simple minion is not properly displaying, first make sure your minion summon item has `buffType` set and `shoot` set to the minion projectile type. Also make sure that the projectile has `minionSlots` assigned as well._

IF something doesn't work with your minions, you'll need to use a `Mod.Call` call in `Mod(System).PostSetupContent` to inform Summoners' Association. Make sure to follow the message format perfectly.

`Mod.Call` allows for mods to communicate with each other and cooperate, more info on `Mod.Call` can be learned from the [tModLoader wiki](https://github.com/tModLoader/tModLoader/wiki/Expert-Cross-Mod-Content#call-aka-modcall-intermediate). This guide will go through each `Mod.Call` pattern and corresponding arguments in detail below.

# Mod.Calls
## AddMinionInfo
1. `"AddMinionInfo", int itemID, int buffID, int projectileID`
2. `"AddMinionInfo", int itemID, int buffID, List<int> projectileIDs`
3. `"AddMinionInfo", int itemID, int buffID, Dictionary<string, object> projModel`
4. `"AddMinionInfo", int itemID, int buffID, List<Dictionary<string, object>> projData`

This call registers a minion weapon, a minion buff, and one or multiple minion projectiles to Summoners' Association for use in various features.

**1.** is generally not necessary if your item it set up properly and the weapon only summons 1 minion (See the note above).

**2.** is required if your item summons more than one projectile in general (i.e. all at once/cycling/random) - All minions need to be included in the call. This is not always the case though, see below.

The remaining calls (**3.** and **4.**) utilize a dictionary approach to specify data about the projectile(s) via a "model", it's syntax is as follows:
```cs
new Dictionary<string, object>() {
    ["ProjID"] = ProjectileType<MinionProjectile>(),
    ["Slot"] = 1f, //Optional, inferred from minionSlots
}
```

This is required whenever the default behavior (i.e. fetching the slot via `minionSlots`) is insufficient. It can be useful if you have a Stardust Dragon type minion (which has 4 segments, 2 of which have 0.5 slots): The default behavior would show something completely wrong on the _Summoners' Association Card_, so instead what you can do is specify one of the middle segments and give it a "Slot" of 1f, and give all other segments 0f slots.