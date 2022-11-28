# Freezing

The Freezing mechanic of powder snow has been pretty much completely reworked: freezing can now come from many different sources, not just powder snow; and it is also much more difficult to warm up again. There are also some new effects associated with the cold beyond damage and slowing to make it more punishing. However, there are new ways of protecting yourself against the cold. The system is also highly configurable, and pretty much all of the numbers can be changed to suit your liking.

# Freezing Data

The `TicksFrozen` NBT field of entities is used for this system. However, it is now affected by a new attribute called Max frost (ID is `frostiful:generic.max_frost`). The number of freezing ticks that an entity with this attribute can have is `140 * value_of_max_frost`. It is best to think of this attribute as being able to act as a multiplier of the vanilla amount that an entity can have. Entities without this attribute (which is all non-living entities such as boats) still can only have the default maximum of 140 freezing ticks. 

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

Entities will also get the following status effects at different percentages of their freezing tick scale:

* Weakness I at 50%
* Mining Fatigue I at 75%
* Weakness II at 100%
* Mining Fatigue II at 100%

These status effects are not currently configurable, but they will be in some manner eventually. 

## Visual effects

### Powder Snow Outline

The Powder Snow Outline (the frosty effect on your screen when you're in powder snow) does not render as soon as you have any freezing ticks. Instead, by default, it will begin rendering at a 50% freezing scale. However, this is configurable.

### Cold Heart Overlay

Your freezing scale is displayed in a more numerically quantifiable way on top of your health bar as 'cold hearts'. This scales with your max health, up to a maximum of 10 hearts. This can be disabled via config.

### Shaking

When an entity's freezing scale is at or above 50%, they will begin to shake. This is configurable.

# Frost Resistance

# Freezing Sources

## Powder Snow

## Passive Freezing

## Frost Tipped Arrows

## Enervation

# Heat Sources

## Block Light

Any source of artificial light (aka block light) higher ([configurable](https://github.com/TheDeathlyCow/frostiful/wiki/Config)) provides warmth each tick according to the following formula:

```
warmth = warmth_per_light_level* = (light_level - min_light_level**)
```

\* This value is configurable: default value is `4`

\*\* This value depends on the time: During the day it is `7`, and at night it is `9`. Both values are also configurable.

## Sun Lichen

Sun lichen provides some warmth when stepped on to help players in the early game not immediately freeze to death in snowy biomes. See the [Sun Lichen page](https://github.com/TheDeathlyCow/frostiful/wiki/Sun-Lichen) for more details.

## Enervation (again!)

The Enervation enchantment provides some warmth when used to strike enemies. See the [Enchantments page](https://github.com/TheDeathlyCow/frostiful/wiki/Enchantments) for more details.

## Being On Fire

Being on fire provides `10` warmth each tick by default. This value is configurable. 

## Unable to freeze

Some entities cannot freeze. This includes spectators and creative mode players, as well as any entity type that belongs to the tag `frostiful:freeze_immune`. This tag by default includes the following entries: `#minecraft:freeze_immune_entity_types`, `minecraft:wither`, `minecraft:ender_dragon`, `minecraft:warden`, and `#c:bosses`. Any entity that cannot freeze will gain `100` warmth per tick (configurable).