# `apsim run`

Runs files with the second executable, `apsim` (project `APSIM.Cli`).

```bash
apsim run Sugarcane.apsimx
```

**Prefer [`Models`](run-simulations.md).** `apsim run` accepts options such as `--csv`, `--list-simulations`, `--upgrade` and `--simulation-names`, but its code only uses the file names and `--recursive`. In tests, `--csv` produced no CSV and `--list-simulations` ran the file instead of listing it, both with exit code `0`.

**Source:** `APSIM.Cli/Program.cs` (`Run`)

[Back to index](README.md)
