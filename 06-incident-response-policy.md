# POL-IR-001: Incident Response Policy

| Field | Value |
|---|---|
| **Policy ID** | POL-IR-001 |
| **Title** | Incident Response Policy |
| **Version** | 1.0 |
| **Status** | Active |
| **Owner** | Vince-SecOperations |
| **Approver** | Vince-SecOperations (single-operator lab: self-approval under EX-002, compensated by post-incident review) |
| **Effective date** | 2026-12-30 |
| **Next review** | 2027-12-30, or sooner after any P1 incident or emergency change raised under this policy |
| **Applies to** | The lab Microsoft 365 tenant, its Azure subscription and every system in scope of the SOC SOPs |
| **Implemented by** | SOP-001 Alert and Incident Triage, SOP-002 Containment, SOP-003 Eradication, Remediation and Recovery ([SOC-Portfolio/00-Lab-Setup-and-SOPs](https://github.com/Vince-SecOperations/SOC-Portfolio/tree/main/00-Lab-Setup-and-SOPs)) |
| **Related** | [03 Change management procedure](03-change-management-procedure.md), [05 RACI and decision rights](05-raci-and-decision-rights.md), exception register (this repository) |

---

## 1. Purpose

This policy establishes who may declare a security incident, what authority a declared incident confers, and where incident authority ends and change management begins.

It exists so that the SOC can stop an attacker in minutes without bypassing governance, and so that every action taken under that authority remains accountable afterwards.

## 2. Scope

- **In scope:** suspected and confirmed security incidents affecting identities, endpoints, cloud workloads, SaaS applications, email and network in the environment; containment, eradication and reconciliation of precautionary actions; the boundary between incident work and change work.
- **Out of scope:** service incidents with no security cause (IT service management), invocation of business continuity (the continuity plan), and permanent changes to the environment (the change management procedure), except where this policy says otherwise.

## 3. Policy statements

### 3.1 Declaring an incident

1. An analyst at any level may open an incident. An incident is declared when SOP-001 records a true positive, escalates a suspected true positive, or an SOP-002 entry trigger is met.
2. Declaration activates the authority in this policy immediately. It does not wait for a meeting, a ticket in another system or a management decision.
3. Every declared incident has a named IR lead. Every P1 incident, and every incident that touches a Tier 0 asset, also has a named incident commander.

### 3.2 Containment and eradication are incident authority

1. Containment, eradication and reconciliation actions taken under a declared incident are authorised by this policy. They **shall not** be submitted for change advisory approval and **shall not** wait for a change window.
2. That authority is limited to the authority matrix in SOP-002 §7. The matrix is a ceiling, not a target: the analyst takes the narrowest action that closes the attacker's path.
3. **Rationale.** The risk being managed is the attacker's activity, not the change. Waiting for change approval while an attacker holds access transfers that risk to the organisation without reducing it.

### 3.3 Pre-authorised actions

1. Actions marked ✅, 🔔 or 🟡 in SOP-002 §7 are pre-authorised by this policy.
2. In ITIL terms these are **standard changes**: lower risk than not acting, repeatable, documented in SOP-002 and approved in advance, so no per-instance change approval is required.
3. 🟡 actions need an incident-internal approval from L2/L3 or the IR lead. That approval is recorded in the incident, not in the change register.
4. SOP-002 §7 is the catalogue of pre-authorised actions. Adding an action to it, or lowering the approval an action needs, is a revision of SOP-002 made outside an incident and reviewed under §7 of this policy. It is never done during an incident.

### 3.4 Emergency changes

1. Actions marked 🔴 in SOP-002 §7, and any containment or eradication action whose blast radius exceeds the matrix, are executed as **emergency changes**.
2. Approval by the incident commander and the accountable asset or business owner constitutes the emergency approval. It may be given verbally or in the out-of-band incident channel, and is recorded in the incident at the time it is given.
3. The emergency change record is completed within **2 business days** of execution and references the incident.
4. Where the activity is historic and the SOC is scoping first, the emergency change is raised during scoping, so that approval is in place before the coordinated containment window opens.
5. Emergency changes raised under this policy may proceed during a change freeze.

### 3.5 The boundary with change management

Every action is tested against one rule:

> **Cutting the attacker's access, or removing what the attacker added, is incident work. Changing how the organisation's own environment is configured is change work, even when an incident prompted it.**

| Phase | Governed by | Examples |
|---|---|---|
| **Containment** | This policy (SOP-002) | Revoke sessions; isolate a device; remove an attacker-added role assignment, authentication method or OAuth grant; block an exact indicator |
| **Eradication** | This policy (SOP-003) | Remove attacker persistence, tooling and attacker-created accounts; reset compromised credentials |
| **Reconciliation** | This policy (SOP-002 §8.4) | Release precautionary isolation; re-enable an account once authorisation is confirmed |
| **Remediation** | Change management | Patch the weakness that was exploited; correct the misconfiguration the attacker used |
| **Hardening** | Change management | Enforce phishing-resistant MFA for administrators; restrict VM extensions with Azure Policy; extend logging; add or tune detections |
| **Recovery** | Change management, against the SOP-003 recovery criteria | Rebuild or restore systems; return a service to production; restore data |

1. Remediation and hardening identified during an incident **shall not** be carried out under incident authority. They are raised as change follow-ups from the incident record or the post-incident review.
2. Tier 0 eradication actions with environment-wide effect, for example resetting the krbtgt account twice, follow the Tier 0 route as emergency changes even though they are eradication.

### 3.6 Liveness sets the timing

The four judgements handed over by SOP-001 stay separate. Stage sets urgency, authorisation sets the verdict, liveness sets the order, and the access path decides whether containment is needed at all.

| SOP-001 handover | What happens | Approval for 🔴 actions |
|---|---|---|
| **Live, access path open** | Contain now within the matrix | Emergency approval given at execution; change record completed afterwards |
| **Historic, access path open** | Scope first; contain in one coordinated window no later than the SOP-001 timebox | Emergency change raised during scoping and approved before the window opens |
| **Access path proven closed** | No containment | None for containment; remediation and hardening follow as normal changes |

None of these removes the requirement to record and review every action.

### 3.7 Temporary controls

Long-term containment controls are reviewed at incident closure. Any control still required is converted into a normal change within **5 business days** of closure, or removed. A temporary control does not become permanent configuration by default.

### 3.8 Records

1. Every action taken under this policy is recorded in the incident with its UTC time, operator, target, authority basis (matrix entry, incident approval or emergency change reference) and result, using the SOP-002 §14 record.
2. The incident record is the audit trail for every action taken without a change record. An action that cannot be shown in the incident record is treated as unauthorised.

### 3.9 Limits of incident authority

Incident authority does not permit:

- irreversible or destructive actions before a confirmed true positive and the approvals in SOP-002 §7;
- disabling break-glass or security-tooling identities through the standard SOC workflow;
- mass action above the threshold in SOP-002 §7.3 without incident commander approval;
- overriding a legal hold, contractual obligation, regulatory duty or client rules of engagement;
- acting in any tenant other than the affected one (SOP-002 §13).

Urgency does not widen authority. Where authority is absent or unclear, the analyst escalates with the recommended action, the evidence and the business impact.

### 3.10 Post-incident review

1. A post-incident review is completed for every P1 and P2 incident, and for every incident that used an emergency change.
2. The review lists every action taken without a change record and confirms each sat inside the matrix. An action outside the matrix without an emergency change is recorded as a deviation and entered in the exception register.
3. The review produces the remediation and hardening change follow-ups, each with an owner and a target date.

## 4. Roles

| Role | Responsibility under this policy |
|---|---|
| **Analyst (L1 to L3)** | Declares incidents; executes pre-authorised actions within the matrix; records every action |
| **IR lead** | Approves 🟡 actions; owns the incident record and the containment plan |
| **Incident commander** | Approves 🔴 actions jointly with the asset owner; owns P1 and Tier 0 incidents; chairs the post-incident review |
| **Asset or business owner** | Co-approves 🔴 actions; accepts service impact; owns restoration decisions |
| **Change approver** | Receives emergency change records; approves remediation, hardening and recovery changes |
| **DPO, legal and privacy** | Owns notification decisions when personal or regulated data may have left organisational control |

## 5. Lab application

In this single-operator lab, the analyst, IR lead, incident commander, asset owner and change approver are one person. Self-approval is permitted under exception EX-002 and is compensated by a published post-incident review. Standing Tier 0 administrative access in the lab is covered by EX-003.

In an enterprise these roles are held by different people. The separation between the person who executes an action and the person who approves it is a control in its own right, and this lab does not claim to demonstrate it.

## 6. Exceptions

Exceptions are raised in the exception register with an owner, compensating controls and an expiry date. An exception does not retrospectively authorise an action outside SOP-002 §7. It records that one occurred and how the resulting risk was handled.

## 7. Review

This policy is reviewed annually, after any P1 incident, after any emergency change raised under it, and whenever SOP-002 §7 changes. Changes are made by pull request in this repository under a change issue; the merged pull request and the closed issue together form the approval record.

## 8. Related documents

- [SOP-001, SOP-002 and SOP-003](https://github.com/Vince-SecOperations/SOC-Portfolio/tree/main/00-Lab-Setup-and-SOPs): triage, containment, and eradication, remediation and recovery procedures
- [03 Change management procedure](03-change-management-procedure.md): normal, standard and emergency changes
- [05 RACI and decision rights](05-raci-and-decision-rights.md)
- Exception register (this repository)
- [NIST SP 800-61 Rev. 3: Incident Response Recommendations and Considerations for Cybersecurity Risk Management](https://csrc.nist.gov/pubs/sp/800/61/r3/final)
- ITIL 4 Change Enablement practice: standard, normal and emergency change types

---

## Revision history

| Version | Date | Author | Change |
|---|---|---|---|
| 1.0 | 2026-12-30 | Vince-SecOperations | Initial release. Establishes incident authority for containment, eradication and reconciliation; defines the boundary with change management; maps pre-authorised SOP-002 actions to standard changes and 🔴 actions to emergency changes; ties approval timing to liveness. |
