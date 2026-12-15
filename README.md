# Acme-docs

# Acme Network Project: Active Directory Lab

A hands-on build of a small-business Windows network for the fictional company **Acme.EDU**. The lab runs entirely in virtual machines and covers the core of an Active Directory environment: authentication, file and print services, Group Policy, and day-to-day help-desk support.

## What I Built

### Part I: Core Network Build

- **Virtual infrastructure:** workstation, DD-WRT router, and server VMs on one LAN, with VMware Tools installed
- **Storage:** additional virtual disks, renamed drives, and shadow copies enabled on the data volume
- **Active Directory Domain Services:** new forest, domain controller promotion, and OU structure under `CorporateOffice`
- **Time sync:** `PDC_NTP_sync` GPO with a WMI filter so only the PDC emulator syncs to external NTP sources
- **DHCP and DNS:** DHCP scope on the server, router DHCP disabled, and troubleshooting of a workstation that kept using the router for DNS (`ipconfig /release`, `/renew`, `/flushdns`)
- **Domain join:** workstation joined and its computer account moved into the correct OU
- **Auditing GPO:** success and failure auditing for directory service access, logon events, and object access
- **Secure shares:** `Users$`, `PUB`, and `APPS` shares with inheritance removed, audit entries added, and NTFS permissions tightened
- **Home directories and drive mapping:** `H:` home drive per user, plus a drive-mapping GPO and tests of the share security
- **Remote Desktop:** enabled with PowerShell and tested from the workstation
- **Security GPOs:**
  - Password and account lockout policy (Default Domain Policy)
  - Secure interactive logon (legal banner, hide last signed-in user)
  - 10-minute inactivity screen timeout
  - Local Administrator and Guest accounts disabled and renamed
  - Standard desktop background

### Part II: Support Requests

| # | Request | Skills shown |
|---|---|---|
| 1 | New user accounts | AD user creation, home folder permissions |
| 2-4 | `Pol-Proc` and `PUB\HR` folders | AGDLP (global groups into domain local groups), read-only vs. modify access |
| 5-6 | Finance users and shared `BusOff` folder | Group-based folder access |
| 7 | New HR employee | User template, group membership |
| 8 | Read-only access to `APPS` subfolders | Per-folder DL/G groups for CapBudg, Millenium, Notepad++, Office, Printer Drivers, PuTTY, TimeEntry |
| 9-10 | Network printers | DHCP reservations, TCP/IP ports, restricting a printer to specific users |
| 11 | Terminated employee | Disable account, remove groups, move to Terminations OU |
| 12 | Disciplinary Actions folder | Narrowing access to authorized users only |
| 13 | Account lockout | Lockout testing and unlocking in AD Users and Computers |
| 14-15 | Software deployment | GPO software installation (Notepad++ to computers, PuTTY to users) |
| 16 | Forgotten password | Password reset with account unlock |



Created a printer access group with the wrong scope (Global instead of Domain Local) and corrected it
Printer driver was not detected automatically, so the generic driver path was used
