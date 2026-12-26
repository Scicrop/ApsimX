# In-memory results: `--in-memory-db`

Keeps results in memory instead of writing a `.db` file.

```bash
Models Sugarcane.apsimx --in-memory-db --verbose
```

Results are lost when the process ends, so this suits checks that a file runs, not data collection. Do not combine it with [`--csv`](csv.md): nothing is exported, or stale results are exported if an old `.db` is present.

**Source:** `Models/Main.cs`

[Back to index](README.md)
