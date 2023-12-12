# Freezing

The Freezing mechanic of powder snow has been pretty much completely reworked: freezing can now come from many different sources, not just powder snow; and it is also much more difficult to warm up again. There are also some new effects associated with the cold beyond damage and slowing to make it more punishing. However, there are new ways of protecting yourself against the cold. The system is also highly configurable, and pretty much all of the numbers can be changed to suit your liking.

# Freezing Data

Frostiful uses [Cardinal Components API](https://github.com/Ladysnake/Cardinal-Components-API) for temperature and wetness data, and the temperature data fully replaces the vanilla `TicksFrozen` data. Temperature is now affected by a new attribute called Min Temperature (ID is `thermoo:generic.max_frost`). The minimum temperature that an entity with this attribute can have is `140 * value_of_max_frost`. It is best to think of this attribute as a multiplier of the vanilla amount of freezing ticks that an entity can have. Entities without this attribute (which are all non-living entities) have a minimum temperature of 0.

An important component to many aspects of temperature is the freezing/temperature scale. This is a percentage measurement of how cold an entity is. It is calculated as the entity's current temperature / their minimum temperature. 

# Freezing Effects

As entities get colder, different effects will begin to appear on them. Detailed information about these effects, including how to configure them, can be found on the [temperature effects page](https://github.com/TheDeathlyCow/frostiful/wiki/Temperature-Effects).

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