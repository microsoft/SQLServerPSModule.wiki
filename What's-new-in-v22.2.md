New Features:
- Bumped Microsoft.Data.SqlClient and other DLLs to pickup updates and (security) fixes.

Bug fixes:
- Fixed in issue where `Set-SqlColumnEncryption` was silently ignoring the `-UseOnlineApproach` parameter, hence PS was going ahead with offline approach silently.
- Fixed intermittent execution timeouts while using the Always Encrypted cmdlets.
