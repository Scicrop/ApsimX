# Manage checkpoints

Stores a named snapshot of the current results, so that later runs can be compared with it.

**Where:** right-click the `DataStore`, then *Show Checkpoints*.

- **Add** saves the results together with the `.apsimx` file and the files it references. Reusing a name asks before overwriting.
- **Delete** removes a checkpoint after confirmation.
- **Show on graphs?** overlays a checkpoint on the graphs.

The code can also revert to a checkpoint (`RevertCheckpoint`), but this panel has no button for it.

**Without the GUI:** copy the `.apsimx`, weather and `.db` files to a separate folder for each version.

**Source:** `ApsimNG/Presenters/CheckpointsPresenter.cs`, `Models/Core/Simulations.cs`

[Back to index](README.md)
