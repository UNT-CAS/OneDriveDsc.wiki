This setting allows you to explicitly control whether OneDrive [Files On-Demand](https://support.office.com/en-us/article/learn-about-onedrive-files-on-demand-0e6860d3-d9f3-4971-b321-7092438fb38e) is enabled for your tenant.
[More Info...](https://getadmx.com/?Category=OneDrive&Policy=Microsoft.Policies.OneDriveNGSC::FilesOnDemandEnabled)

**Supported on:** At least Windows Server, Windows 10 Version 1709.

**Expected Value `[string]`:**

| Setting | Description |
|--|--|
| **`Present`** | This will set `Ensure = 'Present'`, and OneDrive will force this setting to be applied. |
| **`Absent`** | This will set `Ensure = 'Absent'`, and OneDrive will not have this setting applied. |
| **Not Set** | This will not be managed. This will not undo previously set settings; you may want to *ensure absent* for that. |

# Examples

- [`FilesOnDemandEnabled` present; aka enforce enabled.](https://github.com/UNT-CAS/OneDriveDsc/blob/master/Examples/FilesOnDemandEnabled_1Present.ps1)
- [`FilesOnDemandEnabled` absent; aka enforce disabled.](https://github.com/UNT-CAS/OneDriveDsc/blob/master/Examples/FilesOnDemandEnabled_2Absent.ps1)