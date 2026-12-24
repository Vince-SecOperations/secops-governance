# Detection Lifecycle Standard   v1.0 · Owner: Detection Engineering lead

| Stage | Exit criteria |
|-------|---------------|
| Requirement | Linked to an intel requirement (PIR) and ATT&CK technique |
| Draft | rule.kql and rule.yaml in a branch; raw event inspected |
| Tested | Positive test fired, negative test quiet, delay recorded, evidence redacted |
| Reviewed | Pull request approved; triage steps and false positives written |
| Deployed | Merged to main and deployed by pipeline only (no portal edits) |
| Monitored | Alert volume and closure reasons reviewed monthly |
| Retired | Removed through a change when no longer relevant |

- Severity: High for Tier 0 grants, Medium for Tier 1.
- Every rule must state its suppression method (approved-change watchlist), never "disable the rule".
- Detection content is code: semantic version in rule.yaml, changelog in the PR.
