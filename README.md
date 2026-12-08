# Active Directory Home Lab: IT Help Desk Tickets

**Author:** Chris Ntim

A hands-on Windows Active Directory lab built in VirtualBox. I set up a domain controller and a Windows 10 client, then worked through three of the most common help desk tickets: an **account lockout**, a **password reset**, and a **Group Policy restriction**. Each ticket is documented with the steps I took, how I verified the fix, and screenshots.

---

## Overview

Help desk and IT support technicians spend a large part of their day working in Active Directory: unlocking accounts, resetting passwords, and applying or troubleshooting Group Policy. This project recreates that environment on a single Windows PC and walks through those tickets the way they would be handled on the job, including checking the caller's issue on the domain controller before making changes and confirming the fix afterward.

**What I built:**

- A Windows Server 2022 domain controller (DC01) running **Active Directory Domain Services (AD DS)** and **DNS** for the domain **lab.local**
- A Windows 10 client (CLIENT01) joined to the domain
- Departmental **Organizational Units (OUs)**: LabUsers containing IT, HR, and Sales
- A domain **account lockout policy**
- A **Group Policy Object (GPO)** restricting Control Panel for users in the IT OU

---

## Skills Demonstrated

- Installing and configuring Windows Server 2022 and Windows 10 in **VirtualBox**
- Virtual networking with a **NAT Network**
- Deploying **Active Directory Domain Services** and **DNS**, and creating a new domain
- Assigning a **static IP** to a server
- Joining a Windows 10 client to a domain
- Organizing users with **Organizational Units**
- Configuring the **account lockout policy** through the Default Domain Policy
- Using **PowerShell Active Directory cmdlets** to verify account status (`Get-ADDefaultDomainPasswordPolicy`, `Get-ADUser`)
- Unlocking accounts and resetting passwords in **Active Directory Users and Computers (ADUC)**
- Creating, linking, and verifying **Group Policy Objects** (`gpupdate /force`, `gpresult /r`)
- **Troubleshooting** installation media, network connectivity, and misleading client-side messages

---

## Lab Architecture

| Component | Details |
| --- | --- |
| Host | VirtualBox on Windows |
| Virtual network | NAT Network "LabNet", 10.0.2.0/24 |
| **DC01** (domain controller) | Windows Server 2022 Evaluation; AD DS + DNS |
| DC01 domain | lab.local (NetBIOS name: LAB) |
| DC01 IP address | 10.0.2.10/24 (static) |
| DC01 gateway | 10.0.2.1 |
| DC01 DNS servers | 127.0.0.1 and 8.8.8.8 |
| **CLIENT01** (client) | Windows 10; DNS set to 10.0.2.10; joined to lab.local |
| OU structure | LabUsers > IT, HR, Sales |
| Test user | John Smith (jsmith), in the IT OU |

```mermaid
graph TD
    subgraph Host["Host: VirtualBox on Windows"]
        subgraph LabNet["NAT Network: LabNet (10.0.2.0/24)"]
            DC["DC01<br/>Windows Server 2022 Evaluation<br/>AD DS + DNS<br/>lab.local (LAB)<br/>10.0.2.10/24<br/>Gateway 10.0.2.1<br/>DNS 127.0.0.1, 8.8.8.8"]
            CLIENT["CLIENT01<br/>Windows 10<br/>DNS 10.0.2.10<br/>Joined to lab.local"]
        end
    end
    CLIENT -- "Domain authentication / DNS queries" --> DC
    DC --> LU["OU: LabUsers"]
    LU --> IT["OU: IT<br/>jsmith (John Smith)"]
    LU --> HR["OU: HR"]
    LU --> SALES["OU: Sales"]
```

---

## Setup Summary

1. **Created the virtual network.** In VirtualBox, I created a NAT Network named **LabNet** (10.0.2.0/24) so the VMs could communicate with each other.
2. **Built DC01.** I installed **Windows Server 2022 Evaluation**, gave it the static IP **10.0.2.10/24** with gateway **10.0.2.1**, and set DNS to **127.0.0.1** and **8.8.8.8**.
3. **Promoted DC01 to a domain controller.** I added the **Active Directory Domain Services** and **DNS** roles and created a new forest named **lab.local** (NetBIOS name **LAB**).
4. **Built CLIENT01.** I installed **Windows 10**, set its DNS server to **10.0.2.10** so it would use DC01 for name resolution, and **joined it to lab.local**.
5. **Organized Active Directory.** In ADUC, I created the OU **LabUsers** with three department OUs inside it: **IT**, **HR**, and **Sales**. I created the user **John Smith (jsmith)** in the **IT** OU.

---

## Help Desk Tickets

### Ticket 1: Account Lockout

**Scenario:** A user, John Smith (jsmith), reports that he can't sign in to his computer. This is a classic lockout ticket: the account must be verified as locked on the domain controller, then unlocked.

**Steps:**

1. **Configured the account lockout policy on DC01.** In **Group Policy Management**, I edited the **Default Domain Policy** and opened **Computer Configuration > Policies > Windows Settings > Security Settings > Account Policies > Account Lockout Policy**. I set the **Account lockout threshold** to **3**, and Windows filled in **30 minutes** for the lockout duration and reset counter.
2. **Applied the policy** with `gpupdate /force`.

   ![gpupdate /force on DC01 completing successfully for both computer and user policy](screenshots/ticket1-gpupdate-dc01.png)

   *`gpupdate /force` on DC01: computer and user policy updated successfully.*

3. **Reproduced the lockout.** On CLIENT01, I signed in as `LAB\jsmith` with incorrect passwords until the account locked.
4. **Verified the lockout on DC01** with PowerShell:
   - `Get-ADDefaultDomainPasswordPolicy` showed **LockoutThreshold: 3**, confirming the policy was active.
   - `Get-ADUser jsmith -Properties BadLogonCount, LockedOut` showed **BadLogonCount: 3** and **LockedOut: True**.
5. **Unlocked the account in ADUC.** In **Active Directory Users and Computers**, I turned on **View > Advanced Features**, opened **LabUsers > IT > John Smith > Properties**, and on the **Account** tab checked **Unlock account**.

   PowerShell alternative: `Unlock-ADAccount jsmith`

**Verification:**

- PowerShell confirmed the account was locked before the fix (**BadLogonCount: 3**, **LockedOut: True**).
- The account was unlocked in ADUC using the **Unlock account** checkbox on the **Account** tab.

![PowerShell on DC01 showing LockoutThreshold 3 and jsmith with BadLogonCount 3, LockedOut True](screenshots/ticket1-powershell-lockout-verification.png)

*PowerShell on DC01: `Get-ADDefaultDomainPasswordPolicy` shows LockoutThreshold 3, and `Get-ADUser jsmith` shows BadLogonCount 3 and LockedOut True. The DistinguishedName also confirms jsmith is in the IT OU.*

---

### Ticket 2: Password Reset

**Scenario:** The same user forgot his password and needs a reset. This is one of the most frequent help desk requests.

**Steps:**

1. On DC01, in **Active Directory Users and Computers**, I opened **LabUsers > IT**, right-clicked **John Smith**, and selected **Reset Password**.
2. I entered a temporary password twice.
3. I checked **User must change password at next logon** so the user would set a password only he knows.
4. On CLIENT01, the user signed in with the temporary password and received the prompt: **"The user's password must be changed before signing in."**
5. The user set a new password.

**Verification:**

- The "password must be changed" prompt confirmed the reset and the "must change password at next logon" setting took effect.
- The user set a new password.

**Best practice:** Before resetting a password, a help desk technician should verify the caller's identity. Temporary passwords should not be reused.

![CLIENT01 sign-in screen showing "The user's password must be changed before signing in."](screenshots/ticket2-must-change-password-prompt.png)

*CLIENT01: Windows requires jsmith to change his password before signing in after the reset.*

---

### Ticket 3: Group Policy Restriction (Block Control Panel)

**Scenario:** A manager asks for Control Panel to be blocked for standard users in the IT department.

**Steps:**

1. On DC01, in **Group Policy Management**, I right-clicked the **IT** OU and selected **Create a GPO in this domain, and Link it here**.
2. I named the GPO **IT- Block Control Panel**.
3. I edited the GPO and opened **User Configuration > Policies > Administrative Templates > Control Panel**.
4. I set **Prohibit access to Control Panel and PC settings** to **Enabled**.
5. On CLIENT01, signed in as jsmith, I ran `gpupdate /force`.
6. I tried to open **Control Panel**.

**Verification:**

- Control Panel displayed a **Restrictions** message: *"This operation has been cancelled due to restrictions in effect on this computer. Please contact your system administrator."*
- `gpresult /r` on CLIENT01 listed **IT- Block Control Panel** under **Applied Group Policy Objects**, applied from **DC01.lab.local**.

![Restrictions message on CLIENT01 saying the operation was cancelled due to restrictions](screenshots/ticket3-control-panel-restriction.png)

*CLIENT01: Control Panel is blocked by Group Policy.*

![gpresult /r output on CLIENT01 listing IT- Block Control Panel under Applied Group Policy Objects, applied from DC01.lab.local](screenshots/ticket3-gpresult-applied-gpo.png)

*`gpresult /r` on CLIENT01 for jsmith: "IT- Block Control Panel" appears under Applied Group Policy Objects, and Group Policy was applied from DC01.lab.local.*

---

## Troubleshooting and Lessons Learned

| Issue | What Happened | Resolution / Lesson |
| --- | --- | --- |
| **Wrong installation media on CLIENT01** | CLIENT01 was first installed from the Windows Server ISO by mistake. | I reinstalled CLIENT01 with the Windows 10 ISO. **Lesson:** check which ISO is attached to the VM's optical drive before installing. |
| **Ping failure before the domain join** | The client could not reach the domain, which blocks a domain join. | I fixed it by correcting the network/admin setting. **Lesson:** verify basic network connectivity between client and domain controller before trying to join a domain. |
| **No lockout message on Windows 10** | Windows 10 kept showing "incorrect password" instead of a lockout message, so it wasn't clear whether the account was locked. | I confirmed the lockout on the domain controller with PowerShell (`Get-ADUser jsmith -Properties BadLogonCount, LockedOut`). **Lesson:** don't rely only on what the client displays; check the source of truth on the domain controller. |

---

## Next Steps

- **Sales-user GPO:** Create a separate GPO linked to the **Sales** OU to practice applying different policies to different departments.
- **PowerShell bulk user creation:** Use a PowerShell script with a CSV file to create multiple users in their department OUs at once, instead of creating them one at a time in ADUC.
- **Security+ tie-ins:** Connect this lab to CompTIA Security+ topics such as account lockout and password policies, least privilege, identity and access management, and hardening systems through Group Policy.

---

## Resume Bullets

- Built a Windows Server 2022 Active Directory home lab in VirtualBox with AD DS and DNS, and joined a Windows 10 client to the domain.
- Organized users into department OUs and set a domain account lockout policy to protect against brute-force sign-in attempts.
- Handled common help desk tickets: verified lockouts with PowerShell, unlocked accounts, and reset passwords with a required change at next sign-in.
- Created and linked a Group Policy Object to restrict Control Panel access, and confirmed it applied with `gpupdate` and `gpresult`.
