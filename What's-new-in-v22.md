# Relevant changes in v22 (compared to v21):

- The following cmdlets were removed starting in version 22.0.20:
  - `Save-SqlMigrationReport`: The cmdlet did not seem very useful and had the disadvantage of pulling in a ton of dependencies on packaged not available on nuget.org. I doubt it will ever come back.

  - `Add-SqlFirewallRule` - cmdlet ceased to work several years ago
  - `Remove-SqlFirewallRule` - cmdlet ceased to work several years ago
  - `Set-SqlAuthenticationMode` - cmdlet ceased to work several years ago
  - `Set-SqlNetworkConfiguration` - cmdlet ceased to work several years ago
  - `Start-SqlInstance` - cmdlet ceased to work several years ago
  - `Stop-SqlInstance.md` - cmdlet ceased to work several years ago
  
- PSDrive roots permanently removed:
  - `SQLSERVER:\DAC`: it had been broken for several years.
  - `SQLSERVER:\Utility`: ancient/obsolete UCP funcionality. Not sure it was actually working. 
 
- PSDrive roots removed (may come back, if there's interest)
  - `SQLSERVER:\SSIS`: required one or more DLLs that are not available on nuget.org (and not even available at the time v22.0.20 went out). Would be interesting to see if people actually miss it.

- More cmdlets ported over to PS7:
  - `Invoke-PolicyEvaluation`
  - `Enable-SqlAlwaysOn`: see https://github.com/microsoft/SQLServerPSModule/issues/4
  - `Disable-SqlAlwaysOn`: see https://github.com/microsoft/SQLServerPSModule/issues/4
  - All the Always Encrypted cmdlets
  - All the AS cmdlets (they were available only in preview versions of v21)

- Updated cmdlets
  - New-SqlAvailabilityGroup: see https://github.com/microsoft/SQLServerPSModule/issues/6

- Cmdlets only availale in PS5 (still):
  - `Test-SqlAvailabilityGroup`
  - `Test-SqlAvailabilityReplica`
  - `Test-SqlDatabaseReplicaState`
  They would require porting `Microsoft.SqlServer.Management.HadrDmf` to net6.0, which is not done available yet.

# New in v22.0.30
  - Migration to Microsoft.Data.SqlClient 4.1.0
  - Refreshed Sql Assessment cmdlets
  - Added missing `Enable-SlqAlwaysOn` / `Disable-SlqAlwaysOn` on PS7 

# New in v22.0.??
  - Migration to Microsoft.Data.SqlClient 5.0.1
  - New AE cmdlets (TBD)
  - Removal of the dependency on Microsoft.SqlServer.BatchParser.dll (native 64bit dll); now both PS5.x and PS7.x Invoke-Sqlcmd share the same dependency on Microsoft.SqlTools.ManagedBatchParser.dll (fully managed). Please, report possible incompatibilities that may be found.