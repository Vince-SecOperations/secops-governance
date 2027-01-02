# SecOps governance

Central governance for my SOC and detection engineering lab: the policy, standards and procedures every sprint follows, plus the **closed change records** kept as audit evidence.

- **Policy and standards:** `01` to `05` (start with `README-governance.md`)
- **Change register:** Jira, from CHG-2027-003. Each change gets an ID `CHG-YYYY-NNN`, which pull requests quote. Earlier changes are in this repo's Issues.
- **Change calendar (changes before CHG-2027-003):** the *Change calendar* project board (Requested → Approved → Scheduled → Implemented → Reviewed)
- **Guardrails as code:** `guardrails/` (Azure Policy definitions)
- **Closed change records:** `change-records/`

Lab note: one person holds every role. See exception register EX-002 in `02-privileged-access-standard.md`.
