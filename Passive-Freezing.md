Passive freezing is the primary survival mechanic of the mod. It can be disabled by setting the gamerule `frostiful.doPassiveFreezing` to `false`, or by disabling it in the config. Passive freezing only applies to "natural" dimensions like the Overworld, and not the Nether or The End. 

As of Frostiful 0.5, much of this is controlled by the Thermoo Environment Controller. The default implementation is detailed here: https://github.com/TheDeathlyCow/thermoo/wiki/Default-Environment-Controller-Implementation

# Biome Temperature

The first thing to understand about passive freezing is biome temperature. Each biome has a temperature that is utilized by this mod to automatically determine how cold a biome is. The temperature of all vanilla biomes lies somewhere on a scale between -2 and +2. The amount of passive frost given in a biome is linearly related to the biome's temperature. In fact, some biomes can even provide passive warmth! 

The formula for the amount passive frost given each tick is as follows:

```
passive_freezing = floor(-mul * (biome_temperature - cutoff) + 1)
```
The variables `mul` and `cutoff` are configurable. 

If you want to know the per-tick freeze rate of a given biome, you can use the command `/frostiful gettemperature`. 

Passive freezing is also affected by frost resistance, so even a small amount of frost resistance can completely negate passive freezing in some biomes.

## Temperature Changes

The temperature of a biome changes at night. By default it will decrease by 0.25, which with default config leads to a passive freezing increase of 1 per tick. This means that some of the cooler biomes that don't have any freezing during the day can start freezing at night. 

Dry biomes (biomes where it does not rain, such as deserts and savannas) have a much more dramatic temperature decrease at night. These biomes are normally quite hot during the day, providing significant passive warmth. But at night they will instead begin freezing as the lack of moisture in the air makes it hard for the biome to hold warmth. This effect can be disabled.

# Wetness

Getting wet increases the amount of frost gained from passive freezing. Players have a new piece of data with the path `Frostiful.WetTicks` that tracks how wet they are. It has a minimum value of 0 and a maximum value of 600. However, it is mainly used as a 0-1 percentage scale. When out in the rain, this increases by `1` per tick. When touching, but not submerged in, water this increases by `5` per tick. When submerged in water, it will max out immediately. 

Players who are not exposed to water will have their wetness value decreased by `1` per tick. Being near light sources also speeds this up somewhat.

The formula for drying is as follows:
```
drying = -(1 + block_light_level // 4)
```

When passive freezing for a given biome is greater than 0, it is modified based on the player's wetness scale according to the following formula:

```
passive_freezing := ceil(passive_freezing * (1 + (multiplier * player_wetness_scale)))
```
Where `multiplier` is a configurable multiplier that defaults to `2.1`. 

This only has an effect when the player does *not* have either the conduit power or water-breathing status effects.
