# Freezing

The Freezing mechanic of powder snow has been pretty much completely reworked: freezing can now come from many different sources, not just powder snow; and it is also much more difficult to warm up again. There are also some new effects associated with the cold beyond damage and slowing to make it more punishing. However, there are new ways of protecting yourself against the cold. The system is also highly configurable, and pretty much all of the numbers can be changed to suit your liking.

# Freezing Data

The `TicksFrozen` NBT field of entities is used for this system. For simplicity, this field will be referred to as "frost" from here on out. Frost is now affected by a new attribute called Max frost (ID is `frostiful:generic.max_frost`). The maximum amount of frost that an entity with this attribute can have is `140 * value_of_max_frost`. It is best to think of this attribute as a multiplier of the vanilla amount of frost that an entity can have. Entities without this attribute (which is all non-living entities such as boats) still can only have the default maximum of 140 frost points. 

# Freezing Effects

As entities get colder, different effects will begin to appear on them.

## Game effects

### Slowness

A cold entity's movement speed will be modified according to the formula:

```
speed_modifier = -0.05 * current_freeze_scale
```

Where `current_freeze_scale` is a number between 0 and 1 representing how cold the player is as a percentage of their max frost. This is unchanged from vanilla.

### Status Effects

Entities will also get the following status effects at different percentages of their freeze scale:

* Weakness I at 50%
* Mining Fatigue I at 75%
* Weakness II at 100%
* Mining Fatigue II at 100%

These status effects are not currently configurable, but they will be in some manner eventually. 

### Damage

When an entity reaches 100% frost, they will take a pulse of damage every 20 ticks (configurable). The amount of damage depends on the type of the entity, but most entities will receive 2 points of damage, and other entities that are more vulnerable to frost (like blazes), will receive 5 points.

## Visual effects

### Powder Snow Outline

The Powder Snow Outline (the frosty effect on your screen when you're in powder snow) does not render as soon as you have any amount of frost. Instead, by default, it will begin rendering at a 50% frost. However, this is configurable.

### Cold Heart Overlay

Your freezing scale is displayed in a more numerically quantifiable way on top of your health bar as 'cold hearts'. This scales with your max health, up to a maximum of 10 hearts. This can be disabled by clients via config.

![Image of the cold heart overlay](https://i.gyazo.com/007a2775e115aaede981d8de5cefaa8c.png)

The cold heart overlay. 

### Freezing Heart Overlay

As in vanilla, when a player reaches their maximum frost, their hearts will turn completely blue.

### Shaking

When an entity's freezing scale is at or above 75%, they will begin to shake. This percentage is configurable (in Vanilla, it is 100%).

# Frost Resistance

Frost Resistance is an attribute of living entities that reduces the amount of incoming frost by a percentage. Each point of frost resistance corresponds to a 10% decrease in incoming frost. Entities can have up to `10` points of frost resistance, and no less than `-10` points. Negative values will increase the amount of incoming frost.

## Frost Resistance Sources

Entities can get Frost Resistance from [Fur Armour](https://github.com/TheDeathlyCow/frostiful/wiki/Fur-Armor) and the [Warmth status effect](https://github.com/TheDeathlyCow/frostiful/wiki/Status-Effects).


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

# Freezing Sources

## Powder Snow

By default, all non-immune entities in powder snow will receive `30` points of frost each tick.

## Frost Tipped Arrows

When an entity is struck by a frost-tipped arrow, they receive 1000 points of frost. This is configurable.

## Enervation

The Enervation enchantment steals warmth from its victims and gives it to the owner. See the [Enchantments page](https://github.com/TheDeathlyCow/frostiful/wiki/Enchantments) for more details.

# Heat Sources

## Block Light

Any source of artificial light (aka block light) higher ([configurable](https://github.com/TheDeathlyCow/frostiful/wiki/Config)) provides warmth each tick according to the following formula:

```
warmth = warmth_per_light_level = (light_level - min_light_level)
```

`warmth_per_light_level` is configurable: default value is `4`

The value of `min_light_level` depends on the time: During the day it is `7`, and at night it is `9`. Both values are also configurable.

## Sun Lichen

Sun lichen provides some warmth when stepped on to help players in the early game not immediately freeze to death in snowy biomes. See the [Sun Lichen page](https://github.com/TheDeathlyCow/frostiful/wiki/Sun-Lichen) for more details.

## Enervation (again!)

The Enervation enchantment provides some warmth when used to strike enemies. See the [Enchantments page](https://github.com/TheDeathlyCow/frostiful/wiki/Enchantments) for more details.

## Being On Fire

Being on fire provides `10` warmth each tick by default. This value is configurable. 

## Unable to freeze

Some entities cannot freeze. This includes spectators and creative mode players, as well as any entity type that belongs to the tag `frostiful:freeze_immune`. This tag by default includes the following entries: `#minecraft:freeze_immune_entity_types`, `minecraft:wither`, `minecraft:ender_dragon`, `minecraft:warden`, and `#c:bosses`. Any entity that cannot freeze will gain `100` warmth per tick (configurable).