# Split into separate `.apsimx` files

Writes each simulation, including each factorial combination, to its own file, for example to distribute work across machines.

**Where:** right-click a `Simulations`, `Folder`, `Simulation` or `Experiment` node, then *Generate .apsimx files*, and choose a folder.

Files are named `generated-0.apsimx`, `generated-1.apsimx` and so on. External files are copied to the same folder and their paths are removed, so that the folder is self-contained.

**Without the GUI:** no switch exists. Alternatives are [`--simulation-names`](../cli/simulation-names.md) to divide the work, or [`--batch`](../cli/batch.md) to save one file per row. The function `GenerateApsimXFiles.Generate` can also be called from .NET code.

**Source:** `ApsimNG/Presenters/ExplorerPresenter.cs`, `Models/Core/Run/GenerateApsimXFiles.cs`

[Back to index](README.md)
