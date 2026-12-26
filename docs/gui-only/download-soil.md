# Download soil

Searches for soils near a location and adds the chosen ones to the simulation.

**Where:** right-click a `Folder` or `Zone` node, then *Download soil...*

Sources found in the code include APSOIL and ISRIC-based global soils served by CSIRO. The search uses latitude, longitude and a radius, and place names can be looked up. A `Nutrient` model is added when the soil has none.

**Without the GUI:** keep validated soils in a library file and copy one with `add [MySoil] from soils.apsimx to [Field]`. See [`add`](../cli/command-add.md).

Global estimates do not replace a measured profile when the decision depends on soil water.

**Source:** `ApsimNG/Presenters/SoilDownloadPresenter.cs`

[Back to index](README.md)
