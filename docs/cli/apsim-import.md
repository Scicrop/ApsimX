# Import APSIM Classic files: `apsim import`

Converts an old `.apsim` file to `.apsimx`.

```bash
apsim import old.apsim
```

The new file has the same name with the extension `.apsimx`. Conversion problems are printed, but a file may still be written, so open and check the result before using it. This was tested only with a small file from the unit tests.

**GUI equivalent:** *Import old .apsim file*.

**Source:** `APSIM.Cli/Program.cs` (`Import`)

[Back to index](README.md)
