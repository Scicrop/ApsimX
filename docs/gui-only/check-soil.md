# Check a soil

Validates the parameters of a soil without running a simulation.

**Where:** right-click a `Soil` node, then *Check soil*.

The soil is standardised first. Invalid parameters are reported as an error; otherwise a confirmation appears.

**Without the GUI:** no switch exists. Run a short simulation and look for errors and soil warnings in `_Messages`. This is not a guaranteed equivalent of the check.

**Source:** `ApsimNG/Menus/ContextMenu.cs` (`CheckSoil`), `Models/Soils/Soil.cs`

[Back to index](README.md)
