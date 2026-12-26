# simulated-help-desk-tickets
Forty-five text-based Level I Help Desk simulations covering desktop hardware, peripherals, Windows 11, Ubuntu Linux, macOS, Active Directory, Group Policy, access management, DNS, VPN connectivity, network troubleshooting, incident prioritization, Tier 2 escalation, end-user verification, and professional ticket documentation.

## Help Desk Training Portfolio

**Progress: 45 of 50 simulated tickets completed (90%)**

All tickets are fictional, coached training exercises designed to develop Level I IT Support skills. They do not represent actual employment or production incidents.

| Training Day | Ticket Numbers | Documentation |
|---|---|---|
| Day 1 | HD-001 to HD-005 | Included below |
| Day 2 | HD-006 to HD-010 | Included below |
| Day 3 | HD-011 to HD-015 | Included below |
| Day 4 | HD-016 to HD-020 | [View Day 4](Help-Desk-Day-4-HD-016-to-HD-020.md) |
| Day 5 | HD-021 to HD-025 | [View Day 5](Help-Desk-Day-5-HD-021-to-HD-025.md) |
| Day 6 | HD-026 to HD-030 | [View Day 6](Help-Desk-Day-6-HD-026-to-HD-030.md) |
| Day 7 | HD-031 to HD-035 | [View Day 7](Help-Desk-Day-7-HD-031-to-HD-035.md) |
| Day 8 | HD-036 to HD-040 | [View Day 8 tickets](Help-Desk-Day-8-HD-036-to-HD-040.md) |
| Day 9 | HD-041 to HD-045 | [View Day 9](Help-Desk-Day-9-HD-041-to-HD-045.md) |
---

## Day 1 — Desktop Hardware and Peripherals

December 8, 2026 | Simulated Level I support training, not actual employment or Sheriff's Office incidents.

Five polished practice tickets

HD-001 — Susan, Administration

Issue: External monitors showed No Signal; keyboard and mouse unresponsive; laptop screen worked.
Root cause: Dock AC adapter power cord partially disconnected from wall outlet.
Resolution: Guided user to securely reconnect power cord.
Verification: Both monitors, keyboard and mouse worked.
Status: Closed — Resolved.

HD-002 — Michael, Records

Issue: Desktop would not power on; no lights, fans or display.
Root cause: Power strip switched off.
Resolution: Guided user to switch on power strip.
Verification: Windows started; user logged in and accessed records application.
Status: Closed — Resolved.

HD-003 — Jennifer and Linda, Finance

Issue: Shared Finance printer offline; both users unable to print.
Root cause: Ethernet cable not securely connected.
Resolution: Guided Jennifer to reconnect cable securely.
Verification: Link lights illuminated, printer Ready, both users printed successfully.
Status: Closed — Resolved.

HD-004 — Robert, Human Resources

Issue: Keyboard and mouse unresponsive at Windows login screen.
Suspected cause: Two tested rear USB ports unresponsive; known-good mouse also failed on tested rear port. Underlying cause unknown.
Workaround: Connected original devices to front USB ports.
Verification: Both devices worked after restart; user logged in and accessed employee records application.
Escalation: Investigate rear ports, hardware, drivers and USB controller. Rear ports not retested after restart.
Status: Escalated — Workaround provided.

HD-005 — Patricia, Administration

Issue: Desktop repeatedly shut down after 15–20 minutes; unsaved work lost.
Suspected cause: Overheating due to dust and obstructed ventilation; unusually loud fan.
Workaround: Save work, shut down desktop, use approved spare company laptop.
Verification: User logged in, accessed shared drive and opened report.
Escalation: Authorized technician to inspect and clean cooling components, check temperatures, investigate other causes and verify stable operation.
Status: Escalated — Workaround provided.


---

## Day 2 — Operating Systems, Network Troubleshooting and Incident Management

December 10, 2026 | Simulated Level I Help Desk training, not actual employment or real-world incidents.

### Training Objectives

- Windows 11 troubleshooting
- Ubuntu Linux troubleshooting
- macOS troubleshooting
- Network and shared drive troubleshooting
- Incident prioritization and business impact assessment
- Tier 1 to Tier 2 escalation
- End-user verification and ticket documentation

### Five Practice Tickets

#### HD-006 — Nancy, Administration
**Windows 11 — High CPU Utilization**

- **Issue:** Extremely slow computer performance, delayed application loading, and intermittent application unresponsiveness.
- **Findings:** Task Manager showed approximately 98% total CPU utilization. The Company Backup Agent consumed approximately 82% CPU and was running outside its reported normal schedule. The underlying cause remained unconfirmed.
- **Workaround:** Avoided interrupting the company backup process. Directed the user to an authorized spare company laptop.
- **Verification:** User successfully logged into the spare laptop, accessed the shared drive, opened her report, and resumed work.
- **Escalation:** Systems Administration team to investigate backup scheduling and excessive CPU utilization.
- **Status:** Escalated — Workaround provided.

#### HD-007 — Daniel, Records
**Windows 11 — Black Screen After Login**

- **Issue:** Black screen after login following a Windows update. Mouse pointer was visible, but desktop icons, taskbar, and Start menu were missing.
- **Findings:** Windows responded to Ctrl + Alt + Delete. The issue persisted after restarting. Task Manager showed that Windows Explorer was not running.
- **Resolution:** Opened Task Manager, selected Run new task, and launched `explorer.exe` without administrative privileges.
- **Verification:** Desktop, taskbar, and Start menu were restored. Windows Explorer launched automatically after another restart. User successfully accessed the records application.
- **Escalation:** Investigate why Windows Explorer initially failed to launch and whether the recent update contributed.
- **Status:** Service restored — Escalated for root cause investigation.

#### HD-008 — Kevin, IT Operations
**Ubuntu Linux — Disk Space Troubleshooting**

- **Issue:** User could not save a work file and received the error "No space left on device."
- **Findings:** Used `df`, `du`, and `sort` to investigate disk utilization. Identified `/dev/sda2` at 100% capacity and `/var/log/syslog` consuming approximately 72 GiB. The underlying cause of excessive logging remained unknown.
- **Diagnostic command:** `du -ahx --max-depth=1 /var/log | sort -rh`
- **Workaround:** Guided the user to save work on an approved, company-issued encrypted external drive. Preserved system logs without deleting or modifying them.
- **Verification:** User successfully saved the work file to the approved external drive.
- **Escalation:** Linux Systems Administration team to investigate excessive logging, review log rotation, preserve required records, and safely restore disk space.
- **Status:** Escalated — Workaround provided.

#### HD-009 — Sarah, Human Resources
**macOS — Application and System Performance**

- **Issue:** MacBook became extremely slow, with a spinning rainbow wheel appearing when opening applications.
- **Findings:** Activity Monitor showed Microsoft Teams consuming approximately 95% CPU and becoming unresponsive.
- **Resolution:** Closed unnecessary applications. Attempted Command + Q without success. Used Command + Option + Escape to force quit Microsoft Teams. Guided the user to save her work and restart the MacBook.
- **Verification:** System performance returned to normal. Microsoft Teams reopened successfully. Camera, microphone, and speakers were functioning properly.
- **Status:** Closed — Resolved.

#### HD-010 — Michael, Accounting
**Windows 11 — Shared Drive Failure and Tier 2 Escalation**

- **Issue:** Unable to access the shared accounting drive.
- **Error:** 0x80070035 — The network path was not found.
- **Network path:** `\\FILE-SERVER\Accounting`
- **Findings:** Ethernet, internet access, and Outlook were functioning normally. Six employees experienced the same shared drive failure.
- **Business impact:** Financial reporting was blocked, with an important report due within one hour.
- **Priority:** High.
- **Escalation:** Infrastructure Support — Tier 2.
- **Root cause:** The Server service responsible for Windows file sharing had stopped unexpectedly.
- **Resolution:** Tier 2 restarted the Server service and confirmed that the accounting share was accessible.
- **Verification:** User successfully opened, modified, and saved a financial spreadsheet. All five additional affected employees regained access.
- **Status:** Closed — Resolved.

---

### Day 2 — Skills Demonstrated

- Multi-platform operating system troubleshooting
- CPU and disk resource utilization analysis
- Windows Explorer process recovery
- Linux command-line diagnostics
- macOS Activity Monitor and Force Quit
- Data protection and least privilege
- Business continuity and authorized workarounds
- Incident management and problem management
- Incident prioritization and Tier 2 escalation
- End-user verification and professional documentation


---

## Day 3 — Active Directory, Group Policy, Access Management and VPN

December 11, 2026 | Text-based Level I Help Desk simulations. All employees, incidents, and troubleshooting results are fictional training scenarios, not actual employment experience.

### HD-011 — Active Directory Account Lockout

- **Employee:** Jessica Miller
- **Department:** Human Resources
- **Operating System:** Windows 11 / iOS
- **Issue:** Employee was unable to log in to her company computer after changing her password the previous day.
- **Root Cause:** Active Directory account lockout. Outdated credentials on the company smartphone were a suspected contributing factor, but the underlying cause was not confirmed.
- **Resolution:**
  - Verified employee identity through the approved company procedure.
  - Temporarily disconnected the company smartphone from the network to prevent additional authentication attempts.
  - Located the employee account in Active Directory Users and Computers (ADUC).
  - Unlocked the account without resetting the password.
  - Guided the employee through signing in with her current password.
  - Reconnected the smartphone and updated Outlook authentication.
- **Verification:** Employee successfully logged in to Windows, accessed orientation documents, and verified Outlook email functionality on the smartphone. No further account lockout occurred during testing.
- **Status:** Closed — Resolved.

---

### HD-012 — Password Reset and Identity Verification

- **Employee:** David Thompson
- **Department:** Finance
- **Operating System:** Windows 11
- **Issue:** Employee forgot his password after returning from vacation and could not access his company computer.
- **Root Cause:** Forgotten password. The employee's company smartphone was unavailable for the standard identity verification procedure.
- **Resolution:**
  - Declined the request to send a temporary password to a personal Gmail account.
  - Independently contacted the employee's manager through the approved company directory.
  - Completed the authorized alternative identity verification procedure.
  - Located the employee account in ADUC.
  - Reset the password using a unique, strong temporary password.
  - Enabled "User must change password at next logon."
  - Delivered the temporary password through the approved secure procedure.
  - Guided the employee through creating a new permanent password without requesting disclosure of that password.
- **Verification:** Employee successfully logged in to Windows, accessed Outlook and the Finance shared drive, and opened, edited, and saved the required Excel report.
- **Status:** Closed — Resolved.

---

### HD-013 — Group Policy Troubleshooting

- **Employee:** Linda Anderson
- **Department:** Accounting
- **Operating System:** Windows 11
- **Issue:** Employee's replacement computer was missing the accounting application desktop shortcut available to other department employees.
- **Root Cause:** The Accounting Application Policy was missing from the user's applied Group Policies. The underlying reason for the missing policy was not confirmed.
- **Resolution:**
  - Verified employee identity.
  - Confirmed Windows login, email, and internet functionality.
  - Ran `gpresult /r` to review applied Group Policies.
  - Identified the missing Accounting Application Policy.
  - Ran `gpupdate /force` to refresh computer and user policies.
  - Confirmed successful policy updates.
  - Asked the employee to save her work and restart the computer.
  - Ran `gpresult /r` again to verify the Accounting Application Policy was applied.
- **Verification:** The accounting application shortcut appeared. Employee successfully opened the application, accessed monthly reports, entered information, and saved her work.
- **Status:** Closed — Resolved.

---

### HD-014 — Shared Folder Access Permissions

- **Employee:** Amanda Wilson
- **Department:** Human Resources
- **Operating System:** Windows 11
- **Issue:** Employee transferred from Marketing to Human Resources but could not access the HR shared folder and retained access to the former department's folder.
- **Root Cause:** Active Directory security group memberships had not been updated following the department transfer.
- **Resolution:**
  - Verified employee identity.
  - Ran `whoami /groups` to investigate current security group memberships.
  - Independently contacted the authorized HR resource owner.
  - Confirmed approved access request AR-2026-014.
  - Opened ADUC using `dsa.msc`.
  - Added the employee to HR_Users and HR_Share_RO.
  - Removed Marketing_Users and Marketing_Share_RW.
  - Retained the standard Domain Users membership.
  - Applied the principle of least privilege by granting only authorized read-only access.
  - Guided the employee through restarting and signing in again to obtain a refreshed access token.
  - Ran `whoami /groups` to verify the updated group memberships.
- **Verification:** Employee successfully accessed the HR shared folder and opened an authorized test document. Modification was denied as expected for read-only access. Access to the former Marketing shared folder was denied.
- **Status:** Closed — Resolved.

---

### HD-015 — VPN Connectivity Troubleshooting

- **Employee:** Michael Roberts
- **Department:** Finance
- **Operating System:** Windows 11
- **Work Environment:** Remote — Company-issued laptop
- **Issue:** Employee could not connect to the company VPN from his home network, preventing access to the internal Finance application.
- **Root Cause:** DNS resolution failure through the home router's configured DNS service prevented resolution of the VPN server hostname. The underlying reason for the DNS failure was not confirmed.
- **Resolution:**
  - Verified employee identity through the approved company procedure.
  - Provided a temporary workaround using a company-issued smartphone to attend the scheduled meeting.
  - Confirmed the company VPN profile was present.
  - Verified public IP connectivity using `ping 8.8.8.8`.
  - Ran `nslookup vpn.company.example` and identified a DNS request timeout.
  - Ran `ipconfig /all` to investigate IP, DHCP, gateway, and DNS configurations.
  - Ran `ipconfig /flushdns` to clear the local DNS resolver cache.
  - Ran `ping 192.168.1.1` to verify default gateway connectivity.
  - Repeated the VPN hostname lookup and ran `nslookup www.microsoft.com`, confirming continued DNS resolution failures.
  - Obtained employee permission to restart the home router.
  - Guided the employee through safely power-cycling the router without resetting its configuration.
  - Confirmed the laptop reconnected to Wi-Fi.
  - Verified successful DNS resolution for both hostnames.
  - Reconnected to the company VPN and guided the employee to complete MFA authentication independently.
- **Verification:** DNS resolution was restored, VPN connection was established, and the employee successfully accessed the internal Finance application. Employee confirmed the ability to open, edit, and save the required report and successfully attended the scheduled meeting using the company smartphone.
- **Status:** Closed — Resolved.

---

### Day 3 — Command-Line Reference

| Command | Purpose |
| --- | --- |
| `dsa.msc` | Open Active Directory Users and Computers |
| `gpmc.msc` | Open Group Policy Management Console |
| `gpresult /r` | Display a summary of applied Group Policies |
| `gpupdate /force` | Force a Group Policy refresh |
| `gpresult /h report.html` | Generate a detailed HTML Group Policy report |
| `whoami` | Display the current user identity |
| `whoami /groups` | Display security groups in the current access token |
| `hostname` | Display the computer name |
| `ipconfig /all` | Display detailed network configuration |
| `ipconfig /flushdns` | Clear the local DNS resolver cache |
| `ping 8.8.8.8` | Test public IP connectivity |
| `ping 192.168.1.1` | Test connectivity to the scenario's default gateway |
| `nslookup www.microsoft.com` | Test public hostname resolution |
| `nslookup vpn.company.example` | Test VPN hostname resolution in the fictional scenario |

---

### Day 3 — Skills Demonstrated

- Active Directory account management
- Account unlocking and secure password resets
- Employee identity verification
- Group Policy troubleshooting
- Identity and Access Management (IAM)
- Role-Based Access Control (RBAC)
- Least privilege and authorized access management
- Department transfer and access revocation
- Windows access token verification
- Windows command-line diagnostics
- TCP/IP, DHCP, and DNS troubleshooting
- VPN connectivity troubleshooting
- Secure multifactor authentication (MFA)
- Business continuity and temporary workarounds
- Confirmed findings versus suspected underlying causes
- End-user verification and professional ticket documentation
- Customer service and effective communication
