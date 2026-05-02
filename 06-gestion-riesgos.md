# Risk Management — Sprint 2

## Risk Inventory

| Code | Risk | Description | Category |
|---|---|---|---|
| R1 | Environment or deployment failures | Differences between local environment, Docker, database, or dependencies may prevent the MVP from running correctly. | Technical |
| R2 | Insufficient test coverage | Critical features could remain without adequate automated validation. | Quality |
| R3 | Misalignment between backlog and development | Implemented stories might not fully match what was committed for Sprint 2. | Management |
| R4 | Role permission errors | A customer, seller, or unauthorized user could access data or actions that do not belong to them. | Security |
| R5 | Order or total inconsistencies | The system could incorrectly calculate totals, quantities, or associations between order, product, and seller. | Technical / Operational |
| R6 | Excessive scope | Attempting to implement a real gateway, subdomains, combos, or advanced analytics could destabilize the MVP. | Product |
| R7 | Low comprehension by sellers | Non-technical users may have difficulty managing products or orders. | Usability |
| R8 | Incomplete ceremony evidence | The delivery may lose traceability if minutes, photos, recordings, or decisions are not recorded. | Management |
| R9 | Dependency on manual processes | Part of the flow may still require manual validations or actions, affecting scalability. | Operational |
| R10 | Inherited technical debt | Old names, references from other projects, or outdated structures may affect clarity and maintainability. | Technical / Documentary |

---

## Scale Used

| Probability | Description |
|---|---|
| Rare | May occur but is not expected during the sprint |
| Unlikely | Could occur under specific conditions |
| Possible | May occur during development or validation |
| Very Likely | Expected if no preventive actions are taken |
| Certain | Will occur or has already been observed |

| Impact | Description |
|---|---|
| Negligible | Does not affect the main delivery |
| Marginal | Partially affects a minor activity |
| Moderate | Affects a relevant feature or piece of evidence |
| Critical | May compromise an important deliverable |
| Catastrophic | May prevent delivery or sprint presentation |

---

## Probability-Impact Matrix

| Risk | Probability | Impact | Level |
|---|---|---|---|
| R1 | Possible | Critical | Moderate Risk |
| R2 | Very Likely | Critical | Moderate Risk |
| R3 | Possible | Moderate | Moderate Risk |
| R4 | Possible | Critical | Moderate Risk |
| R5 | Possible | Critical | Moderate Risk |
| R6 | Very Likely | Critical | Moderate Risk |
| R7 | Possible | Moderate | Moderate Risk |
| R8 | Very Likely | Moderate | Moderate Risk |
| R9 | Possible | Moderate | Moderate Risk |
| R10 | Very Likely | Moderate | Moderate Risk |

---

## RACI Matrix

| Risk Management Activity | Product Owner | Scrum Master | Tech Lead | Development Team | Stakeholders |
|---|---|---|---|---|---|
| Identify product risks | A | R | C | C | I |
| Prioritize Sprint 2 risks | A | R | C | C | I |
| Define technical mitigations | C | C | A | R | I |
| Validate permissions and functional security | I | C | A | R | I |
| Verify automated tests | I | C | A | R | I |
| Document evidence in Wiki | A | R | C | C | I |
| Validate business case | A | C | I | I | C |
| Plan usability tests | A | R | C | I | C |
| Manage scope and debt | A | R | C | C | I |

**RACI key:** R = Responsible, A = Accountable, C = Consulted, I = Informed.

---

## Mitigation Strategies

| Risk | Mitigation Strategy | Primary Owner |
|---|---|---|
| R1 | Document execution commands, validate Docker/migrations, and record environment errors. | Tech Lead / Dev Team |
| R2 | Require at least two automated tests per delivered feature: happy path and alternative flow. | Tech Lead / Dev Team |
| R3 | Maintain a traceability matrix linking story, acceptance criterion, test case, and result. | Scrum Master / Product Owner |
| R4 | Implement and test permissions by role: customer, seller, and admin. | Tech Lead |
| R5 | Calculate totals in the backend and do not trust values sent by the frontend. | Dev Team |
| R6 | Explicitly declare advanced non-critical Sprint 2 features as out of scope. | Product Owner / Scrum Master |
| R7 | Design a usability protocol with real customer and seller tasks to execute in Sprint 3. | Product Owner / Scrum Master |
| R8 | Record ceremonies with minutes, decisions, commitments, and evidence links. | Scrum Master |
| R9 | Prioritize visible and traceable order statuses to reduce informal management. | Dev Team |
| R10 | Search and fix inherited references, incorrect names, and outdated documentation. | Dev Team |
