# Command: `save`

Writes the current state to a file.

```text
save scenario.apsimx
```

- A relative path is resolved from the folder of the command file.
- An existing file is overwritten without confirmation.
- Later `run` output still goes to the `.db` of the originally loaded file, and [`--csv`](csv.md) then produces nothing. To get `scenario.db`, end the command file with `save` and run `Models scenario.apsimx` separately.

**GUI equivalent:** *Save* and *Save As*.

**Source:** `APSIM.Core/CommandProcessor/Commands/SaveCommand.cs`

[Back to index](README.md)
