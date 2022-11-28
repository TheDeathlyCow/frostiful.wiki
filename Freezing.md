
# Freezing Sources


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

## Enervation

The Enervation enchantment provides some warmth when used to strike enemies. See the [Enchantments page](https://github.com/TheDeathlyCow/frostiful/wiki/Enchantments) for more details.

## Being On Fire

Being on fire provides `10` warmth each tick by default. This value is configurable. 

## Unable to freeze

Some entities cannot freeze. This includes spectators and creative mode players, as well as any entity type that belongs to the tag `frostiful:freeze_immune`. This tag by default includes the following entries: `#minecraft:freeze_immune_entity_types`, `minecraft:wither`, `minecraft:ender_dragon`, `minecraft:warden`, and `#c:bosses`. Any entity that cannot freeze will gain `100` warmth per tick (configurable).