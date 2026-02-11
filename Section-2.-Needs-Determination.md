
## 2.1 Functional Requirements

## Requirements Elicitation Technique

The primary requirements elicitation technique used in this project was a **semi-structured interview** with the client (the store representative). This approach was selected because the client operates as a small business without formalized digital processes or documented system specifications. In such contexts, structured technical documentation is typically unavailable, and operational knowledge resides directly with the business owner.

The semi-structured interview allowed the team to prepare guiding questions in advance (regarding order management, inventory control, payment processing, and daily operational challenges), while maintaining flexibility to explore issues that emerged during the conversation. This method ensured that requirements were grounded in real operational pain points rather than assumptions.

In addition to the interview, the team performed **direct observation of the current sales workflow**. The store currently manages:

- Inventory through manually updated Excel spreadsheets.
- Orders and payment confirmations through WhatsApp conversations.
- Payment validation based on screenshots or direct message confirmations.

The team had access to the Excel documents used for inventory tracking, which provided evidence of manual stock updates and lack of automation. Additionally, WhatsApp message flows were reviewed (with client consent) to understand how orders are placed, confirmed, and validated. This observation confirmed that all transactions are currently initiated and coordinated via messaging platforms, with no centralized order management system.

These evidences supported the identification of critical system needs such as centralized order tracking, automated inventory updates, and structured payment confirmation mechanisms.

The combination of semi-structured interviews and direct process observation was appropriate for the scale of the client’s operation and ensured that the defined functional requirements directly reflect the store’s real operational challenges.

The following functional requirements were defined based on interviews with the client (a specific SME store), direct observation of their current sales process through social media and messaging platforms, and internal system modeling sessions. These requirements reflect both the immediate needs of the client and the scalable architecture envisioned for future marketplace expansion.

### Seller Management

FR1. The system must allow a seller to register using secure credentials (email and password).

FR2. The system must allow a seller to authenticate and access a protected dashboard.

FR3. The system must allow a seller to update store profile information, including name, description, contact information, and branding elements.

FR4. The system must allow an administrator to approve or reject seller registration requests.

FR5. The system must allow an administrator to suspend or deactivate a seller account.

---

### Product and Inventory Management

FR6. The system must allow a seller to create new products including name, description, price, images, and available stock quantity.

FR7. The system must allow a seller to edit product information after creation.

FR8. The system must allow a seller to deactivate or delete products from public visibility.

FR9. The system must automatically update product inventory when an order is successfully completed.

FR10. The system must prevent purchases of products whose stock quantity is zero.

---

### Order Management

FR11. The system must allow customers to add products to a shopping cart.

FR12. The system must allow customers to modify quantities or remove products from the cart before checkout.

FR13. The system must allow customers to complete a checkout process including shipping information entry.

FR14. The system must create an order record in the database once payment is confirmed.

FR15. The system must allow sellers to view and manage incoming orders from a centralized dashboard.

FR16. The system must allow sellers to update order status (e.g., pending, confirmed, shipped, completed).

---

### Payment and Notifications

FR17. The system must integrate with an external payment gateway to process online payments securely.

FR18. The system must receive and store payment confirmation or rejection responses from the payment gateway.

FR19. The system must send automated email notifications to customers upon successful order confirmation.

FR20. The system must send automated email notifications to sellers when a new order is placed.

---

### Marketplace and Scalability Features

FR21. The system architecture must support multiple sellers operating under a multi-tenant structure.

FR22. The system must allow customers to browse products either through an individual store URL or through a shared marketplace view.

FR23. The system must generate a unique store URL structure (subdomain-ready architecture) for each seller.

FR24. The system must implement role-based access control distinguishing at least three roles: seller, administrator, and customer.

FR25. The system must log critical events (user login, product creation, order placement, payment confirmation) for auditing purposes.


## 2.2 Competitive Analysis

In order to properly position the proposed solution, three established platforms with similar functionalities were analyzed. The objective of this analysis is not to compete directly with large-scale commercial solutions, but to understand their value propositions, pricing models, and limitations relative to the specific needs of the client (a single SME store) and the scalable marketplace vision of the project.

---

### 1. Shopify

**Company:** Shopify Inc.  
**Business Model:** SaaS E-commerce Platform  
**Cost:** Starting at approximately $39 USD/month (Basic Plan), plus transaction fees depending on payment method.

**Overview:**

Shopify is a globally recognized SaaS platform that enables businesses to create fully functional online stores. It provides hosting, templates, payment integration, analytics, and app extensions within a subscription-based model.

**Strengths:**

- Mature and stable infrastructure.
- Wide ecosystem of plugins and integrations.
- Professional store templates.
- Reliable hosting and security.

**Limitations Relative to Our Solution:**

- Focused on independent stores rather than collaborative multi-seller ecosystems.
- Does not natively support revenue-sharing models between different sellers.
- Monthly subscription cost may be restrictive for early-stage micro-businesses.
- Customization beyond templates often requires paid extensions.

**Differentiation:**

The proposed solution focuses on combining individual store autonomy with marketplace collaboration capabilities and a lower-cost academic prototype structure tailored for small businesses in digital transition.

---

### 2. Mercado Libre

**Company:** Mercado Libre Inc.  
**Business Model:** Commission-Based Marketplace  
**Cost:** Commission per sale (percentage varies by product category).

**Overview:**

Mercado Libre is one of the largest online marketplaces in Latin America. Sellers list products on a centralized platform where transactions are managed under Mercado Libre’s ecosystem.

**Strengths:**

- High customer traffic.
- Integrated logistics and payment services.
- Strong regional brand recognition.

**Limitations Relative to Our Solution:**

- Sellers do not operate independent branded stores at infrastructure level.
- The platform controls visibility algorithms and commission structures.
- No structural support for collaborative product creation between independent sellers.
- High dependency on platform policies and commission model.

**Differentiation:**

The proposed system aims to preserve seller autonomy through personalized store identity while enabling marketplace exposure and future collaborative sales mechanisms.

---

### 3. Tiendanube (Nuvemshop)

**Company:** Tiendanube (Latin American SaaS provider)  
**Business Model:** SaaS Store Builder  
**Cost:** Subscription model starting approximately between $25–$50 USD/month depending on plan.

**Overview:**

Tiendanube allows small businesses to create independent online stores with integrated payment and shipping solutions.

**Strengths:**

- Designed specifically for SMEs.
- Localized payment integrations.
- Template-based store creation.

**Limitations Relative to Our Solution:**

- No built-in shared marketplace environment between stores.
- No native revenue-sharing functionality between independent sellers.
- Monthly subscription cost regardless of sales volume.

**Differentiation:**

The proposed project combines store builder capabilities with a marketplace-ready architecture, allowing structured scalability toward multi-seller interaction.

---

## Comparative Summary

| Platform        | Model Type              | Cost Structure                | Main Limitation Compared to Proposed Solution |
|----------------|-------------------------|------------------------------|----------------------------------------------|
| Shopify        | SaaS Store Builder      | Monthly subscription + fees  | No collaborative marketplace logic           |
| Mercado Libre  | Centralized Marketplace | Commission per transaction   | Limited seller autonomy                     |
| Tiendanube     | SaaS Store Builder      | Monthly subscription         | No multi-seller shared ecosystem             |

---

## Strategic Positioning

The proposed platform is positioned as:

- A structured digitalization tool for a specific SME client.
- Architecturally designed to evolve into a multi-tenant marketplace.
- Focused on operational formalization rather than large-scale marketplace competition.
- Developed with industry-standard technologies (Django, React, Docker, AWS).
- A lower-cost alternative prototype tailored to businesses transitioning from informal digital sales.

This positioning allows the project to remain realistic in scope while demonstrating clear architectural scalability and differentiation from existing commercial platforms.

<img width="1899" height="903" alt="gol1" src="https://github.com/user-attachments/assets/47cb6cd9-2a56-4f50-bf31-cd6e8c2c4ada" />
![gol2](https://github.com/user-attachments/assets/0e12f951-0270-4c1c-8eaa-a672d9a00ff3)
![gol3](https://github.com/user-attachments/assets/7dd6f173-63cc-4464-8972-6b6cde7c11c6)
![gol4](https://github.com/user-attachments/assets/b3d4ebe5-89fb-4ebb-9304-e57590e88f2b)
