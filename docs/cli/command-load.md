# Command: `load`

Opens a file inside a [command file](apply.md).

```text
load Sugarcane.apsimx
```

Later commands act on the loaded file. Relative paths are resolved from the folder of the command file. `load` is not needed when the `.apsimx` file is given on the command line.

**Source:** `APSIM.Core/CommandProcessor/Commands/LoadCommand.cs`

[Back to index](README.md)
