# Privileged Access Standard   v1.0 · Owner: IAM lead

## Privileged roles (source of truth for detections R1 and R2)
| Plane | Role | Tier |
|-------|------|------|
| Entra | Global Administrator, Privileged Role Administrator, Privileged Authentication Administrator | Tier 0 |
| Entra | User Administrator, Authentication Administrator, Helpdesk Administrator, Application Administrator, Cloud Application Administrator | Tier 1 |
| Azure | Owner, User Access Administrator, Role Based Access Control Administrator (any scope) | Tier 0 |

## Rules
- PA-1 No standing Tier 0 assignments except two break-glass accounts. Target state: eligible through PIM (needs Entra ID P2; not licensed in the lab, see exception EX-001).
- PA-2 Every privileged grant has an approved change (or PIM request) reference.
- PA-3 Tier 0 grants require two approvers; Tier 1 require one approver who is not the requester.
- PA-4 Privileged grants are time-limited: max 8 hours for activation, 30 days for project assignments, then reviewed.
- PA-5 Break-glass accounts are excluded from Conditional Access and alerted on any sign-in.
- PA-6 Direct Owner assignments at subscription scope are audited by Azure Policy (guardrails/).

## Exception register
| ID | Rule | Reason | Compensating control | Risk owner | Expires |
|----|------|--------|----------------------|------------|---------|
| EX-001 | PA-1 PIM | No Entra ID P2 in lab | Detections R1/R2 plus change reference check | Vincent Chinedu | 31 Mar 2027 |
| EX-002 | PA-3 separate approver | Single-person lab | Post-implementation review on every ticket | Vincent Chinedu | 31 Mar 2027 |
| EX-003 | PA-1 no standing Tier 0 | Lab admin account holds standing Owner and Global Administrator; no PIM licence; subscription ends in about 29 days | MFA on the account; weekly privileged access review; R1/R2 alerting from 28 Dec | Vincent Chinedu | 24 Jan 2027 |
