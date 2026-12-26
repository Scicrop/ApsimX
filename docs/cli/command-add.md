# Command: `add`

Adds a model to the tree.

```text
add new Memo to [Simulations] name Notes
add new Memo to all Zone name Notes
add [Report] from Wheat.apsimx to [Field] name WheatReport
```

| Form | Source of the added model |
|---|---|
| `add new Type` | A new, empty model of that type |
| `add [Model] from file` | A copy from another file |
| `add [Model]` | A copy of a model already in the file |

- `new` is required to create a model. Without it, APSIM looks for an existing model and fails if there is none.
- `all` adds the model to every node of the given type.
- `name` is optional.

## Known pitfall

`add [Report] to [Field] name ReportCopy` also **renamed the original** in a test, leaving two nodes called `ReportCopy`. To copy a model within the same file under a new name, use [`duplicate`](command-duplicate.md).

**GUI equivalent:** *Add model...*, or copy and paste.

**Source:** `APSIM.Core/CommandProcessor/Commands/AddCommand.cs`

[Back to index](README.md)
