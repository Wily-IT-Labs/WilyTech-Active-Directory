# Active Directory & Windows Server 2022 Administration

## Project Overview

This repository showcases hands-on Active Directory and Windows Server 2022 administration labs developed within WilyTech, a simulated enterprise IT environment.

The project demonstrates practical experience in domain administration, identity management, access control, Group Policy, PowerShell automation, security, and enterprise troubleshooting.

## Lab Environment

| Component | Configuration |
|---|---|
| Organization | WilyTech |
| Server Operating System | Windows Server 2022 |
| Client Operating System | Windows 11 Pro |
| Domain Controller | DC01 |
| Client Workstation | PC01 |
| Active Directory Domain | ad.wilytech.test |
| Virtualization | VMware Workstation |
| Network | 192.168.72.0/24 |
| Network Services | DNS and DHCP |

## Infrastructure Architecture

```text
WilyTech Enterprise Environment
|
+-- DC01 - Windows Server 2022
|   +-- Active Directory Domain Services
|   +-- DNS Server
|   +-- DHCP Server
|   +-- Group Policy Management
|   +-- File and Storage Services
|   +-- Organizational Units
|   +-- Users and Security Groups
|
+-- PC01 - Windows 11 Pro
    +-- Domain-Joined Workstation
    +-- Domain User Authentication
    +-- Group Policy Enforcement
    +-- Shared Resource Access
```

## Lab Portfolio

| Lab | Topic | Documentation |
|---|---|---|
| 01 | Active Directory Domain Services and Domain Setup | [View Lab](./01-AD-DS-Domain-Setup/) |
| 02 | Users, Security Groups and Organizational Units | [View Lab](./02-Users-Groups-OUs/) |
| 03 | NTFS, SMB Permissions and AGDLP | [View Lab](./03-NTFS-SMB-AGDLP/) |
| 04 | Group Policy Administration and Security Filtering | [View Lab](./04-Group-Policy/) |
| 05 | Active Directory PowerShell Automation | [View Lab](./05-PowerShell-Automation/) |
| 06 | Active Directory Security and Troubleshooting | [View Lab](./06-Security-Troubleshooting/) |

## Technical Skills

### Active Directory Domain Services

- AD DS installation and configuration
- Domain controller deployment
- Active Directory forest and domain configuration
- Windows workstation domain joining
- Domain authentication
- DNS and DHCP configuration

### Identity and Access Management

- Active Directory user administration
- Security group management
- Organizational Unit management
- Group membership administration
- Role-based access control concepts
- Least privilege principles

### File Services and Access Control

- NTFS permissions
- SMB shared folder administration
- Permission inheritance
- AGDLP permission model
- Department-based resource access
- Access permission validation

### Group Policy Administration

- Group Policy Object creation and management
- GPO linking to Organizational Units
- Security filtering
- User and computer policy configuration
- Group Policy enforcement and verification
- Group Policy troubleshooting

### PowerShell Automation

- Active Directory PowerShell module
- Bulk user provisioning
- User and group administration
- Organizational Unit administration
- Administrative task automation
- Active Directory configuration verification

### Security and Troubleshooting

- Active Directory security administration
- Account and authentication troubleshooting
- Domain connectivity investigation
- Access permission troubleshooting
- Security event investigation
- Event log analysis

## Technologies and Tools

- Windows Server 2022
- Windows 11 Pro
- Active Directory Domain Services (AD DS)
- Active Directory Users and Computers (ADUC)
- Group Policy Management Console (GPMC)
- DNS Manager
- DHCP Manager
- Windows PowerShell
- Server Manager
- Event Viewer
- VMware Workstation
- NTFS and SMB

## Administrative Commands

| Command | Purpose |
|---|---|
| Get-ADUser | Retrieve Active Directory user information |
| Get-ADGroup | Retrieve security group information |
| New-ADUser | Create Active Directory user accounts |
| Add-ADGroupMember | Manage security group membership |
| Get-ADDomain | Retrieve domain configuration |
| gpupdate /force | Refresh Group Policy settings |
| gpresult /r | Verify applied Group Policies |
| ipconfig /all | Inspect network configuration |
| nslookup | Troubleshoot DNS resolution |
| Get-Acl | Inspect access control permissions |

## Lab Methodology

Each lab follows a structured enterprise IT administration methodology:

1. Identify the business or technical requirement.
2. Analyze the existing infrastructure.
3. Implement the required configuration.
4. Test functionality and security.
5. Troubleshoot configuration issues.
6. Validate the results.
7. Document procedures and technical evidence.

## Project Objectives

- Build practical Windows Server administration skills.
- Develop enterprise identity and access management knowledge.
- Implement secure access to organizational resources.
- Automate repetitive administrative tasks.
- Strengthen infrastructure troubleshooting capabilities.
- Develop professional technical documentation.
- Prepare for real-world enterprise IT responsibilities.

## Documentation and Evidence

Each lab directory provides technical documentation and supporting evidence where applicable, including:

- Lab objectives
- Configuration procedures
- Technical explanations
- PowerShell commands
- Screenshots
- Testing and validation
- Final results

All activities are performed in a controlled virtual enterprise environment for educational and professional development purposes.

## Career Focus

- IT Support Specialist
- Desktop Support Technician
- Junior System Administrator
- Windows Server Administrator
- Identity and Access Management (IAM)
- Microsoft Entra ID Administration

## Author

**Wily Tolentino**

IT Support | System Administration | Identity and Access Management

[GitHub Portfolio](https://github.com/Wily-IT-Labs)

---

*WilyTech Enterprise IT Lab — Active Directory & Windows Server 2022 Administration Portfolio.*
