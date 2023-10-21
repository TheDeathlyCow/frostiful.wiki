Passive freezing is the primary survival mechanic of the mod. It can be disabled by setting the gamerule `frostiful.doPassiveFreezing` to `false`, or by disabling it in the config. Passive freezing only applies to "natural" dimensions like the Overworld, and not the Nether or The End. 


# Biome Temperature

The first thing to understand about passive temperature changes is biome temperature. Each biome has a temperature that is utilized by vanilla to determine if the biome is snowy, and what colour the grass should be. Frositful uses this to automatically determine how cold a biome is. 

Biomes with a temperature below `0.15` (ie, biomes that have snow), have a base temperature change of -1.

Some biomes are extra cold and have a base temperature change of `-3`. Which biomes these are exactly is determined by the biome tag `frostiful:freezing_biomes`. 

At night, the temperature of all biomes with a temperature below `0.25` (specifically, taigas, snowy, and the freezing biomes) have a basic temperature reduced by 1. 

"Dry" biomes that receive no rain also have their ambient temperature change set to -1. This is to mimic a [real life effect](https://earthobservatory.nasa.gov/biome/biodesert.php) of how cold deserts get at night, but it can be disabled.

If you want to know the ambient temperature change at a particular location, you can use the command `/thermoo environment checktemperature ~ ~ ~`. 

# Wetness

Entities can also become wet. It has a minimum value of 0 and a maximum value of 600. However, it is mainly used as a 0-1 percentage scale. When out in the rain, this increases by `1` per tick. When touching, but not submerged in, water this increases by `5` per tick. When submerged in water, it will max out immediately. 

Entities that are not exposed to water will have their wetness value decreased by `1` per tick. Being near light sources also speeds this up somewhat.

The formula for drying is as follows:
```
drying = -(1 + block_light_level // 4)
```

# Block Light

Any source of artificial light (aka block light) provides warmth each tick per level of light according to the following formula:

```
warmth = warmth_per_light_level * (light_level - min_light_level_for_warmth)
```
