Enable this setting to prevent the OneDrive sync client (OneDrive.exe) from generating network traffic (checking for updates, etc.) until the user signs in to OneDrive or starts syncing files to the local computer.
[More Info...](https://getadmx.com/?Category=OneDrive&Policy=Microsoft.Policies.OneDriveNGSC::PreventNetworkTrafficPreUserSignIn)

**Supported on:** At least Windows 7.

**Expected Value `[string]`:**

| Setting | Description |
|--|--|
| **`Present`** | This will set `Ensure = 'Present'`, and OneDrive will force this setting to be applied. |
| **`Absent`** | This will set `Ensure = 'Absent'`, and OneDrive will not have this setting applied. |
| **Not Set** | This will not be managed. This will not undo previously set settings; you may want to *ensure absent* for that. |

# Examples

- [`PreventNetworkTrafficPreUserSignIn` present; aka enforce enabled.](https://github.com/UNT-CAS/OneDriveDsc/blob/master/Examples/PreventNetworkTrafficPreUserSignIn_1Present.ps1)
- [`PreventNetworkTrafficPreUserSignIn` absent; aka enforce disabled.](https://github.com/UNT-CAS/OneDriveDsc/blob/master/Examples/PreventNetworkTrafficPreUserSignIn_2Absent.ps1)