# Change Management Procedure   v1.0 · Owner: Change Manager

## Change types
| Type | Meaning | Approval | Example |
|------|---------|----------|---------|
| Standard | Pre-approved, low risk, repeatable, has a written method | None per instance (template approved once) | Tuning a rule's threshold within agreed limits |
| Normal | Assessed individually | Change owner + CAB (or delegated approver if low risk) | New detection rule, privileged role test |
| Emergency | Needed now to stop harm | ECAB (2 people), retrospective review within 2 working days | Disabling a compromised admin, blocking an attacker IP |

## Risk assessment (impact x likelihood)
| | Likelihood Low (1) | Medium (2) | High (3) |
|---|---|---|---|
| **Impact High (3)** | 3 Medium | 6 High | 9 High |
| **Impact Medium (2)** | 2 Low | 4 Medium | 6 High |
| **Impact Low (1)** | 1 Low | 2 Low | 3 Medium |

- Low: delegated approver. Medium: change owner + one peer. High: full CAB.
- Impact considers: privilege level touched, number of users, security tooling affected, reversibility.

## Lifecycle
1. **Request (RFC):** GitHub issue from the "Change request" form. Gets an ID `CHG-YYYY-NNN`.
2. **Assess:** type, risk score, test plan, rollback plan, window.
3. **Approve:** label `approved` plus approver comment. Board column moves to *Scheduled*.
4. **Implement:** only inside the window. Pull request links the issue (`Refs #n`).
5. **Verify:** test evidence attached (detection fired, negative test quiet).
6. **Post-implementation review (PIR):** outcome, issues, lessons. Close with `successful`, `failed` or `rolled-back`.

## Rules
- No approved change, no implementation. Unapproved changes found by detections are raised as security incidents.
- Detection alerts produced by an approved change are closed as *Benign Positive: approved change* with the CHG reference.
- Freeze periods: no Normal changes during declared freezes (e.g. year end) without CAB exception.
