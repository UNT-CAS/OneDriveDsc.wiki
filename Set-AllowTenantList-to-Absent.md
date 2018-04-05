Not providing a parameter doesn't remove previously managed settings.
It just tells DSC to stop managing the setting.

If you want to undo setting applied, you need to set those changes to `'Absent'`.
Some of the parameters don't take an `Absent` value.
These parameters require an empty object or a zero in order to remove the setting.
See the [parameter details section](../wiki#parameters) for parameter specific information.

```powershell
OneDrive -AllowTenantList @()
```