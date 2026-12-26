# Generate documentation: `apsim document`

Creates an HTML description of a file or of one of its models.

```bash
apsim document Sugarcane.apsimx
apsim document Sugarcane.apsimx --path "[Field].Sugarcane"
apsim document Sugarcane.apsimx --params
```

- The output has the name of the input with the extension `.html`. **Each call overwrites the previous one**, whichever options are used.
- `--path` (`-p`) documents a single model.
- `--params` documents parameters, inputs and outputs.
- `--recursive` searches subdirectories.

**GUI equivalent:** *Create documentation*.

**Source:** `APSIM.Cli/Program.cs` (`Document`)

[Back to index](README.md)
