# Windows Server - Active Directory Home Lab

Project Overview

This project documents the design, configuration, and administration of a simulated small-business IT environment using VMware Workstation, Windows Server 2025, and Windows 11 Pro.

The purpose of this lab was to develop practical IT support and systems administration skills by building and managing a Windows domain environment.

The lab includes Active Directory Domain Services, DNS, DHCP, Group Policy, user and group management, shared folders, and NTFS permissions. It also includes a Help Desk troubleshooting simulation.

## Lab Environment

| Component    | 	  Configuration |
|---|---|
|Virtualization	| VMware Workstation |
|Server OS	    |    Windows Server 2025 Standard Evaluation |
|Client OS	    |   Windows 11 Pro |
|Domain Controller  |	 DC01 |
|Client Workstation | PC01 |
|Domain Name      	| mcintosh.local |
|NetBIOS Name	      |  MCINTOSH |
|Network	          |  192.168.10.0/24 |
|Virtual Network	  |  VMnet2 (Host-only) |
|DC01 IP Address	  |  192.168.10.10 |
|DHCP Address Pool  | 192.168.10.100–192.168.10.200 |

Network Topology

The lab uses an isolated host-only virtual network.

* DC01 provides domain services, DNS, and DHCP.
* PC01 is joined to the MCINTOSH domain.
* DHCP assigns client IP addresses.
* DNS resolves domain resources and services.
* Active Directory manages domain users, computers, and security groups.

Technologies and Skills Practiced

* VMware Workstation virtualization
* Windows Server 2025 administration
* Active Directory Domain Services (AD DS)
* Domain controller configuration
* Organizational Units (OUs)
* User and security group management
* DNS configuration and troubleshooting
* DHCP scope configuration and authorization
* Windows 11 domain joining
* Group Policy configuration
* Shared folder administration
* Share and NTFS permissions
* Domain authentication troubleshooting
* Help Desk incident documentation

Completed Lab Tasks

1. Virtualization and Network Setup

* Created DC01 and PC01 virtual machines.
* Configured an isolated VMware host-only network.
* Configured VMnet2 with the 192.168.10.0/24 subnet.
* Disabled VMware DHCP to use Windows Server DHCP.

2. Active Directory

* Installed and configured Active Directory Domain Services.
* Promoted DC01 to a domain controller.
* Created the mcintosh.local domain.
* Created organizational units for IT, Operations, Management, Service Accounts, and Users.
* Created domain users and security groups.
* Joined PC01 to the domain.

3. DNS and DHCP

* Installed DNS and DHCP server roles.
* Configured DC01 with a static IP address.
* Created and activated a DHCP scope.
* Configured DNS server and domain name DHCP options.
* Authorized the DHCP server in Active Directory.
* Verified that PC01 received a DHCP address.
* Tested domain DNS service discovery using an LDAP SRV record lookup.

4. Group Policy

Created and linked the Operations Workstation Baseline Group Policy Object to the Operations OU.

Configured an interactive logon warning:

Title: Authorized Access Only

Message: This computer is for authorized MCINTOSH personnel only. Unauthorized access is prohibited.

Verified that the policy was applied on PC01 using gpresult.

5. File Sharing and Permissions

Created an Operations shared folder on DC01.

Network path: \\DC01\Operations

Configured access using Active Directory security groups:

* Operations-Users — Change and Read share permissions; Modify NTFS permissions.
* IT-Admins — Full Control.
* Existing SYSTEM and Administrators permissions retained.

Tested access from PC01 by opening the shared folder and creating a test file. Verified that an account without the required access was denied.

6. Help Desk Incident Simulation

Incident LAB-INC-001: Disabled Domain Account

Issue: A domain user could not sign in to PC01.

Troubleshooting and resolution:

1. Created a separate test domain account.
2. Disabled the account in Active Directory Users and Computers.
3. Attempted to sign in from PC01.
4. Confirmed the Windows error: “Your account has been disabled. Please see your system administrator.”
5. Re-enabled the account in Active Directory.
6. Retested the sign-in from PC01.
7. Confirmed successful authentication.

Result: Incident successfully resolved.

Repository Evidence

Screenshots documenting the configuration and testing are stored in the screenshots directory.

Evidence includes:

* VMware virtual machine configuration
* Active Directory users and organizational units
* DHCP scope configuration
* DNS verification
* Group Policy configuration and application
* Shared folder and permissions
* Successful and unsuccessful access tests
* Disabled account sign-in error
* Successful sign-in after account reactivation

Skills Demonstrated

This project demonstrates practical experience with Windows-based IT infrastructure, domain administration, access control, network services, and basic Help Desk troubleshooting.

It represents hands-on home lab experience and is intended as a learning and technical portfolio project.

Disclaimer

This is a personal educational home lab. The domain, users, and network environment are simulated and do not represent a production business network.
