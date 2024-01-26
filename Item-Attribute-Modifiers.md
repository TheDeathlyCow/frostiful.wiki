Item Attribute Modifiers are a datapack category that can be used to specify attribute modifiers for the 'generic' version of *any* item. 'Generic' meaning the default version you get from the Creative Inventory/JEI, crafting or `/give` without specifying any NBT data. They are quite useful for adding Frost Resistance to modded armours from other mods, but they can be used to add (or change) attribute modifiers of *any* attribute for *any* item. 

⚠️ Note: This feature is deprecated and no longer supported. Prefer to use the item tags `#frostiful:warm_armor` and `#frostiful:very_warm_armor` instead. This functionality will be added to Thermoo in the future. 

# JSON Format

Item Attribute Modifiers are specified by datapacks in the directory `[namespace]/frostiful/item_attribute_modifiers/`.

This goes without saying, but it is strongly recommended you understand how attributes and attribute modifiers work before attempting to add these modifiers. Especially how the UUID works. The Minecraft Wiki is a useful starting point if you don't understand them already: https://minecraft.fandom.com/wiki/Attribute

They have the following format:

* `item`: Resource Location. The Resource Location of any item to apply the attribute modifiers to.
* `slot`: Enum: one of `mainhand`, `offhand`, `feet`, `legs`, `chest`, `head` (case sensitive). The equipment slot that the attribute modifier applies to. This may work with mods that extend the `EquipmentSlot` enum via Fabric ASM, however this is untested. 
* `attribute_modifiers`: List of [attribute holders](#Attribute-Holders). May also be a single object. These attribute holders will be applied to the `item` when equipped in the given `slot`. 

### Attribute Holders

Attribute holders have the following JSON-format:
* `attribute`: Resource Location. The location/id of the attribute to apply the modifier to. For example: `minecraft:generic.armor` or `frostiful:generic.frost_resistance`. 
* `modifier`: A compound of the following format:
    * `uuid`: UUID string. The UUID of the attribute modifier.
    * `operation`: Enum, one of `ADDITION`, `MULTIPLY_BASE`, or `MULTIPLY_TOTAL` (case insensitive). The operation mode of the attribute modifier. See the Minecraft wiki for details on how this works. 
    * `value`: Double. The value of the attribute modifier `operation`.
    * `name` (Optional): String. The name of the attribute modifier. Defaults to the empty string.

# Examples

The base mod contains examples on how to format these modifiers which you can see [here](https://github.com/TheDeathlyCow/frostiful/tree/main/src/main/resources/data/frostiful/frostiful/item_attribute_modifiers).

Other examples:

Make the Frost Wand provide negative frost resistance:
```json
{
	"item": "frostiful:frost_wand",
	"slot": "mainhand",
	"attribute_modifiers": {
		"attribute": "frostiful:generic.frost_resistance",
		"modifier": {
			"uuid": "53ce6852-f0e9-48b5-a451-f6d458f835a2",
			"value": -2.0,
			"operation": "addition",
			"name": "Frost Wand negative frost resistance"
		}
	}
}
```
