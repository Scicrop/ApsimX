# Run simulations

Runs every enabled simulation in one or more `.apsimx` files.

```bash
Models Wheat.apsimx
Models Wheat.apsimx Maize.apsimx
Models "Examples/*.apsimx"
```

- Results are written to a SQLite file next to the input, with the same base name (`Wheat.db`).
- File names may contain wildcards. Quote them to let APSIM, rather than the shell, expand them.
- The exit code is `0` on success and `1` when a simulation fails or no file is found.
- A successful exit does not mean a clean run. Warnings, such as missing weather days, are stored in the `_Messages` table of the `.db` file (`MessageType` 0 = error, 1 = warning).

**GUI equivalent:** *Run* (F5).

**Source:** `Models/Main.cs`, `Models/Core/Run/Runner.cs`

[Back to index](README.md)
