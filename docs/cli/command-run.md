# Command: `run`

Runs the simulations as they stand at that point of the [command file](apply.md).

```text
load Sugarcane.apsimx
[SUGAR management].Script.NoRatoons=2
run
```

Without this command, a command file only edits. The options `--verbose`, `--csv`, `--cpu-count`, `--simulation-names`, `--playlist` and `--in-memory-db` are passed on to it. `--scope` is not.

**GUI equivalent:** *Run* (F5).

**Source:** `APSIM.Core/CommandProcessor/Commands/RunCommand.cs`, `Models/Main.cs`

[Back to index](README.md)
