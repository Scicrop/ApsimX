# Export the summary to a text file

Writes the summaries of all simulations to one `.sum` file next to the `.apsimx` file.

**Where:** right-click the `DataStore`, then *Export summary to text files*.

Despite the menu name, the code requests HTML-formatted output.

**Without the GUI:** query `_Messages` and `_InitialConditions` as shown in [View the run summary](view-summary.md). [`--csv`](../cli/csv.md) exports reports, not this document.

**Source:** `ApsimNG/Menus/ContextMenu.cs` (`ExportSummaryToTextFiles`), `Models/Summary.cs`

[Back to index](README.md)
