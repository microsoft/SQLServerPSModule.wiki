Version 22.3.0 of the module was released on July 4th, 2024 ("Independence Day Release" :-))

**New Features:**
- AE cmdlets:
  - Added In-Place (Enclave-Enabled) Online Encryption.
  - Added support for encryption of temporal tables.
  - Added support for all credential types to Add-SqlAzureAuthenticationContext via the new parameter `-DefaultAzureCredential`. See issue [#81](https://github.com/microsoft/SQLServerPSModule/issues/81).
  - Added new parameter `-AllowVerboseLogging` to Set-SqlColumnEncryption cmdlet to allow capturing verbose logs. See issue [#85](https://github.com/microsoft/SQLServerPSModule/issues/85).
- All projects recompiled for net6.0 (from netcoreapp3.1) and PS7.2 SDK. This is step in the direction of net8.0 as per issue [#17](https://github.com/microsoft/SQLServerPSModule/issues/17), however that won't happen until Azure Automation moves to PS7.4+.
- Aligned the dependencies on Azure SDK to what the Az.Account/Az.Resources/etc modules are currently shipping: this should mitigate most issues that have been reported over the time (it's not a definitive fix, but hopefully a reasonable compromise for the time being)

**Cmdlets removal:**
- As mentioned in issue [#84](https://github.com/microsoft/SQLServerPSModule/issues/84) the `Sql Vulnerability Assessment Cmdlets` were removed. This is aligned to what happened in [SSMS 19.1](https://learn.microsoft.com/sql/relational-databases/security/sql-vulnerability-assessment?view=sql-server-ver16#removal-of-the-sql-vulnerability-assessment-in-sql-server-management-studio-191)

**Bug fixes:**
- Set-SqlColumnEncryption cmdlet is not propagating the access token to Always Encrypted. See issue [#80](https://github.com/microsoft/SQLServerPSModule/issues/80).
- Relaxed mininum required version to use the module from PS 7.2.1 to PS7.2.0, to unblock running PS7 on Azure Automation. See issue [#72](https://github.com/microsoft/SQLServerPSModule/issues/72).
- Add-SqlLogin now works when targeting SQL Azure DB. See issue [#79](https://github.com/microsoft/SQLServerPSModule/issues/79).
- Add-SqlLogin now works when targeting SQL Azure DB. See issue [#79](https://github.com/microsoft/SQLServerPSModule/issues/79).
- Fixed issues in Read-SqlTableData/Read-SqlViewData/Write-SqlTableData/Get-SqlDatatabase where using the `-AccessToken` parameter was not working in some scenarios. See issue [#66](https://github.com/microsoft/SQLServerPSModule/issues/66).
- Fixed issue where Write-SqlTableData was not writing properly the progress bar. See issue [#75](https://github.com/microsoft/SQLServerPSModule/issues/75).
- Fixed issue where Invoke-Sqlcmd is not returning any data when the first result set (of multiple result sets) contains no rows. See [#82](https://github.com/microsoft/SQLServerPSModule/issues/82).
- Fixed issue where Get-SqlErrorLog may fail and throw an `Unable to cast object of type 'System.DBNull' to type 'System.DateTime`. See [#87](https://github.com/microsoft/SQLServerPSModule/issues/87).



