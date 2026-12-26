# ad-home-lab
Windows Server Active Directory home lab: help desk tickets for account lockout, password reset, and Group Policy.
# Active Directory Home Lab

I built a small Windows Active Directory lab in VirtualBox to practice day-to-day help desk tasks—setting up a domain from scratch, joining a Windows 10 workstation, and walking through three common tickets: an account lockout, a password reset, and a Group Policy restriction.

## Lab Setup

Everything runs on a VirtualBox NAT Network (`LabNet`, `10.0.2.0/24`) on my Windows host:

- **DC01** — Windows Server 2022 Evaluation running AD DS and DNS for `lab.local` (`LAB`), static IP `10.0.2.10/24`, gateway `10.0.2.1`, DNS `127.0.0.1` and `8.8.8.8`
- **CLIENT01** — Windows 10 pointed to `10.0.2.10` for DNS and joined to `lab.local`
- **AD Structure** — `LabUsers` OU containing `IT`, `HR`, and `Sales`, with a test user `John Smith` (`jsmith`) in `IT`

```mermaid
graph TD
    subgraph Host["VirtualBox (Windows Host)"]
        subgraph LabNet["NAT Network: LabNet (10.0.2.0/24)"]
            DC["DC01<br/>Windows Server 2022<br/>AD DS + DNS (lab.local)<br/>10.0.2.10/24"]
            CLIENT["CLIENT01<br/>Windows 10<br/>DNS: 10.0.2.10"]
        end
    end
    CLIENT -- "Auth & DNS" --> DC
    DC --> LU["OU: LabUsers"]
    LU --> IT["OU: IT (jsmith)"]
    LU --> HR["OU: HR"]
    LU --> SALES["OU: Sales"]
```

## Tickets

### 1. Account Lockout

John Smith (`jsmith`) couldn't sign in on CLIENT01 after failed login attempts.

1. In Group Policy Management on DC01, I edited the Default Domain Policy (`Computer Configuration > Policies > Windows Settings > Security Settings > Account Policies > Account Lockout Policy`) and set the lockout threshold to 3 bad attempts (30-minute lockout duration and reset counter), then ran `gpupdate /force`.

   ![gpupdate /force on DC01](ticket1-gpupdate-dc01.png)

2. On CLIENT01, I intentionally entered wrong passwords as `LAB\jsmith` until the lockout triggered.
3. On DC01, I checked the policy and user state in PowerShell:
   ```powershell
   Get-ADDefaultDomainPasswordPolicy
   Get-ADUser jsmith -Properties BadLogonCount, LockedOut
   ```
   That confirmed `LockoutThreshold: 3`, `BadLogonCount: 3`, and `LockedOut: True`.

   ![PowerShell lockout verification on DC01](ticket1-powershell-lockout-verification.png)

4. Unlocked the account in Active Directory Users and Computers (`View > Advanced Features`, then `LabUsers > IT > John Smith > Properties > Account > Unlock account`). You can also do this directly in PowerShell with `Unlock-ADAccount jsmith`.

### 2. Password Reset

Reset `jsmith`'s password and forced a change at next sign-in.

1. In ADUC on DC01, I opened `LabUsers > IT`, right-clicked John Smith, and selected Reset Password.
2. Entered a temporary password and checked **User must change password at next logon**.
3. Signed in on CLIENT01 with the temporary password, confirmed Windows prompted *"The user's password must be changed before signing in,"* and set a new password.

![CLIENT01 must change password prompt](ticket2-must-change-password-prompt.png)

### 3. Block Control Panel with Group Policy

Created a GPO to block Control Panel for users in the `IT` OU.

1. In Group Policy Management on DC01, I created and linked a new GPO named `IT- Block Control Panel` directly to the `IT` OU.
2. Enabled `User Configuration > Policies > Administrative Templates > Control Panel > Prohibit access to Control Panel and PC settings`.
3. Signed in as `jsmith` on CLIENT01, ran `gpupdate /force`, and tried opening Control Panel—Windows blocked it with the expected restrictions popup.

![Control Panel restriction popup on CLIENT01](ticket3-control-panel-restriction.png)

4. Ran `gpresult /r` on CLIENT01 to confirm `IT- Block Control Panel` showed up under Applied Group Policy Objects from `DC01.lab.local`.

![gpresult /r output on CLIENT01](ticket3-gpresult-applied-gpo.png)

## Issues I Ran Into

- **Wrong ISO on CLIENT01:** Accidentally booted CLIENT01 from the Windows Server ISO the first time around and had to wipe and reinstall with the Windows 10 ISO.
- **Ping failed before joining the domain:** CLIENT01 couldn't reach DC01 at first, which blocked the domain join until I fixed the network/adapter settings and verified basic connectivity.
- **Misleading lockout message on Windows 10:** Even after `jsmith` was locked out, the Windows 10 login screen kept saying "incorrect password" instead of saying the account was locked. Checking `Get-ADUser` on DC01 was the only way to see what was actually going on.

## What I Want to Add Next

- A separate GPO scoped to the `Sales` OU to practice different policies per department
- A PowerShell script to bulk-create users from a CSV into their department OUs
