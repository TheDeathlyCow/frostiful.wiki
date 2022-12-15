This command deals with an entity's current [frost](https://github.com/TheDeathlyCow/frostiful/wiki/Freezing). It is effectively a command to read and modify the `TicksFrozen` NBT field of an entity without having to use `/data`. 

# Syntax

## Get

```
frost get <target: entity> [(current | max | progress)]
```

### Current

Result: the current frost of the `target` entity.

### Max

Result: the maximum frost of the `target` entity.

### Progress

The `progress` sub-command has an additional, optional argument:

```
frost get <target> progress [<scale: int>]
```

Result: the floor of the freezing scale of the `target` entity multiplied by `scale`. `scale` is optional and defaults to 100.
