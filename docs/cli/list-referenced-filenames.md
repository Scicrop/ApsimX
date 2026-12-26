# List external files: `--list-referenced-filenames`

Prints the external files a simulation depends on, such as weather files.

```bash
Models Sugarcane.apsimx --list-referenced-filenames
Models Sugarcane.apsimx --list-referenced-filenames-unmodified
```

- The first form prints absolute paths.
- The second is meant to print paths as stored in the file. With the sugarcane example, whose weather path is stored relative to `%root%`, both forms printed the same absolute path.

Use the list to collect everything needed to reproduce a run on another machine.

**Source:** `Models/Main.cs` (`ListReferencedFileNames`)

[Back to index](README.md)
