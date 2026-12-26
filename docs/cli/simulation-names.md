# Filter by name: `--simulation-names`

Runs only the simulations whose names match a regular expression.

```bash
Models Factorial.apsimx --simulation-names "^RangeExperiment" --verbose
```

- The names of factorial combinations can be matched too, for example `RangeExperimentFertiliser0`.
- Preview a pattern with [`--list-simulations`](list-simulations.md), which honours this filter.
- [`--list-enabled-simulations`](list-enabled-simulations.md) ignores the filter.

**GUI equivalent:** select a node and run it, or use a playlist.

**Source:** `Models/Options.cs`, `Models/Main.cs`

[Back to index](README.md)
