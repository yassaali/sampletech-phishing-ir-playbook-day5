# SampleTech Phishing Incident Response Playbook

**LogicFast Cybersecurity Internship — Day 5**  
**Scenario:** An employee reports, “I clicked the link and entered my password.”  
**Purpose:** Give SampleTech's Employee, IT Lead, Manager, and Owner a calm, ordered response. This is a proposed playbook for the scenario, not a statement that an incident occurred or that SampleTech uses any particular product.

## 1. Severity Levels & Classification

Use the highest level supported by current evidence. Reassess as facts change. A message being reported without interaction does not by itself establish account compromise.

| Severity | Classification guide | One example incident |
| --- | --- | --- |
| **Low** | Suspicious message or link is reported; no link opened, credentials submitted, attachment run, or account/device impact is indicated. | An employee reports a suspicious email and confirms they did not click its link. |
| **Medium** | A link was opened or an attachment interacted with, but there is no indication that credentials were submitted, code ran, or an account/device was accessed. Verify before raising or lowering severity. | An employee opened a suspicious sign-in page but did not enter information and closed it. |
| **High** | Credentials were submitted, or other evidence indicates likely unauthorized access to one account; scope and impact are not yet established. Prioritize immediate account containment and investigation. | **The stated scenario:** an employee clicked a phishing link and entered their password. This is **High** because the credential is confirmed exposed and could enable an active account takeover, even though unauthorized use and wider impact are not yet confirmed. |
| **Critical** | Evidence indicates active or broad compromise, material impact, or access affecting multiple accounts or sensitive data; urgent leadership coordination is required. | Sign-in/audit evidence confirms the stolen account was used to access sensitive data and send phishing messages to multiple employees. |

**Initial classification for this report: High — confirmed credential compromise with potential active takeover.** Do not call it a confirmed account takeover or data breach unless evidence supports that conclusion.

## 2. Incident Response Playbook Phases & Role Ownership

Follow the phases in order. **Every action below has one accountable owner role.** IT Lead may use the available identity, email, endpoint, and audit controls; if a named control or log is not available, record that limitation and escalate to Owner rather than silently skipping the risk.

### Phase 1 — Preparation

- **IT Lead:** Maintain a known-good route for urgent reporting and a way to reach the identity and email administrators; document how to disable an account, revoke sessions, reset credentials, inspect forwarding rules, search mail, and export relevant audit logs for the services SampleTech actually uses.
- **Owner:** Ensure IT Lead has authority to contain an account promptly and to request the necessary provider or administrator support.
- **Manager:** Make sure employees know to report suspected credential submission promptly and without fear of blame.
- **Employee:** Know how to contact IT Lead or Manager using a trusted route that is not the suspicious message or link.

### Phase 2 — Detection / Reporting

- **Employee:** Tell IT Lead (or Manager if IT Lead is not immediately reachable) that a password was entered; provide the approximate time, device, account, and any visible page or prompt. Do not send the password.
- **Employee:** Stop interacting with the page and do not approve unexpected sign-in or multi-factor prompts. Leave the email and browser/device state intact for IT inspection.
- **Manager:** Pass the report to IT Lead promptly, share only the facts provided, and avoid blame or claims about impact.
- **IT Lead:** Record report time, reporter/account, reported click and credential-entry time, message details, device, and observed prompts; classify initially as **High** and open an incident record.
- **IT Lead:** Ask whether the employee reused that password elsewhere and whether they entered any other information; record the answer without collecting the secret. Treat other accounts as in scope only if evidence or the employee's report supports it.

### Phase 3 — Containment

- **IT Lead:** **First disable or lock the affected account** to block new authentication; record the action and time. If the control is unavailable, contact the authorized identity administrator or provider immediately and escalate to Owner.
- **IT Lead:** Revoke the account's active sessions, refresh tokens, and remembered sign-ins using available controls; record completion or any limitation. Disabling alone may not end sessions already issued.
- **IT Lead:** Preserve the original email with full headers and initial sign-in/audit evidence before cleanup; then inspect mailbox rules, forwarding destinations, and delegates for unauthorized changes. Record and preserve suspicious settings before removing them.
- **IT Lead:** Search all available mailboxes for the same sender, subject, URL, and message identifiers; record matching recipients and delivery status. Do not assume the report is isolated.
- **IT Lead:** After disable/lock and session revocation, initiate a password reset through a known-good route. Require a new unique password; if the employee confirms reuse elsewhere, have them change those affected credentials through their legitimate services. Never ask the employee to disclose passwords.
- **Employee:** Stop using the affected account until IT Lead confirms it is safe; report any new authentication prompt or suspicious message through a trusted channel.
- **Manager:** Help IT Lead reach the employee and coordinate work coverage without asking the employee to investigate or delete evidence.
- **Owner:** Make timely containment decisions if IT Lead reports that access cannot be blocked or the incident appears to be expanding.

### Phase 4 — Eradication

- **IT Lead:** Remove unauthorized mailbox rules, forwarding, delegates, or other persistence only after recording their details and preserving relevant evidence.
- **IT Lead:** Review available authentication, mailbox, and audit logs for unfamiliar sign-ins, suspicious message sends, permission changes, and access after the reported time; document time range, findings, and gaps.
- **IT Lead:** Identify and remove or block the phishing message, sender, and URL using available mail controls after preserving the original and identifying recipients; document actions taken.
- **IT Lead:** If evidence indicates malicious software or device changes, isolate the affected device using available controls and inspect it before cleanup or reset; escalate if specialist support is needed.
- **Owner:** Approve external provider or specialist assistance when IT Lead identifies capability or evidence gaps that prevent a reliable scope assessment.

### Phase 5 — Recovery

- **IT Lead:** Confirm unauthorized rules/access are removed, active sessions are revoked, and available logs show no continuing suspicious activity before restoring account access.
- **IT Lead:** Restore the account only after the user completes a secure password reset and any available additional authentication checks; require fresh sign-in and verify the employee can work normally.
- **IT Lead:** Monitor available sign-in, mailbox, and audit activity for renewed suspicious behavior; record the monitoring period and any findings in the incident record.
- **Employee:** Use the account only after IT Lead confirms restoration; report unexpected prompts, sent messages, or access changes immediately.
- **Manager:** Confirm the employee can resume work and route any client or business impact to IT Lead and Owner.
- **Owner:** Decide, with Manager and IT Lead, whether evidence indicates client data may be involved and whether additional response or notification steps are needed. Do not infer client impact from credential entry alone.

### Phase 6 — Lessons Learned

- **IT Lead:** Build a timeline from the report, containment actions, evidence, and recovery; list confirmed facts separately from unknowns and record which controls/logs were unavailable.
- **Manager:** Hold a short, no-blame review with the employee and IT Lead to identify reporting friction and training or process improvements.
- **Owner:** Review impact, response decisions, and any client-notification determination with Manager and IT Lead; assign and track corrective actions.
- **IT Lead:** Update this playbook, reporting instructions, and relevant technical procedures based on evidence from the incident and tabletop; record an owner and due date for each improvement.
- **Employee:** Share what made the message convincing and whether reporting steps were clear; do not forward the phishing message broadly.

## 3. First-15-Minutes Checklist — Standalone Print Page

**Scenario:** Employee clicked a phishing link and entered a password. Follow in order; record the time and result of each action. Use a known-good administrative route.

### Minute 0–2 | Receive and stabilize

- [ ] **Employee:** Report the affected account, approximate click/entry time, device, and what was entered. Do not send the password.
- [ ] **IT Lead:** Start the incident record; classify **High**; note current time and a trusted callback route.
- [ ] **Employee:** Stop interacting with the page; do not approve unexpected prompts, delete the email, or reset/clean the device.

### Minute 2–5 | Block access first

- [ ] **IT Lead:** Disable or lock the affected account **before password reset**; record time and result.
- [ ] **IT Lead:** Revoke active sessions/tokens and remembered sign-ins; record time and result. Escalate immediately to Owner/authorized administrator if blocked.

### Minute 5–10 | Check for spread and persistence

- [ ] **IT Lead:** Preserve the original email with full headers and capture visible timestamps before moving or removing anything.
- [ ] **IT Lead:** Inspect and record mailbox rules, forwarding destinations, and delegates; preserve suspicious settings before removal.
- [ ] **IT Lead:** Search all available mailboxes for the sender, subject, URL, and message ID; record recipients and delivery status.

### Minute 10–15 | Preserve and secure recovery

- [ ] **IT Lead:** Export available sign-in, audit, and mailbox logs for the relevant time range; save with incident notes and access limited to responders.
- [ ] **IT Lead:** After account lock and session revocation, start a secure password reset via a known-good route; do not collect or reuse the old password.
- [ ] **IT Lead:** Tell Manager/Owner the confirmed facts, actions, unknowns, and any blocked step; keep the account disabled until checks support recovery.

**Why this order:** Disabling/locking blocks new sign-ins, while session revocation invalidates access that may already be authenticated. A password reset alone may leave existing sessions usable; contain those paths first, then reset through a trusted route.

## 4. Internal Communication Plan & Sample Staff Message

Share confirmed facts on a need-to-know basis. IT Lead coordinates updates with Manager and Owner; timing below is a response target, not a claim about prior SampleTech practice.

| Audience | When | What to communicate | Owner |
| --- | --- | --- | --- |
| **Management (Manager / Owner)** | Promptly after the initial report and after any material change | Initial classification, account-containment status, known facts, unknown scope, service limitations, decisions needed, and next update time. Do not present suspected access or client impact as confirmed. | **IT Lead** sends; **Manager/Owner** acknowledge and decide/escalate. |
| **All Staff** | When IT Lead confirms there is a relevant message or protective action for staff; update if findings change | How to report the specific message, avoid clicking/replying, preserve it, and not forward it. State only what is confirmed and where to report via a trusted route. | **Manager** sends wording approved with **IT Lead**; **Owner** approves broad incident statements. |
| **Affected Clients (if their data may be involved)** | After evidence review indicates their data may be involved and Owner has coordinated the appropriate response | Only verified facts relevant to the client, what is known/unknown about data, protective steps if supported, and the next update/contact route. Avoid premature assurances or speculation. | **Owner** decides and coordinates; **Manager** prepares; **IT Lead** supplies technical facts. |

**Sample all-staff message (send only if relevant):**

> We are reviewing a reported suspicious email. Please do not click its link or reply. If you received the message, leave it in your mailbox and report it to IT Lead through the usual trusted reporting route. We are checking the facts and will share an update if staff need to take action.

**Never say before facts are confirmed:** “We have been hacked”; that the account was definitely taken over or data stolen; a guessed number of affected people or clients; that the incident is contained or resolved without verification; or anything that blames the employee. Do not speculate on breach scope or promise an outcome.

## 5. Evidence Preservation Guide

**IT Lead owns collection and records who collected each item, when, from where, and where it is stored.** Preserve originals when possible, work from copies, retain timestamps/time zone, and restrict access to responders. Do not collect or store the employee's password.

### Preserve

- **Original phishing email:** Export/download the original message in its native format when available, including full headers, sender/recipient details, subject, message ID, timestamps, links, and attachments. Record mailbox and collection time. Preserve before quarantine or deletion.
- **Screenshots:** Capture the message, suspicious page, and relevant prompts with the full screen and visible date/time where practical. Do not revisit the phishing link to recreate a screenshot. Note the capture time and device.
- **Identity and audit records:** Export available sign-in/authentication, session, password-change, audit, and permission-change logs for the time surrounding the report. Record the query/time range and export time.
- **Mailbox evidence:** Preserve rule/forwarding/delegate settings and relevant mailbox audit records before changing them. Save the all-mailbox search terms, time range, matching message identifiers, and recipient results.
- **Device and incident notes:** Record device identifier as available, reported sequence, observed prompts, containment actions, timestamps, decisions, and any evidence gaps. Preserve relevant device records before isolation, cleanup, or reset.

### Do NOT Delete or Clean Up

- **Employee:** Do not delete the email, empty Trash/Deleted Items, clear browser history/cache, close or reset the browser/device to “clean it,” or remove suspicious rules or messages yourself.
- **IT Lead:** Do not delete or quarantine the original before preserving its full headers and recording recipients. Do not remove suspicious settings until their details and relevant logs are captured.
- **Everyone:** Do not forward the message to colleagues or click the link again. Report it through a trusted route and leave evidence untouched until IT Lead instructs otherwise.

If evidence is at risk of disappearing, IT Lead records what is available and the limitation, preserves the highest-value originals first, and escalates to Owner for support.

## 6. 30-Minute Tabletop Exercise

**Purpose:** Test decisions and role handoffs without accessing, changing, or sending anything through a real system. Assign Employee, IT Lead, Manager, and Owner roles. Suggested pacing: 3 minutes to set roles, 5 minutes per question, and 2 minutes to capture actions.

1. **Minute 0:** An employee says, “I clicked the link and entered my password,” but cannot recall the exact time. What do Employee and IT Lead ask or record first, and what initial severity is assigned?
2. **Minute 3:** IT Lead can lock the account, but the employee reports an unexpected sign-in prompt and the session-revocation control is temporarily unavailable. Who is contacted, what is the next containment step, and what must not happen before the password reset?
3. **Minute 8:** The original email may have reached other staff, and a forwarding rule looks unfamiliar. What evidence is preserved before any cleanup, and how does IT Lead check recipient scope?
4. **Minute 15:** Logs show a sign-in from an unfamiliar location after the reported click, but it is not yet clear what was accessed. What can be stated to Management and All Staff now, what remains unknown, and who approves a client message?
5. **Minute 25:** The account is reset and no further suspicious sign-in is currently visible. What verification is required before recovery, what monitoring and evidence gaps remain, and who owns each follow-up action?

**Close:** Record one playbook improvement, its role owner, and a due date. Do not test by sending phishing mail, clicking a live link, or changing any real account.
