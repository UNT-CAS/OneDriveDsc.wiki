Welcome to the OneDriveDsc wiki!
OneDriveDsc contains various DSC settings for the OneDrive sync client, especially for configuring settings specific to enterprise functionality in the client.

Can apply ~both~ computer ~and user~ policies with this resource.

# Parameters

## Computer Policies

- [AllowTenantList](AllowTenantList)
- [BlockTenantList](BlockTenantList)
- [FilesOnDemandEnabled](FilesOnDemandEnabled)
- [DehydrateSyncedTeamSites](DehydrateSyncedTeamSites)
- [PreventNetworkTrafficPreUserSignIn](PreventNetworkTrafficPreUserSignIn)
- [RemoteAccess32](RemoteAccess32)
- [RemoteAccess64](RemoteAccess64)
- [AutomaticUploadBandwidthPercentage](AutomaticUploadBandwidthPercentage)
- [SilentAccountConfig](SilentAccountConfig)
- [DiskSpaceCheckThresholdMB](DiskSpaceCheckThresholdMB)

## User Policies

[User Templates](https://getadmx.com/?Category=OneDrive) haven't been applied yet. It's [on the todo list](https://github.com/UNT-CAS/OneDriveDsc/issues/11).

# Examples

- [Via Datum YAML](Via-Datum-YAML)
- [Via Powershell](Via-Powershell)
- [Via Powershell Splatting](Via-Powershell-Splatting)
- [Set AllowTenantList to Absent](Set-AllowTenantList-to-Absent)

# Notes

- [What is a DSC Composite Resource?](https://docs.microsoft.com/en-us/powershell/dsc/authoringresourcecomposite)
- [What Group Policies are available for OneDrive?](https://getadmx.com/?Category=OneDrive)
- [DSC Resource Naming Guidelines](https://blogs.msdn.microsoft.com/powershell/2017/12/08/dsc-resource-naming-and-support-guidelines/)
  - [DSC Resource Best Practices](https://github.com/PowerShell/DscResources/blob/master/BestPractices.md)
  - [DSC Resource Style Guidelines](https://github.com/PowerShell/DscResources/blob/master/StyleGuidelines.md)