# Command: `duplicate`

Copies a model, with its children, next to the original.

```text
duplicate [Simulation] name NoFertiliser
[NoFertiliser].Field.Manager folder.Fertilise on fixed date.Enabled=false
```

Use it to create a treatment that differs from a baseline in one setting. Give the copy a name, so that later commands can address it and results stay distinguishable.

**GUI equivalent:** *Duplicate*.

**Source:** `APSIM.Core/CommandProcessor/Commands/DuplicateCommand.cs`

[Back to index](README.md)
