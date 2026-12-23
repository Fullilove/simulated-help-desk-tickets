# Day 4 — Hardware and Software Inventory
December 21, 2026 | Grace Fullilove | Simulated Level I Help Desk training

These five fictional, text-based scenarios were completed with coaching prompts and feedback. No production systems were accessed, no real incidents were investigated, and all names, asset identifiers, system records and outcomes are illustrative. This portfolio demonstrates reasoning, communication, documentation and escalation practice, not professional employment or hands-on operation of enterprise consoles.

## HD-016 — Hardware inventory and asset assignment discrepancy
**Employee:** Rachel Morgan | **Department:** Human Resources | **Environment:** Dell Latitude 5450, Windows 11

- **Issue:** Replacement laptop asset tag IT-2026-0472 did not match assignment form IT-2026-0458.
- **Root cause:** Inventory Management reviewed deployment records and confirmed an incorrect replacement was delivered.
- **Resolution:** Verified identity; documented both tags; coordinated with Inventory Management. The previous company laptop IT-2024-0219 was confirmed authorized as a temporary workaround. Avoided unauthorized record changes or confidential data transfers. Inventory Management exchanged the replacement and updated its records.
- **Verification:** Correct tag IT-2026-0458 matched the assignment; inventory reconciliation confirmed. Employee signed in, tested Outlook send/receive, accessed authorized HR shared folder and PowerPoint orientation materials, and verified Teams camera and microphone. Incorrect laptop returned; previous laptop recorded as returned pending processing.
- **Status:** Closed — Resolved.

## HD-017 — Software inventory and deployment discrepancy
**Employee:** James Anderson | **Department:** Finance | **Environment:** Windows 11, managed laptop FIN-LT-083

- **Issue:** Adobe Acrobat Pro missing following hardware refresh; only Reader installed. Employee needed to edit and combine PDFs for a report due in two hours and considered an unapproved download.
- **Root cause:** Authorized software was not installed on the replacement device. Reason for deployment omission unconfirmed.
- **Resolution:** Verified identity, business need, active named-user license and installation authorization. Advised against the unapproved website. Guided installation through approved Microsoft Intune Company Portal; activated using the corporate account and user-initiated MFA. No administrator password or restart was needed in the simulation.
- **Verification:** Confirmed activation, opened and edited approved test PDFs, combined files, saved to authorized Finance share and reopened saved file. Employee could resume report work.
- **Status:** Closed — Resolved without Tier II escalation.

## HD-018 — Microsoft 365 license assignment and Excel activation
**Employee:** Linda Parker | **Department:** Marketing | **Environment:** Windows 11, Microsoft 365

- **Issue:** Desktop Excel displayed Unlicensed Product; editing disabled before a presentation. Outlook also requested sign-in.
- **Root cause:** Microsoft 365 Administration confirmed the desktop application license was inadvertently removed during a licensing group update. The recent password change was an initial clue, not the confirmed root cause.
- **Resolution:** Verified identity; reauthenticated Outlook successfully. Restarted and reauthenticated Excel without resolving activation. Reproduced the issue using Linda's own account on an approved spare laptop. Read-only licensing records showed the missing desktop apps entitlement. Used Excel for the web with her own corporate account as an approved workaround. Escalated to Microsoft 365 Administration, which restored the authorized license. Refreshed Excel authentication.
- **Verification:** Product Activated displayed; employee opened, edited, calculated, saved to approved SharePoint folder and reopened spreadsheet. Presentation preparation completed on time.
- **Status:** Closed — Resolved following authorized administrator intervention.

## HD-019 — Employee offboarding and equipment lifecycle management
**Employee:** Robert Thompson | **Department:** Operations | **Reference:** OFF-2026-0198

- **Issue:** Departing employee requested personal photograph retrieval and equipment-return guidance; considered copying everything to personal USB and factory resetting the laptop.
- **Outstanding issue:** Company smartphone MOB-2025-0089 left at home and not returned by scheduled deadline. Last working day was December 21.
- **Actions:** Verified identity and approved HR offboarding request. Advised against unauthorized transfers or factory reset. Authorized IT supervised personal photo retrieval and preserved company documents. Coordinated asset return and notified IT Asset Management and manager of outstanding smartphone. No false return record or unauthorized account extension.
- **Verification:** Laptop IT-2024-0318, dock, adapter, keyboard, mouse and encrypted company USB received and verified. Company documents preserved; personal photo retrieval supervised; account deactivation confirmed by Systems Administration. Sanitization assigned to authorized IT; smartphone outstanding.
- **Status:** Pending — Awaiting remaining equipment return. IT Asset Management to coordinate return December 22; verify asset ID and custody record before closing the return task. Sanitization tracked separately.

## HD-020 — Unauthorized software detection and endpoint security escalation
**Employee:** Michelle Davis | **Department:** Accounting | **Environment:** Windows 11, company laptop

- **Issue:** Slow performance, unwanted pop-ups and Windows Security warning following installation of a free PDF converter. Financial report due that afternoon.
- **Confirmed finding / suspected cause:** Unauthorized software identified and a potentially unwanted application (PUA) alert observed. Broader malware infection, initial infection mechanism, and data breach not established.
- **Actions:** Documented alert and escalated promptly to Information Security. Under the simulated company procedure the affected device was isolated from the network, left powered on and security evidence preserved. No file transfers, uninstall, restart or reconnection without security authorization. Information Security reviewed available account activity (no suspicious activity identified so far), approved the preceding day's SharePoint document and authorized a spare managed laptop with the employee's own corporate account.
- **Verification:** Security team confirmed network isolation and evidence preservation. Employee signed into approved spare laptop, opened approved SharePoint report and verified Excel functionality. Productivity restored, but original device not cleared.
- **Status:** Escalated — Open pending Information Security investigation, remediation and authorized recovery. Do not reconnect until security team approves.

## Interview review — practice aloud
1. **Asset tag mismatch:** Verify identity and collect physical identifiers; compare authorized records, coordinate with asset management, use an approved workaround, verify corrected assignment and user functionality, document.
2. **Missing licensed software:** Verify entitlement and business need, use approved deployment channel, corporate sign-in and MFA, test the functions the user needs and document.
3. **Unlicensed Office apps:** Check connectivity, correct account, recent changes and authentication; compare across approved devices; review licensing records, escalate if modification is outside authority; offer authorized web workaround; verify activation and functionality.
4. **Offboarding:** Follow authorized HR/manager request, preserve organizational data, protect credentials, record actual asset custody, coordinate with relevant teams and leave outstanding tasks pending.
5. **Suspected malware or PUA:** Gather essential information, follow approved incident response procedure, coordinate containment and preserve evidence; escalate promptly to security; use only security-approved alternative device and files. Distinguish restored productivity from incident resolution.

## Technical vocabulary
| Term | Meaning |
|---|---|
| ITAM / SAM | IT asset management / software asset management |
| Asset tag | Organization's equipment tracking identifier |
| Serial number | Manufacturer's hardware identifier |
| Asset reconciliation | Compare physical equipment and authorized inventory records |
| Hardware refresh | Scheduled replacement of equipment |
| Software entitlement | Authorized right to use an application |
| Named-user license | License assigned to a named user |
| Intune Company Portal | Approved application self-service in managed environments |
| MFA | Multifactor authentication; approve only requests matching one's initiated sign-in |
| Fault isolation | Narrow the scope of a problem by controlled comparisons |
| Offboarding | Authorized departure process |
| Data retention | Preservation of records according to policy |
| Data sanitization | Approved process for making data inaccessible |
| Deprovisioning | Removal of access or assigned resources |
| Chain of custody | Documented possession and transfer of an asset or evidence |
| PUA | Potentially unwanted application; not by itself proof of a broader compromise |
| Containment | Limiting spread or impact of a security incident |
| Eradication | Removing the identified threat under approved procedures |
| Recovery | Safely restoring systems and verifying functionality |
| Business continuity | Maintaining operations using approved alternatives |

## Training takeaways
- Verify before modifying inventory or granting access. Do not share credentials.
- Use approved deployment channels; a license is not the same as installed software.
- Symptoms following an account across devices can suggest a user-specific issue; investigate before declaring root cause.
- Protect data and preserve evidence according to company procedures; do not transfer potentially compromised files.
- Distinguish a confirmed cause from suspected contributors, and a workaround from permanent resolution.
- Respect least privilege and escalate with clear ownership. Do not mark an outstanding task as completed.

## Day 4 checkpoint
Five simulated exercises completed: three resolved; one equipment return pending; one security incident escalated and open. Overall portfolio: 20 of 50 planned cases. Next: Day 5 — Mobile device provisioning, HD-021 through HD-025.
