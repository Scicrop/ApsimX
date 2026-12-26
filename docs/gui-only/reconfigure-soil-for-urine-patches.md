# Reconfigure a soil for urine patches

Prepares a soil to simulate nutrient patches, such as those left by grazing animals.

**Where:** right-click a `Soil` inside a simulation, then *Reconfigure soil for urine patches*.

It removes the `Nutrient` model, replaces each solute with a `SolutePatch` that keeps its values, and adds a `NutrientPatchManager`.

**Without the GUI:** there is no single command. Prepare one soil in the GUI and reuse it with [`add ... from`](../cli/command-add.md) or [`replace`](../cli/command-replace.md).

**Source:** `ApsimNG/Menus/ContextMenu.cs` (`SetupSoilForPatching`)

[Back to index](README.md)
