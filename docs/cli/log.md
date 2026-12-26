# Set summary verbosity: `--log`

Sets the level of detail recorded by every `Summary` node in the file.

```bash
Models Sugarcane.apsimx --log warning
```

- Levels: `error`, `warning`, `information`, `diagnostic`, `all`. Any other word fails with exit code `1`.
- **The file is changed on disk and is not run.** Run it in a separate call.
- The short form is `-l`.

**GUI equivalent:** the verbosity setting of the `Summary` node.

**Source:** `Models/Main.cs`

[Back to index](README.md)
