This policy applies if OneDrive Files On-Demand is enabled.
This policy enables you to migrate previously downloaded teamsite content to be Online-only.
[More Info...](https://getadmx.com/?Category=OneDrive&Policy=Microsoft.Policies.OneDriveNGSC::DehydrateSyncedTeamSites)

**Supported on:** At least Windows Server, Windows 10 Version 1709.

**Expected Value `[string]`:**

| Setting | Description |
|--|--|
| **`Present`** | This will set `Ensure = 'Present'`, and OneDrive will force this setting to be applied. |
| **`Absent`** | This will set `Ensure = 'Absent'`, and OneDrive will not have this setting applied. |
| **Not Set** | This will not be managed. This will not undo previously set settings; you may want to *ensure absent* for that. |

# Examples

- [`DehydrateSyncedTeamSites` present; aka enforce enabled.](https://github.com/UNT-CAS/OneDriveDsc/blob/master/Examples/DehydrateSyncedTeamSites_1Present.ps1)
- [`DehydrateSyncedTeamSites` absent; aka enforce disabled.](https://github.com/UNT-CAS/OneDriveDsc/blob/master/Examples/DehydrateSyncedTeamSites_2Absent.ps1)