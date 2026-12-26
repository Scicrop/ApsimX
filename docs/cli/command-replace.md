# Command: `replace`

Substitutes a model with a copy of another one.

```text
replace [OldNotes] with [NewNotes]
replace all [Soil] with [Clay] from soils.apsimx
replace all [clock] with [Weather] from Wheat.apsimx name NewName
```

- Models are matched by **name**, not by type.
- Without `all`, only the first match is replaced.
- The replacement keeps the old name unless `name` is given. It also keeps the enabled state of the old model.
- The type is not checked. The third line above is accepted although it replaces a clock with weather, so verify the result.

**Source:** `APSIM.Core/CommandProcessor/Commands/ReplaceCommand.cs`

[Back to index](README.md)
