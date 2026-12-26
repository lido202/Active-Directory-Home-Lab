# HD-001: Employee account lockout

> Simulated IT support case based on my personal Active Directory home lab. No commercial or production ticketing system was used.

| Field | Details |
|---|---|
| Category | Identity and access management |
| Priority | Medium (simulated) |
| Affected account | Fictional HR employee, sjohnson |
| Environment | Windows 11 / DC01 / homelab.com |
| Status | Lockout reproduced and diagnosed; final unlock/sign-in evidence pending |

## Issue

The test user was unable to sign in after repeated invalid password attempts. Windows displayed a message indicating the account was locked.

## Investigation

1. Checked the configured domain lockout GPO.
2. Verified the effective values using `Get-ADDefaultDomainPasswordPolicy`: 5 invalid attempts, 15-minute lockout duration, and 15-minute observation window.
3. Queried Active Directory with `Search-ADAccount -LockedOut -UsersOnly`. The fictional test account was returned as locked.
4. Filtered the domain controller Security log for Event ID 4740 and identified the affected user and caller workstation.

## Root cause

The repeated invalid password attempts in the controlled lab test triggered the configured account lockout policy.

## Resolution procedure

On DC01, use Active Directory Users and Computers to locate the affected user, open Properties > Account, and select Unlock account if still locked. In a real help desk, verify the user's identity and follow the organization's account recovery policy before acting. Do not reset a password unless necessary.

## Verification

Confirm the regular test user can sign in using the correct password and capture a follow-up screenshot. The case remains pending this final documentation; the lockout itself is verified.

## Evidence

- [Effective domain lockout policy](../screenshots/18_Effective_Account_Lockout_Policy.png)
- [Windows 11 locked-account message](../screenshots/19_Account_Lockout_Verified.png)
- [Security Event 4740](../screenshots/20_Security_Event_4740_Investigation.png)
