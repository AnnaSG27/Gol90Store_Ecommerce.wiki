# Test Cases Designed and Executed — Sprint 2

## Test Case Convention

| Field | Description |
|---|---|
| CP | Test case identifier |
| Related HU/FR | Associated user story or functional requirement |
| Scenario | Situation being validated |
| Type | Manual, automated, integration, negative, permissions, or smoke |
| Expected result | Expected system behavior |
| Obtained result | Actual execution result |
| Status | Passed, Failed, Blocked, or Pending evidence |

---

## Test Cases

| CP | Related HU/FR | Scenario | Type | Expected Result | Obtained Result | Status |
|---|---|---|---|---|---|---|
| CP-S2-01 | HU-S2-01 / FR-S2-01 | Customer adds available product to cart | Smoke / integration | Product visible in cart with selected quantity | Pending — to be updated with real evidence | Pending evidence |
| CP-S2-02 | HU-S2-01 / FR-S2-01 | Customer tries to proceed with empty cart | Negative | System prevents creating an empty order | Pending — to be updated with real evidence | Pending evidence |
| CP-S2-03 | HU-S2-02 / FR-S2-02 | Customer creates order with valid products | Automated / integration | Order created with backend-calculated total | Pending — to be updated with real evidence | Pending evidence |
| CP-S2-04 | HU-S2-02 / FR-S2-02 | Customer tries to create order with invalid quantity | Automated / negative | API rejects the request | Pending — to be updated with real evidence | Pending evidence |
| CP-S2-05 | HU-S2-03 / FR-S2-03 | Customer views their own orders | Automated / permissions | Only sees their own orders | Pending — to be updated with real evidence | Pending evidence |
| CP-S2-06 | HU-S2-03 / FR-S2-03 | Customer tries to view another customer's order | Automated / negative | Access denied or resource not visible | Pending — to be updated with real evidence | Pending evidence |
| CP-S2-07 | HU-S2-04 / FR-S2-04 | Seller views orders linked to their products | Automated / permissions | Sees orders related to their products | Pending — to be updated with real evidence | Pending evidence |
| CP-S2-08 | HU-S2-04 / FR-S2-04 | Seller tries to view unrelated orders | Automated / negative | Does not see other sellers' orders | Pending — to be updated with real evidence | Pending evidence |
| CP-S2-09 | HU-S2-05 / FR-S2-05 | Authorized seller updates order status | Automated / integration | Status updated correctly | Pending — to be updated with real evidence | Pending evidence |
| CP-S2-10 | HU-S2-05 / FR-S2-05 | Customer tries to update order status | Automated / negative | Operation rejected by permissions | Pending — to be updated with real evidence | Pending evidence |
| CP-S2-11 | HU-S2-05 / FR-S2-05 | User sends invalid status | Automated / negative | API rejects the invalid status | Pending — to be updated with real evidence | Pending evidence |
| CP-S2-12 | HU-S2-06 / FR-S2-06 | Backend test suite execution | Automated / regression | Suite completes without critical errors | Pending — to be updated with real command output | Pending evidence |

---

## Execution Evidence

| Command | Purpose | Result | Note |
|---|---|---|---|
| `python manage.py test` | Run backend automated tests | Pending — to be updated with real output | Do not complete without real execution |
| `pytest` | Run suite if project uses pytest | Pending — to be updated with real output | Use only if applicable |
| `ruff check .` | Backend static analysis | Pending — to be updated with real output | Use only if applicable |
| `npm run lint` / `bun run lint` | Frontend validation | Pending — to be updated with real output | Use actual repo command |
| GitHub Actions workflow | Validation on PR/push | Pending — to be updated with real evidence | Use real link if available |

---

## Note

All fields marked as "Pending" must be completed with real results from the repository before the final presentation. Test command outputs, results, and statuses must not be invented.
