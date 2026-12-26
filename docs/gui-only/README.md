# GUI-only features

One page per feature of the graphical interface (`ApsimNG`) that has no dedicated command-line option. Each page suggests an alternative where one exists.

These pages were written from the source code (file format version 224). The interface itself was not operated, so labels and positions may differ slightly on screen. For everything else, see [command-line features](../cli/README.md).

## Weather and soil data

- [Download weather](download-weather.md)
- [Download soil](download-soil.md)
- [View weather data](view-weather-data.md)

## Results and graphs

- [Manage checkpoints](manage-checkpoints.md)
- [Browse results](browse-results.md)
- [View the run summary](view-summary.md)
- [Export the summary to a text file](export-summary.md)
- [Export to Excel](export-to-excel.md)
- [Empty the data store](empty-data-store.md)
- [Rerun post-simulation tools](refresh-data-store.md)
- [Interactive graphs](interactive-graphs.md)
- [Reset graph axes](reset-graph-axes.md)
- [Clear the graph panel cache](clear-graph-panel-cache.md)
- [View a map](view-map.md)

## Building and checking models

- [Split into separate `.apsimx` files](generate-apsimx-files.md)
- [Check a soil](check-soil.md)
- [Reconfigure a soil for urine patches](reconfigure-soil-for-urine-patches.md)
- [Script editor assistance](script-editor.md)
- [Copy paths and code snippets](copy-path-and-snippets.md)
- [Find all references](find-all-references.md)
- [Show the model structure](show-model-structure.md)
- [Convert between memo and documentation](convert-memo-and-documentation.md)
- [Undo and redo](undo-redo.md)

## Development and testing

- [Accept test statistics](accept-tests.md)
- [Verify server compatibility](verify-server-compatibility.md)
- [Upgrade resource files](upgrade-resource-files.md)
- [Script the interface](ui-scripting.md)

## Application

- [Examples and toolboxes](examples-and-toolboxes.md)
- [Split screen](split-screen.md)
- [Application settings](application-settings.md)
- [Upgrade APSIM](upgrade-application.md)

## GUI actions with a command-line equivalent

| GUI action | Command line |
|---|---|
| Run | [`Models file.apsimx`](../cli/run-simulations.md) |
| Add model, copy and paste | [`add`](../cli/command-add.md) |
| Delete, Duplicate | [`delete`](../cli/command-delete.md), [`duplicate`](../cli/command-duplicate.md) |
| Move up, Move down | [`move`](../cli/command-move.md), with a known limitation |
| Rename, Enabled, edit parameters | [set a property](../cli/command-set-property.md) |
| Add to Playlist | [set the playlist text](../cli/playlist.md) |
| Export output to text files | [`--csv`](../cli/csv.md) |
| Create documentation | [`apsim document`](../cli/apsim-document.md) |
| Import old .apsim file | [`apsim import`](../cli/apsim-import.md) |

Pure navigation aids, such as expanding the tree, clearing the status panel and the recent-files list, are not documented.
