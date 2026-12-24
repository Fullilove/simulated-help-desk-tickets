# Day 7 — Application Support, Access Management and Security

December 23, 2026 | Yueh Hua Fullilove (Grace) | Simulated Level I Help Desk training

**Training disclosure:** These five fictional, text-based scenarios were completed with coaching and feedback. All names, identifiers, system records, approvals and results are illustrative. No production systems were accessed or actual incidents investigated. This portfolio demonstrates troubleshooting reasoning, user communication, documentation, escalation and security awareness in simulation, not professional IT employment or independent enterprise administration.

## HD-031 — Outlook unable to send or receive email

**Employee:** Jennifer Mitchell | **Department:** Accounting | **Environment:** Windows 11, classic Microsoft Outlook

**Issue:** User reported no new messages since the morning, an important vendor invoice was expected, and an outgoing message remained in the Outbox. Windows updates had occurred the previous night.

**Root Cause:** Outlook was in Work Offline mode. The reason the setting was enabled was not established; the Windows update was not established as the cause.

**Resolution:** Confirmed that company web and network resources were available. Guided the user to the Send/Receive tab and disabled Work Offline. Outlook reconnected to Microsoft Exchange and messages resumed. The user saved open work and restarted the laptop as an additional check; the restart was not required for this specific fix.

**Verification:** Outlook remained connected after restart. The expected invoice arrived. A coworker confirmed receipt of a test email and replied; the user received the reply. The Outbox was empty.

**Status:** Resolved — Closed in simulation.

**Learning reflection:** Verify both sending and receiving; an empty Outbox alone is not proof of delivery. Prefer the least disruptive suitable action.

## HD-032 — Microsoft Teams microphone configuration

**Employee:** Michael Anderson | **Department:** Project Management | **Environment:** Windows 11, Microsoft Teams, Jabra Evolve2 40 USB headset

**Issue:** User could hear participants in Teams, but participants could not hear him. A management meeting was imminent.

**Root Cause:** Windows and Teams initially selected the Realtek Microphone Array instead of the Jabra headset microphone. The Teams application continued to select Realtek after Windows input was corrected.

**Resolution:** Guided the user to select the Jabra microphone in Windows Sound settings; verified microphone input activity. The issue persisted in Teams. Confirmed headset audio output was working and, with coaching, investigated Teams device settings. Changed the Teams microphone selection to the Jabra microphone.

**Verification:** The user held a short Teams conversation with a coworker. Both confirmed clear incoming and outgoing audio without interruptions. No system restart was required.

**Status:** Resolved — Closed in simulation.

**Learning reflection:** Microphone is input; speakers are output. Application settings may differ from operating system settings. Do not repeatedly troubleshoot a component that has been confirmed working without new evidence.

## HD-033 — Shared network printer offline configuration

**Employee:** Patricia Wilson | **Department:** Human Resources | **Environment:** Windows 11, HR-Printer-01 shared network printer

**Issue:** Three documents remained in the user's print queue. A coworker could print successfully to the same printer.

**Root Cause:** Use Printer Offline was enabled on the user's local print queue. The reason the setting was enabled was not established.

**Resolution:** Verified coworker printing and the user's connectivity to company resources. Reopening settings and restarting Windows after saving work did not help. Guided the user to disable Use Printer Offline. Printer returned to Ready status and existing print jobs resumed. No print jobs were cancelled.

**Verification:** User collected and confirmed that all three original documents printed completely and correctly. A Windows test page printed successfully; printer remained Ready and queue was empty.

**Status:** Resolved — Closed in simulation.

**Learning reflection:** Determine issue scope, inspect configuration before cancelling jobs or restarting, and verify physical output as well as queue state.

## HD-034 — Shared folder access denied after team transfer

**Employee:** Daniel Thompson | **Department:** Finance — Financial Reporting | **Environment:** Windows 11, Active Directory
**Simulated access request:** AR-2026-0842

**Issue:** User received Access Denied when opening the MonthlyReports shared network folder, preventing completion of the monthly report. User had transferred from Accounts Payable to Financial Reporting within Finance.

**Root Cause:** Account was missing Finance-FinancialReporting security group membership required for the requested folder access.

**Resolution:** Verified identity via the approved simulated process and investigated read-only group membership. Initially no documented new access approval was found. Manager and resource owner approvals and security review were subsequently recorded. Escalated to Tier II Active Directory Administration because Level I had read-only administrative privileges. Tier II added the authorized group membership and confirmed directory replication; previous group access was not restored. Guided the user to save work, sign out of Windows and sign back in.

**Verification:** User accessed the folder and read the report. Used an approved, non-sensitive test document to make a small change, save, reopen and verify persistence. No production financial data was modified for testing in the scenario.

**Status:** Resolved following Tier II escalation — Closed in simulation.

**Learning reflection:** Identity verification is distinct from authorization. Group membership is distinct from effective file permissions. Implement approved changes only within delegated authority and verify practical access using an approved test document.

## HD-035 — Credential phishing and potential account compromise

**Employee:** Elizabeth Parker | **Department:** Purchasing | **Environment:** Windows 11, Microsoft 365
**Simulated security incident:** SEC-2026-035

**Issue:** User received an email impersonating IT and clicked a suspicious link to a Microsoft-looking sign-in page. Entered username and password but did not approve an unexpected MFA request. Reported the incident promptly.

**Root Cause:** Credential phishing through a fraudulent sign-in page. The security team confirmed a suspicious external sign-in attempt; successful unauthorized sign-in was not observed in the initial review. Endpoint compromise was not determined.

**Resolution:** Reassured the user without blame, instructed her not to interact further with the suspicious page or unexpected MFA requests, verified identity, preserved the email and escalated promptly to Information Security. Under Security's instructions, the user reset her password through the approved company portal on an approved secure workstation, keeping credentials private. Information Security revoked existing sessions, blocked the phishing website and reviewed sign-in logs. Original laptop remained under investigation.

**Verification:** User signed in successfully from the approved workstation with the new password and completed expected MFA initiated by her own legitimate sign-in. Outlook and required purchasing applications were accessible. Advised her to leave the original laptop untouched until cleared by Security and report further suspicious activity.

**Status:** Escalated to Information Security — Initial containment completed and alternative business access restored; endpoint and security investigation remain open. Not marked as fully resolved.

**Learning reflection:** MFA denial does not undo credential exposure. Account containment, business continuity and incident closure are distinct. Do not test new credentials on a potentially compromised device.

## Day 7 summary

Five coached simulations completed and documentation reviewed. Four scenarios resolved, including one following Tier II escalation; one remained escalated for ongoing Security investigation.

**Cumulative training progress: 35 of 50 simulated tickets (70%).** Next: Day 8 — HD-036 through HD-040.

Key practices: customer reassurance, scope assessment, least-disruptive troubleshooting, two-way functional checks, least privilege, authorized change, escalation, evidence preservation and accurate ticket status.
