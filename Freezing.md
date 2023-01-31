# Freezing

The Freezing mechanic of powder snow has been pretty much completely reworked: freezing can now come from many different sources, not just powder snow; and it is also much more difficult to warm up again. There are also some new effects associated with the cold beyond damage and slowing to make it more punishing. However, there are new ways of protecting yourself against the cold. The system is also highly configurable, and pretty much all of the numbers can be changed to suit your liking.

# Freezing Data

The `TicksFrozen` NBT field of entities is used for this system. For simplicity, this field will be referred to as "frost" from here on out. Frost is now affected by a new attribute called Max frost (ID is `frostiful:generic.max_frost`). The maximum amount of frost that an entity with this attribute can have is `140 * value_of_max_frost`. It is best to think of this attribute as a multiplier of the vanilla amount of frost that an entity can have. Entities without this attribute (which are all non-living entities) still can only have the default maximum of 140 frost points. 

# Freezing Effects

As entities get colder, different effects will begin to appear on them. Detailed information about these effects, including how to configure them, can be found on the [temperature effects page](https://github.com/TheDeathlyCow/frostiful/wiki/Temperature-Effects).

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

Passive freezing is frost gained (or lost) from the environment. Being in cold biomes increases your frost, being in hot biomes decreases it.

For more information, see the [Passive Freezing page](https://github.com/TheDeathlyCow/frostiful/wiki/Passive-Freezing).

# Freezing Wind 

[Freezing Wind](https://github.com/TheDeathlyCow/frostiful/wiki/Freezing-Wind) will freeze players that it collides with. 

# Freezing Sources

## The Frostologer

The [Frostologer](https://github.com/TheDeathlyCow/frostiful/wiki/Frostologer) fight involves a lot of freezing; see that page for more details. 

## Powder Snow

By default, all non-immune entities in powder snow will receive a configurable amount of frost each tick.

## Frost Tipped Arrows

When an entity is struck by a frost-tipped arrow, they receive a configurable amount of frost. These arrows are carried by Strays and Chillagers. 

## Enervation and Curse of Frozen Touch

The Enervation Curse of Frozen Touch enchantments transfer warmth between their user and victim. See the [Enchantments page](https://github.com/TheDeathlyCow/frostiful/wiki/Enchantments) for more details.

## Icicles

When falling on icicles or when an icicle is thrown at an entity, they will receive a configurable amount of frost.

# Heat Sources

## Block Light

Any source of artificial light (aka block light) higher ([configurable](https://github.com/TheDeathlyCow/frostiful/wiki/Config)) provides warmth each tick according to the following formula:

```
warmth = warmth_per_light_level = (light_level - min_light_level)
```

`warmth_per_light_level` is configurable

## Sun Lichen

Sun lichen provides some warmth when stepped on to help players in the early game not immediately freeze to death in snowy biomes. See the [Sun Lichen page](https://github.com/TheDeathlyCow/frostiful/wiki/Sun-Lichen) for more details.

## Enervation and Curse of Frozen Touch (again!)

The Enervation and and Curse of Frozen Touch enchantments transfer warmth between their user and victim. See the [Enchantments page](https://github.com/TheDeathlyCow/frostiful/wiki/Enchantments) for more details.

## Being On Fire

Being on fire provides some warmth each tick by default. This value is configurable. 

If the entity has Fire Resistance, fire will be immediately extinguished when the entity is cold (has frost > 0). 

## Conduit Power

When the player is submerged in water and has the status effect Conduit Power, they will gain `12` warmth per tick.

## Unable to freeze

Some entities cannot freeze. This includes spectators and creative mode players, as well as any entity type that belongs to the tag `frostiful:freeze_immune`. This tag by default includes the following entries: `#minecraft:freeze_immune_entity_types`, `minecraft:wither`, `minecraft:ender_dragon`, `minecraft:warden`, and `#c:bosses`. Any entity that cannot freeze will gain `100` warmth per tick (configurable).