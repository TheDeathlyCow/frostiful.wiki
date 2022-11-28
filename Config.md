# Client Config

This config contains anything that relates to client-side-only features such as rendering and the HUD. Changing these on a dedicated server will do nothing.

* Frost overlay start percent (0-1): Double between 0 and 1 that determines at what freeze scale the frost overlay should start rendering at
* Do cold heart overlay: Whether to render the cold heart overlay or not
* Shaking start percent (0-1): Double between 0 and 1 that determines at what freeze scale entities should begin shaking

# Combat config

* Heat drain per level of Enervation: How much frost should be drained from enemies per level of the [Enervation Enchantment](https://github.com/TheDeathlyCow/frostiful/wiki/Enchantments)

# Freezing Config

* Do passive freezing: Global toggle on whether passive freezing should be enabled. Both this config option and the gamerule `frostiful.doPassiveFreezing` must be true for passive freezing to take effect!
* 