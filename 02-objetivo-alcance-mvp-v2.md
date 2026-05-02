# MVP V2 Objective and Scope — Sprint 2

## Product Objective for Sprint 2

Build and validate a minimal transactional marketplace flow that allows customers to add products to the cart, create orders, view their order history, and sellers to manage received orders with role-differentiated status control and permissions.

## Functional Scope

| Area | Sprint 2 Scope | Expected Outcome |
|---|---|---|
| Catalog | Maintain browsing of available products | Customer can review published products |
| Cart | Add and maintain products in the cart | Customer can prepare a purchase |
| Checkout | Build a minimal purchase confirmation flow | Customer can generate an order |
| Customer orders | View own orders | Customer can see history and status |
| Seller orders | View orders tied to seller's products | Seller can manage received demand |
| Order status | Update order status | Seller/admin can reflect operational progress |
| Permissions | Differentiate customer, seller, and admin | Unauthorized access to data or actions is prevented |
| Automated tests | Validate critical flows with tests | Risk of regressions is reduced |
| Technical quality | Document execution, CI/lint if applicable | Technical traceability is improved |
| Wiki | Centralize Sprint 2 delivery | Evaluator can find every deliverable |

## Technical Scope

- Backend API for order management, permissions, and validations.
- Frontend with catalog, cart, checkout, customer history, and seller dashboard views.
- Database with user, product, order, and order-item models.
- Authentication and role control: customer, seller, and admin.
- Automated tests covering critical backend flows.
- Repository integration and quality evidence.

## Out of Scope for Sprint 2

| Feature | Reason for Exclusion |
|---|---|
| Real payment gateway | Requires external integration, credentials, financial error handling, and additional validation. Sprint 2 prioritizes a verifiable flow. |
| Per-seller subdomains | Advanced SaaS capability requiring DNS configuration, routing, and deployment. |
| Seller collaboration combos | Requires business rules for commercial agreements, combined inventory, and revenue splitting. |
| Automatic revenue splitting | Depends on financial logic and contractual agreements between sellers. |
| Internal chat | Not necessary to validate the main purchase/order flow. |
| Advanced notifications | Can be added after the base flow is validated. |
| Advanced analytics | Requires historical data and definition of business indicators. |
| Smart recommendations | Not part of the transactional MVP V2. |
| Production deployment | Sprint 2 prioritizes functionality, tests, and academic evidence. |

## Definition of Done for Sprint 2

A story is considered done when:

1. The feature is implemented in both backend and frontend.
2. At least one automated happy-path test exists.
3. At least one automated negative or alternative test exists.
4. The story appears in the traceability matrix with a status.
5. The feature is reviewed in the Wiki with evidence or an honest placeholder.

## Assumptions and Constraints

| Item | Description |
|---|---|
| Assumption: test data | The team has sample data to execute and verify the order flow. |
| Assumption: local environment | The development environment runs backend, frontend, and database locally. |
| Constraint: no real gateway | Checkout does not integrate a real payment provider in Sprint 2. |
| Constraint: no production deployment | MVP V2 is validated in a local or development environment. |
| Constraint: usability | Usability tests are planned in Sprint 2 and executed in Sprint 3. |
