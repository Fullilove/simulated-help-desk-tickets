# Day 9 — Level I Help Desk Training Simulations (HD-041 to HD-045)

**December 25, 2026 | Christmas Day | Grace's IT Support Training Portfolio**

Five fictional, text-based, coached training exercises. These are not actual employment, production incidents, or independent enterprise administration. All employee, vendor and incident details are fictional.

## HD-041 — Microsoft 365 desktop applications display Unlicensed Product

**Issue:** Linda Mitchell (Human Resources; simulated asset HR-LT-026) could use Microsoft 365 Online, Outlook and Teams, but installed Word and Excel displayed **Unlicensed Product**. Her account and MFA worked normally; no recent password change.

**Diagnostic findings:** The affected account could access web applications. A Microsoft 365 license assignment change had occurred the previous day. Tier II Microsoft 365 administration confirmed that the user had been incorrectly reassigned from Business Standard to Business Basic.

**Root cause:** Incorrect Microsoft 365 license assignment; Business Basic did not provide the required desktop-app entitlement.

**Resolution / actions taken:**
- Verified user and asset information; documented affected applications and activation message.
- Escalated to the authorized Microsoft 365 administrator, who restored the authorized Business Standard license.
- Guided the user to save documents, close Office desktop applications, reopen Word, navigate to File > Account, and check activation using her own company account. No reinstall or password reset was required.

**Verification:** Desktop activation restored; user successfully edited and saved non-sensitive test documents.

**Status:** Closed — activation and functionality verified.

**Learning point:** Web access does not prove desktop license entitlement. Check account and service scope, and involve the authorized licensing administrator rather than reinstalling or changing entitlement independently.

---

## HD-042 — Excel macro security warning on an external workbook

**Issue:** Thomas Wilson (Accounting) opened a macro-enabled workbook sent by his manager, Karen. A yellow security warning stated that macros had been disabled, preventing automated calculations.

**Diagnostic findings:** Sender and business purpose were verified through known communication channels. The manager had received the workbook, `Quarterly_Financial_Report.xlsm`, from a fictional external vendor (Summit Financial Solutions); it had not been reviewed by IT.

**Root cause:** Security controls disabled macros in an unreviewed external workbook. The warning alone does not establish that the workbook is malicious.

**Resolution / actions taken:**
- Instructed the user not to enable content or bypass the warning.
- Escalated to Information Security with workbook name, vendor, delivery method and business purpose.
- Requested preservation of the original email and attachment and submission through the approved security reporting portal. No forwarding to other employees or uploading to public scanning services.
- Provided an approved SharePoint template as the temporary business workaround.

**Verification:** No macros enabled; evidence preserved and submitted through the approved portal; no uncontrolled sharing or public scanning; approved template working normally.

**Status:** Open — escalated to Information Security for review (simulated reference SEC-2026-042).

**Learning point:** Preserve evidence and follow approved processes. A business workaround restores productivity without bypassing controls; security review remains open.

---

## HD-043 — Microsoft Teams camera shows black video

**Issue:** Jessica Morgan could hear and see other meeting participants, but they could not see her camera video.

**Diagnostic findings:** The integrated camera was detected in Windows but its preview was black. Basic camera mode was tested without improvement; the physical privacy shutter was covering the webcam.

**Root cause:** Closed physical webcam privacy shutter.

**Resolution / actions taken:** Opened the physical shutter. Returned the temporary Basic camera mode test setting to its original state.

**Verification:** Windows camera preview showed the user; she rejoined Microsoft Teams, saw her own preview, and a coworker confirmed clear video. Audio remained functional.

**Status:** Closed — camera functionality verified.

**Learning point:** Check physical privacy shutters, connections and permissions before disruptive software or driver changes.

---

## HD-044 — Internal finance website fails to resolve on one laptop

**Issue:** David Reynolds (Finance; simulated asset FIN-LT-038, Windows 11) received `DNS_PROBE_FINISHED_NXDOMAIN` when opening `finance.example.com`. Outlook, Teams and other websites worked. A coworker could reach the same official URL.

**Diagnostic findings:**
- Confirmed problem scope was limited to the user's device and the affected hostname.
- `ipconfig /displaydns` showed a negative cache entry.
- `nslookup` using simulated internal DNS resolved the hostname to `10.20.5.25`.
- In this simulation, a cache flush attempt failed due to insufficient privileges.

**Root cause:** Stale negative DNS resolver cache entry on the affected laptop.

**Resolution / actions taken:** Escalated findings to Tier II Endpoint Support. The authorized technician established a remote support session and successfully ran `ipconfig /flushdns` with administrative privileges. No router restart or DNS server change was needed.

**Verification:** The employee regained access to the authorized financial reporting website and could resume his monthly report; Outlook and Teams continued working normally.

**Status:** Closed — access and productivity restored.

**Learning point:** Scope the problem before making changes. DNS lookup evidence can distinguish a local cache issue from a server-side name-resolution failure. Use authorized support for actions requiring elevated access.

---

## HD-045 — Credential phishing and unexpected MFA approvals

**Issue:** Elizabeth Carter (Finance; simulated asset FIN-LT-052) received three unexpected Microsoft Authenticator approvals after entering her company email and password on a fraudulent Microsoft 365 revalidation page. The first two were denied; the remaining request was subsequently denied.

**Root cause:** Credential phishing resulted in password exposure and suspicious authentication attempts. No successful unauthorized sign-in or endpoint compromise was confirmed in the initial review.

**Resolution / actions taken:**
- Verified the employee and affected company account; instructed her to deny unexpected MFA requests, stop using the potentially compromised account, and preserve evidence.
- Escalated to Information Security. Under Security's direction, she disconnected Wi-Fi and Ethernet, kept the original laptop powered on and isolated, preserved evidence, and remained available by phone. The spare laptop stayed unused until explicitly authorized.
- Security and Identity Administration coordinated account containment, password reset, session revocation, MFA review, malicious-site blocking and sign-in log investigation.
- After Security authorized the approved spare device, the user signed in to the official company Microsoft 365 portal with her new password privately and completed only the MFA request she initiated.

**Verification:** Account authentication and authorized access to Outlook, Teams, financial reporting portal and documents restored on the spare device. No unexpected MFA requests appeared during verification. Original laptop remained isolated.

**Status:** Open — escalated to Information Security (simulated reference SEC-2026-045). Account productivity restored; security investigation continues.

**Learning point:** Denying unexpected MFA is important but does not undo password exposure. Preserve evidence, follow Security-approved containment and account recovery, verify authorized access without sharing credentials, and keep the incident open until the responsible team completes its investigation.

---

## Day 9 results

| Ticket | Result |
| --- | --- |
| HD-041 | Closed — Microsoft 365 license restored |
| HD-042 | Open — security review of external macro workbook; approved workaround verified |
| HD-043 | Closed — physical camera shutter opened |
| HD-044 | Closed — DNS cache flushed by authorized Tier II |
| HD-045 | Open — Security investigation; account access restored on authorized spare device |

**Progress:** 45 of 50 fictional coached simulations completed (90%). Three Day 9 cases closed; two remain open in simulated escalation workflows. Completion of a learning exercise does not imply closure of its fictional incident.

**Next training:** Day 10 — HD-046 through HD-050.

**Portfolio:** https://github.com/Fullilove/simulated-help-desk-tickets

