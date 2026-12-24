# RACI and decision rights

R = does it, A = accountable (one only), C = consulted, I = informed

| Activity | Requester | IAM lead | Change Manager / CAB | SOC analyst | Detection Eng | CISO |
|----------|-----------|----------|----------------------|-------------|---------------|------|
| Request privileged access | R | A | C | I | | |
| Approve Tier 0 grant | | R | A | I | | C |
| Approve new detection rule | | C | A | C | R | I |
| Deploy detection to production | | | I | I | R | A |
| Triage alert on privileged grant | | C | C | R | | I |
| Close alert as approved change | | | C | R/A | | |
| Accept risk / approve exception | | C | C | | | A |

## Decision scale (who can decide what)
| Decision | Lowest level that may decide |
|----------|------------------------------|
| Standard change | Engineer (pre-approved template) |
| Low-risk normal change | Delegated approver (team lead) |
| Medium / High risk change | CAB |
| Emergency containment | On-call SOC lead + one manager (ECAB), reviewed after |
| Policy exception or risk acceptance | Risk owner (CISO for Tier 0) |
