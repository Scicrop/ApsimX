# Script the interface

Runs a C# script against the user interface at start-up, for example for interface tests.

```bash
ApsimNG script.cs
```

The script must have an `Execute` method, which receives the main presenter. Although started from a terminal, this drives the graphical application and needs a display.

**Without the GUI:** use a [command file](../cli/apply.md) to automate simulations.

**Source:** `ApsimNG/UserInterface.cs`, `ApsimNG/Presenters/MainPresenter.cs` (`ProcessStartupScript`)

[Back to index](README.md)
