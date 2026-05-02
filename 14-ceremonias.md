# Ceremonies and Evidence — Sprint 2

## Purpose

This section centralizes the evidence of ceremonies and client meetings held during Sprint 2. It includes the Sprint Review session with Alejandro Perez, owner of Gol 90, where the MVP V2 was demonstrated live via screen share.

---

## Ceremony Register

| Ceremony | Date | Participants | Evidence | Outcome |
|---|---|---|---|---|
| Sprint Planning | Pending — to be updated | Team + Product Owner | Pending — to be attached | Definition of Sprint 2 goal, scope, and stories |
| Follow-up / Daily | Pending — to be updated | Team | Pending — to be attached | Progress review, blockers, and tasks |
| Technical review | Pending — to be updated | Dev team | Pending — to be attached | Feature and test validation |
| Sprint Review — Client Demo | 2026-05-02 | Andres Velez Rendon + Alejandro Perez (Gol 90) | See photo evidence below | Live MVP V2 demo via Microsoft Teams screen share |
| Retrospective | Pending — to be updated | Team | Pending — to be attached | Identification of improvements for Sprint 3 |

---

## Client Meeting — Sprint Review with Alejandro Perez (Gol 90)

**Date:** 2026-05-02
**Format:** Microsoft Teams video call with screen sharing
**Client:** Alejandro Perez — owner of Gol 90
**Presenter:** Andres Velez Rendon

### Meeting Objective

Present the MVP V2 increment to the client, walking through the seller flow, admin panel, product management, and the full customer order cycle. Gather feedback on the platform experience and validate that the delivered scope addresses the business needs discussed in earlier sprints.

### Demo Flow Covered

1. Teams call established with client.
2. Django admin login and admin panel presented.
3. Seller account profile and dashboard shown.
4. Seller product catalog browsed and a product edited.
5. Customer checkout flow executed, resulting in a confirmed order.
6. Seller order management panel shown with live order data and status controls.

### Photo Evidence

---

#### Photo 1 — Teams call with client

![Teams call established with Alejandro Perez Lopera (Gol 90) and Andres Velez Rendon](evidence/meetings/alejandro-perez-gol90/photo-01-teams-call-with-client.jpg)

**Caption:** Microsoft Teams call open between Andres Velez Rendon and Alejandro Perez Lopera. Screen sharing active for the MVP V2 demo session.

---

#### Photo 2 — Admin login demo

![Django admin login page shown during the client demo session](evidence/meetings/alejandro-perez-gol90/photo-02-admin-login-demo.jpg)

**Caption:** Django administration login screen shown to the client. Demonstrates that the platform has a secured admin entry point separate from the seller and customer flows.

---

#### Photo 3 — Admin panel data model

![Django admin panel showing Pedidos, Productos, and Usuarios model groups](evidence/meetings/alejandro-perez-gol90/photo-03-admin-panel-data-model.jpg)

**Caption:** Django admin panel presenting the full data model: order items, orders, payments (Pedidos); product images, products (Productos); and user-related models (Usuarios). Confirms the backend structure supporting the MVP V2.

---

#### Photo 4 — Seller account profile

![Seller account profile page in the Gol90Store frontend](evidence/meetings/alejandro-perez-gol90/photo-04-seller-account-profile.jpg)

**Caption:** Seller account profile page in the Gol90Store frontend. Shows the authenticated seller view with navigation options to continue shopping, view cart, and access the seller panel. Demonstrates role-based session handling.

---

#### Photo 5 — Seller dashboard overview

![Seller commercial dashboard showing the three main management sections](evidence/meetings/alejandro-perez-gol90/photo-05-seller-dashboard-overview.jpg)

**Caption:** Seller dashboard ("Panel Vendedor — Gestion comercial") presenting the three core management areas: received orders, my products, and purchase history. Delivered as part of the Sprint 2 MVP V2 seller flow.

---

#### Photo 6 — Seller product catalog

![Seller product catalog listing all published products with price, stock, and status](evidence/meetings/alejandro-perez-gol90/photo-06-seller-product-catalog.jpg)

**Caption:** Seller product catalog ("Mis productos") showing all published listings with price, stock level, and publication status. Includes real Gol 90 product data: Colombia national team, Real Madrid, América de Cali, Millonarios, PSG, Bayern Munich, AC Milan, and Liverpool jerseys.

---

#### Photo 7 — Seller product edit form

![Seller product edit form for a Real Madrid jersey listing](evidence/meetings/alejandro-perez-gol90/photo-07-seller-product-edit.jpg)

**Caption:** Product edit form ("Actualizar publicacion") for a Demo Local — Real Madrid jersey. Shows editable fields: title, team, season, category, price, stock, status, sizes, and description. Demonstrates full seller product management capability.

---

#### Photo 8 — Checkout order confirmed

![Order confirmation screen after successful checkout](evidence/meetings/alejandro-perez-gol90/photo-08-checkout-order-confirmed.jpg)

**Caption:** Order confirmation screen ("Pedido confirmado") displayed after a successful checkout during the demo. The simulated payment was approved and inventory updated in the backend. Reference EC3B2GAD visible. Demonstrates the complete customer purchase flow.

---

#### Photo 9 — Seller order management

![Seller order management view showing received orders with status controls](evidence/meetings/alejandro-perez-gol90/photo-09-seller-order-management.jpg)

**Caption:** Seller order management view ("Pedidos recibidos") showing two live orders: a Camiseta Retro Intercontinental (total $1,399,500, status "En preparacion") and a Camiseta Local Millonarios (total $519,800, status "Confirmado"). Status update controls are active. Demonstrates the end-to-end seller order management flow delivered in Sprint 2.

---

### Client Feedback

Pending — to be completed with client feedback collected during or after the session.

---

## Meeting Minutes Template

### Date

Pending — to be updated for remaining ceremonies.

### Participants

Pending — to be updated.

### Meeting Objective

Pending — to be updated.

### Decisions Made

| Decision | Owner | Impact |
|---|---|---|
| Pending — to be updated | Pending | Pending |

### Blockers Identified

| Blocker | Follow-up Owner | Status |
|---|---|---|
| Pending — to be updated | Pending | Pending |

### Commitments

| Owner | Commitment | Deadline | Status |
|---|---|---|---|
| Pending — to be updated | Pending | Pending | Pending |

---

## Team Members

Valid project contributors:

- Andres Velez Rendon
- Anna
- David Curelop
- Abraham

---

## Evidence Folder Structure

```text
evidence/
  meetings/
    alejandro-perez-gol90/
      photo-01-teams-call-with-client.jpg
      photo-02-admin-login-demo.jpg
      photo-03-admin-panel-data-model.jpg
      photo-04-seller-account-profile.jpg
      photo-05-seller-dashboard-overview.jpg
      photo-06-seller-product-catalog.jpg
      photo-07-seller-product-edit.jpg
      photo-08-checkout-order-confirmed.jpg
      photo-09-seller-order-management.jpg
```
