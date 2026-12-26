# Merge result databases: `--merge-db-files`

Combines the results of several runs into one database.

```bash
Models A.apsimx B.apsimx --merge-db-files
```

- Name the `.apsimx` or `.db` files. The extension is replaced with `.db`.
- The output is always `merged.db`, in the folder of the first file. **An existing `merged.db` is overwritten.**
- With a single file, `merged.db` is just a copy of it.
- Run the simulations first. This option only merges existing results.

**Source:** `Models/Main.cs`, `APSIM.Shared/Utilities/DBMerger.cs`

[Back to index](README.md)
