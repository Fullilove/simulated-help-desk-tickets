# Day 8 — Cloud Synchronization, Endpoint Security and Remote Access

December 24, 2026 | Yueh Hua Fullilove (Grace) | Simulated Level I Help Desk training

**Training disclosure:** These five fictional, text-based scenarios were completed with coaching and feedback. Names, identifiers, system records, approvals and outcomes are illustrative. No production systems were accessed. The portfolio demonstrates troubleshooting reasoning, user communication, documentation, escalation and security awareness in simulation, not professional IT employment or independent enterprise administration.

## HD-036 — OneDrive synchronization paused

**Employee:** Emily | **Department:** Human Resources | **Environment:** Windows 11, OneDrive

**Issue:** A coworker could not see the employee's latest document updates in the shared OneDrive folder.

**Root Cause:** OneDrive synchronization was paused on the employee's workstation. The reason synchronization was paused was not established.

**Resolution:** Confirmed network connectivity and compared the document version using an authorized spare company device. A non-sensitive test document helped establish that new changes were not reaching the cloud. Inspected OneDrive settings and resumed synchronization. No restart was required.

**Verification:** The coworker refreshed the shared folder and opened the updated document. The test document synchronized, and the employee checked the local folder and cloud view again. Updated files remained accessible; no data loss was reported.

**Status:** Resolved — Closed in simulation.

**Learning reflection:** Distinguish local file changes from cloud synchronization. Use a non-sensitive test file and verify the recipient's access as well as the sender's view.

## HD-037 — PDF editor installation requires administrator authorization

**Employee:** Daniel | **Department:** Accounting

**Issue:** Employee needed to edit and combine PDFs for financial reporting but encountered an administrator credential prompt when attempting to install a downloaded editor.

**Root Cause:** No approved formal software request or administrative installation authorization was in place. The prompt reflected the expected privilege boundary, not a defect.

**Resolution / Actions Taken:** Verified the employee's identity according to the simulated process. Advised against unauthorized installation or use of administrator credentials. Coordinated with the employee's manager Karen and Endpoint Support. The manager was directed to submit a formal software request through the internal service portal. Tier II confirmed the authorized deployment process and an approved, licensed Accounting workstation as a temporary alternative. The employee was instructed to use only existing permissions and his own company account. The downloaded installer was not executed further; any assessment or deployment belongs to authorized IT staff.

**Verification:** Employee signed in on the approved workstation, opened Adobe Acrobat Pro, and confirmed access to authorized documents. Successfully edited, combined and saved a non-sensitive sample PDF. Temporary capability was restored; deployment to the original laptop was not yet verified.

**Status:** Escalated to Tier II — Open, pending approval, authorized deployment and verification.

**Follow-up:** Confirm approval and deployment outcome, then verify the application on the employee's assigned laptop before closing the request.

**Learning reflection:** Least privilege, software licensing and change authorization protect the organization. Providing a verified temporary workaround does not make a pending software request complete.

## HD-038 — Browser certificate warning caused by incorrect date

**Employee:** Sarah | **Department:** Procurement | **Environment:** Windows, company purchasing portal

**Issue:** Browser displayed “Your connection isn't private.” Exact error: `NET::ERR_CERT_DATE_INVALID`.

**Root Cause:** The affected laptop's system date was one year behind (December 24, 2025 instead of December 24, 2026). The underlying cause of the incorrect clock remained subject to separate investigation.

**Resolution:** Confirmed that another authorized company device accessed the official portal without the warning. Asked the employee not to bypass the warning, install certificates or enter credentials on the affected site. Provided the observed error and clock information to the Security Analyst. With Security's guidance, opened Windows Settings > Time & language > Date & time > Additional settings and selected Sync now. Verified the correct date, time and time zone.

**Verification:** Refreshed and retested the official portal. The HTTPS connection displayed normally and no certificate warning returned. Only after this check, the employee signed in with her own authorized account and confirmed she could access purchase orders and review a saved draft. System date, time and time zone remained correct. No certificate warning was bypassed or unauthorized certificate installed.

**Status:** Resolved — Help Desk ticket closed in simulation after Security coordination. Separate investigation into why the clock was incorrect is distinct from this ticket.

**Learning reflection:** Certificate validity is assessed against the client clock. Compare the affected device with an authorized known-good device; do not assume that a warning is harmless or override it.

## HD-039 — Personal USB drive blocked by endpoint policy

**Employee:** Robert | **Department:** Marketing

**Issue:** Employee attempted to transfer company files to a personal USB drive for an upcoming presentation. The drive was recognized, but the file transfer was blocked.

**Root Cause:** Endpoint Support confirmed intentional removable-storage write restrictions. The policy operated as designed; no USB hardware failure was established.

**Resolution:** Explained that company files must be handled using authorized storage and approved access methods. No policy changes or workaround to the restriction were attempted. Guided the employee to an authorized conference room computer and the company's internal SharePoint library. Employee safely disconnected the personal USB drive. Consulted Endpoint Support about company-approved encrypted removable storage and authorization requirements.

**Verification:** Employee signed in using his own company account, accessed the authorized SharePoint library, opened the presentation and supporting documents, and verified the presentation on the conference room computer. No company files had been copied to the personal drive; policy remained intact.

**Status:** Resolved — Closed in simulation.

**Learning reflection:** A security control is not necessarily a malfunction. Identify the legitimate business need and offer an approved alternative without weakening the control.

## HD-040 — Mapped network drive unavailable while VPN disconnected

**Employee:** Amanda | **Department:** Operations | **Environment:** Windows 11, remote work, mapped S: drive

**Issue:** Employee could not access the internal S: drive; File Explorer showed a red X and a network path error. Internet and cloud applications were available.

**Root Cause:** The company VPN was disconnected, so the remote workstation could not reach the internal network share.

**Resolution:** Inspected the mapped drive and distinguished internet connectivity from access to internal resources. With coaching, checked the company VPN before attempting disruptive or unnecessary changes. Guided the employee to connect using the authorized VPN application and her own authentication. Refreshed File Explorer with F5 and reopened S:. Router power cycling, remapping and laptop restart were considered during troubleshooting but were not required.

**Verification:** Red X disappeared. Employee opened S:, viewed the authorized Operations folders, and opened the latest operations report. Repeated the File Explorer refresh and access check. VPN remained connected; no network errors reappeared.

**Status:** Resolved — Closed in simulation.

**Learning reflection:** Working internet and cloud applications do not prove access to an internal SMB share. Check the VPN first when a remote user cannot reach a mapped internal drive.

---

## Day 8 results

| Ticket | Result |
| --- | --- |
| HD-036 | Closed — OneDrive synchronization resumed |
| HD-037 | Open — Tier II software request; temporary approved workaround verified |
| HD-038 | Closed — system time corrected with Security guidance |
| HD-039 | Closed — authorized SharePoint alternative; USB policy retained |
| HD-040 | Closed — corporate VPN reconnected |

**Progress:** 40 of 50 fictional coached simulations completed (80%). Four Day 8 cases closed; one remains open in the simulated escalation workflow. Completion of a learning exercise does not imply closure of its fictional incident.

**Next training:** Day 9 — HD-041 through HD-045.

**Portfolio:** https://github.com/Fullilove/simulated-help-desk-tickets
