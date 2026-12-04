# Ticket 03: S: drive not mapping

| Field | Details |
|---|---|
| Ticket ID | LAB-003 |
| Date | 2026-12-01 |
| Requester | Amara Okafor (Sales) |
| Category | Group Policy / file share |
| Priority | Medium |
| Status | Resolved |
| Time spent | [FILL IN] minutes |

## Summary

After logging in, the S: drive (the Sales shared folder) does not appear in File Explorer.

## Steps taken

1. Confirmed the network path to the server works: `ping DC01` succeeded.
2. Confirmed the Sales policies were reaching the user: the Control Panel restriction (from the same OU) was working. This ruled out the OU link, security filtering, and network connectivity, and pointed at the drive map setting itself.
3. Reviewed the Drive Maps preference in `Sales - Map S Drive` (User Configuration, Preferences, Windows Settings, Drive Maps).
4. Found the root cause: the **Location** field read `\\doc01/salesshare`, with a misspelled server name and a forward slash.
5. Corrected it to `\\DC01\SalesShare`.
6. On CLIENT01, ran `gpupdate /force`, signed out, and signed back in (drive maps apply at logon).
7. The S: drive appeared with the shared files.

![Drive map location corrected to \\DC01\SalesShare](../screenshots/ticket-03-drive-map-fixed.png)
![Drive Maps entry after the fix](../screenshots/ticket-03-drive-map-list.png)
![S: drive visible after the fix](../screenshots/ticket-03-s-drive.png)

## Root cause

A typo in the UNC path of the Group Policy drive map.

## Resolution

Corrected the path to `\\DC01\SalesShare`, refreshed policy, and had the user sign out and in. Verified the drive mapped and that Sales users can open files.

## Prevention

- Copy UNC paths from the share's properties instead of typing them.
- Test `\\server\share` in File Explorer before building a drive map.
- Use `gpresult /r /scope user` to confirm which GPOs applied before checking individual settings.
