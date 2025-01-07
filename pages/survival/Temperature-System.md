# Temperature System - Freezing

> [!TIP]
> **TL;DR**: You get cold from being in dark and cold places, and you can warm up from being near block light sources. Being wet will also increase the speed at which you get colder.

Frostiful replaces and greatly expands upon the power snow mechanic introduced in Minecraft 1.17. Freezing can now come from many sources in the world, not just the powder snow block. It also needs new effects and displays to better indicate exactly how cold you are. Freezing is also more permanent: the cold stays with you and you will need to seek out heat sources to recover from the cold. However, there are new ways of protecting yourself against the cold. The system is also highly configurable, and pretty much all of the numbers can be changed to suit your liking.

These are essentially two ways of getting cold in Frostiful: [passive freezing](#passive-freezing) from the environment, and [active freezing](#other-freezing-sources) from other sources like Powder Snow and combat.

As you get hotter, you will face negative [effects](#temperature-effects) such as slowness, mining fatigue, weakness, and eventually freezing damage.  

To counteract cold, you need to warm up. Warming can come from a few sources, but the primary source is from [block light](#heating). This includes all light sources - torches, glowstone, campfires, lava - and even modded ones.


| Table of Contents                                  |
| -------------------------------------------------- |
| [Temperature Display](#temperature-display-on-hud) |
| [Passive Freezing / Exposure](#passive-freezing)   |
| [Temperature Effects](#temperature-effects)        |
| [Heating](#heating)                                |
| [Armor](#armor)                                    |
| [Other Freezing Sources](#other-freezing-sources)  |

# Temperature Display on HUD

Your body temperature is displayed as a freezing heart overlay on your health bar. When you reach the minimum body temperature, the hearts will become fully frozen. Once your temperature bar gets half full, a frosty overlay will beging to fade in until you reach your minimum body temperature. This is the same overlay used in vanilla for powder snow.

[[/images/cold_hearts.png]]<br/>
*The temperature bar just at half of minimum temperature.*

[[/images/freezing.png]]<br/>
*A full temperature bar and Frosty overlay.*

# Passive Freezing

Passive freezing is the primary survival mechanic of the mod. It can be disabled by setting the gamerule `frostiful.doPassiveFreezing` to `false`, or by disabling it in the config. Passive freezing only applies to "natural" dimensions like the Overworld, and not the Nether or The End. 

## Biome Temperature

Each biome in the game is automatically sorted into one of five different temperature categories. These categories are never frozen, freezing, cold, cold at night, and normal. Frostiful uses a system of dynamic tags (along with the biome's internal temperature) to determine how cold a biome should be. A biome's category is chosen by which set of conditions it achieves FIRST from the following list:

1. If a biome has the tag `#frostiful:freezing_blacklist_biomes`, it will be unaffected by freezing forever.
2. Otherwise, if a biome has the [season's 'freezing biomes' tag](#seasonal-temperature-tags), it will have an outdoor temperature change of `-3`, and a dark temperature change of `-4`. 
3. Otherwise, if a biome has an internal temperature of `0.15` or less (ie, the biome is snowy), OR if the biome has the [season's 'cold biomes' tag](#seasonal-temperature-tags), it will have an outdoor temperature change of `-1`, and a dark temperature change of `-2`. 
4. Otherwise, if the biome has the [season's 'cool biomes' tag](#seasonal-temperature-tags), it will have an outdoor temperature change of `0`, and a dark temperature change of `-1`. 
    * If `doDryBiomeNightFreezing` is enabled in config and the biome has the tag `#frostiful:dry_biomes`, then the biome will also belong to this category. This tag includes deserts, badlands, savannas, and other biomes where it does not rain. This is to mimic a [real life effect](https://earthobservatory.nasa.gov/biome/biodesert.php) of how cold deserts get at night, but it can be disabled.
5. Finally, if a biome meets none of the above conditions, it is considered "normal" and is never cold.

If you want to know the ambient temperature change at a particular location, you can use the command `/thermoo environment checktemperature ~ ~ ~`. 

### Seasonal Temperature Tags

The exact tags used to determine a biome's 'temperature category' changes depending on the season, if a seasons mod is installed. For example, if the current season is Winter, then the winter tags will be used to define the cool, cold, and freezing biomes. If a seasons mod is not installed, then Frostiful will use the **Spring** tags by default.

<details>
<summary>Temperature Tags Default Definitions</summary>

| Tag ID                                  | Default Values (summarized)                     |
| --------------------------------------- | ----------------------------------------------- |
| `frostiful:temperature/spring/cool`     | Taigas, Extreme Hills                           |
| `frostiful:temperature/spring/cold`     | All Snowy biomes                                |
| `frostiful:temperature/spring/freezing` | Ice Spikes, Frozen Peaks, other Icy biomes      |
| `frostiful:temperature/summer/cool`     | All Cold biomes from Spring                     |
| `frostiful:temperature/summer/cold`     | All Freezing biomes from Spring                 |
| `frostiful:temperature/summer/freezing` | Empty                                           |
| `frostiful:temperature/autumn/cool`     | All Cool biomes from Spring                     |
| `frostiful:temperature/autumn/cold`     | All Cold biomes from Spring                     |
| `frostiful:temperature/autumn/freezing` | All Freezing biomes from Spring                 |
| `frostiful:temperature/winter/cool`     | All temperate biomes, like Plains, Forests, etc |
| `frostiful:temperature/winter/cold`     | All Cool biomes from Spring                     |
| `frostiful:temperature/winter/freezing` | All Cold *and* Freezing biomes from Spring      |


</details>

<br/>

> [!IMPORTANT]
> Frostiful does not add seasons by itself. You must install a Seasons mod like [Fabric Seasons](https://modrinth.com/mod/fabric-seasons) or [Serene Seasons](https://modrinth.com/mod/serene-seasons) **AND** [Thermoo Patches](https://modrinth.com/mod/thermoo-patches) to make Frostiful aware of the seasons. If these mods are not installed, then Frostiful will use the **Spring** tags by default.

## Wetness

Entities can also become wet. Being wet makes players become colder, faster, and makes all entities drip.

Wetness (or soaking) has a minimum value of 0 and a maximum value of 600. However, it is mainly used as a 0-1 percentage scale. When out in the rain, this increases by `1` per tick. When touching, but not submerged in, water this increases by `5` per tick. When submerged in water, it will max out immediately. 

Entities that are not exposed to water will have their wetness value decreased by `1` per tick. Being near light sources also speeds this up somewhat.

The formula for drying is as follows:
```
drying = -(1 + block_light_level // 4)
```

Wetness values can be read or adjusted using the command `/thermoo soaking`

> [!IMPORTANT]
> If Scorchful is installed, Frostiful's soaking and drying mechanics will be automatically disabled.

# Temperature Effects

As entities get colder, they will face an increasing number of negative effects.

| Temperature Percent | Effect                                                 | Entities affected          |
| ------------------- | ------------------------------------------------------ | -------------------------- |
| -99% and below      | Freeze damage                                          | All non-immune entities    |
| -99% and below      | Extra Freeze damage                                    | Blaze, Strider, Magma Cube |
| 0% and below        | Increasing Slowness, scales with how cold you are      | Player only                |
| -50% and below      | Weakness I                                             | Player Only                |
| -75% and below      | Mining Fatigue I                                       | Player Only                |
| -50% and below      | Weakness II,  Mining Fatigue II                        | Player Only                |

## Game effects

### Slowness

A cold entity's movement speed will be modified according to the formula:

```
speed_modifier = -0.05 * current_freeze_scale
```

Where `current_freeze_scale` is a number between 0 and 1 representing how cold the player is as a percentage of their min temperature. This is unchanged from vanilla.

### Status Effects

Entities will also get the following status effects at different percentages of their freeze scale:

* Weakness I at 50%
* Mining Fatigue I at 75%
* Weakness II at 100%
* Mining Fatigue II at 100%

### Damage

When an entity reaches 100% freezing, it will take a pulse of damage every 20 ticks (configurable). The amount of damage depends on the type of entity, but most entities will receive 2 points of damage, and other entities that are more vulnerable to frost (like blazes), will receive 5 points.

## Visual effects

### Powder Snow Outline

The Powder Snow Outline (the frosty effect on your screen when you're in powder snow) does not render as soon as you have any amount of frost. Instead, by default, it will begin rendering at a 50% freezing. However, this is configurable.

### Cold Heart Overlay

Your freezing scale is displayed in a more numerically quantifiable way on top of your health bar as 'cold hearts'. This scales with your max health, up to a maximum of 10 hearts. This can be disabled by clients via config. This bar has also been made compatible with Overflowing Bars and Colorful Hearts. If there is a mod that causes the bar to not render, please raise an issue. 

![Image of the cold heart overlay](https://i.gyazo.com/007a2775e115aaede981d8de5cefaa8c.png)

The cold heart overlay. 

### Freezing Heart Overlay

As in vanilla, when a player reaches their maximum freezing, their hearts will turn completely blue.

### Shivering

When an entity's freezing scale is at or above 50%, they will begin to shiver. When the entity is shivering, they gain a small amount of warmth each tick, at the cost of hunger. When the player's hunger gets too low, they will continue to shiver but gain no warmth. 

# Heating

Any source of artificial light (aka block light) provides warmth each tick per level of light according to the following formula:

```
warmth = warmth_per_light_level * (light_level - min_light_level_for_warmth)
```

# Frost Resistance

Frost Resistance is an attribute of living entities that reduces the amount of incoming freezing by a percentage. Each point of frost resistance corresponds to a 10% decrease in incoming freezing. Entities can have up to `10` points of frost resistance, and no less than `-10` points. Negative values will increase the amount of incoming freezing.

## Frost Resistance Sources

Entities can get Frost Resistance from [Fur Armour](https://github.com/TheDeathlyCow/frostiful/wiki/Fur-Armor) and the [Warmth status effect](https://github.com/TheDeathlyCow/frostiful/wiki/Status-Effects). They can also get negative frost resistance from [Frost Bite](https://github.com/TheDeathlyCow/frostiful/wiki/Status-Effects#frost-bite) and the [Cloak of Frostology](https://github.com/TheDeathlyCow/frostiful/wiki/Frostology-Cloak)

# Passive Freezing

Passive freezing is freezing sources from the environment. Being in cold biomes increases your freezing. 

For more information, see the [Passive Freezing page](https://github.com/TheDeathlyCow/frostiful/wiki/Passive-Freezing).

# Freezing Sources

# Freezing Wind 

[Freezing Wind](https://github.com/TheDeathlyCow/frostiful/wiki/Freezing-Wind) will freeze players that it collides with. 

## The Frostologer

The [Frostologer](https://github.com/TheDeathlyCow/frostiful/wiki/Frostologer) fight involves a lot of freezing; see that page for more details. 

## Powder Snow

By default, all non-immune entities in powder snow will receive a configurable amount of freezing each tick.

## Frost Tipped Arrows

When an entity is struck by a frost-tipped arrow, they receive a configurable amount of freezing. These arrows are carried by Strays and Chillagers. 

## Enervation and Curse of Frozen Touch

The Enervation Curse of Frozen Touch enchantments transfer warmth between their user and victim. See the [Enchantments page](https://github.com/TheDeathlyCow/frostiful/wiki/Enchantments) for more details.

## Icicles

When falling on icicles or when an icicle is thrown at an entity, they will receive a configurable amount of freezing.

## Packed Snowballs

Throwing Packed snowballs at entities will freeze them slightly

# Heat Sources

## Block Light

Any source of artificial light (aka block light) higher ([configurable](https://github.com/TheDeathlyCow/frostiful/wiki/Config)) provides warmth each tick according to the following formula:

```
warmth = warmth_per_light_level * (light_level - min_light_level)
```

`warmth_per_light_level` is configurable

## Sun Lichen

Sun lichen provides some warmth when stepped on to help players in the early game not immediately freeze to death in snowy biomes. See the [Sun Lichen page](https://github.com/TheDeathlyCow/frostiful/wiki/Sun-Lichen) for more details.

## Enervation and Curse of Frozen Touch (again!)

The Enervation and and Curse of Frozen Touch enchantments transfer warmth between their user and victim. See the [Enchantments page](https://github.com/TheDeathlyCow/frostiful/wiki/Enchantments) for more details.

## Being On Fire

Being on fire provides some warmth each tick by default. This value is configurable. 

If the entity has Fire Resistance, fire will be immediately extinguished when the entity is cold (has temperature < 0). 

## Conduit Power

When the player is submerged in water and has the status effect Conduit Power, they will gain `12` warmth per tick.

## Hot floor

Standing on hot floor blocks, such as Magma Blocks, provides heat each tick, unless the entity is wearing boots enchanted with Frost Walker

