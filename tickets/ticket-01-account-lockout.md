# Ticket 01: Account locked out

| Field | Details |
|---|---|
| Ticket ID | LAB-001 |
| Date | 2026-12-01 |
| Requester | Hannah Cole (Sales) |
| Category | Account access |
| Priority | Medium (user cannot work) |
| Status | Resolved |
| Time spent | [15] minutes |

## Summary

The user cannot sign in to CLIENT01 and sees: "The referenced account is currently locked out and may not be logged on to."

![Lockout message on CLIENT01](../screenshots/ticket-01-lockout-message.png)

## Steps taken

1. Confirmed the user's identity and that the account is `hcole` in the Sales OU.
2. Opened Active Directory Users and Computers on DC01, found Hannah Cole in the Sales OU, and opened her properties.
3. On the **Account** tab, confirmed the lockout state: "This account is currently locked out on this Active Directory Domain Controller."
4. Checked the cause. The domain lockout policy locks an account after 5 invalid sign-in attempts for 15 minutes, so repeated wrong passwords were the cause.
5. Ticked **Unlock account** and clicked OK.
6. Asked the user to sign in again.

![Account tab showing the lockout](../screenshots/ticket-01-adu-lockout.png)

## Resolution

Unlocked the account in Active Directory. The user signed in successfully.

## Prevention

- Advise the user about the lockout policy (5 attempts, 15-minute window).
- If lockouts repeat, check for saved old passwords on phones or mapped drives that keep retrying with the wrong credentials.
