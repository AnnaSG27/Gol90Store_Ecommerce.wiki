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
``` 
---


# Component Diagram of the System

# Architectural Design Justification

## Overview

The proposed component architecture follows a layered, decoupled design that separates the system into five distinct layers: Client, Frontend, Backend, Database, and External Services. This separation is intentional and directly aligned with the nature of the application, which is a web-based e-commerce SaaS platform, and with the non-functional requirements prioritized for the MVP.

The architecture is deliberately simple enough to be implemented and maintained by a small development team, while remaining structurally prepared to evolve into a multi-tenant marketplace without requiring a fundamental redesign of core components.

---

## Why This Architecture Fits the Application Type

An e-commerce SaaS platform involves multiple independent concerns that must operate cohesively:

- User-facing interaction and interface rendering.
- Business rules (pricing logic, inventory updates, order lifecycle).
- Transactional data persistence.
- Integration with external financial services (payment gateway).
- Notification mechanisms (email services).

A tightly coupled or monolithic design without separation of concerns would make these responsibilities difficult to test, maintain, and extend independently.

The proposed architecture enforces a strict communication flow:

- The React frontend communicates exclusively with the Django REST API.
- The Django backend contains all business logic and coordinates interactions with the database and external services.
- No layer bypasses another.

This guarantees that every request follows a predictable and auditable path through the system — a critical property for applications that process payments and manage inventory.

---

## Alignment with Non-Functional Requirements

### Security

Django provides built-in protection against common web vulnerabilities such as CSRF, SQL injection, XSS, and clickjacking. It also includes a mature authentication framework with role-based access control capabilities.

All communication with external services (payment gateway, email service) is handled exclusively through the backend layer. Sensitive credentials, API keys, and transaction validation logic are never exposed to the frontend. The frontend has no direct access to the database or external services, which significantly reduces the attack surface.

---

### Reliability and Data Integrity

PostgreSQL was selected for its strong transactional guarantees (ACID compliance). Operations such as order creation require atomic updates across:

- Order records
- Order items
- Inventory levels
- Payment status

These operations are coordinated through Django’s ORM and database transactions, preventing inconsistencies such as overselling or incomplete orders.

The separation between the backend payment registration module and the external payment gateway ensures that payment validation is server-side controlled and does not rely on client-side input.

---

### Usability

React enables the development of a responsive and dynamic single-page application, providing a smooth experience for:

- Sellers managing their store.
- Customers browsing and purchasing products.

Because the frontend is decoupled from backend logic, user interface improvements or mobile optimizations can be implemented without modifying core business logic. This flexibility is particularly important since the target users are non-technical small business owners accustomed to intuitive social media interfaces.

---

### Maintainability

The component diagram reflects logical modularity within the backend:

- Authentication module
- Product management module
- Order processing module
- Inventory management module
- Payment registration module

Even though implemented within a single Django project, these concerns are logically separated, enabling independent development, testing, and modification.

Docker containerization ensures consistent environments across development, testing, and production. This eliminates configuration drift and reduces deployment risk. The frontend-backend separation further enables parallel development without cross-team blocking.

---

### Scalability (Future-Readiness)

The architecture does not hardcode single-store assumptions. The data model includes a Store entity from the outset, allowing future transition to a multi-tenant marketplace.

The API layer can be extended to support subdomain-based store resolution or other tenant isolation strategies without structural redesign. PostgreSQL supports both schema-based and row-level multi-tenancy approaches, compatible with Django’s ORM.

AWS infrastructure provides incremental scalability options:

- EC2 or ECS for compute scaling.
- RDS read replicas for database scaling.
- Load balancing for horizontal expansion.

This ensures that the MVP can evolve into a larger system without migration to a new technological stack.

---

## Technology Selection Rationale

| Technology         | Justification |
|--------------------|---------------|
| **Django + DRF**   | Mature framework with built-in security, ORM, and authentication. Django REST Framework provides standardized API patterns with serialization, validation, and permission control. Reduces development time while maintaining production readiness. |
| **React**          | Industry-standard frontend library for interactive single-page applications. Component-based architecture promotes reusability and supports iterative UI improvements. |
| **PostgreSQL**     | ACID-compliant relational database with strong support for transactional integrity, complex queries, and multi-tenant strategies. Fully supported in AWS RDS. |
| **Docker**         | Ensures environment reproducibility across development and production. Simplifies deployment and team collaboration. |
| **AWS**            | Provides scalable infrastructure (EC2/ECS for compute, RDS for database, S3 for storage) that supports growth beyond the MVP without architectural changes. |


<img width="732" height="872" alt="component_diagram" src="https://github.com/user-attachments/assets/597322de-cb79-4f8a-bf05-858553beb75c" />
