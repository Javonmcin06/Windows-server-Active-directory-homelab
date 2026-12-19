# Windows Server 2025 Active Directory Home Lab

![Windows Server](https://img.shields.io/badge/Windows%20Server-2025-0078D6?logo=windows&logoColor=white)
![Windows 11](https://img.shields.io/badge/Windows%2011-Pro-0078D6?logo=windows11&logoColor=white)
![VMware](https://img.shields.io/badge/VMware-Workstation-607078?logo=vmware&logoColor=white)
![Active Directory](https://img.shields.io/badge/Active%20Directory-AD%20DS-2E7D32)

I built a small-business Windows domain from scratch in VMware Workstation. Windows Server 2025 runs the domain controller and Windows 11 Pro runs the client workstation. The lab covers Active Directory, DNS, DHCP, Group Policy, file sharing with permissions, and a Help Desk troubleshooting exercise.

I built it to practice skills used in **IT Support, Help Desk, and junior systems administration** roles.

---

## Table of Contents
1. [Lab Environment](#lab-environment)
2. [Network Topology](#network-topology)
3. [Phase 1: Domain Controller Setup](#phase-1--domain-controller-setup)
4. [Phase 2: Active Directory Domain Services](#phase-2--active-directory-domain-services)
5. [Phase 3: OUs, Users and Security Groups](#phase-3--organizational-units-users-and-security-groups)
6. [Phase 4: DHCP](#phase-4--dhcp)
7. [Phase 5: Windows 11 Client and Domain Join](#phase-5--windows-11-client-pc01-and-domain-join)
8. [Phase 6: Group Policy](#phase-6--group-policy)
9. [Phase 7: File Sharing and Permissions](#phase-7--file-sharing-and-permissions)
10. [Phase 8: Help Desk Ticket LAB-INC-001](#phase-8--help-desk-troubleshooting-lab-inc-001)
11. [Validation Summary](#validation-summary)
12. [Skills Demonstrated](#skills-demonstrated)
13. [Useful Commands](#useful-commands)

---

## Lab Environment

| Component | Configuration |
|---|---|
| Virtualization | VMware Workstation |
| Server OS | Windows Server 2025 Standard Evaluation (Desktop Experience) |
| Client OS | Windows 11 Pro |
| Domain Controller | `DC01` (4 GB RAM, 2 vCPU, 60 GB disk) |
| Client Workstation | `PC01` (4 GB RAM, 2 vCPU, 60 GB disk) |
| Domain / NetBIOS | `mcintosh.local` / `MCINTOSH` |
| Virtual Network | VMnet2 (Host-only), `192.168.10.0/24` |
| DC01 Static IP | `192.168.10.10` (also the DNS server) |
| DHCP Pool | `192.168.10.100` – `192.168.10.200` |
| File Share | `\\DC01\Operations` |

## Network Topology

```
        VMware VMnet2 (Host-only, isolated)  -  192.168.10.0/24

  +-----------------------------+          +-----------------------------+
  | DC01  Windows Server 2025   |          | PC01  Windows 11 Pro        |
  | 192.168.10.10 (static)      | <------> | 192.168.10.100 (DHCP)       |
  | AD DS / DNS / DHCP / SMB    |          | Domain member               |
  +-----------------------------+          +-----------------------------+
```

The lab runs on an isolated host-only network, separate from my home network. I turned off VMware's built-in DHCP on VMnet2 so the Windows Server DHCP role hands out client addresses.

---

## Phase 1 – Domain Controller Setup

* Installed Windows Server 2025 (Desktop Experience) in a new VM.
* Renamed the server to **DC01**.
* Connected the VM's network adapter to **VMnet2 (Host-only)**.
* Set a static IPv4 address of `192.168.10.10/24`, with DNS pointing to itself.
* Checked the settings with `ipconfig /all` and `ping`.

| Server Manager after install | Server renamed to DC01 |
|---|---|
| ![Server Manager](Screenshots/01-DC01-Server-Manager.png) | ![DC01 renamed](Screenshots/02-DC01-Renamed.png) |

| VMnet2 host-only adapter | Static IP configuration |
|---|---|
| ![VMnet2](Screenshots/03-DC01-VMnet2-Network.png) | ![Static IP](Screenshots/04-DC01-Static-IP.png) |

| ipconfig verification | Ping test |
|---|---|
| ![ipconfig](Screenshots/05-DC01-IP-Verification.png) | ![ping](Screenshots/06-DC01-Ping-Test.png) |

## Phase 2 – Active Directory Domain Services

* Installed the **AD DS** role with Group Policy Management and RSAT tools.
* Promoted DC01 to a domain controller in a **new forest**: `mcintosh.local`.
* All prerequisite checks passed. The DNS delegation warning is expected because there is no parent DNS zone in an isolated lab.
* After the reboot, signed in as `MCINTOSH\Administrator`.

| AD DS role installed | Prerequisite check passed |
|---|---|
| ![AD DS installed](Screenshots/07-ADDS-Role-Installed.png) | ![Prereq check](Screenshots/08-ADDS-Prerequisite-Check-Passed.png) |

![Domain login](Screenshots/09-DC01-Domain-Admin-Login.png)

## Phase 3 – Organizational Units, Users and Security Groups

Built a directory structure that models a small business:

* **OUs:** IT, Management, Operations, Service Accounts
* **Security groups:** `IT-Admins`, `IT-HelpDesk`, `Operations-Users`
* **Users:** fictional employees created in their department OUs and added to the right groups

| Active Directory structure | OUs created |
|---|---|
| ![AD structure](Screenshots/10-Active-Directory-Structure.png) | ![OUs](Screenshots/11-Organizational-Units.png) |

| Security groups | Adding a user to IT-HelpDesk |
|---|---|
| ![Groups](Screenshots/12-Security-Groups.png) | ![Add to group](Screenshots/13-Add-User-to-IT-HelpDesk.png) |

| User membership in Operations-Users | Users in the Operations OU |
|---|---|
| ![Group membership](Screenshots/14-User-Operations-Group-Membership.png) | ![Operations users](Screenshots/15-Operations-OU-Users.png) |

## Phase 4 – DHCP

* Installed the **DHCP Server** role on DC01 and completed the post-install configuration, which authorizes the server in AD.
* Created and activated the IPv4 scope **Lab-Clients**: `192.168.10.100` – `192.168.10.200`, /24, with an 8-day lease.
* Set scope options **006 DNS Server** to `192.168.10.10` and **015 DNS Domain Name** to `mcintosh.local`.

| DHCP role installing | DHCP role installed |
|---|---|
| ![DHCP installing](Screenshots/16-DHCP-Role-Installing.png) | ![DHCP installed](Screenshots/17-DHCP-Role-Installed.png) |

![DHCP scope](Screenshots/18-DHCP-Scope.png)

## Phase 5 – Windows 11 Client (PC01) and Domain Join

* Created the **PC01** VM and connected it to **VMnet2**.
* Installed Windows 11 Pro.
* Confirmed PC01 got a DHCP lease from DC01: IP `192.168.10.100`, DNS server `192.168.10.10`, suffix `mcintosh.local`.
* Joined PC01 to the **mcintosh.local** domain.
* Signed in as a domain user and confirmed with `whoami`, which returned `mcintosh\acarter`.
* Moved the PC01 computer object from the default Computers container into the **Operations OU**.

| PC01 VM created | PC01 on VMnet2 |
|---|---|
| ![PC01 created](Screenshots/19-PC01-VM-Created.png) | ![PC01 network](Screenshots/20-PC01-VMnet2-Network.png) |

| Installing Windows 11 | Windows 11 installed |
|---|---|
| ![Installing](Screenshots/21-PC01-Installing-Windows-11.png) | ![Installed](Screenshots/22-PC01-Windows-Installed.png) |

| DHCP lease from DC01 | Joined to mcintosh.local |
|---|---|
| ![PC01 ipconfig](Screenshots/23-PC01-DHCP-IP-Configuration.png) | ![Domain joined](Screenshots/24-PC01-Domain-Joined.png) |

| Domain sign-in screen | Domain user login (`whoami`) |
|---|---|
| ![Sign-in](Screenshots/25-PC01-Domain-Sign-In-Screen.png) | ![whoami](Screenshots/26-PC01-Domain-User-Login.png) |

| PC01 computer object in AD | PC01 moved to Operations OU |
|---|---|
| ![Computer object](Screenshots/27-PC01-AD-Computer-Object.png) | ![Operations OU](Screenshots/28-PC01-Moved-to-Operations-OU.png) |

## Phase 6 – Group Policy

Created the **Operations Workstation Baseline** GPO and linked it to the Operations OU. It sets an interactive logon notice:

| Policy setting | Value |
|---|---|
| Interactive logon: Message title | Authorized Access Only |
| Interactive logon: Message text | This computer is for authorized MCINTOSH personnel only. Unauthorized access is prohibited. |

After a `gpupdate /force` and a reboot, PC01 showed the notice at sign-in.

| GPO linked to Operations OU | Logon warning on PC01 |
|---|---|
| ![GPO linked](Screenshots/29-GPO-Linked-to-Operations-OU.png) | ![Logon warning](Screenshots/30-PC01-GPO-Logon-Warning.png) |

## Phase 7 – File Sharing and Permissions

* Created `C:\Shares\Operations` on DC01 and shared it as **Operations**.
* **Share permissions:** `IT-Admins` get Full Control, `Operations-Users` get Change and Read.
* **NTFS permissions:** `IT-Admins` get Full Control, `Operations-Users` get Modify. The default SYSTEM and Administrators permissions were kept.
* **Access test:** `acarter` is in `IT-HelpDesk` only (confirmed with `whoami /groups`), so they were **denied** access to `\\DC01\Operations`. An authorized Operations account could open the share and create a test file.

> Share and NTFS permissions both apply to network access. Whichever is more restrictive wins.

| IT-HelpDesk membership (`whoami /groups`) | Operations folder on DC01 |
|---|---|
| ![whoami groups](Screenshots/31-IT-HelpDesk-Group-Verification.png) | ![Shares folder](Screenshots/32-Operations-Shared-Folder-on-DC01.png) |

![Share permissions](Screenshots/33-Operations-Share-Permissions.png)

| Unauthorized user denied | Authorized user creates test file |
|---|---|
| ![Access denied](Screenshots/34-PC01-Unauthorized-Access-Denied.png) | ![Access granted](Screenshots/35-PC01-Authorized-Share-Access.png) |

## Phase 8 – Help Desk Troubleshooting (LAB-INC-001)

A controlled exercise using a separate test account (`testuser01`).

| Field | Details |
|---|---|
| **Ticket** | LAB-INC-001: User cannot sign in to PC01 |
| **Symptom** | Windows shows *"Your account has been disabled. Please see your system administrator."* |
| **Cause** | The `testuser01` account was disabled in Active Directory |
| **Resolution** | Re-enabled the account in Active Directory Users and Computers |
| **Validation** | User signed in to PC01 successfully as `MCINTOSH\testuser01` |
| **Status** | ✅ Resolved |

| Disabled account in ADUC | Disabled-account sign-in error |
|---|---|
| ![Disabled account](Screenshots/36-LAB-INC-001-Disabled-Test-Account.png) | ![Disabled error](Screenshots/37-LAB-INC-001-Disabled-Account-Error.png) |

![Successful login](Screenshots/38-LAB-INC-001-Successful-Login.png)

---

## Validation Summary

| Area | Validation performed | Status |
|---|---|---|
| Virtual network | DC01 and PC01 on isolated VMnet2 | ✅ |
| Active Directory | Domain created; OUs, users and groups configured; PC01 joined | ✅ |
| DHCP | PC01 got a lease from the Windows Server scope | ✅ |
| DNS | PC01 uses DC01 for DNS; domain join and sign-in succeed | ✅ |
| Group Policy | Logon warning shows on PC01 | ✅ |
| File services | Unauthorized access denied; authorized access works | ✅ |
| Troubleshooting | Disabled account re-enabled and sign-in verified | ✅ |

## Skills Demonstrated

* VMware Workstation virtualization and isolated virtual networking
* Windows Server 2025 installation and administration
* Active Directory Domain Services and domain controller promotion
* OU design, user and computer account management
* Security groups and group-based access control
* DNS and DHCP configuration (scopes, options, authorization, lease checks)
* Joining Windows 11 to a domain and testing domain sign-in
* Creating, linking and verifying Group Policy Objects
* SMB file shares and share/NTFS permission management
* Help Desk ticket workflow: diagnose, fix, verify, document

## Useful Commands

| Command | Purpose |
|---|---|
| `ipconfig /all` | Check IP address, DHCP server, DNS server and suffix |
| `ping 192.168.10.10` | Test connectivity to the domain controller |
| `nslookup -type=SRV _ldap._tcp.dc._msdcs.mcintosh.local` | Check DNS service discovery for the DC |
| `whoami` / `whoami /groups` | Show the signed-in account and its group memberships |
| `gpupdate /force` | Refresh Group Policy |
| `gpresult /scope computer /r` | Show which GPOs applied to the computer (run as administrator) |
| `\\DC01\Operations` | Open the Operations share from PC01 |

## Documentation

The full write-up is in [`Documentation/`](Documentation/Windows_Server_Active_Directory_Home_Lab_Portfolio_Guide.docx).

---

> **Disclaimer:** This is a personal educational home lab. The domain, users, computers, network and business scenario are all simulated. It shows hands-on practice, not administration of a production environment.
