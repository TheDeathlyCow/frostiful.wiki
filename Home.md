> [!NOTE]
> This wiki is currently in the process of being migrated to a new host. You can find the new wiki at: https://modded.wiki/w/Mod:Frostiful

**Frostiful** is a snow-focused mod that aims to expand the freezing mechanic introduced with powder snow in new and interesting ways. It adds new ways to become cold, rather than just falling into powder snow. It also adds ways of getting warm, rather than just not being in powder snow.

# For Players

## ❄️ Survival (How to not die)

* [Temperature system page](./Temperature-System): ⭐ How Temperature works with Frostiful, and how to not die.
* [Weather](./Weather)

## 🧊 Blocks

* [Brittle Ice](./Brittle-Ice)
* [Cut Ice](./Cut-Ice)
* [Frozen Torch](./Frozen-Torch)
* [Icicle](./Icicle)
* [Icy Trial Spawner](./Icy-Trial-Spawner)
* [Icy Vault](./Icy-Vault)
* [Packed Snow](./Packed-Snow)
* [Sun Lichen](./Sun-Lichen)

## 🎒 Items

* [Armor Trim Patterns](./Armor-Trim-Patterns) 
* [Banner Patterns](./Banner-Patterns)
* [Cloak of Frostology](./Cloak-of-Frostology)
* [Frost Wand](./Frost-Wand)
* [Frozen Rod](./Frozen-Rod)
* [Fur Armor](./Fur-Armor)
* [Fur Tufts](./Fur-Tufts)
* [Glacial Arrow](./Glacial-Arrow)
* [Glacial Heart](./Glacial-Heart)
* [Ice Skates & Armored Ice Skates](./Ice-Skates) 
* [Packed Snowball](./Packed-Snow) 

## 🧟 Entities

* [Biter](./Biter)
* [Chillager](./Chillager)
* [Frostologer](./Frostologer)

## 🪄 Enchantments and Status Effects

* [Enchantments](./Enchantments)
* [Status Effects](./Status-Effects)

## 🏰 Structures

* [Chillager Outpost](./Chillager-Outpost)
* [Frostologer's Castle](./Frostologers-Castle)

# ⚙️ For Mod Pack makers and developers

> [!WARNING]
> This section has moved to https://frostiful.thedeathlycow.com/

* [Config file](./Config)
* [Datapack Tags](./Tags)
* [Temperature Effects](https://github.com/TheDeathlyCow/thermoo/wiki): Note this is documentation for Thermoo temperature effects, which Frostiful uses. For the effects that are actually in Frostiful see [Temperature System](./Temperature-System#temperature-effects).

## 🖥️ Mod Integrations 

* [Tips](https://modrinth.com/mod/tips): Added some Frostiful-specific tips
* [Enchantment Descriptions](https://modrinth.com/mod/enchantment-descriptions): Descriptions are provided for Frostiful's enchantments
* [Trinkets](https://modrinth.com/mod/trinkets): The Cloak of Frostology can be equipped in the Cape slot

Some modded warm foods will provide [Warmth](./Status-Effects). This can be configured with the [item tag](./Tags#items) `#frostiful:warm_foods`.

* [Farmer's Delight](https://modrinth.com/mod/farmers-delight-fabric): Hot Cocoa provides the Warmth effect
* [Farmer's Respite](https://www.curseforge.com/minecraft/mc-mods/farmers-respite): Teas and warm foods provide the Warmth effect
* [Festive Delight](https://www.curseforge.com/minecraft/mc-mods/festive-delight): Christmas Tea provides the Warmth effect
* [Frozen Up](https://www.curseforge.com/minecraft/mc-mods/frozen-up): Truffle Hot Chocolate provides the Warmth effect
* [Spectrum](https://modrinth.com/mod/spectrum): Hot Chocolate, Demon Tea, Restoration Tea, and Glistering Jelly Tea provide the Warmth effect

# Compatibility

While this mod is designed to be as compatible as possible with other mods, it is inevitable that issues will arise. Specific incompatibilities will be documented here as they become known.

* [Hephaestus / Tinker's Construct](https://github.com/Alpha-s-Stuff/TinkersConstruct): Temperature bar not showing up. **FIX:** set `extraHeartRenderer` to `false` in the `mantle-client.toml` config.
* [Iris Shaders](https://github.com/IrisShaders/Iris): Frostiful Armor Trim Patterns not showing up consistently. Currently no fix. **HELP WANTED**

## Other Temperature Mods

Most other temperature mods do not work with Frostiful's temperature system and likely never will. Running Frostiful with these mods is redundant as they also add their own temperature system in addition to Frostiful. These mods may technically run together, however if you want to have a warm temperature system with Frostiful I would recommend using [Scorchful](https://modrinth.com/mod/scorchful) instead, as it was made to work together with Frostiful.

All of the following temperature mods should not be used with Frostiful (note that this list is not exhaustive, these are just the ones I've heard of):
* PyroFrost
* EnvironmentZ
* Thermite
* Tough as Nails
* Cold Sweat
* Homeostatic
* Metabolism

For the mods that add thirst - [Dehydration](https://modrinth.com/mod/dehydration) works with Frostiful and does not add a temperature system.



