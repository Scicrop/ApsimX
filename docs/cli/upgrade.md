# Upgrade the file format: `--upgrade`

Converts `.apsimx` files to the format of the installed version, without running them.

```bash
Models Sugarcane.apsimx --upgrade --verbose
```

**The file is overwritten in place**, so keep a copy or use version control. Older files can be run without this step, because they are converted in memory when opened.

Check the version before and after with [`--file-version-number`](file-version-number.md). In a test, the sugarcane example went from version 138 to 224.

**Source:** `Models/Main.cs` (`UpgradeFile`), `APSIM.Core/ApsimFile/Converter.cs`

[Back to index](README.md)
