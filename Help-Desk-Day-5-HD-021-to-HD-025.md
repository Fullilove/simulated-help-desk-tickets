# Help Desk Training — Day 5: Mobile Device Management and Support

**Date:** December 21, 2026  
**Learner:** Yueh Hua Fullilove (Grace)  
**Program:** 10-day Help Desk practice — 50 simulated tickets  
**Scope:** HD-021–HD-025  
**Portfolio:** https://github.com/Fullilove/simulated-help-desk-tickets

> Portfolio disclosure: These are fictional, coached role-play exercises, not production IT work, actual employee records, or independently performed Intune administration. Company policies, personnel, asset records and verification results are simulated. Procedures and management capabilities vary by organization and configuration. In a live environment, consult the employer's current knowledge base and authorized administrators.

## HD-021 — New employee smartphone provisioning

**Employee:** Jennifer Miller | **Department:** Human Resources | **Device:** Corporate-owned iPhone  
**Category:** Service request — Mobile device provisioning

- **Issue:** New employee needed access to company email, calendar and Teams before orientation.
- **Initial condition:** Assigned iPhone was not yet enrolled; employee had no registered MFA method. Employee asked whether to use her personal Apple Account.
- **Resolution / actions taken:** Verified identity, device assignment and manager approval. Reviewed the approved Apple Business Manager and Automated Device Enrollment (ADE) workflow into Microsoft Intune. Confirmed the displayed organization matched the employer. Guided corporate sign-in without requesting the employee's password or MFA codes. Explained MFA using a banking analogy. Escalated a Temporary Access Pass (TAP) request to the authorized IAM administrator, who issued it via an approved secure channel. Employee entered it privately, registered MFA and completed enrollment and application setup. No MFA policy bypass or unapproved account creation.
- **Verification:** Confirmed corporate authentication, MFA registration and test, Intune enrollment and compliance, Outlook send/receive, calendar invitation and Teams test meeting. Security policies applied.
- **Status:** Resolved — service request closed.

**Learning points:** Remote Management is a device-management enrollment function, not evidence that a human technician is actively controlling the phone. A corporate iPhone does not necessarily require a new Apple Account. Do not request passwords, verification codes or TAP values. A TAP is a time-limited credential issued under authorized policy; it is not a reason to turn off MFA.

## HD-022 — Mobile email synchronization

**Employee:** Michael Anderson | **Department:** Sales | **Device:** Corporate Android smartphone  
**Category:** Incident — Mobile application connectivity

- **Issue:** Outlook stopped receiving new emails; calls and ordinary SMS still worked. Customer email was urgently needed.
- **Root cause:** Employee had manually disabled both Wi-Fi and mobile data to conserve battery. Airplane mode was OFF. Outlook had no internet connection.
- **Resolution / actions taken:** Verified identity. Confirmed email worked on the company laptop, restoring immediate business productivity. Checked smartphone storage (82 GB free of 128 GB) and network settings. Identified Wi-Fi and mobile data were disabled. Guided connection to approved company Wi-Fi and refreshed Outlook. Avoided unnecessary reinstallation and device replacement.
- **Verification:** Confirmed approved Wi-Fi, internet connectivity, inbox synchronization and successful sending and receiving of a test email.
- **Status:** Resolved — ticket closed.

**Preventive guidance:** Use approved connections and company-authorized mobile data when away from the office. Follow company policies for public Wi-Fi and remote access. Ordinary calls and SMS may work without mobile internet; this does not establish application connectivity.

## HD-023 — Mobile compliance and Conditional Access

**Employee:** Sarah Thompson | **Department:** Finance | **Device:** Corporate iPhone  
**Category:** Incident — Compliance-based access restriction

- **Issue:** Outlook, Teams and corporate resource access were blocked by a device compliance notification.
- **Root cause:** Employee postponed an approved iOS update, leaving the device below the simulated organization's minimum OS requirement.
- **Resolution / actions taken:** Verified identity and reviewed the Intune compliance record. Identified the OS as noncompliant. Used the employee's approved company laptop for her budget meeting. Confirmed the approved update, adequate storage, approved Wi-Fi and available charger (battery was 24%). Guided installation and restart. After the update, compliance had not yet refreshed; guided the employee to request a device status check through Company Portal. Did not override the access policy or perform a factory reset.
- **Verification:** Confirmed OS update, Intune compliance reassessment, restored authorized access to Outlook, Teams and corporate documents, test email functionality, and successful meeting attendance on the laptop.
- **Status:** Resolved — ticket closed.

**Learning points:** Intune evaluates device compliance; Conditional Access may use that assessment to grant or block access. An installed update does not by itself prove compliance has been reassessed. Keep approved updates current within company deadlines. An alternate approved device can restore productivity while remediation proceeds.

## HD-024 — Lost company smartphone

**Employee:** David Wilson | **Department:** Project Management | **Device:** Corporate iPhone  
**Category:** Potential security incident — Missing corporate asset

- **Issue:** Missing iPhone with access to company email, documents, Teams and Microsoft Authenticator.
- **Initial condition:** Phone accidentally left underneath a restaurant table. Temporary loss of physical control; theft and unauthorized access were not established.
- **Resolution / actions taken:** Verified employee identity, asset assignment and last-known-use timeline. Last recorded Intune check-in was approximately 20 minutes before the support call; this did not establish location or possession. Documented and escalated immediately to Information Security while the employee searched safely. Authorized personnel activated Managed Lost Mode, confirmed remote lock, revoked corporate sessions and reviewed account activity. After physical recovery, authorized personnel assessed the device, confirmed recovery approval, disabled Lost Mode and restored approved corporate access. No remote wipe performed.
- **Verification:** Recovery of correct asset confirmed; no suspicious activity identified in the simulated assessment, not proof that unauthorized access was impossible. Security authorization obtained. Compliance, corporate authentication, MFA, Outlook, Teams and documents tested successfully. Security closure approval received.
- **Status:** Resolved — ticket closed following Information Security approval.

**Preventive education:** Secure company equipment and report loss immediately. Follow approved policies regarding personal photos and data on corporate devices, including transfer permissions. Recovery does not itself authorize reconnection or unlocking. Remote actions may be destructive or depend on the device connecting; the appropriate team determines containment and recovery.

## HD-025 — BYOD and app-only management

**Employee:** Emily Parker | **Department:** Marketing | **Device:** Personally owned Android smartphone  
**Category:** Service request — BYOD / Mobile Application Management

- **Issue:** Employee requested work Outlook and Teams on a personal phone and was concerned about privacy and possible full-device wiping.
- **Initial condition:** Employee needed approved setup instructions and clarification of privacy and access scope before accepting BYOD configuration.
- **Resolution / actions taken:** Verified employee identity and BYOD eligibility through approved IT records. Reviewed simulated company policy permitting Intune MAM without full-device enrollment. Explained MDM versus MAM and data separation. Guided installation of Company Portal (required in this scenario), Outlook and Teams from the official app store, corporate sign-in, MFA and app PIN setup. Explained app protection policies, restrictions against forwarding or copying company data into personal Gmail, Google Drive or unmanaged apps, and the need for authorization before home printing. Discussed selective corporate app-data removal during authorized offboarding; did not promise automatic removal or full-device wipe.
- **Verification:** Confirmed corporate authentication, MFA and app PIN; Outlook send/receive and Teams operation; app protection restrictions tested with approved nonsensitive test data; personal applications remained functional; employee understood privacy and data-handling policies. Full-device MDM enrollment was not performed.
- **Status:** Resolved — service request closed.

**Learning points:** In this simulated app-only configuration, full-device remote wipe is not available through MAM. Selective wipe targets protected corporate app data and may leave the applications installed. The organization's access to device or app information depends on the management configuration; verify privacy documentation before promising what is visible. Application PINs add protection but do not necessarily represent another MFA factor. Use hypothetical examples rather than disclosing other employees' incidents.

## Day 5 knowledge review

| Term | Meaning |
|---|---|
| BYOD | Bring Your Own Device: approved personal-device use for work. |
| MDM | Mobile Device Management: management of device settings, configurations and compliance within enrollment permissions. |
| MAM | Mobile Application Management: protection and management of corporate app data. |
| Microsoft Intune | Device and application management platform. |
| Apple Business Manager | Organization's Apple device assignment and administration service. |
| ADE | Automated Device Enrollment: approved enrollment workflow for organization-owned Apple devices. |
| IAM | Identity and Access Management. |
| MFA | Multifactor Authentication: authentication requiring different factor types. |
| TAP | Temporary Access Pass: time-limited credential issued through an authorized identity process. |
| Conditional Access | Access decisions based on configured signals and controls, potentially including device compliance. |
| DLP | Data Loss Prevention: controls helping prevent unauthorized disclosure or transfer of sensitive information. |
| Managed Lost Mode | Authorized management action for supported managed Apple devices; features depend on enrollment and device state. |
| Selective wipe | Authorized removal of protected corporate data from managed applications, rather than factory-resetting the device. |
| Defense in depth | Multiple complementary security controls to limit risk if another control fails. |

## Interview practice — answer aloud

1. A new employee cannot enroll a corporate iPhone because MFA is not registered. How do you help without disabling MFA?
2. A smartphone can make calls but Outlook does not sync. What do you check, and in what order?
3. A phone meets the new OS requirement but still shows noncompliant. How do you proceed?
4. An employee has lost a managed phone. What do you document, escalate and verify before closing?
5. An employee is concerned that BYOD management will erase personal photos. How do you explain the differences between MDM, MAM and selective wipe?

### Suggested answer structure

Verify identity and authorization → gather symptoms and scope → consult company policy → take least-disruptive approved action → escalate where permissions require → verify technical and security outcomes → document and educate.

### Coaching reminders

- Avoid guessing, sharing credentials, bypassing security controls or making privacy promises without checking policy.
- Separate initial findings and actions taken from verification of the final state.
- Record exactly what was confirmed and who performed authorized actions; do not record credentials.
- Avoid unnecessary factory resets, hardware replacement or software reinstallation.
- Restore productivity using approved alternatives while preserving security requirements.
- For simulated portfolio entries, distinguish actual learner practice from hypothetical administrative actions and results.

## Progress checkpoint

Day 5 completed: five simulated cases, all resolved in the exercise, including one security incident closed with authorized approval.

Overall: 5 of 10 training days and 25 of 50 simulated tickets (50%). 

Informal coaching assessments (with guidance): HD-021 95/100; HD-022 96/100; HD-023 94/100; HD-024 96/100; HD-025 95/100. Average 95.2%. These are not official certification or independent practical exam results.
