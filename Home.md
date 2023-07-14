**Frostiful** is a snow-focused mod that aims to expand the freezing mechanic introduced with powder snow in new and interesting ways. It adds new ways to become cold, rather than just falling into powder snow. It also adds ways of getting warm, rather than just not being in powder snow.

# How to not die 

**You become warm by being near block light sources**. This includes things like torches, campfires, glowstone, and most other blocks that produces artificial light. It does *not* include the sun/sky. There are still some other ways to get warm though, more information about them can be found on the [Freezing page](https://github.com/TheDeathlyCow/frostiful/wiki/Freezing)

# Thermoo

If you are interested in how temperature works under the hood, including passive freezing and temperature effects, see the Thermoo wiki: https://github.com/TheDeathlyCow/thermoo/wiki/

# Configuration

This mod is very highly configurable. Detailed information about what each config option does can be found on the [Config page](https://github.com/TheDeathlyCow/frostiful/wiki/Config)

# Blocks

* [Icicle](https://github.com/TheDeathlyCow/frostiful/wiki/Icicle)
* [Sun Lichen](https://github.com/TheDeathlyCow/frostiful/wiki/Sun-Lichen)
* [Frozen Torch](https://github.com/TheDeathlyCow/frostiful/wiki/Frozen-Torch)
* [Packed Snow](https://github.com/TheDeathlyCow/frostiful/wiki/Packed-Snow)
* [Cut Ice](https://github.com/TheDeathlyCow/frostiful/wiki/Cut-Ice)

# Items

* [Fur & Fur Armor](https://github.com/TheDeathlyCow/frostiful/wiki/Fur-Armor)
* [Frost Wand](https://github.com/TheDeathlyCow/frostiful/wiki/Frost-Wand)
* [Cloak of Frostology](https://github.com/TheDeathlyCow/frostiful/wiki/Frostology-Cloak)
* [Frost Tipped Arrow](https://github.com/TheDeathlyCow/frostiful/wiki/Icicle#usage)
* [Packed Snowball](https://github.com/TheDeathlyCow/frostiful/wiki/Packed-Snow) 
* [Ice Skates & Armored Ice Skates](https://github.com/TheDeathlyCow/frostiful/wiki/Ice-Skates) 
* [Frosty Armor Trim](https://github.com/TheDeathlyCow/frostiful/wiki/Frosty-Armor-Trim) 

# Entities

* [Frostologer](https://github.com/TheDeathlyCow/frostiful/wiki/Frostologer)
* [Chillager](https://github.com/TheDeathlyCow/frostiful/wiki/Chillager)
* [Biter](https://github.com/TheDeathlyCow/frostiful/wiki/Biter)
* [Freezing Wind](https://github.com/TheDeathlyCow/frostiful/wiki/Freezing-Wind)

# Structures

* [Frostologer's Castle](https://github.com/TheDeathlyCow/frostiful/wiki/Frostologers-Castle)

# Commands

This mod adds a couple of commands, mainly for debugging purposes, but they can also be used for datapacks.

* [Commands added by Thermoo](https://github.com/TheDeathlyCow/thermoo/wiki/Commands-(Datapacks))
* [`/root`](https://github.com/TheDeathlyCow/frostiful/wiki/Root-Command)

# Compatibility

Known compatibility issues and potential workarounds/fixes will be listed here as they become known. If you find a compatibility issue, feel free to raise an [issue](https://github.com/TheDeathlyCow/frostiful/issues) or tell me about it on my [Discord](https://discord.gg/aqASuWebRU) and I will add it here.


| Mod Name             | Problem                                               | Versions                                 | Fix or Workaround                                                                                                                      |
| -------------------- | ----------------------------------------------------- | ---------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| Lithium              | Mixin error                                           | Frostiful 0.1.0-0.2.1                    | Add the line `mixin.entity.fast_powder_snow_check=false` to Lithium's config in `lithium.properties`.                                  |
| Origins              | Merling Origin freezes to death very quickly in water | Frostiful 0.1.0-0.2.1                    | Frostiful 0.2.2+ now natively works with the Merling Origin appropriately                                                              |
| EnvironmentZ         | Both mods add a temperatue bar                        | All                                      | The mods don't seem to immediately crash when used together, however you should turn off passive freezing for Frostiful in the config. |
| Immersive Weathering | Freezing Water is applied twice                       | All                                      | In Immersive Weathering's Common Config, set `water_increment` to 0.                                                                   |
| Health Overlay       | Cold hearts not rendering                             | Frostiful 0.1.0-0.2.6                    | Frostiful 0.2.7+ now has native compatibility with Health Overlay                                                                      |
| Lucky Blocks         | Crash on start up                                     | Tested for Frostiul 0.7.1+, likely all   | No fix at this time                                                                                                                    |
| VanillaIcecreamFix   | Crash on start up                                     | Tested for Frostiul 0.7.1+, possibly all | No fix at this time                                                                                                                    |






