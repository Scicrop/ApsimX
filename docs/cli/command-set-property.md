# Command: set a property

Changes the value of a property.

```text
[Simulation].Name=Irrigated
[Fertilise on fixed date].Enabled=false
[SUGAR management].Script.NoRatoons=3
[Report].VariableNames=[Clock].Today, [Sugarcane].canefw
[Report].VariableNames+=[Sugarcane].lai
[Notes].Text= from notes.txt
```

| Form | Effect |
|---|---|
| `path=value` | Sets the value. Lists are separated by commas, and `null` clears it |
| `path+=value` | Adds an item to a list of strings |
| `path= from file` | Uses the contents of a text file |

- Parameters of a `Manager` script are reached through `.Script`.
- `Enabled=false` disables a node, like *Enabled* in the GUI.

## Known pitfalls

- `-=`, meant to remove a list item, failed in tests with `Cannot find property [Report].VariableNames-`. Set the whole list instead.
- `from` fails when the file's text starts with a bracketed reference, such as a list of report variables.

**Source:** `APSIM.Core/CommandProcessor/Commands/SetPropertyCommand.cs`

[Back to index](README.md)
