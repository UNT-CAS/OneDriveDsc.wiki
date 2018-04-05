```powershell
Node 'localhost' {
  $OneDrive = @{
    AllowTenantList = @('UNT CAS')
    DehydrateSyncedTeamSites = 'Present'
    FilesOnDemandEnabled = 'Present'
    PreventNetworkTrafficPreUserSignIn = 'Present'
    SilentAccountConfig = 'Present'
  }
  OneDrive @OneDrive
}