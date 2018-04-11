This setting lets you prevent users from easily uploading files to other organizations by specifying a list of allowed tenant IDs.
[More Info...](https://getadmx.com/?Category=OneDrive&Policy=Microsoft.Policies.OneDriveNGSC::AllowTenantList)

**Supported on:** At least Windows 7.

**Expected Value `[string[]]`:**

| Setting | Description |
|--|--|
| **`@('My Tenant', ...)`** | This will set `Ensure = 'Present'`, and OneDrive will allow all of the tenant IDs in this list. |
| **`@()`** | This will set `Ensure = 'Absent'`, and OneDrive will allow any tenant ID. |
| **Not Set** | This will not be managed. This will not undo previously set settings; you may want to *ensure absent* for that. |

# Examples

- [`AllowTenantList` with 1 tenant.](https://github.com/UNT-CAS/OneDriveDsc/blob/master/Examples/AllowTenantList1_Length_01.ps1)
- [`AllowTenantList` with 5 tenants.](https://github.com/UNT-CAS/OneDriveDsc/blob/master/Examples/AllowTenantList1_Length_05.ps1)
- [`AllowTenantList` with 10 tenants.](https://github.com/UNT-CAS/OneDriveDsc/blob/master/Examples/AllowTenantList1_Length_10.ps1)
- [`AllowTenantList` with 0 tenants; force allowing of any tenant.](https://github.com/UNT-CAS/OneDriveDsc/blob/master/Examples/AllowTenantList1_Length_z0.ps1)