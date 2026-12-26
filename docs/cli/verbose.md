# Progress messages: `--verbose`

Prints a line with the elapsed time as each simulation finishes, then the total time.

```bash
Models Sugarcane.apsimx --verbose
```

```text
Simulation (/path/Sugarcane.apsimx) has finished. Elapsed time was 1.5 seconds.
Elapsed time was 1.7 seconds
```

With [`--upgrade`](upgrade.md) it also confirms each processed file. It does not print the warnings raised inside a simulation. Those are stored in the `_Messages` table; see [`--log`](log.md).

**Source:** `Models/Main.cs`

[Back to index](README.md)
