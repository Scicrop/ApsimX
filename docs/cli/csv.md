# Export reports to CSV: `--csv`

Writes each report table to a CSV file after the run.

```bash
Models Sugarcane.apsimx --csv
```

This creates `Sugarcane.Report.csv`, following the pattern `<file>.<table>.csv`.

## Known pitfalls

The exporter looks for a `.db` file named after the `.apsimx` file currently in use. This has two consequences, neither of which changes the exit code:

- **After `save` under a new name:** in a [command file](apply.md), results stay in the original `.db`, so no CSV is produced. Save first, then run the new file in a second `Models` call.
- **With [`--in-memory-db`](in-memory-db.md):** no CSV is produced. If an older `.db` with the same name exists, the CSV is generated from those **old results**.

**GUI equivalent:** *Export output to text files* on the `DataStore`.

**Source:** `Models/Main.cs` (`OnSimulationGroupCompleted`)

[Back to index](README.md)
