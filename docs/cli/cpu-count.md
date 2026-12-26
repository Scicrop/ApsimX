# Control parallelism: `--cpu-count` and `--single-threaded`

Simulations in a file run in parallel by default. These options limit that.

```bash
Models Factorial.apsimx --cpu-count 4
Models Factorial.apsimx --single-threaded
```

- `--cpu-count` defaults to `-1`, which leaves the choice to APSIM. `0` is rejected with exit code `1`.
- `--single-threaded` runs simulations one after another.
- When several `Models` processes run on the same machine, set `--cpu-count` so that they do not compete for all cores.

**Source:** `Models/Options.cs`, `Models/Core/Run/Runner.cs`

[Back to index](README.md)
