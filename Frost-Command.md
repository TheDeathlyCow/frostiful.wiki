
⚠️ As of Frostiful 0.5, this command has been removed and replaced by [`/thermoo temperature`](https://github.com/TheDeathlyCow/thermoo/wiki/Commands-(Datapacks))

This command deals with an entity's current [frost](https://github.com/TheDeathlyCow/frostiful/wiki/Freezing). It is effectively a command to read and modify the `TicksFrozen` NBT field of an entity without having to use `/data`. 

# Syntax

```
frost (get | set | add | remove) <...>
```

## Get

```
frost get <target: entity> [(current | max | progress)]
```

### Current

Result: the current frost of the `target` entity.

### Max

Result: the maximum frost of the `target` entity.

### Progress<sup>TBA</sup>

The `progress` sub-command has an additional, optional argument:

```
frost get <target: Entity> progress [<scale: int=100>]
```

Result: the floor of the freezing scale of the `target` entity multiplied by `scale`. `scale` is an optional integer with a minimum value of 1 and defaults to 100.

## Set 

```
frost set <target: Entity> <amount: int>
```

Sets the `target`'s frost to the specified `amount`, clamping between 0 and the entity's maximum frost.

Fails when the target is not a living entity.

Result: 1

## Add

```
frost add <target: Entity> <amount: int> [<apply frost resistance: bool=false>]
```

Adds the specified `amount` of frost to the `target`'s current frost, clamped between 0 and their max frost. If the optional argument `apply frost resistance` is `true`, then the amount added will be modified according to the target's frost resistance. 

Fails when the target is not a living entity. 

Result: 1

## Remove

```
frost remove <target: Entity> <amount: int>
```

Removes the specified `amount` of frost from the `target`'s current frost, clamped between 0 and their max frost. 
