
# Passive Freezing

Passive freezing is the primary survival mechanic of the mod. It can be disabled by setting the gamerule `frostiful.doPassiveFreezing` to `false`, or by disabling it in the config. Passive freezing only applies to "natural" dimensions like the Overworld, and not the Nether or The End. 

The first thing to understand about passive freezing is biome temperature. Each biome has a temperature that is utilized by this mod to automatically determine how cold a biome is. The temperature of all vanilla biomes lies somewhere on a scale between -2 and +2. The amount of passive frost given in a biome is linearly related to the biome's temperature. In fact, some biomes can even provide passive warmth! 

The formula for the amount passive frost given each tick is as follows:

```
passive_freezing = floor(-mul * (biome_temperature - cutoff) + 1)
```
The variables `mul` and `cutoff` are configurable. 

If you want to know the per-tick freeze rate of a given biome, you can use the command `/frostiful gettemperature`. 

Passive freezing is also affected by frost resistance, so even a small amount of frost resistance can completely negate passive freezing in some biomes.

### Wetness

Also affected by the passive freezing game rule, when players are wet in cold biomes, they will receive `2` points of frost per tick. This is, of course, configurable. Wetness is defined as either touching water, being rained on, or being inside a bubble column. 
