Version 22.4.5.1 of the module was released on June 17th, 2025.

**New Features:**
- [Update AE cmdlets to accept both secure token as well as plaintext token](https://github.com/microsoft/SQLServerPSModule/issues/107)
- [Add DisableFallBackToClientSide Parameter in Set-SqlColumnEncryption Cmdlet](https://github.com/microsoft/SQLServerPSModule/issues/96)
- [Use SecureString for -AccessToken](https://github.com/microsoft/SQLServerPSModule/issues/95)
- Core version now targeting dotnet8: please move to PWSH 7.4+

**Cmdlets removal:**
None

**Bug fixes:**
- [Unable to Use Invoke-Sqlcmd with Az.Accounts 5.1](https://github.com/microsoft/SQLServerPSModule/issues/104)
- [Import SQLServer followed by Connect-MgGraph fails to connect to Graph](https://github.com/microsoft/SQLServerPSModule/issues/103)
- [[Always Encrypted]: DacFx Deploy is returning error 8171 when using NOEXPAND for indexed views](https://github.com/microsoft/SQLServerPSModule/issues/101)
- [Security vulnerability of System.Text.Encodings.Web.dll v4.0.5.1 used](https://github.com/microsoft/SQLServerPSModule/issues/99)
- [Method Not Found Error for Invoke-SqlCmd Cmdlet](https://github.com/microsoft/SQLServerPSModule/issues/97)
- [Restore-SqlDatabase tries to connect to the database it is trying to restore](https://github.com/microsoft/SQLServerPSModule/issues/94)
- [Could not load file or assembly 'Azure.Security.KeyVault.Keys, Version=4.4.0.0'](https://github.com/microsoft/SQLServerPSModule/issues/91)
- [invoke-Sqlcmd : Method not found: 'Microsoft.Identity.Client.PublicClientApplicationBuilder](https://github.com/microsoft/SQLServerPSModule/issues/89)