# Search subdirectories: `--recursive`

Applies the file specification to all subdirectories as well.

```bash
Models "Tests/Validation/*.apsimx" --recursive
```

Quote the pattern so that the shell does not expand it first. The switch also works with the listing, upgrade and `--log` options, which use the same file search.

**Source:** `APSIM.Shared/Utilities/DirectoryUtilities.cs` (`FindFiles`)

[Back to index](README.md)
