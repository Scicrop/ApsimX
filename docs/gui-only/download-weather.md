# Download weather

Downloads a weather file for a location and period, and links it to the simulation.

**Where:** right-click a `Weather` or `Simulation` node, then *Download weather...*

- **Australia:** SILO Data Drill or SILO Patched Point, from Queensland's Long Paddock service. An email address is required.
- **World:** NASA POWER, alone or with rainfall from another source. The dialog refuses dates before 1981 and end dates within the last 45 days for NASA/CHIRPS data.
- The location can be given as coordinates or found from a place name through Google's geocoding service.

**Without the GUI:** obtain the data yourself, write a `.met` or supported CSV file, and set `[Weather].FileName=...` in a [command file](../cli/command-set-property.md). Check units, gaps and the provider's terms.

**Source:** `ApsimNG/Utility/WeatherDownloadDialog.cs`, `ApsimNG/Utility/WeatherThirdPartyUtility.cs`

[Back to index](README.md)
