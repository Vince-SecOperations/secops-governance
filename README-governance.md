# Governance layer

How decisions flow in this lab, top to bottom, the same way they do in an enterprise:

```
Information Security Policy        (WHY: board-approved intent, rarely changes)
  └─ Standards                     (WHAT: measurable rules, e.g. who may hold Owner)
       └─ Procedures               (HOW: change management, detection lifecycle)
            └─ Records             (PROOF: change tickets, pull requests, test records, cases)
```

| File | Level | Owner (enterprise) |
|------|-------|--------------------|
| 01-policy-extract.md | Policy | CISO, approved by the board |
| 02-privileged-access-standard.md | Standard | Identity and Access Management lead |
| 03-change-management-procedure.md | Procedure | Change Manager (ITSM) |
| 04-detection-lifecycle-standard.md | Standard | SOC / Detection Engineering lead |
| 05-raci-and-decision-rights.md | Decision rights | CISO |

Framework mapping: ISO/IEC 27001:2022 A.5.15 Access control, A.5.18 Access rights, A.8.2 Privileged access rights, A.8.16 Monitoring activities, A.8.32 Change management; NIST CSF 2.0 Govern (GV) and Detect (DE); ITIL 4 Change Enablement.

**Lab deviation (recorded, not hidden):** one person holds every role. Segregation of duties is therefore an accepted exception, with a compensating control: every change gets a post-implementation review recorded on its ticket.
