Sun Lichen is a multiface growth block similar to Glow Lichen or Sculk Growth in Vanilla. 

It has four variants: Cold Sun Lichen, Cool Sun Lichen, Warm Sun Lichen, and Hot Sun Lichen. Each variant provides increasing amounts of heat when stepped on by an entity. 

# Obtaining

Sun Lichen grows on cobblestone rocks in cold and snowy biomes. The biomes it generates in are specified by the biome tag [`frostiful:has_feature/sun_lichen_covered_rock`](https://github.com/TheDeathlyCow/frostiful/blob/main/src/main/resources/data/frostiful/tags/worldgen/biome/has_feature/sun_lichen_covered_rock.json).

Each Sun Lichen variant must be mined with shears in order to obtain it in item form.

Using bone meal on Sun Lichen will grow one block of the same variant, similar to Glow Lichen.

![Sun lichen covered rock in a snowy tundra](https://cdn.discordapp.com/attachments/297157792723238913/1047006649824583760/2022-11-28_18.28.47.png)

# Usage

Sun Lichen produces a light level of `0` / `2` / `4` / `6` depending on its level, from cold to hot. Notably, not even Hot Sun Lichen does not produce enough light to provide passive warmth.

## Discharging Heat

Sun Lichen is a source of heat in the wild. It absorbs heat from the Sun during the day and will discharge it into any entity that touches it, burning that entity a bit but also removing some of its [frost](https://github.com/TheDeathlyCow/frostiful/wiki/Freezing). All variants except Cold Sun Lichen can discharge heat. Sun Lichen discharged `100` heat per level (configurable), meaning it is capable of reducing frost in an entity by up to 300 points. Discharging heat also causes the target entity to take 1 point of burn damage. Only entities that can burn will have heat discharged to them.

### Recharging

After discharging, each variant of Sun Lichen will transform into Cold Sun Lichen and will need to recharge. In order to recharge, it must be placed in sunlight (not block light). It will then absorb this heat at a rate proportional to the amount of light present. If it is placed in an area with no sunlight (for example, a cave), it will slowly discharge its heat. 
