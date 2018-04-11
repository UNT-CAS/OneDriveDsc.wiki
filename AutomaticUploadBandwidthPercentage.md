This setting allows you to configure the maximum percentage of the available bandwidth on the computer that OneDrive sync will use to upload.
(OneDrive only uses this bandwidth when syncing files.)
The bandwidth available to a computer is constantly changing so a percentage allows sync to respond to both increases and decreases in bandwidth availability while syncing in the background.
The lower the percentage of bandwidth OneDrive sync is allowed to take, the slower the computer will sync files.
Microsoft recommends a value of 50% or higher.
Sync enables upload limiting by periodically allowing the sync engine to go full speed for one minute and then slowing down to the upload percentage set by this setting. This enables two key scenarios.
First, a very small file will get uploaded quickly because it can fit in the interval where sync is measuring the maximum possible speed.
Second, for any long running upload, sync will keep optimizing the upload speed per the percentage value set by this setting.
[More Info...](https://getadmx.com/?Category=OneDrive&Policy=Microsoft.Policies.OneDriveNGSC::AutomaticUploadBandwidthPercentage)

**Supported on:** At least Windows 7.

**Expected Value `[int]`:**

| Setting | Description |
|--|--|
| **`10` - `99`** | This will set `Ensure = 'Present'`, and OneDrive will force this setting to be applied. |
| **`0`** | This will set `Ensure = 'Absent'`, and computers will allow the users to determine how much upload bandwidth they can use. |
| **Not Set** | This will not be managed. This will not undo previously set settings; you may want to *ensure absent* for that. |

# Examples

- [`AutomaticUploadBandwidthPercentage` set to the minimum value of 10%; enforce enabled to 10%.](https://github.com/UNT-CAS/OneDriveDsc/blob/master/Examples/AutomaticUploadBandwidthPercentage_10.ps1)
- [`AutomaticUploadBandwidthPercentage` set to 50%; enforce enabled to 50%.](https://github.com/UNT-CAS/OneDriveDsc/blob/master/Examples/AutomaticUploadBandwidthPercentage_50.ps1)
- [`AutomaticUploadBandwidthPercentage` set to the maximum value of 99%; enforce enabled to 99%.](https://github.com/UNT-CAS/OneDriveDsc/blob/master/Examples/AutomaticUploadBandwidthPercentage_99.ps1)
- [`AutomaticUploadBandwidthPercentage` set to `0`; allow users to decide.](https://github.com/UNT-CAS/OneDriveDsc/blob/master/Examples/AutomaticUploadBandwidthPercentage_z0.ps1)