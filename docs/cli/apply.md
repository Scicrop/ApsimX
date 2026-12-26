# Edit and run from a command file: `--apply`

Executes a text file of commands that load, edit, save and run simulations. This is the main way to build scenarios without the GUI.

```bash
Models Sugarcane.apsimx --apply commands.txt
Models --apply commands.txt      # the file uses "load"
```

Example `commands.txt`:

```text
load Sugarcane.apsimx
[Report].VariableNames=[Clock].Today, [Sugarcane].ratoon_no, [Sugarcane].canefw
[Report].EventNames=[Sugarcane].Harvesting
duplicate [Simulation] name NoFertiliser
[NoFertiliser].Field.Manager folder.Fertilise on fixed date.Enabled=false
run
```

## Commands

[load](command-load.md) · [save](command-save.md) · [run](command-run.md) · [set a property](command-set-property.md) · [add](command-add.md) · [delete](command-delete.md) · [duplicate](command-duplicate.md) · [replace](command-replace.md) · [move](command-move.md)

## Behaviour

- Commands run in order. The first error stops the file and returns exit code `1`.
- The input file is not changed unless you `save` over it.
- Nothing runs unless the file contains `run`.
- Results go to the `.db` of the file that was loaded, even after `save` under another name.
- If the command file is in another folder, give its **absolute path**. A relative path such as `config/commands.txt` failed in tests with `Basepath argument is not fully qualified` when the file used `load`.
- `--run-use-config` and `--edit-use-config` are deprecated. In a test, `--edit-use-config` was silently ignored and the file ran unmodified.

**Source:** `Models/Main.cs` (`DoCommands`), `APSIM.Core/CommandProcessor`

[Back to index](README.md)
