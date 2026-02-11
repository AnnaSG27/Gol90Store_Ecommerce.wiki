# Architecture Design

## 1. Scope of the MVP

The Minimum Viable Product (MVP) focuses on solving the immediate operational needs of a specific SME store that currently manages sales through social media and messaging platforms. While the long-term vision of the solution is to evolve into a multi-tenant marketplace platform supporting multiple stores, the MVP will prioritize the digital formalization of a single store’s sales process.

The MVP will include:

- Secure user authentication (seller and administrator roles).
- Store profile configuration.
- Product creation, editing, activation, and stock management.
- Shopping cart functionality.
- Order creation and status management.
- Integration with an external payment gateway.
- Automated email notifications for order confirmation.
- Basic role-based access control.

The MVP will not include advanced marketplace features such as collaborative revenue-sharing between stores, ranking algorithms, advanced analytics dashboards, logistics automation, or marketing tools. However, the domain model and architecture will be designed to support future expansion without major structural refactoring.

The goal of the MVP is operational stabilization and digital formalization, not feature completeness.

---

## 2. System Dimensions and Non-Functional Requirements

### System Dimensions

The system is designed for a small-business environment with moderate and predictable traffic levels.

Expected usage conditions for the MVP include:

- A single active store (initial deployment).
- Dozens of daily users, primarily customers browsing products.
- Low concurrency levels (estimated < 50 simultaneous users in peak moments).
- Low-to-moderate request volume (estimated < 10 requests per second under typical conditions).

Performance expectations:

- Page load time: ideally between 1–3 seconds under normal network conditions.
- Checkout and order creation operations must execute reliably and consistently.
- Database transactions (order creation + inventory update + payment registration) must maintain atomicity and data consistency.

The architecture (Docker + AWS + PostgreSQL) allows horizontal scalability if user volume increases in future iterations.

---

### Non-Functional Requirements

The following non-functional requirements are prioritized:

#### Security

- Secure authentication and password hashing.
- Role-based access control (seller, administrator).
- Protection against common web vulnerabilities (CSRF, input validation).
- Secure integration with external payment gateways.
- Use of HTTPS in production environment.

#### Reliability and Data Integrity

- Atomic database transactions for order processing.
- Inventory consistency (no negative stock).
- Proper handling of payment confirmation callbacks.
- Logging of critical system events.

#### Usability

- Clear and intuitive user interface.
- Minimal friction during checkout process.
- Dashboard simplicity for non-technical sellers.
- Responsive design compatible with desktop and mobile browsers.

#### Maintainability

- Modular backend architecture (Django apps).
- Separation between frontend and backend.
- Containerized deployment using Docker.
- Clean and readable codebase.

#### Scalability

- Multi-tenant-ready data model.
- Cloud infrastructure (AWS) supporting future growth.
- Stateless backend services enabling horizontal scaling if needed.

---

## 3. Domain Modeling

The domain model represents the core business logic required to formalize the store’s sales process while remaining extensible toward a future multi-store marketplace structure.

The diagram (to be attached separately) illustrates only the main domain entities and their primary relationships. Secondary technical entities have been intentionally omitted to preserve conceptual clarity.

### Main Domain Entities

1. **User**

Represents authenticated individuals interacting with the system. Includes attributes such as id, email, password, and role. A user may own stores and may place orders depending on system configuration.

2. **Store**

Represents a digital storefront within the platform. Includes attributes such as id, name, description, and subdomain. A store lists products and receives orders.

3. **Product**

Represents items offered for sale. Includes id, name, price, stock, and status. Products belong to a store and can appear in multiple order items.

4. **Order**

Represents a purchase transaction. Includes id, total amount, status, and creation timestamp. An order is placed at a specific store and contains one or more order items.

5. **OrderItem**

Represents the association between a product and an order. Includes quantity and price at the time of purchase. Each order contains one or more order items, and each order item references one product.

6. **Payment**

Represents the payment record associated with an order. Includes id, status, reference number, and timestamp. An order may have zero or one associated payment.

---

### Domain Relationships Overview

- A User may own multiple Stores.
- A User may place multiple Orders.
- A Store lists multiple Products.
- An Order is placed at exactly one Store.
- An Order contains one or more OrderItems.
- Each OrderItem references one Product.
- An Order may be associated with one Payment.

---

### Domain Diagram (Main Entities Only)
(The following diagram was built exclusively with the MAIN ENTITIES as it was prompted by the guide document)
The following class diagram represents the primary domain structure:

```mermaid
classDiagram

class User {
  id
  email
  password
  role
}

class Store {
  id
  name
  description
  subdomain
}

class Product {
  id
  name
  price
  stock
  status
}

class Order {
  id
  totalAmount
  status
  createdAt
}

class OrderItem {
  id
  quantity
  priceAtPurchase
}

class Payment {
  id
  status
  reference
  timestamp
}

User "1" -- "0..*" Store : owns
User "1" -- "0..*" Order : places
Store "1" -- "0..*" Product : lists
Product "1" -- "0..*" OrderItem : referenced in
Order "1" *-- "1..*" OrderItem : contains
Order "1" -- "0..1" Payment : paid through
Order "0..*" -- "1" Store : placed at
