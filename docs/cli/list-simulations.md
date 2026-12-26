# List simulations: `--list-simulations`

Prints the names of all simulations, including disabled ones and factorial combinations, without running them.

```bash
Models Factorial.apsimx --list-simulations
Models Factorial.apsimx --list-simulations --simulation-names "Irrigation"
```

The second form lists only the names that match the regular expression.

**Source:** `Models/Main.cs` (`ListSimulationNames`)

[Back to index](README.md)
