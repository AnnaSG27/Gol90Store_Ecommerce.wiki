# Automated Testing Strategy — Sprint 2

Sprint 2 incorporates an automated testing strategy focused on validating the critical flows of the MVP V2. These tests do not replace manual or usability testing; they complement them by allowing critical system rules to be verified in a repeatable way.

## Strategy Table by Feature

| Feature | Test Type | Justification |
|---|---|---|
| Authenticated access to protected endpoints | API integration | Verifies that only authenticated users can access sensitive operations. |
| Order creation from checkout | API / functional integration | Validates the core MVP V2 flow: converting selected products into an order. |
| Rejection of invalid order | Negative / integration | Ensures the system does not accept non-existent products, invalid quantities, or inconsistent data. |
| Customer order retrieval | API / permission integration | Verifies each customer can only view their own orders. |
| Customer isolation | Negative / security | Prevents order exposure between different users. |
| Seller order retrieval | API / permission integration | Validates the seller only sees orders related to their products. |
| Seller isolation | Negative / security | Prevents a seller from viewing or managing another seller's orders. |
| Order status update | API / functional integration | Verifies order status can be changed correctly by an authorized role. |
| Rejection of unauthorized update | Negative / security | Ensures customers or unrelated sellers cannot modify order statuses. |
| Valid status enforcement | Negative / business rules | Prevents invalid or inconsistent statuses within the order lifecycle. |
| Catalog/cart regression | Smoke / integration | Reduces the risk of breaking existing flows when adding orders. |
| CI execution | Automated / quality | Validates changes before merging them into the main branch. |

## Testing Principles

1. Tests must focus on features delivered during Sprint 2.
2. Each critical feature must have a successful scenario and a negative or alternative one.
3. Permission tests are mandatory because the system handles differentiated roles.
4. Totals and critical validations must be verified from the backend.
5. Documented results must correspond to commands that were actually run.
6. The traceability matrix must connect story, criterion, test case, result, and status.

## Related Sections

- Test cases designed and executed: [08 — Test Cases and Execution](./08-casos-prueba-ejecucion)
- Full traceability: [09 — Traceability Matrix](./09-matriz-trazabilidad)
- Bugs and quality observations: [10 — Bug Register and Quality](./10-registro-bugs-calidad)
- Git and CI evidence: [13 — Git and CI Evidence](./13-evidencia-git-ci)
