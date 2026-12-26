# List enabled simulations: `--list-enabled-simulations`

Prints the names of the enabled simulations without running them. Use it to confirm how many scenarios a file will execute.

```bash
Models Factorial.apsimx --list-enabled-simulations
Models Factorial.apsimx -e | wc -l
```

Unlike [`--list-simulations`](list-simulations.md), this option ignores `--simulation-names`.

**Source:** `Models/Main.cs` (`ListSimulationNames`)

[Back to index](README.md)
