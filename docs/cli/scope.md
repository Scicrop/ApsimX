# Run part of a file: `--scope`

Runs only the model at the given path and what lies beneath it.

```bash
Models trials.apsimx --scope "[Irrigated]"
```

The short form is `-s`. The command fails if the path cannot be resolved. If `--playlist` is also given, the playlist takes precedence and the scope is ignored.

**GUI equivalent:** select a simulation, experiment or folder and run it.

**Source:** `Models/Main.cs`

[Back to index](README.md)
