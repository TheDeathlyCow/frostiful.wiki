This page describes the various datapack tags used by Frostiful. It includes both new tags added by Frostiful, and tags from Thermoo that Frostiful appends to.

> [!TIP]
> Items that are most relevant to mod pack authors have been marked with :star:


> Items that are most relevant to mod pack authors have been marked with :star:. 


# Armor Materials (deprecated)

Location: `data/frostiful/tags/armor_material`.

| Tag ID                            | Description                                                                  | Default values (summarized)  |
| --------------------------------- | ---------------------------------------------------------------------------- | ---------------------------- |
| `#thermoo:resistant_to_cold`      | Armour materials that are somewhat resistant to [cold](./Temperature-System) | Netherite                    |
| `#thermoo:very_resistant_to_cold` | Armour materials that are very resistant to cold                             | Fur and Fur Padded Chainmail |

This tags are defined in Thermoo, which you may want to read more about [here](https://github.com/TheDeathlyCow/thermoo/wiki/Armor-Materials-API).

> [!WARN]
> These tags are deprecated, it is preferred that you use a separate mod like [Item Components](https://modrinth.com/mod/item-components) to modify attributes of custom armours instead.

# Blocks

Location: `data/frostiful/tags/block`.

| Tag ID                                         | Description                                                                                                       | Default values (summarized)                            |
| ---------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------ |
| `#frostiful:icicle_growable`                   | The root of an [icicle](./Icicle) will not fall from these blocks once placed, allowing for infinite growth       | Ice                                                    |
| `#frostiful:icicle_replaceable_blocks`         | Blocks that an [icicle](./Icicle) can replace when growing                                                        | Ice                                                    |
| `#frostiful:is_open_flame`                     | Fire blocks that will be replaced with air when blown out by [Freezing Wind](./Weather)                           | Fire, Soul Fire                                        |
| `#frostiful:has_open_flame`                    | Light blocks with a boolean `lit` property that will be set to false when blown out by [Freezing Wind](./Weather) | Campfires, Candles, Candle Cakes                       |
| `#frostiful:frostologer_cannot_freeze`         | Blocks that the [Frostologer](./Frostologer) cannot freeze with their destroy heat sources spell                  | Portals, Beacons, Vaults, Spawners                     |
| `#frostiful:hot_floor`                         | Provide heat when stood on                                                                                        | Magma blocks                                           |
| `#frostiful:frozen_torches`                    | The frozen torch blocks. Exists for purely technical reasons                                                      | Frozen Torch and Frozen Wall Torch                     |
| `#frostiful:covered_rocks_cannot_replace`      | Blocks that covered rocks cant replace with cobble stone during generation                                        | Logs, leaves, and other blocks features cannot replace |
| `#frostiful:covered_rock_covering_replaceable` | Blocks that the [sun lichen](./Sun-Lichen) generated on covered rocks can replace                                 | Sun lichen, glow lichen, snow                          |



# Biomes

Location: `data/frostiful/tags/worldgen/biome`.

| Tag ID                                           | Description                                                      | Default values (summarized)  |
| ------------------------------------------------ | ---------------------------------------------------------------- | ---------------------------- |
| `#frostiful:has_feature/sun_lichen_covered_rock` | Biomes that [sun lichen](./Sun-Lichen) covered rocks generate in | Snowy, icy, and taiga biomes |
| `#frostiful:has_feature/icicle_cluster`          | Biomes that [icicle](./icicle) clusters generate in              | Snowy and icy biomes         |
| `#frostiful:has_feature/brittle_ice`             | Biomes that [brittle ice](./brittle-ice) sheets generate in      | Frozen ocean                 |


* The biomes in which Sun Lichen covered rocks generate are . 
* The biomes in which the Frostologer's Castle generate are `#frostiful:has_structure/frostologer_castle`. 
* The biomes that freezing wind will spawn in all the time are controlled by the biome tag `#frostiful:freezing_wind_always_spawns`. 
* The biomes that freezing wind will spawn in during storms are controlled by the biome tag `#frostiful:freezing_wind_spawns_in_storms`. 
* For tags relating to biome temperatures, see [Passive Freezing](https://github.com/TheDeathlyCow/frostiful/wiki/Passive-Freezing)

# Entity Types

Location: `data/frostiful/tags/entity_type`.

| Tag ID                                     | Description                                                                         |
| ------------------------------------------ | ----------------------------------------------------------------------------------- |
| `#frostiful:benefits_from_cold`            | Mobs that benefit from freezing, like the [Frostologer](./Frostologer).             |
| `#frostiful:heavy_entity_types`            | Mobs that [pack snow](./Packed-Snow) when walking on it.                            |
| `#frostiful:root_immune`                   | Mobs that are immune to the freezing root effect of the [Frost Wand](./Frost-Wand). |
| `#frostiful:is_brushable`                  | Animals that can be brushed for [fur tufts](./Fur-Tufts)                            |
| `#frostiful:advancement/creepers`          | Which mobs count for the [Stop Right There advancement](./Advancements)             |
| `#frostiful:brushing/drops_ocelot_fur`     | Which animals drop Ocelot Fur Tufts when brushed                                    |
| `#frostiful:brushing/drops_wolf_fur`       | Which animals drop Wolf Fur Tufts when brushed                                      |
| `#frostiful:brushing/drops_polar_bear_fur` | Which animals drop Polar Bear Fur Tufts when brushed                                |

### Items
* Items that are considered 'fur tufts' for the purposes of crafting fur padding armour is determined by the item tag `frostiful:fur_tufts`. The default tag is available [here](https://github.com/TheDeathlyCow/frostiful/blob/main/src/main/resources/data/frostiful/tags/items/fur_tufts.json)
* When equipped in the feet slot of entities, items with the tag `frostiful:powder_snow_walkable` can be used to not sink in Powder Snow. The default tag includes leather and fur-type boots, and is available [here](https://github.com/TheDeathlyCow/frostiful/blob/main/src/main/resources/data/frostiful/tags/items/powder_snow_walkable.json)
* Items that are considered icicles for the purpose of crafting are defined as having the tag `#c:icicles`. 
* ⭐ Food and drink items that provide warmth have the tag `frostiful:warm_foods`. 



### Enchantments

* `#frostiful:exclusive_set/heat_drain` - Heat-drain like enchantments that can't both be put on the same item at the same time.
* `#frostiful:is_frosty` - if the player's boots are enchanted with this enchantment, then they gain no heat from hot floor. Only includes Frost Walker by default.
