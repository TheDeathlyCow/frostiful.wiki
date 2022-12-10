
'Temperature effects' are effects that are applied to all entities based on how cold they are. They include things like mining fatigue and slowness. 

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

Temperature effects are specified by datapacks in the directory `[namespace]/frostiful/temperature_effects/`. 

They have the following format:

* `type`: Resource Location. Either `frostiful:status_effect` or `frostiful:scaling_attribute_modifier`. 
* `entity`: A [predicate](https://minecraft.fandom.com/wiki/Predicate) (optional). This predicate is used to check if the effect should be applied. The only context given for the predicate is the `this` entity and the origin. Defaults to NULL, which is treated as always true.
* `config`: A compound. Format depends on the value of `type`:
    - If `type` is `frostiful:status_effect`, the effect will apply a [status effect](https://minecraft.fandom.com/wiki/Effect) to the affected entity at a particular freezing threshold. Its format is as follows:
        - `progress_threshold`: Float. The minimum frost scale threshold that the effect should begin to be applied at.
        - `amplifier`: Integer. The amplifier of the status effect.
        - `duration`: Integer (optional). The duration of the status effect to be applied in ticks. Defaults to 100.
        - `effect`: Resource Location. This is the ID of the status effect to be applied. 
    - If `type` is `frostiful:scaling_attribute_modifier`, the effect will apply an [attribute modifier](https://minecraft.fandom.com/wiki/Attribute#Modifiers) to the affected entity that scales its magnitude with respect to the entity's current freezing scale. Its format is as follows:
        - `scale`: Float (optional). The scale is multiplied by the freezing scale of the victim in order to compute the value of the attribute modifier to be applied. Defaults to 1.
        - `modifier_uuid`: UUID string. The UUID of the attribute modifier to be applied. 
        - `name`: String (optional). The name of the attribute modifier to be applied. Defaults to the empty string.
        - `attribute_type`: Resource Location. This is the ID of the attribute to be modified. 
        - `operation`: Enum: one of `ADDITION`, `MULTIPLY_BASE`, or `MULTIPLY_TOTAL` (case insensitive). The operation of the attribute modifier.
### Examples

Give nausea when sprinting with at least 75% frost:
```json
{
	"type": "frostiful:status_effect",
	"entity": {
		"condition": "minecraft:entity_properties",
		"entity": "this",
		"predicate": {
			"flags": {
				"is_sprinting": true
			}
		}
	},
	"config": {
		"progress_threshold": 0.75,
		"amplifier": 0,
		"duration": 50,
		"effect": "minecraft:nausea"
	}
}
```

Increase max health with frost 

```json
{
	"type": "frostiful:scaling_attribute_modifier",
	"config": {
		"scale": 10,
		"modifier_uuid": "18be0acc-26a6-4d4a-8aef-384e10a658f2",
		"name": "Max health scale",
		"attribute_type": "minecraft:generic.max_health",
		"operation": "ADDITION"
	}
}
```



