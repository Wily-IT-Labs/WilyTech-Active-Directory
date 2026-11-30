# Lab 06 — Active Directory Security & Troubleshooting

## Overview

This hands-on lab demonstrates account recovery, password administration, Group Policy troubleshooting, security event investigation and audit reporting in a simulated enterprise Active Directory environment (WilyTech).

## Lab Environment

| Component | Configuration |
|---|---|
| Domain controller | DC01 — Windows Server 2022 |
| Client | PC01 — Windows 11 Pro |
| Active Directory domain | ad.wilytech.test |
| NetBIOS domain | WILYTECH |
| Test account | daniel.rivera |
| Virtualization | VMware Workstation |
| Tools | AD DS, Group Policy Management, Event Viewer, PowerShell, auditpol |

## Objectives

- Configure and validate account lockout policies.
- Troubleshoot account access and restore user access.
- Manage passwords and account lifecycle operations.
- Configure and verify advanced audit policies through Group Policy.
- Investigate security events and export an audit report.

## Implementation and Evidence

### Account Lockout and Recovery

Reviewed the domain lockout policy, configured the lab policy through Group Policy, simulated invalid credentials on PC01, verified the locked account in Active Directory, unlocked it and validated the user session.

<details>
<summary>01 initial domain lockout policy</summary>

![01 initial domain lockout policy](screenshots/01-initial-domain-lockout-policy.png)

</details>

<details>
<summary>02 account lockout gpo configuration</summary>

![02 account lockout gpo configuration](screenshots/02-account-lockout-gpo-configuration.png)

</details>

<details>
<summary>03 effective domain lockout policy</summary>

![03 effective domain lockout policy](screenshots/03-effective-domain-lockout-policy.png)

</details>

<details>
<summary>04 invalid credentials test</summary>

![04 invalid credentials test](screenshots/04-invalid-credentials-test.png)

</details>

<details>
<summary>05 locked account powershell verification</summary>

![05 locked account powershell verification](screenshots/05-locked-account-powershell-verification.png)

</details>

<details>
<summary>06 account lockout client message</summary>

![06 account lockout client message](screenshots/06-account-lockout-client-message.png)

</details>

<details>
<summary>07 account unlock verification</summary>

![07 account unlock verification](screenshots/07-account-unlock-verification.png)

</details>

<details>
<summary>08 login after unlock</summary>

![08 login after unlock](screenshots/08-login-after-unlock.png)

</details>


### Password Management

Reviewed the domain password policy, reset the test account password, required a password change at next logon and verified the resulting account status.

<details>
<summary>09 domain password policy</summary>

![09 domain password policy](screenshots/09-domain-password-policy.png)

</details>

<details>
<summary>10 password reset and change at logon</summary>

![10 password reset and change at logon](screenshots/10-password-reset-and-change-at-logon.png)

</details>

<details>
<summary>11 mandatory password change</summary>

![11 mandatory password change](screenshots/11-mandatory-password-change.png)

</details>

<details>
<summary>12 password change success</summary>

![12 password change success](screenshots/12-password-change-success.png)

</details>

<details>
<summary>13 password status verification</summary>

![13 password status verification](screenshots/13-password-status-verification.png)

</details>


### Account Disable and Enable

Disabled the test account, verified that sign-in was denied, re-enabled the account and validated the restored user session.

<details>
<summary>14 account disabled verification</summary>

![14 account disabled verification](screenshots/14-account-disabled-verification.png)

</details>

<details>
<summary>15 disabled account login denied</summary>

![15 disabled account login denied](screenshots/15-disabled-account-login-denied.png)

</details>

<details>
<summary>16 account enabled verification</summary>

![16 account enabled verification](screenshots/16-account-enabled-verification.png)

</details>

<details>
<summary>17 login after account enable</summary>

![17 login after account enable](screenshots/17-login-after-account-enable.png)

</details>


### Security Auditing and GPO Troubleshooting

The Security log contained file-system audit events (4663) and a historical account lockout event (4740), but new account-management events were missing. The effective User Account Management audit setting was No Auditing. Enabling it with auditpol temporarily worked, but the setting reverted. I reviewed applied domain-controller GPOs, configured Audit User Account Management in the WilyTech - File Access Auditing GPO, refreshed Group Policy and verified Success and Failure auditing. The exact policy setting responsible for the earlier reversion was not independently isolated.

Key diagnostic commands:

```powershell
auditpol /get /subcategory:"User Account Management"
gpresult /r /scope computer
gpupdate /force
auditpol /get /subcategory:"User Account Management"
```

<details>
<summary>18 event viewer file system audit 4663</summary>

![18 event viewer file system audit 4663](screenshots/18-event-viewer-file-system-audit-4663.png)

</details>

<details>
<summary>19 historical lockout event 4740</summary>

![19 historical lockout event 4740](screenshots/19-historical-lockout-event-4740.png)

</details>

<details>
<summary>20 account management auditing disabled</summary>

![20 account management auditing disabled](screenshots/20-account-management-auditing-disabled.png)

</details>

<details>
<summary>21 temporary audit policy configuration</summary>

![21 temporary audit policy configuration](screenshots/21-temporary-audit-policy-configuration.png)

</details>

<details>
<summary>22 audit policy change event 4719</summary>

![22 audit policy change event 4719](screenshots/22-audit-policy-change-event-4719.png)

</details>

<details>
<summary>23 audit policy reverted diagnosis</summary>

![23 audit policy reverted diagnosis](screenshots/23-audit-policy-reverted-diagnosis.png)

</details>

<details>
<summary>24 applied domain controller gpos</summary>

![24 applied domain controller gpos](screenshots/24-applied-domain-controller-gpos.png)

</details>

<details>
<summary>25 audit user account management before configuration</summary>

![25 audit user account management before configuration](screenshots/25-audit-user-account-management-before-configuration.png)

</details>

<details>
<summary>26 effective audit policy after gpupdate</summary>

![26 effective audit policy after gpupdate](screenshots/26-effective-audit-policy-after-gpupdate.png)

</details>


### Security Event Investigation

Generated a new lockout event for daniel.rivera and identified PC01 as the caller computer. Unlocked the account, reset its password and tested disabling and enabling it. Verified the corresponding security events and the administrator responsible for the recorded actions.

<details>
<summary>27 new account lockout event 4740</summary>

![27 new account lockout event 4740](screenshots/27-new-account-lockout-event-4740.png)

</details>

<details>
<summary>28 lockout event user and source computer</summary>

![28 lockout event user and source computer](screenshots/28-lockout-event-user-and-source-computer.png)

</details>

<details>
<summary>29 account unlock event 4767</summary>

![29 account unlock event 4767](screenshots/29-account-unlock-event-4767.png)

</details>

<details>
<summary>30 account status after unlock</summary>

![30 account status after unlock](screenshots/30-account-status-after-unlock.png)

</details>

<details>
<summary>31 password reset event 4724</summary>

![31 password reset event 4724](screenshots/31-password-reset-event-4724.png)

</details>

<details>
<summary>32 account disable enable audit events</summary>

![32 account disable enable audit events](screenshots/32-account-disable-enable-audit-events.png)

</details>


### Audit Reporting and Final Validation

Exported the five account-management events to AD-Security-Audit-Report.csv and imported the file to verify its event IDs. Confirmed that Daniel Rivera was enabled, unlocked and had a non-expired password. Validated the domain user session on PC01 with whoami.

<details>
<summary>33 ad security audit report export</summary>

![33 ad security audit report export](screenshots/33-ad-security-audit-report-export.png)

</details>

<details>
<summary>34 ad security audit report validation</summary>

![34 ad security audit report validation](screenshots/34-ad-security-audit-report-validation.png)

</details>

<details>
<summary>35 final account status verification</summary>

![35 final account status verification](screenshots/35-final-account-status-verification.png)

</details>

<details>
<summary>36 successful login after account recovery</summary>

![36 successful login after account recovery](screenshots/36-successful-login-after-account-recovery.png)

</details>

## Security Events Verified

| Event ID | Description |
|---|---|
| 4663 | Object access (file system) |
| 4719 | System audit policy changed |
| 4740 | User account locked out |
| 4767 | User account unlocked |
| 4724 | Attempt to reset an account password (Audit Success in this test) |
| 4725 | User account disabled |
| 4722 | User account enabled |

## PowerShell Commands

```powershell
Unlock-ADAccount -Identity "daniel.rivera"

Get-WinEvent -FilterHashtable @{LogName='Security'; ID=4740} -MaxEvents 5 |
    Format-List TimeCreated,Id,Message

Get-ADUser -Identity "daniel.rivera" -Properties LockedOut,PasswordExpired,PasswordLastSet |
    Format-List Name,Enabled,LockedOut,PasswordExpired,PasswordLastSet
```

## Results

- Account lockout and recovery workflow successfully tested.
- Effective account-management auditing verified after Group Policy refresh.
- Five account-management event IDs confirmed in the exported CSV report.
- Final account state: Enabled = True, LockedOut = False, PasswordExpired = False.
- Domain user session verified on PC01 as `wilytech\daniel.rivera`.

## Skills Demonstrated

Active Directory administration, identity and access management, account lifecycle management, Group Policy troubleshooting, Windows security auditing, PowerShell, incident investigation and technical documentation.

## Scope

This project was performed in a simulated lab environment using test accounts. It demonstrates practical administrative workflows, not production incident response experience. The screenshots document the exercises; the CSV report was generated and validated locally on DC01.
