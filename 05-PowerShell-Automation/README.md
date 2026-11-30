# Lab 05 – Active Directory PowerShell Automation

## Project Overview

This lab simulates a real-world enterprise Active Directory environment at WilyTech, focusing on administrative automation, employee onboarding, identity management, security group assignments, and resource access validation using PowerShell.

## Lab Environment

- Windows Server 2022
- Windows 11 Pro
- VMware Workstation
- Active Directory Domain Services (AD DS)
- Domain: ad.wilytech.test
- Domain Controller: DC01
- Client Workstation: PC01
- PowerShell Active Directory Module
- NTFS and SMB Permissions
- AGDLP Permission Model

## Objectives

- Automate Active Directory user administration.
- Identify and update missing user attributes.
- Perform bulk employee provisioning using CSV files.
- Automate security group membership assignments.
- Generate administrative and provisioning reports.
- Enforce mandatory password changes.
- Validate authentication and resource access.
- Troubleshoot account provisioning issues.

## 01 – Active Directory Module Verification

Verified the Active Directory PowerShell module required for domain administration and automation.

![AD Module](screenshots/01-active-directory-module-verification.png)

## 02 – Active Directory User Inventory

Retrieved existing domain users and reviewed their account attributes and status.

![User Inventory](screenshots/02-active-directory-user-inventory.png)

## 03 – User Attributes Update

Updated employee attributes, including department, job title, and company information.

![User Attributes](screenshots/03-user-attributes-update.png)

## 04 – Missing Department Audit

Identified user accounts with missing department information using PowerShell filtering.

![Department Audit](screenshots/04-missing-department-audit.png)

## 05 – Bulk User Attributes Update

Used PowerShell pipelines to update multiple employee accounts efficiently.

![Bulk Update](screenshots/05-bulk-user-attributes-update.png)

## 06 – Automated Department Update

Implemented PowerShell loops to automate department and company attribute updates across organizational units.

![Department Automation](screenshots/06-automated-department-update.png)

## 07 – Active Directory CSV Report

Generated and validated a CSV report containing employee account information.

![CSV Report](screenshots/07-active-directory-csv-report.png)

## 08 – New Employees CSV Validation

Prepared and validated a CSV file containing five new employees for automated onboarding.

![CSV Validation](screenshots/08-new-employees-csv-validation.png)

## 09 – Bulk User Creation and Recovery

Provisioned employee accounts using PowerShell automation.

Identified disabled accounts during the provisioning process, reviewed the domain password policy, reset account passwords, enabled the affected accounts, and implemented error handling.

![Account Provisioning](screenshots/09-bulk-user-creation-and-recovery.png)

## 10 – Automated Security Group Assignment

Automated employee security group assignments based on department membership.

Implemented the AGDLP model:

Accounts → Global Groups → Domain Local Groups → Permissions

![Group Assignment](screenshots/10-automated-security-group-assignment.png)

## 11 – Bulk User Provisioning Verification

Verified employee usernames, departments, account status, security group membership, and mandatory password change requirements.

![Provisioning Verification](screenshots/11-bulk-user-provisioning-verification.png)

## 12 – Employee Provisioning Report

Generated a CSV report documenting the results of the automated employee onboarding process.

![Provisioning Report](screenshots/12-employee-provisioning-report.png)

## 13 – Mandatory Password Change

Validated that newly provisioned employees were required to change their temporary passwords during their first domain sign-in.

![Password Change](screenshots/13-mandatory-password-change.png)

## 14 – New Employee Login Validation

Successfully authenticated a newly provisioned employee on a domain-joined Windows 11 workstation.

Verified security group membership using the whoami /groups command.

![Login Validation](screenshots/14-new-employee-login-validation.png)

## 15 – Automated Resource Access Validation

Confirmed that an authorized Marketing employee could access the departmental network share and create files through inherited group-based permissions.

![Resource Access](screenshots/15-automated-resource-access-validation.png)

## 16 – Unauthorized Resource Access Denied

Verified that the Marketing employee was denied access to the Finance network share, demonstrating departmental access restrictions and the principle of least privilege.

![Access Denied](screenshots/16-unauthorized-resource-access-denied.png)

## PowerShell Commands and Techniques

- Get-ADUser
- Set-ADUser
- New-ADUser
- Get-ADGroup
- Add-ADGroupMember
- Get-ADDefaultDomainPasswordPolicy
- Set-ADAccountPassword
- Enable-ADAccount
- Import-Csv
- Export-Csv
- Where-Object
- Select-Object
- ForEach-Object
- Foreach loops
- Hashtables
- PSCustomObject
- Try/Catch error handling
- SecureString password handling

## Skills Demonstrated

- Active Directory Administration
- PowerShell Scripting and Automation
- Identity and Access Management (IAM)
- Automated Employee Onboarding
- Bulk User Provisioning
- Security Group Management
- Role-Based Access Management
- AGDLP Implementation
- NTFS and SMB Permissions
- Authentication Troubleshooting
- CSV Reporting and Auditing
- Least Privilege Enforcement

## Final Results

- Successfully provisioned five new employee accounts.
- Automated department-based security group assignments.
- Recovered and enabled affected user accounts.
- Generated employee inventory and provisioning reports.
- Validated mandatory password changes.
- Confirmed successful domain authentication.
- Verified authorized and unauthorized resource access.

## Conclusion

This lab demonstrates practical enterprise Active Directory automation and identity lifecycle management using PowerShell. The implementation reduces repetitive administrative tasks, improves consistency, and supports secure, scalable access management.

## Project Status

Completed Successfully

---
Part of the WilyTech Active Directory Administration Lab Series.
