# Project 3: Active Directory and Group Policy Home Lab

A small corporate-style Windows domain built from scratch in VirtualBox: a domain controller, a domain-joined Windows 11 client, an OU structure, users and security groups, Group Policy, a permissioned file share, and three help desk tickets worked from report to resolution.

## Objective

Simulate the environment most corporate help desks support every day. I built a Windows Server 2022 Active Directory domain, joined a Windows 11 workstation to it, applied Group Policy by department, and resolved common user issues (account lockout, forgotten password, drive not mapping) the way a Tier 1 technician would. Every problem I hit while building the lab is documented in the issues log below.

## Environment and tools

| Item | Details |
|---|---|
| Host | Windows PC, 8 GB RAM |
| Virtualization | Oracle VirtualBox 7.2.22 |
| Domain controller | DC01: Windows Server 2022 Standard Evaluation (Desktop Experience) |
| Client | CLIENT01: Windows 11 Enterprise LTSC Evaluation (build 26100) |
| Domain | `lab.local` (NetBIOS name `LAB`) |
| Admin tools | Active Directory Users and Computers, Group Policy Management, DNS Manager, Event Viewer, PowerShell, Command Prompt |
| Data | Fictional users and company only. No real data. |

## Network design

| Machine | Role | Adapter | Address |
|---|---|---|---|
| DC01 | Domain controller, DNS, file server | Internal network `labnet` | 192.168.10.10 / 255.255.255.0, DNS 192.168.10.10 |
| DC01 | Updates and internet access | NAT | DHCP (10.0.2.15) |
| CLIENT01 | Domain-joined workstation | Internal network `labnet` only | 192.168.10.20 / 255.255.255.0, DNS 192.168.10.10 |

The client has only the internal adapter so that it resolves `lab.local` through the domain controller. DC01 forwards external DNS queries to 8.8.8.8.

![IP configuration on DC01](screenshots/01-dc01-ipconfig.png)

## Domain structure

**Organizational units:** `Sales`, `HR`, `IT`, `Security Groups`, `Disabled Users`, `Workstations`

**Users (fictional):**

| OU | Name | Logon name |
|---|---|---|
| Sales | Amara Okafor | aokafor |
| Sales | Daniel Reyes | dreyes |
| Sales | Priya Nair | pnair |
| Sales | Hannah Cole | hcole |
| HR | Grace Mensah | gmensah |
| HR | Tom Becker | tbecker |
| HR | Lena Kowalski | lkowalski |
| IT | Chidi Eze | ceze |
| IT | Sarah Lindqvist | slindqvist |
| IT | Marcus Boateng | mboateng |

**Security groups** (in the `Security Groups` OU):

| Group | Purpose | Members |
|---|---|---|
| Sales-Staff | Access to the Sales file share | The four Sales users |
| HR-Staff | HR department | The three HR users |
| IT-Admins | IT team, full access to the Sales share | The three IT users |

No lab users were added to Domain Admins (least privilege).

![Sales-Staff members](screenshots/02b-group-sales-staff.png)
![HR-Staff members](screenshots/02c-group-hr-staff.png)
![IT-Admins members](screenshots/02d-group-it-admins.png)

![OU structure in Active Directory Users and Computers](screenshots/02-ou-structure.png)
![OUs and users listed with PowerShell](screenshots/02e-ous-and-users-powershell.png)

## File share

`\\DC01\SalesShare` (folder `C:\Shares\SalesShare`)

| Layer | Permission |
|---|---|
| Share permissions | Sales-Staff: Full Control, IT-Admins: Full Control (Everyone removed) |
| NTFS permissions | Set on `C:\Shares` and inherited by `SalesShare`; Sales-Staff: Modify, IT-Admins: Full Control, plus SYSTEM and Administrators |

Share permissions and NTFS permissions are evaluated together, and the more restrictive result applies. Access is therefore controlled by group membership, not by individual users.

![NTFS permissions on the Sales share](screenshots/08-sales-share-ntfs-permissions.png)

## Group Policy

| GPO | Linked to | Settings | Purpose |
|---|---|---|---|
| Default Domain Policy (edited) | `lab.local` | Minimum length 10, complexity enabled, maximum age 90 days, history 24; lockout after 5 invalid attempts for 15 minutes | Enforce strong passwords and limit brute-force attempts |
| Sales - Map S Drive | Sales OU | User preference: map `\\DC01\SalesShare` to S: | Give Sales staff their shared folder automatically |
| Block Control Panel | Sales and HR OUs | Prohibit access to Control Panel and PC settings | Stop non-IT users changing system settings |
| Workstation Logon Banner | Workstations OU | Logon message title and text ("Authorized Users Only") | Show a legal notice before sign-in |

Password and lockout settings only work at the domain level. They do not apply when linked to an OU.

![Default Domain Policy password settings](screenshots/03-password-policy-gpo.png)
![Default Domain Policy lockout settings](screenshots/03b-lockout-policy-gpo.png)
![Password policy before and after (Get-ADDefaultDomainPasswordPolicy)](screenshots/03c-password-policy-before-after.png)
![GPMC showing where the GPOs are linked](screenshots/04-gpmc-links.png)
![Block Control Panel GPO setting](screenshots/10-gpo-block-control-panel.png)
![Logon banner GPO setting](screenshots/11-gpo-logon-banner-settings.png)

## Verification

| Test | Result |
|---|---|
| `nslookup lab.local` from CLIENT01 | Returns 192.168.10.10 |
| CLIENT01 joined to `lab.local` | Computer account appears in AD, then moved to the Workstations OU |
| Domain login as `LAB\aokafor` | `whoami` returns `lab\aokafor` |
| Sales user | S: drive mapped, Control Panel blocked |
| IT user (`ceze`) | No S: drive, full Control Panel access; `gpresult` lists no applied GPOs |
| HR user (`gmensah`) | Control Panel blocked, no S: drive; `gpresult` lists Block Control Panel |
| Workstation logon banner | "Authorized Users Only" notice appears before sign-in on CLIENT01 |
| Weak password at password change | Rejected by the domain password policy |
| `gpresult /r /scope user` | Lists the applied GPOs for the user |

![whoami on CLIENT01](screenshots/05-whoami-client.png)
![gpresult for a Sales user](screenshots/06-gpresult.png)
![gpresult for an IT user](screenshots/06b-gpresult-it-user.png)
![gpresult for an HR user](screenshots/06c-gpresult-hr-user.png)
![Logon banner on CLIENT01](screenshots/09-logon-banner-client.png)
![CLIENT01 in the Computers container](screenshots/07-client-joined.png)

## Help desk tickets

| Ticket | Summary | Outcome |
|---|---|---|
| [01: Account locked out](tickets/ticket-01-account-lockout.md) | Sales user locked out after repeated failed logins | Unlocked in Active Directory |
| [02: Forgotten password](tickets/ticket-02-password-reset.md) | Sales user needs a password reset | Reset with forced change at next logon; policy enforced on the new password |
| [03: S: drive not mapping](tickets/ticket-03-drive-not-mapping.md) | Sales user cannot see the S: drive | Corrected a typo in the Group Policy drive map path |

## Issues encountered and how I resolved them

| # | Issue | Diagnosis | Resolution |
|---|---|---|---|
| 1 | User creation failed: "password does not meet the password policy requirements" | Password broke the default complexity rules (it contained part of the user's name) | Used a compliant password; recorded policy values with `Get-ADDefaultDomainPasswordPolicy` |
| 2 | DC01 froze during the AD DS role installation | Low memory on the VM; event log showed service timeouts (7000, 7009) | Waited, then restarted; raised VM memory; took snapshots afterward |
| 3 | `dcdiag` reported a failed DFSREvent test | Warnings logged shortly after SYSVOL was shared, following the forced restart | Confirmed SYSVOL and NETLOGON shares existed (`net share`); all other tests passed |
| 4 | `nslookup lab.local` returned 10.0.2.15 (the NAT address) as well as 192.168.10.10 | The DC registered its NAT adapter in DNS; clients could be given an unreachable address | Disabled DNS registration on the NAT adapter, limited DNS to the lab interface, removed the stale A record, ran `ipconfig /registerdns` and restarted Netlogon; `nslookup lab.local` then returned only 192.168.10.10 |
| 5 | Server Manager would not load and PowerShell closed immediately | PowerShell returned exit code -1073741819 (0xC0000005, access violation), meaning a crash, after earlier forced power-offs | Rebuilt the .NET native image cache with `ngen.exe update /force`; used clean shutdowns and snapshots afterward |
| 6 | Windows 11 VM showed a black screen, then hung at the Windows logo | The VirtualBox status bar showed the green turtle icon: VirtualBox was running on Windows' hypervisor instead of native VT-x/AMD-V | Disabled Hyper-V, Virtual Machine Platform, Windows Hypervisor Platform, Memory Integrity and virtualization-based security; set `hypervisorlaunchtype off`; the turtle disappeared |
| 7 | Windows 11 setup said the PC did not meet requirements (TPM 2.0, Secure Boot) | Virtual hardware settings used while troubleshooting | Added `LabConfig` bypass values from the setup console (Shift + F10); acceptable for a lab only |
| 8 | Windows 11 first-run setup looped on "Why did my PC restart?" | `oobe\bypassnro` and `start ms-cxh:localonly` failed ("Access is denied", "Class not registered") on build 26300 | Recreating the VM and re-downloading the ISO did not help, so I changed the variable: used the Windows 11 Enterprise LTSC evaluation ISO (build 26100) |
| 9 | LTSC setup failed with "Windows 11 installation has failed" | A failed install can leave a partial disk behind | Deleted the VM and its files and recreated it; the install completed |
| 10 | Sales user had no S: drive although Control Panel was blocked | The Control Panel policy applying proved the Sales GPOs reached the user, so I checked the Drive Maps item | The location read `\\doc01/salesshare` (wrong server name and a forward slash); corrected to `\\DC01\SalesShare` |

## Issue evidence

**Issue 1: password rejected at user creation**

![Password policy error](screenshots/issue-01-password-rejected.png)

**Issue 2: DC01 frozen during the AD DS role installation, then installed after a restart**

![Installation stuck](screenshots/issue-02-install-frozen.png)
![AD DS installed](screenshots/issue-02-adds-installed.png)

**Issue 3: dcdiag DFSREvent warning**

![dcdiag DFSREvent](screenshots/issue-03-dcdiag-dfsrevent.png)

**Issue 4: DNS advertising the NAT address, before and after the fix**

![nslookup before](screenshots/issue-04-dns-before.png)
![nslookup after](screenshots/issue-04-dns-after.png)

**Issue 5: PowerShell opening and closing immediately**

![PowerShell exits](screenshots/issue-05-powershell-exits.png)

**Issue 6: Windows 11 VM stuck at the Windows logo**

![Windows logo hang](screenshots/issue-06-windows-logo-hang.png)

**Issue 7: Windows 11 requirements check**

![Requirements error](screenshots/issue-07-requirements-error.png)

**Issue 8: first-run setup loop and failed offline workarounds**

![OOBE loop](screenshots/issue-08-oobe-loop.png)
![Bypass commands failing](screenshots/issue-08-oobe-bypass-errors.png)

**Issue 9: installation failed message**

![Installation failed](screenshots/issue-09-install-failed.png)

## Lessons learned

- Check the virtualization mode first (the turtle icon) when a VM is slow or frozen, before changing anything else.
- When an error survives a rebuild and a re-download, change the variable (here, the OS build) instead of repeating the same steps.
- One working policy can narrow a fault: the Control Panel block applying showed the problem was in the drive map setting, not in the OU link or the network.
- Copy UNC paths instead of typing them, and test `\\server\share` in File Explorer before building a drive map.
- Domain password and lockout policy must be set at the domain level.
- Clean shutdowns and snapshots protect a domain controller from corruption.

## Skills demonstrated

Active Directory administration (OUs, users, groups), Group Policy, DNS troubleshooting, Windows Server 2022 and Windows 11, file share and NTFS permissions, account lockout and password reset procedures, virtualization troubleshooting, event log and command-line diagnostics (`nslookup`, `dcdiag`, `gpresult`, `gpupdate`, `ipconfig`), and written technical documentation.
