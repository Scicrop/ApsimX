# Repeat commands per CSV row: `--batch`

Runs the [command file](apply.md) once for each row of a CSV file, replacing `$column` with the row's value.

`scenarios.csv`:

```text
id,rat
1,1
2,3
```

`commands.txt`:

```text
load Sugarcane.apsimx
[SUGAR management].Script.NoRatoons=$rat
[Simulation].Name=S$id
save out_$id.apsimx
run
```

```bash
Models --apply commands.txt --batch scenarios.csv
```

## Behaviour

- Rows run one after another. The results of both rows above were stored together in `Sugarcane.db`, so give each simulation a unique name.
- A failing row does not stop the others. The exit code is the number of errors, so test for "not zero" rather than for `1`.
- Placeholders are replaced as plain text, in column order. Avoid names that are prefixes of others, such as `id` and `id2`.
- Without `--apply`, the option is ignored and the file runs normally.
- The file extension must be `.csv` in lower case. Otherwise nothing is run.

**Source:** `Models/Main.cs`, `APSIM.Shared/Utilities/MacroReplacement.cs`

[Back to index](README.md)
