Frostiful is highly configurable. However, not all of the values in the config are properly bounded and so adjusting them to weird values may result in undocumented behaviour. Adjust the config at your own risk! 

# Datapack Integration

Some things in this mod can be configured through datapacks.

## Tags

### Entity Types
* The Entity Type tag `frostiful:freeze_immune` indicates which mobs are completely immune to freezing. It includes entities like bosses and mobs that are immune to freezing in vanilla. You can find it [here](https://github.com/TheDeathlyCow/frostiful/blob/main/src/main/resources/data/frostiful/tags/entity_types/freeze_immune.json)
* The Entity Type tag `frostiful:benefits_from_cold` indicates which mobs benefit from freezing, like the Frostologer. You can find it [here](https://github.com/TheDeathlyCow/frostiful/blob/main/src/main/resources/data/frostiful/tags/entity_types/benefits_from_cold.json)
* The Entity Type tag `frostiful:heavy_entity_types` indicates which mobs can pack snow when walking on it. You can find it [here](https://github.com/TheDeathlyCow/frostiful/blob/main/src/main/resources/data/frostiful/tags/entity_types/heavy_entity_types.json)
* The Entity Type tag `frostiful:root_immune` indicates which mobs are immune to the root effect of the Frost Wand. You can find it [here](https://github.com/TheDeathlyCow/frostiful/blob/main/src/main/resources/data/frostiful/tags/entity_types/root_immune.json)


### Items
* Items that are considered 'fur' for the purposes of crafting fur armour is determined by the item tag `frostiful:fur`. The default tag is available [here](https://github.com/TheDeathlyCow/frostiful/blob/main/src/main/resources/data/frostiful/tags/items/fur.json)
* When equipped in the feet slot of entities, items with the tag `frostiful:powder_snow_walkable` can be used to not sink in Powder Snow. The default tag includes leather and fur-type boots, and is available [here](https://github.com/TheDeathlyCow/frostiful/blob/main/src/main/resources/data/frostiful/tags/items/powder_snow_walkable.json)
* Items that are considered icicles for the purpose of crafting are defined as having the tag `#c:icicles`. 

### Blocks

* The blocks that icicles cannot fall when attached to is defined as blocks with the tag `#frostiful:icicle_growable`. 

## Temperature Effects

Temperature effects are data-driven as of 0.2.2. You can find information about their pack format on the [Temperature Effects page](https://github.com/TheDeathlyCow/frostiful/wiki/Temperature-Effects)

## Item Attribute modifiers

Datapacks can specify the base attribute modifiers for any item. This might be useful for adding Frost Resistance to armours from other mods. You can find information about them on the [Item Attribute Modifiers page](https://github.com/TheDeathlyCow/frostiful/wiki/Item-Attribute-Modifiers).

# Base Config Files

This documents the various global config options found in `[minecraft]/config/frostiful.json`.

# [IMPORTANT] Update Config

The update config controls the automatic updating of config values. 

* Enable config auto updates [`enableConfigUpdates`]: Enables/disables automatic config updates. **If you are tinkering with the config, this should probably be turned off**. 
* `currentConfigVersion`: The current config version. Does not show in the GUI and should be left alone. 

# Client Config

These are a set of client-side settings that contain options for things like accessibility, rendering, and the HUD. Changing these on a dedicated server will do nothing.

* Frost overlay start percent (0-1) [`frostOverlayStart`]: Double between 0 and 1 that determines at what freeze scale the snowy/frost overlay should start rendering at
* Do cold heart overlay [`doColdHeartOverlay`]: Whether to render the cold heart overlay or not
* Shaking start percent (0-1) [`shakingStartPercent`]: Double between 0 and 1 that determines at what freeze scale entities should begin shaking
* Render water drip particles when wet [`renderDripParticles`]: Whether to render water dripping particles on wet players

# Combat config

This config contains anything related to combat.

* Do chillager patrols [`doChillagerPatrols`]: Whether or not Chillagers should replace Pillagers in patrols in snowy biomes
* Heat drain per level of Enervation [`heatDrainPerLevel`]: How much frost should be drained from enemies per level of the [Enervation Enchantment](https://github.com/TheDeathlyCow/frostiful/wiki/Enchantments)
* Enervation heat drain efficiency [`heatDrainEfficiency`]: What percentage of the heat drained by the Enervation enchantment should be given to the attacker. 
* Ice Breaker damage per level [`iceBreakerDamagePerLevel`]: How much damage the [Ice Breaker Enchantment](https://github.com/TheDeathlyCow/frostiful/wiki/Enchantments) should do per level when breaking rooted entities.
* Ice Breaker base damage [`iceBreakerBaseDamage`]: The base damage the Ice Breaker should apply when breaking rooted entities.
* Max frost spell distance [`maxFrostSpellDistance`]: The maximum distance the spell cast by the [Frost Wand](https://github.com/TheDeathlyCow/frostiful/wiki/Frost-Wand) should be able to go before exploding.
* Frost Wand cool down (ticks) [`frostWandCooldown`]: The cooldown time (in ticks) of the Frost Wand spell.
* Frost Wand root time (ticks) [`frostWandRootTime`]: The time the Rooted effect of the Frost Wand should last. 
* Frostologer heat drain per tick [`frostologerHeatDrainPerTick`]: How much heat the [Frostologer](https://github.com/TheDeathlyCow/frostiful/wiki/Frostologer) should drain per tick when using its freezing attack.
* Packed snowball freeze amount [`packedSnowballFreezeAmount`]: The amount of Frost that the [Packed Snowball](https://github.com/TheDeathlyCow/frostiful/wiki/Packed-Snow) should apply when thrown at an entity.
* Packed snowball damage [`packedSnowballDamage`]: The amount of Damage that the [Packed Snowball](https://github.com/TheDeathlyCow/frostiful/wiki/Packed-Snow) should apply when thrown at an entity.
* Packed snowball vulnerable types damage [`packedSnowballVulnerableTypesDamage`]: The amount of Damage that the [Packed Snowball](https://github.com/TheDeathlyCow/frostiful/wiki/Packed-Snow) should apply when thrown at an entity type that belongs to the tag `#minecraft:freeze_hurts_entity_types`.
* Polar bear shearing damage [`polarBearShearingDamage`]: The amount of Damage that shearing Polar Bears does to them.
* Frostologer passive freezing per tick [`frostologerPassiveFreezingPerTick`]: The amount of passive freezing that the Frostologer should have per tick.
* Frostologer max passive freezing percent (0-1) [`frostologerMaxPassiveFreezing`]: The highest scale at which passive freezing should apply to the Frostologer. 

# Freezing Config

This config contains all of the values associated with freezing.

* Do passive freezing: Global toggle on whether passive freezing should be enabled. Both this config option and the gamerule `frostiful.doPassiveFreezing` must be true for passive freezing to take effect!
* Biome temperature multiplier: The `mul` parameter in the [passive freezing calculation](https://github.com/TheDeathlyCow/frostiful/wiki/Freezing#passive-freezing).
* Passive freezing start temp: The `cutoff` paramter in the [passive freezing calculation](https://github.com/TheDeathlyCow/frostiful/wiki/Freezing#passive-freezing).
* Passive freezing wetness scale multiplier: The `multiplier` variable in the [passive freezing calculation for wetness](https://github.com/TheDeathlyCow/frostiful/wiki/Passive-Freezing#wetness).
* Rain wetness increase per tick: How many points to increase wetness by each tick when in the rain.
* Touching water wetness increase per tick: How many points to increase wetness by each tick when touching, but not submerged in, water. 
* Dry rate: How many points of wetness to remove each tick when not touching water in any way.
* On fire dry rate: How many points of wetness to remove each tick when on fire.
* Soak percent from splash water bottle (0-1): A 0-1 percentage of how wet splash water bottles should make a player.
* Cannot freeze-thaw rate: The amount of frost per tick that should be removed from entities that are immune to the cold.
* On fire thaw rate: The amount of frost per tick that should be removed from entities that are on fire.
* Conduit Power warmth per tick: The amount of warmth gained from having the Conduit Power status effect whilst submerged in water.
* Warmth per light level: The `warmth_per_light_level` paramter in the [block light warmth calculation](https://github.com/TheDeathlyCow/frostiful/wiki/Freezing#block-light)
* Minimum block light level for warmth during the day: The `min_light_level` parameter during the day in the [block light warmth calculation](https://github.com/TheDeathlyCow/frostiful/wiki/Freezing#block-light)
* Minimum block light level for warmth during the night: The `min_light_level` parameter during the night in the [block light warmth calculation](https://github.com/TheDeathlyCow/frostiful/wiki/Freezing#block-light)
* Ticks per freeze damage pulse: The number of ticks between pulses of damage to entities that have 100% frost.
* Freeze damage amount: The amount of damage that entities with 100% frost take each pulse.
* Freeze damage extra amount: The amount of damage that entities that belong to the `minecraft:freeze_hurts_extra_types` tag with 100% frost take each pulse.
* Powder Snow freeze rate: How many points of frost should be applied to entities in powder snow each tick
* Sun Lichen heat per level: The amount of frost that Sun Lichen removes from entities per level of warmth (The levels are cold=0, cool=1, warm=2, hot=3).
* Campfire warmth search size: The box side length that campfires search to look for entities to warm.
* Campfire warmth time: The amount of time in ticks that Warmth granted by campfires should last

# Icicle Config

This config contains values associated with [icicles](https://github.com/TheDeathlyCow/frostiful/wiki/Icicle).

* Become unstable chance: The chance of an icicle block attempting to become unstable on random tick.
* Grow chance: The chance of an icicle block attempting to grow on random tick.
* Grow chance during rain: The chance of an icicle block attempting to grow on random tick when its raining.
* Grow chance during thunder: The chance of an icicle block attempting to grow on random tick when its thundering.
* Frost arrow freeze amount: The amount of frost applied to victims of a [Frost Tipped Arrow](https://github.com/TheDeathlyCow/frostiful/wiki/Icicle).
* Icicle collision freeze amount: The amount of frost applied to entities that hurt themselves on an icicle.