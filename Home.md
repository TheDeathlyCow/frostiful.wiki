**Frostiful** is a snow-focused mod that aims to expand the freezing mechanic introduced with powder snow in new and interesting ways. It adds new ways to become cold, rather than just falling into powder snow. It also adds ways of getting warm, rather than just not being in powder snow.

# How to not die 

**You become warm by being near block light sources**. This includes things like torches, campfires, glowstone, and any other block that produces a light level of 7 or higher. It does *not* include the sun/sky. There are still some other ways to get warm though, more information about them can be found on the [Freezing page](https://github.com/TheDeathlyCow/frostiful/wiki/Freezing)

# Configuration

This mod is very highly configurable. Detailed information about what each config option does can be found on the [Config page](https://github.com/TheDeathlyCow/frostiful/wiki/Config)

# Compatibility

Known compatibility issues and potential workarounds/fixes will be listed here as they become known. If you find a compatibility issue, feel free to raise an [issue](https://github.com/TheDeathlyCow/frostiful/issues) or tell me about it on my [Discord](https://discord.gg/aqASuWebRU) and I will add it here.



| Mod Name | Problem                                               | Versions | Fix or Workaround                                                                                                                                             |
| -------- | ----------------------------------------------------- | -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Lithium  | Mixin error                                           | All      | Add the line `mixin.entity.fast_powder_snow_check=false` to Lithium's config in `lithium.properties`.                                                         |
| Origins  | Merling Origin freezes to death very quickly in water | All      | None officially yet, however you can use the command `/origin has` to test if a player has the merling origin, and then give them the water breathing effect. |




