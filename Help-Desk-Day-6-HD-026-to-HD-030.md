# Help Desk Training — Day 6: Network, Identity and Security Support

**Date:** December 22, 2026  
**Learner:** Yueh Hua Fullilove (Grace)  
**Program:** 10-day Help Desk practice — 50 simulated tickets  
**Scope:** HD-026–HD-030  
**Portfolio:** https://github.com/Fullilove/simulated-help-desk-tickets

> Portfolio disclosure: These five fictional, coached role-play exercises demonstrate troubleshooting reasoning, user communication, escalation and documentation. No enterprise systems were accessed, no real employee records were used, and the administrative actions and verification results below are simulated. Follow the employer's approved procedures and permissions in a live environment.

## HD-026 — Repeated Active Directory account lockout

**Employee:** Kevin | **Department:** Accounting | **Environment:** Windows 11 laptop and company smartphone  
**Category:** Incident — Identity and authentication

- **Issue:** Employee experienced three account lockouts after a company-required password change, interrupting Outlook and shared-drive access.
- **Root cause:** The simulated IAM administrator confirmed repeated authentication attempts from the corporate smartphone using outdated credentials.
- **Resolution / actions taken:** Verified identity; reviewed previous technician's findings and recent password change. Identified a smartphone authentication notification. Temporarily powered off the phone to isolate the suspected source; unlocked the standard employee account using delegated Help Desk permissions. Tested the laptop first, with no further failed attempts during a 15-minute observation. Reconnected the phone and guided approved Outlook and Teams reauthentication with the updated password and MFA. No password or MFA code was collected.
- **Verification:** Confirmed Windows sign-in, access to the accounting shared drive, editing and saving the Excel report, Outlook send/receive on both devices and Teams on the phone. No further lockout or failed authentication was observed during the additional 20-minute test period.
- **Status:** Resolved — ticket closed following user confirmation.

**Learning points:** Differentiate logout from lockout. Identify the authentication source rather than repeatedly unlocking an account. Change one variable at a time. After approved password changes, refresh authentication on authorized devices and applications; do not enter credentials through unsolicited links.

## HD-027 — Corporate VPN connection failure

**Employee:** Patricia | **Department:** Human Resources | **Environment:** Company Windows 11 laptop, home router, corporate mobile hotspot  
**Category:** Incident — Remote connectivity

- **Issue:** Employee could not establish a corporate VPN connection from home; the application indicated the remote server was not responding.
- **Root cause:** Network Support and the internet provider confirmed that the newly installed home router's configuration blocked VPN traffic.
- **Resolution / actions taken:** Verified identity, Wi-Fi and public internet access. Confirmed corporate VPN service was operational and another remote worker could connect. Isolated the network path by connecting the same laptop to an approved company mobile hotspot; VPN and MFA succeeded. Provided the hotspot as a temporary workaround and escalated to Network Support. The internet provider corrected the router configuration with the employee's authorization. Did not reset the password, disable firewalls or change router security settings without approval.
- **Verification:** Employee saved work in an approved company location, restarted the laptop, reconnected to home Wi-Fi and the VPN, completed MFA, accessed the authorized HR application and saved work successfully. Connection remained stable in the simulated test.
- **Status:** Resolved — ticket closed following user confirmation.

**Learning points:** Wi-Fi association alone does not establish internet access. Use the same device and application with an alternate approved connection to isolate a network-path issue. A temporary workaround is not a permanent correction.

## HD-028 — Shared drive access denied following department transfer

**Employee:** Daniel | **Department:** Finance (previously Sales) | **Environment:** Windows 11, Active Directory, departmental file shares  
**Category:** Incident and authorized access change

- **Issue:** Employee could not access the Finance shared drive after a department transfer; previous Sales access remained active.
- **Root cause:** Active Directory group membership had not been updated to match the new role; Finance membership and its approval were initially missing.
- **Resolution / actions taken:** Verified identity; reviewed group membership and access request status. HR confirmed the transfer; the manager and appropriate data owners approved the specific changes. Under simulated delegated Help Desk authority, removed Sales-Shared-Drive membership, added Finance-Shared-Drive membership and retained Domain Users. Allowed changes to propagate; guided the employee to save work, sign out and sign in to refresh authentication. Did not copy another employee's permissions or retain unauthorized old access.
- **Verification:** Employee confirmed Windows sign-in, Finance drive access, and ability to open, edit and save the assigned report. Outlook and Teams remained functional. Access to the old Sales drive was denied as intended.
- **Status:** Resolved — ticket closed following user confirmation.

**Learning points:** HR transfer confirmation is not equivalent to data-owner authorization. Apply least privilege, role-based access control and separation of duties; prevent privilege creep. A Group Policy refresh alone does not necessarily refresh the user's existing security token.

## HD-029 — Microsoft 365 phishing email

**Employee:** Rebecca | **Department:** Administration | **Environment:** Company Windows 11 laptop, Outlook and Teams  
**Category:** Security incident reporting — Credential phishing

- **Issue:** Employee received a message impersonating IT support and threatening Microsoft 365 account suspension unless she verified her password within 30 minutes.
- **Root cause:** Information Security confirmed a phishing campaign using impersonation, urgency and a fraudulent credential-collection page.
- **Resolution / actions taken:** Advised the employee not to click links, open attachments, reply, disclose credentials or forward the email to coworkers. Confirmed no link click, download, credential submission or unexpected MFA approval was reported. Guided use of the approved phishing-reporting process and escalated to Information Security. In the simulation the team identified 14 other recipients, blocked the sender and URL, quarantined identified messages and issued a security awareness notification. Explained social engineering warning signs and independent verification through trusted channels.
- **Verification:** Security review detected no suspicious account activity; no credential disclosure was reported. Information Security authorized normal work and determined no password reset or device isolation was required at that time. Employee verified Outlook and Teams functionality.
- **Status:** Threat contained — Help Desk ticket closed with security authorization; broader campaign management remains with Information Security.

**Learning points:** A familiar logo or sender display name does not establish authenticity. A confirmed phishing attempt does not necessarily mean an account was compromised. Preserve evidence using approved reporting methods and follow Security's containment and recovery instructions.

## HD-030 — Multiple-user wired network outage

**Employees:** Thomas (Operations manager), Alex and colleagues | **Department:** Operations | **Environment:** Second-floor wired LAN, corporate Wi-Fi, mapped network drive  
**Category:** Shared infrastructure incident; linked workstation issue

- **Issue:** All 18 Operations desktops lost wired connectivity, disrupting access to applications, email and shared network drives shortly before a customer meeting.
- **Root cause:** The second-floor network switch lost power when its power cable was accidentally disconnected during maintenance. Network Support verified the cause.
- **Resolution / actions taken:** Verified caller identity, scope, connection type and business impact. Compared first-floor Ethernet, second-floor Ethernet and functioning corporate Wi-Fi; noted absent Ethernet link lights on multiple affected desktops. Suspected shared switch infrastructure and escalated. Network Support confirmed the switch was unreachable. Recommended company-issued laptops on approved Wi-Fi as a temporary workaround, subject to policy. Authorized network technician restored switch power. When 17 users recovered and Alex still had a disconnected mapped drive, treated it as a separate, linked workstation issue. Alex attempted to open the drive, saved work and restarted his workstation; no shared switch restart was needed. The precise workstation-level mechanism was not independently established.
- **Verification:** Network Support confirmed stable switch power, operational uplink, active ports and no additional alerts during testing. Alex verified Windows sign-in, Ethernet, shared-drive access and authorized file editing/saving, Outlook and Teams. Thomas confirmed all 18 employees were restored and the customer meeting was completed using the approved workaround.
- **Status:** Resolved — shared outage and linked workstation issue closed following technical and user confirmation.

**Learning points:** Assess impact and urgency, distinguish shared infrastructure from individual endpoints, and avoid restarting shared equipment unnecessarily. Verify service across the affected population before closure; a remaining individual problem can be tracked separately.

## Day 6 technical vocabulary

| Term | Meaning |
|---|---|
| Account lockout | Access temporarily blocked according to account security policy. |
| Fault isolation | Narrowing a problem by testing one component or variable at a time. |
| VPN | Virtual private network providing an authorized protected connection. |
| MFA | Multifactor authentication using distinct factor types. |
| Least privilege | Grant only access needed for authorized responsibilities. |
| RBAC | Role-based access control. |
| Privilege creep | Accumulation of permissions that are no longer necessary. |
| Security token | Authentication context containing identity and authorization information. |
| Phishing | Deceptive communication attempting to induce disclosure or unsafe actions. |
| Social engineering | Manipulation of people to bypass normal security judgment. |
| Network switch | Device connecting endpoints on a local network. |
| Link light | Indicator of physical network link state; not proof of end-to-end access. |
| Uplink | Connection from a network device to upstream infrastructure. |
| Business continuity | Maintaining essential operations through approved alternatives. |
| Incident escalation | Routing a problem to authorized personnel with appropriate scope, impact and evidence. |

## Interview practice — answer aloud

1. How would you investigate repeated account lockouts after a password change?
2. How would you isolate a VPN problem when home internet works but the corporate VPN does not?
3. How would you handle a new department's access request when an employee still has access to the previous department?
4. What would you do if an employee reported an urgent email requesting credentials, and how would your response differ if credentials were disclosed?
5. How would you prioritize and verify recovery from an outage affecting 18 employees when one workstation still has an issue?

## Progress checkpoint

Day 6: five coached simulated exercises completed. All five Help Desk tickets closed in the scenarios; the phishing campaign's wider response remains with Information Security. Overall: 6 of 10 training days, 30 of 50 planned simulated tickets (60%).

The Ollama desktop investigation was a separate real-world learning activity, not an enterprise Help Desk ticket. It is not included in the 30 simulated ticket count.
