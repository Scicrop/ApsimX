# Command: `delete`

Removes a model and its children.

```text
delete [Notes]
delete [Simulation].Cane Wt
```

| Form | Effect |
|---|---|
| `delete [Model]` | Removes the first match |
| `delete all [Model]` | Removes every match |
| `delete [Model] from [Parent]` | Looks for the model from the given parent |

The root `[Simulations]` node cannot be deleted.

**GUI equivalent:** *Delete*.

**Source:** `APSIM.Core/CommandProcessor/Commands/DeleteCommand.cs`

[Back to index](README.md)
