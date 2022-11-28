
# Freezing Sources


# Heat Sources

## Block Light

Any source of artificial light (aka block light) of strength 7 or higher ([configurable](https://github.com/TheDeathlyCow/frostiful/wiki/Config)) provides warmth according to the following formula:

```
warmth = warmth_per_light_level * (light_level - 7)
```