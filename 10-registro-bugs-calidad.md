# Bug Register and Quality Actions — Sprint 2

This register consolidates bugs, technical observations, corrective actions, and quality items identified during Sprint 2. When a defect has not been confirmed with technical evidence, it is recorded as an observation or preventive action.

## Main Register

| Bug ID | Related HU/CP | Description | Severity | Status | Resolution / Action |
|---|---|---|---|---|---|
| BUG-S2-01 | Documentation | Inherited or inconsistent references existed with the current project team. | Low | Under review | Search and remove references to invalid contributors. |
| BUG-S2-02 | Quality | Missing real execution evidence for some test flows. | Medium | Pending evidence | Update with real command output before final delivery. |
| BUG-S2-03 | HU-S2-02 / CP-S2-04 | Risk of accepting invalid quantities in order creation. | High | Mitigated if test exists | Validate quantity greater than zero and add negative test. |
| BUG-S2-04 | HU-S2-03 / CP-S2-06 | Risk of order exposure between customers. | High | Mitigated if test exists | Validate permissions and customer isolation. |
| BUG-S2-05 | HU-S2-04 / CP-S2-08 | Risk of order exposure between sellers. | High | Mitigated if test exists | Validate query filtered by seller's products. |
| BUG-S2-06 | HU-S2-05 / CP-S2-10 | Risk of status update by unauthorized user. | High | Mitigated if test exists | Restrict update to authorized seller or admin. |
| BUG-S2-07 | CI / Quality | Test workflow may fail if dependencies or variables are not correctly configured. | Medium | Pending evidence | Document minimum configuration and real GitHub Actions output. |
| BUG-S2-08 | Usability | Non-technical sellers may be confused by order statuses. | Medium | Pending Sprint 3 | Validate terminology during Sprint 3 usability tests. |

---

## Quality Categories Monitored

| Category | Description | Sprint 2 Action |
|---|---|---|
| Documentation | Inherited references, names, and structures | Review and correction of invalid references |
| Test coverage | Flows without automated validation | Test suite designed over critical flows |
| Permissions and security | Unauthorized cross-role access | Automated negative tests by role |
| Data consistency | Order total calculations and associations | Backend validation |
| CI evidence | Workflow and command results | Honest placeholder until real evidence is available |
| Usability | Comprehension by non-technical users | Protocol planned; execution in Sprint 3 |

---

## Note on Pending Evidence

Bugs marked as "Mitigated if test exists" must be updated with real test execution evidence from the repository. Those marked as "Pending evidence" must be completed before the final presentation with verifiable real results.
