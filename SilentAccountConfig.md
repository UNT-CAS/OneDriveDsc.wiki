This setting allows you to configure OneDrive silently using the primary Windows account.
[More Info...](https://getadmx.com/?Category=OneDrive&Policy=Microsoft.Policies.OneDriveNGSC::SilentAccountConfig)

**Supported on:** At least Windows 7.

**Expected Value `[string]`:**

| Setting | Description |
|--|--|
| **`Present`** | This will set `Ensure = 'Present'`, and OneDrive will force this setting to be applied. |
| **`Absent`** | This will set `Ensure = 'Absent'`, and OneDrive will not have this setting applied. |
| **Not Set** | This will not be managed. This will not undo previously set settings; you may want to *ensure absent* for that. |

# Examples

- [`SilentAccountConfig` present; aka enforce enabled.](https://github.com/UNT-CAS/OneDriveDsc/blob/master/Examples/SilentAccountConfig_1Present.ps1)
- [`SilentAccountConfig` absent; aka enforce disabled.](https://github.com/UNT-CAS/OneDriveDsc/blob/master/Examples/SilentAccountConfig_2Absent.ps1)