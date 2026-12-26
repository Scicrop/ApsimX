# Upgrade APSIM

Shows available APSIM versions and starts an upgrade.

**Where:** *Upgrade* on the start page. Custom builds, including local builds, are told that they cannot be upgraded.

**Without the GUI:** install a new release, update the Docker image, or update the source and rebuild. Do not confuse this with [`--upgrade`](../cli/upgrade.md), which converts simulation files.

**Source:** `ApsimNG/Presenters/MainPresenter.cs` (`OnUpgrade`), `ApsimNG/Views/UpgradeView.cs`

[Back to index](README.md)
