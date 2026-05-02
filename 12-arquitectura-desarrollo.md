# Architecture and Development — Sprint 2

## General Technical Overview

The project uses a separated web architecture between backend and frontend. The backend handles business logic, persistence, authentication, permissions, and API exposure. The frontend handles the user experience, consumes backend services, and allows customers and sellers to interact with the marketplace.

During Sprint 2, the technical priority was consolidating a vertical order flow without completely redesigning the system. This allows incremental progress, protects existing features, and produces verifiable evidence.

---

## Responsibilities by Layer

| Layer | Responsibility |
|---|---|
| Frontend | Catalog, cart, checkout, customer views, seller views, and visual statuses |
| Backend | Order validation, permissions, total calculation, statuses, and persistence |
| Database | Store users, products, orders, and order items |
| Authentication | Identify the authenticated user and their role within the system |
| Permissions | Restrict actions based on customer, seller, or admin role |
| Tests | Validate critical flows and business rules |

---

## Order Functional Flow

1. Customer browses available products.
2. Customer adds products to the cart.
3. Customer confirms purchase at checkout.
4. Backend validates products, quantities, and authenticated user.
5. Backend calculates subtotal and order total.
6. System creates the order and its items.
7. Customer views the order status.
8. Seller views orders linked to their products.
9. Seller or admin updates the status.
10. Customer can see the updated status.

---

## Technical Principles Applied

| Principle | Application in Sprint 2 |
|---|---|
| Separation of concerns | Frontend presents and consumes; backend validates and persists. |
| Server-side validation | Totals, products, and quantities are validated from the backend. |
| Role-based access control | Customer, seller, and admin have differentiated permissions. |
| Incremental development | One complete flow is prioritized over many incomplete features. |
| Traceability | Stories, criteria, tests, and results are linked in the Wiki. |
| Verifiable quality | Automated tests back up delivered features. |

---

## Main MVP V2 Endpoints

The following endpoints correspond to the backend API for order management. Exact names and routes must be verified in the repository.

| Operation | Method | Estimated Route | Required Permissions |
|---|---|---|---|
| Create order | POST | `/api/orders/` or equivalent | Authenticated customer |
| Retrieve customer orders | GET | `/api/orders/my/` or equivalent | Authenticated customer |
| Retrieve seller orders | GET | `/api/orders/seller/` or equivalent | Authenticated seller |
| Update order status | PATCH | `/api/orders/{id}/status/` or equivalent | Authorized seller or admin |

Pending — to be updated with exact verified routes from the repository.

---

## Key Technical Decisions

| Decision | Justification |
|---|---|
| No real payment gateway | Allows demonstrating the transactional flow without external dependencies in Sprint 2. |
| Backend total validation | Prevents price manipulation from the client side. |
| Differentiated roles | Reduces unauthorized access risks in a multi-user system. |
| Automated tests over API | Allows critical flows to be verified repeatedly and documented. |

---

## Known Limitations of Sprint 2

| Limitation | Description |
|---|---|
| No real gateway | The checkout flow is simulated or referenced but not processed. |
| No production deployment | MVP is validated in a local or staging environment. |
| No notifications | No automatic alerts for customer or seller. |
| No analytics | No usage or conversion metrics available in this version. |
| Frontend E2E | Automated tests focus on backend; frontend has no automated coverage in Sprint 2. |
