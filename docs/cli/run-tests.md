# Run embedded tests: `--run-tests`

Runs the tests contained in the file after its simulations finish.

```bash
Models Tests/Validation/Wheat/Wheat.apsimx --run-tests
```

Tests are nodes such as `Tests`, which compare predicted and observed statistics with the accepted values. The option was accepted in a trial run on a file without tests; running a file that contains tests was not checked here.

Accepting new reference statistics is only possible in the GUI. See [Accept tests](../gui-only/accept-tests.md).

**Source:** `Models/Core/Run/SimulationGroup.cs`, `Models/Tests.cs`

[Back to index](README.md)
