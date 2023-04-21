
Frostiful provides a number of different temperature effects.

# Effects

## Scaling Attribute Modifiers

Entity speed is decreased according to the following formula:

```
speed_modifier = -0.05 * current_freeze_scale
```

Where `current_freeze_scale` is a number between 0 and 1 representing how cold the player is as a percentage of their max frost. This is unchanged from vanilla.

## Status Effects

Entities will also get the following status effects at different percentages of their freeze scale:

* Weakness I at 50%
* Mining Fatigue I at 75%
* Weakness II at 100%
* Mining Fatigue II at 100%

# JSON Format

The technical information about JSON formatting is detailed on the [Thermoo Wiki page](https://github.com/TheDeathlyCow/thermoo/wiki/Temperature-Effects-(Mods-and-Datapacks))



