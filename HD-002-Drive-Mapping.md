# HD-002: Automatic network drive mapping failure

> Simulated IT support case based on my personal Windows Server / Active Directory lab. No production ticketing system was used.

| Field | Details |
|---|---|
| Category | Group Policy / Network drive |
| Priority | Medium (simulated) |
| Affected account | IT department Lab User |
| Symptom | Automatic I: drive mapping is missing |
| Status | Manual access verified; final automatic mapping evidence pending |

## Issue

A user reported that the IT shared network drive was missing from This PC even though the Group Policy was listed as applied.

## Investigation

- Confirmed that the user could reach the IT share using its network path.
- Used `gpresult /r /scope user` to check the applied GPO.
- Used `net use` to determine that the automatic drive mapping was missing.
- Manually mapped the I: drive; the operation succeeded.
- Checked the Application log for Group Policy Drive Maps Event ID 4098. The observed error was 0x80070043 (network name cannot be found).
- Confirmed the IT share name and tested the fully qualified server path.

## Resolution and verification plan

Review the configured GPO location and confirm the share points to the intended local folder. Refresh user Group Policy, sign out and back in, verify the I: drive with `net use I:`, and verify an authorized test file can be created in the correct folder.

Manual connection was successful. The precise cause of the automatic mapping failure and the final client-side result are not conclusively established by the selected screenshots.

## Related evidence

- [HR drive mapping GPO configuration](../screenshots/16_HR_Automatic_Drive_Mapping.png) (related example of the same drive-mapping workflow, not evidence of the IT fix).
