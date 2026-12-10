# simulated-help-desk-tickets
Ten text-based Level I Help Desk simulations covering desktop hardware, peripherals, Windows 11, Ubuntu Linux, macOS, network troubleshooting, incident prioritization, Tier 2 escalation, end-user verification, and professional ticket documentation.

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
