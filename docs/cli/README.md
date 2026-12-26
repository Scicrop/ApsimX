# Command-line features

One page per feature. The main executable is `Models`; `apsim` adds documentation and import. Examples assume that both are on the `PATH`. After a Release build they are in `bin/Release/net10.0`.

Behaviour was checked against the source code (file format version 224), and most options were run on Ubuntu 26.04. Pages say so where something was not tested. For features without a command-line option, see [GUI-only features](../gui-only/README.md).

## `Models` options

- [Run simulations](run-simulations.md)
- [Search subdirectories: `--recursive`](recursive.md)
- [Filter by name: `--simulation-names`](simulation-names.md)
- [Run a playlist: `--playlist`](playlist.md)
- [Run part of a file: `--scope`](scope.md)
- [Control parallelism: `--cpu-count` and `--single-threaded`](cpu-count.md)
- [Progress messages: `--verbose`](verbose.md)
- [Export reports to CSV: `--csv`](csv.md)
- [In-memory results: `--in-memory-db`](in-memory-db.md)
- [Run embedded tests: `--run-tests`](run-tests.md)
- [Edit and run from a command file: `--apply`](apply.md)
- [Repeat commands per CSV row: `--batch`](batch.md)
- [Upgrade the file format: `--upgrade`](upgrade.md)
- [Show the file format version: `--file-version-number`](file-version-number.md)
- [List simulations: `--list-simulations`](list-simulations.md)
- [List enabled simulations: `--list-enabled-simulations`](list-enabled-simulations.md)
- [List external files: `--list-referenced-filenames`](list-referenced-filenames.md)
- [Merge result databases: `--merge-db-files`](merge-db-files.md)
- [Set summary verbosity: `--log`](log.md)
- [Help and program version: `--help` and `--version`](help-and-version.md)

## Commands for `--apply` files

- [Command: `load`](command-load.md)
- [Command: `save`](command-save.md)
- [Command: `run`](command-run.md)
- [Command: set a property](command-set-property.md)
- [Command: `add`](command-add.md)
- [Command: `delete`](command-delete.md)
- [Command: `duplicate`](command-duplicate.md)
- [Command: `replace`](command-replace.md)
- [Command: `move`](command-move.md)

## The `apsim` executable

- [`apsim run`](apsim-run.md)
- [Generate documentation: `apsim document`](apsim-document.md)
- [Import APSIM Classic files: `apsim import`](apsim-import.md)
