# Command: `move`

Moves a model next to another one.

```text
move [SUGAR management] after [Fertilise on fixed date]
move [Fertilise on fixed date] after [Report]
```

Use `before` or `after`. The target may have a different parent.

## Known pitfall

Moving a model **up** within the same parent had no effect in tests and raised no error. For example, `move [Report] before [fertiliser]` left the order unchanged. Move the other model down instead, as in the first line above.

**GUI equivalent:** *Move up*, *Move down*, and drag and drop.

**Source:** `APSIM.Core/CommandProcessor/Commands/MoveCommand.cs`

[Back to index](README.md)
