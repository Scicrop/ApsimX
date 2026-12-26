# View the run summary

Shows the messages, warnings and initial conditions of each simulation as formatted text.

**Where:** select a `Summary` node after a run. The panel selects the simulation and filters messages.

**Without the GUI:** query the tables `_Messages` and `_InitialConditions` in the `.db` file:

```sql
SELECT * FROM _Messages WHERE MessageType <= 1;  -- errors and warnings
```

The level of detail can be set with [`--log`](../cli/log.md).

**Source:** `ApsimNG/Presenters/SummaryPresenter.cs`

[Back to index](README.md)
