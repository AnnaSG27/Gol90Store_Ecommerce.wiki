# Backlog and User Stories — Sprint 2

## Backlog Summary

The Sprint 2 backlog was organized around one main functional increment: enabling the marketplace to validate a minimal purchase and order management flow. Stories were prioritized based on their impact on the MVP V2 and their relationship to sprint deliverables.

| ID | User Story | Priority | Status | Evidence |
|---|---|---:|---|---|
| HU-S2-01 | As a customer, I want to add products to the cart so I can prepare a purchase. | High | Done | Cart flow / UI |
| HU-S2-02 | As a customer, I want to create an order from checkout to formalize my purchase. | High | Done | Endpoint/API + checkout UI + tests |
| HU-S2-03 | As a customer, I want to view my orders to know their status. | High | Done | My orders view + protected endpoint |
| HU-S2-04 | As a seller, I want to see orders linked to my products so I can manage them. | High | Done | Seller dashboard + permission tests |
| HU-S2-05 | As a seller or admin, I want to update an order's status to reflect its progress. | High | Done | PATCH endpoint + tests |
| HU-S2-06 | As a team, we want to automatically validate critical flows to reduce regressions. | High | Done | Automated tests / CI |
| HU-S2-07 | As a team, we want to document traceability between stories, criteria, tests, and results. | High | Done | Traceability matrix |
| HU-S2-08 | As a team, we want to plan usability tests to validate the MVP with end users. | Medium | Done | Usability protocol |
| HU-S2-09 | As a team, we want to update the business case with finances and risks. | High | Done | Business Case V2 |

---

## HU-S2-01 — Add Products to Cart

**As** a customer,
**I want** to add products to the cart,
**so that** I can prepare a purchase before confirming the order.

### Acceptance Criteria

| ID | Criterion |
|---|---|
| CA-S2-01-01 | Customer can add an available product to the cart. |
| CA-S2-01-02 | System displays selected products before checkout. |
| CA-S2-01-03 | System retains selected quantities. |
| CA-S2-01-04 | System prevents proceeding with an empty cart. |

---

## HU-S2-02 — Create Order from Checkout

**As** an authenticated customer,
**I want** to create an order from checkout,
**so that** I can formalize a purchase within the marketplace.

### Acceptance Criteria

| ID | Criterion |
|---|---|
| CA-S2-02-01 | System allows creating an order with existing products and valid quantities. |
| CA-S2-02-02 | Order is associated with the authenticated customer. |
| CA-S2-02-03 | Order total is calculated by the backend. |
| CA-S2-02-04 | System rejects non-existent products or invalid quantities. |
| CA-S2-02-05 | System confirms order creation to the customer. |

---

## HU-S2-03 — View Customer Orders

**As** an authenticated customer,
**I want** to view my orders,
**so that** I can see my purchase history and status.

### Acceptance Criteria

| ID | Criterion |
|---|---|
| CA-S2-03-01 | Customer can only view their own orders. |
| CA-S2-03-02 | List shows status, date, and total of each order. |
| CA-S2-03-03 | Customer cannot view other customers' orders. |
| CA-S2-03-04 | Anonymous users cannot access orders. |

---

## HU-S2-04 — View Seller Orders

**As** an authenticated seller,
**I want** to view orders linked to my products,
**so that** I can manage my sales operations.

### Acceptance Criteria

| ID | Criterion |
|---|---|
| CA-S2-04-01 | Seller can see orders containing their own products. |
| CA-S2-04-02 | Seller cannot see orders belonging exclusively to other sellers. |
| CA-S2-04-03 | View shows customer, products, quantities, total, and status. |
| CA-S2-04-04 | Admin can view orders in general. |

---

## HU-S2-05 — Update Order Status

**As** a seller or admin,
**I want** to update an order's status,
**so that** I can reflect the operational progress of the sale.

### Acceptance Criteria

| ID | Criterion |
|---|---|
| CA-S2-05-01 | Authorized seller can update the status of an order linked to their products. |
| CA-S2-05-02 | Customer cannot update order statuses. |
| CA-S2-05-03 | System rejects invalid statuses or disallowed transitions. |
| CA-S2-05-04 | Updated status becomes visible to the customer. |

---

## HU-S2-06 — Automated Tests for MVP V2

**As** a development team,
**we want** to run automated tests on critical features,
**so that** we reduce regressions and deliver reliable technical evidence.

### Acceptance Criteria

| ID | Criterion |
|---|---|
| CA-S2-06-01 | Every delivered feature has at least one happy-path test. |
| CA-S2-06-02 | Every delivered feature has at least one negative or alternative test. |
| CA-S2-06-03 | The testing strategy is documented in the Wiki. |
| CA-S2-06-04 | Results are documented with command, status, and observations. |

---

## Items Deferred to Sprint 3 or Post-MVP

| Item | Reason for Deferral |
|---|---|
| Real payment gateway | Requires external provider, credentials, financial tests, and error handling. |
| Per-seller subdomains | Requires infrastructure configuration and more advanced deployment. |
| Seller collaboration combos | Requires business rules and commercial agreements. |
| Automatic revenue splitting | Depends on financial model and legal/commercial validation. |
| Advanced notifications | Not critical for demonstrating the base transactional flow. |
| Sales analytics | Requires sufficient real or simulated data. |
| Executed usability tests | Guide states Sprint 2 plans them and Sprint 3 executes them. |

---

## Sprint Closure

Sprint 2 closed with the highest-impact stories for the transactional flow completed. Deferred items correspond to advanced SaaS capabilities to be prioritized in later sprints based on team and stakeholder feedback.

| Category | Count |
|---|---|
| Completed stories | 9 |
| Deferred to Sprint 3 | 7 (advanced features) |
| Cancelled stories | 0 |
