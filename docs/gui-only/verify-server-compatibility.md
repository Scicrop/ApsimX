# Verify server compatibility

Checks whether the selected simulations are suitable for `APSIM.Server`, which keeps a file in memory and runs it repeatedly. The code describes this as a state validation.

**Where:** right-click a node, then *Verify Server Compatibility*.

**Without the GUI:** neither `Models` nor `apsim` offers this check. As a manual test, run a file twice through the server and compare the results.

**Source:** `ApsimNG/Menus/ContextMenu.cs`, `APSIM.Server/V1/Sensibility/SimulationChecker.cs`

[Back to index](README.md)
