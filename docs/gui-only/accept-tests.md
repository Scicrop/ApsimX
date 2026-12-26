# Accept test statistics

Replaces the accepted reference statistics of a model with those of the current run.

**Where:** right-click a `Tests` node, then *Accept tests*. A confirmation is requested.

This changes the baseline for later validation, so review the differences first.

**Without the GUI:** [`--run-tests`](../cli/run-tests.md) only checks the tests; it cannot accept new values.

**Source:** `ApsimNG/Menus/ContextMenu.cs` (`AcceptTests`), `Models/Tests.cs`

[Back to index](README.md)
