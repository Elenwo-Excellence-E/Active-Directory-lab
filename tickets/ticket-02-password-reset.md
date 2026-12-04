# Ticket 02: Forgotten password

| Field | Details |
|---|---|
| Ticket ID | LAB-002 |
| Date | 2026-12-01 |
| Requester | Hannah Cole (Sales) |
| Category | Account access |
| Priority | Medium |
| Status | Resolved |
| Time spent | [15] minutes |

## Summary

The user has forgotten her password and cannot sign in to CLIENT01.

## Steps taken

1. Verified the user's identity before resetting anything (in a real help desk i would use an agreed method such as a callback to a known number or manager approval).
2. In Active Directory Users and Computers, right-clicked Hannah Cole in the Sales OU and chose **Reset Password**.
3. Entered a temporary password, ticked **User must change password at next logon**, and ticked **Unlock the user's account**.
4. Confirmed the "password has been changed" message.
5. Shared the temporary password securely with the user, never in the ticket text.
6. On CLIENT01, signed in with the temporary password. Windows displayed "The user's password must be changed before signing in" and prompted for a new password.
7. A first new password was **rejected** by the domain policy ("does not meet the length, complexity, or history requirements"), which confirms the Default Domain Policy is being enforced.
8. A compliant new password (10 or more characters, mixed case, number, symbol) was accepted: "Your password has been changed."

![Reset Password dialog](../screenshots/ticket-02-reset-dialog.png)
![Forced password change at sign-in](../screenshots/ticket-02-forced-change.png)
![Weak password rejected by policy](../screenshots/ticket-02-policy-rejection.png)
![Password changed successfully](../screenshots/ticket-02-success.png)

## Resolution

Password reset with a forced change at next logon. The user now holds a password only she knows, and it meets the domain policy.

## Prevention

- Always verify identity before a reset.
- Use a temporary password plus a forced change, so the technician never knows the final password.
- Point the user to the knowledge base article on password requirements.
