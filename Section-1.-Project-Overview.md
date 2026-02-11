# Section 1. Project Overview

## 1.1 Problem Description and Software Solution

A significant percentage of SMEs and small businesses sell their products exclusively through social media and instant messaging. This informal model generates structural inefficiencies: manual order management, lack of real-time inventory control, no transaction traceability, dependency on scattered conversations, and zero analytical capability for decision-making.

The problem is not simply the absence of a website, but the lack of a digital infrastructure that formalizes the commercial process without imposing high costs or unnecessary operational complexity.

The project consists of developing a **multi-tenant SaaS marketplace platform**, specifically designed for SMEs that need to structure and scale their digital operations. The solution will provide each seller with:

- A personalized store with its own subdomain.
- Structured catalog and inventory management.
- Centralized order reception.
- Payment gateway integration.
- Optional participation in a shared marketplace.
- Collaborative product creation with automatic revenue sharing.

The proposal is positioned as an intermediate solution between complex enterprise platforms and massive marketplaces, prioritizing low cost, collaborative flexibility, and ease of adoption.

---

## 1.2 Architecture and Selected Technologies

The platform will be developed under a modern, decoupled, and scalability-oriented architecture.

### Backend — Django

**Django** will be used as the main backend framework. This decision is based on objective technical criteria:

- Mature framework, battle-tested in production environments.
- Robust ORM that facilitates complex domain modeling (multi-tenancy, seller relationships, revenue splitting).
- Highly configurable authentication and permissions system.
- Built-in security (CSRF, SQL injection protection, session management).
- Clean architecture following the MVT pattern.
- Excellent REST integration via **Django REST Framework**.

Additionally, the team has solid experience in Python, reducing the learning curve and technical risk.

### Frontend — React

The frontend will be developed in **React**, enabling:

- Dynamic and highly interactive user interfaces.
- Clear separation between presentation layer and business logic.
- Reusable component-based architecture.
- Efficient integration with REST APIs.
- Long-term scalability and maintainability.

The frontend-backend decoupling allows independent evolution of both layers and facilitates future expansions (e.g., mobile application).

### Containerization and Orchestration

The entire application will be containerized using **Docker**, ensuring reproducible environments, dev-to-production consistency, dependency isolation, and controlled deployments.

Container orchestration will be defined based on the final project scope, considering options such as **Kubernetes (EKS)** or AWS managed services for horizontal scalability and high availability.

### Infrastructure and Deployment

Deployment will be carried out on **AWS**, leveraging:

| Service | Purpose |
|---|---|
| EC2 / ECS | Compute and container hosting |
| RDS | PostgreSQL database |
| S3 | Static files and image storage |
| CloudWatch | Monitoring and security |

This architecture ensures scalability, resilience, and alignment with industry standards.

---

## 1.3 Team Members and Roles

| Name | Role | Responsibilities |
|---|---|---|
| Andrés Vélez Rendón | Backend Lead & Architecture | Domain model design, REST APIs, security, AWS deployment |
| Tomás Ramírez | Frontend Lead | UI/UX design, React implementation, backend integration |
| Felipe Gómez | DevOps & Infrastructure | Dockerization, environment configuration, continuous integration |

The role distribution follows a clear technical structure that separates responsibilities, minimizes overlap, and enables parallel development.

---

## 1.4 Target Audience and System Context

### Context Diagram

The following diagram describes the actors and external systems that interact with the platform, along with the nature of each interaction.
```
                          ┌─────────────────────────────────────┐
                          │                                     │
    ┌──────────┐          │      MULTI-TENANT MARKETPLACE       │          ┌──────────────────┐
    │  Seller  │─────────▶│            PLATFORM                 │◀─────────│  Administrator   │
    │  (SME)   │◀─────────│                                     │─────────▶│                  │
    └──────────┘          │   Django · React · Docker · AWS     │          └──────────────────┘
   Store config,          │                                     │         Seller validation,
   Product mgmt,          └──────────┬──────────┬───────────────┘         Transaction monitoring,
   Order fulfillment                 │          │                         Policy enforcement
                                     │          │
                          ┌──────────▼┐    ┌────▼───────────────┐
                          │  End User  │    │  External Systems  │
                          │ (Customer) │    │                    │
                          └────────────┘    │ • Payment Gateway  │
                         Browse, purchase,  │ • Email Service    │
                         track orders       │ • AWS (S3, RDS)    │
                                            │ • Web Browsers     │
                                            └────────────────────┘
```

### Actor–System Interaction Matrix

| Actor / System | Type | Interaction with Platform | Direction |
|---|---|---|---|
| **Seller (SME)** | Primary User | Registers, configures store and subdomain, manages catalog and inventory, fulfills orders, creates collaborative products | Bidirectional |
| **End Customer** | Primary User | Browses marketplace, selects products, adds to cart, completes payment, receives order confirmation | Bidirectional |
| **Platform Administrator** | Internal User | Validates seller accounts, monitors transactions, enforces platform policies, manages incidents | Bidirectional |
| **Payment Gateway** | External System | Processes electronic transactions, returns payment confirmation or rejection | Bidirectional |
| **Transactional Email Service** | External System | Sends order confirmations, registration emails, and notifications | Outbound |
| **AWS Infrastructure** | External System | Provides compute (EC2/ECS), database (RDS/PostgreSQL), and storage (S3) services | Bidirectional |
| **Web Browsers** | Client System | Renders the React frontend; supports desktop and mobile devices | Inbound |

---

## 1.5 Interaction Flow

**Seller:**
`Registration → Store setup → Product creation → Order reception → Dispatch management → Collaborative combo creation`

**Customer:**
`Marketplace browsing → Product selection → Cart → Payment → Order confirmation`

**Administrator:**
`Seller validation → Transaction supervision → Incident management`

---

## 1.6 Glossary

| Term | Definition |
|---|---|
| **Multi-tenant Marketplace** | A platform where multiple sellers operate under a shared infrastructure with logical data isolation. |
| **SaaS** | Software-as-a-Service model, accessible via browser under a subscription. |
| **Custom Subdomain** | A unique URL assigned to each store within the platform ecosystem. |
| **Collaborative Sale** | A composite product offered by multiple sellers with a predefined revenue split. |
| **Payment Gateway** | An external service that processes electronic transactions. |