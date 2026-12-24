# SecOps governance

Central governance for my SOC and detection engineering lab: the policy, standards and procedures every sprint follows, plus the **change register** (GitHub Issues in this repo).

- **Policy and standards:** `01` to `05` (start with `README-governance.md`)
- **Change register:** Issues → *Change request (RFC)*. Each change gets an ID `CHG-YYYY-NNN`; detection repos reference it as `secops-governance#<n>`.
- **Change calendar:** the *Change calendar* project board (Requested → Approved → Scheduled → Implemented → Reviewed)
- **Guardrails as code:** `guardrails/` (Azure Policy definitions)
- **Closed change records:** `change-records/`

Lab note: one person holds every role. See exception register EX-002 in `02-privileged-access-standard.md`.
