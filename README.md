# TradeLink – B2B Wholesale Marketplace

**Connecting businesses. Simplifying wholesale trade.**

TradeLink is a full-stack Business-to-Business (B2B) wholesale marketplace designed to connect retailers and business buyers with wholesalers, distributors, and suppliers through a centralized digital platform.

The platform simplifies wholesale product discovery, supplier comparison, quotation requests, and purchasing order management.

Initially designed for the Ethiopian market, TradeLink focuses on packaged food and non-perishable grocery products, providing businesses with a structured way to discover suppliers and manage wholesale purchasing activities.

> **Project Status:** Portfolio Project – MVP Development  
> **Initial Market:** Addis Ababa, Ethiopia  
> **Currency:** Ethiopian Birr (ETB)

---

## Table of Contents

- [Overview](#overview)
- [Problem Statement](#problem-statement)
- [Our Solution](#our-solution)
- [Objectives](#objectives)
- [User Roles](#user-roles)
- [Core Features](#core-features)
- [Technology Stack](#technology-stack)
- [System Architecture](#system-architecture)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Environment Variables](#environment-variables)
- [Main Workflows](#main-workflows)
- [Security](#security)
- [Future Enhancements](#future-enhancements)
- [Project Documentation](#project-documentation)
- [Contributing](#contributing)
- [License](#license)

---

## Overview

Traditional wholesale purchasing often involves contacting suppliers individually, comparing prices manually, and managing purchasing arrangements through separate communication channels.

TradeLink aims to simplify this process by providing a centralized marketplace where buyers can discover products, connect with suppliers, request quotations, compare offers, and manage orders.

Rather than functioning as a conventional e-commerce store, TradeLink focuses on business-to-business purchasing workflows, particularly bulk orders and supplier quotations.

## Problem Statement

Businesses may experience several difficulties when managing wholesale purchasing:

- Difficulty discovering suitable wholesale suppliers.
- Time-consuming supplier and price comparisons.
- Limited visibility into available products and minimum order quantities.
- Disorganized quotation and purchasing processes.
- Difficulty maintaining structured supplier and order records.

These challenges form the problem assumptions addressed by the TradeLink project.

## Our Solution

TradeLink provides a digital marketplace that brings wholesale buyers and suppliers together.

The platform introduces a structured purchasing workflow:

1. Suppliers register their businesses and publish products.
2. Buyers browse products and discover suppliers.
3. Buyers submit Requests for Quotation (RFQs).
4. Suppliers respond with quotations.
5. Buyers compare available offers.
6. Buyers accept a suitable quotation.
7. The platform generates and manages the associated order.

## Objectives

- Centralize wholesale product discovery.
- Connect buyers with relevant suppliers.
- Simplify wholesale price and offer comparisons.
- Provide a structured quotation management system.
- Support purchasing order creation and tracking.
- Provide suppliers with product and inventory management tools.
- Establish business profiles and supplier verification mechanisms.
- Deliver a secure and maintainable full-stack application.

---

## User Roles

TradeLink supports three primary user roles.

### 1. Buyer

Business buyers can:

- Create and manage business profiles.
- Browse wholesale products.
- Search and filter products.
- Discover suppliers.
- Submit quotation requests.
- Compare supplier quotations.
- Accept quotations.
- Manage purchasing orders.
- Review completed transactions.

### 2. Supplier

Suppliers can:

- Register and manage business profiles.
- Submit business verification requests.
- Publish and manage product listings.
- Set wholesale prices and minimum order quantities.
- Update product availability.
- View eligible quotation requests.
- Submit quotations.
- Manage purchasing orders.
- View business analytics.

### 3. Administrator

Administrators can:

- Manage user accounts.
- Manage business profiles.
- Review supplier verification requests.
- Manage product categories.
- Moderate product listings.
- Monitor quotation and order activities.
- Manage reported users and listings.
- View platform statistics.

---

## Core Features

The following features define the planned MVP scope. Implementation status will be updated as development progresses.

| Feature | Description |
|---|---|
| Authentication | Secure registration and login |
| Role-based access | Separate buyer, supplier, and admin permissions |
| Business profiles | Business information and verification |
| Product marketplace | Wholesale product catalog |
| Search and filtering | Discover products and suppliers |
| RFQ management | Submit and manage quotation requests |
| Quotation management | Submit and compare supplier offers |
| Order management | Generate and track purchasing orders |
| Notifications | Updates about important activities |
| Reviews and ratings | Feedback on completed transactions |
| Admin dashboard | Centralized platform management |
| Analytics | Business and platform activity summaries |

### Key Feature: Request for Quotation (RFQ)

The RFQ workflow is one of the central features of TradeLink.

Instead of contacting multiple suppliers individually, a buyer can submit a quotation request specifying:

- Required product.
- Requested quantity.
- Delivery location.
- Additional requirements.
- Response deadline.

Eligible suppliers can respond with their offers, allowing the buyer to compare prices, quantities, and delivery terms before selecting a quotation.

---

## Technology Stack

TradeLink uses a modern JavaScript/TypeScript full-stack technology stack.

### Frontend

- **React** – Component-based user interface.
- **TypeScript** – Static typing and maintainability.
- **Tailwind CSS** – Responsive styling.
- **React Router** – Application navigation.
- **TanStack Query** – Server-state management.
- **Recharts** – Dashboard data visualization.

### Backend

- **Node.js** – JavaScript runtime.
- **Express.js** – REST API framework.
- **TypeScript** – Backend type safety.
- **Mongoose** – MongoDB object modeling.
- **Zod** – Request validation.
- **JWT** – Authentication and session handling.

### Database and Supporting Services

- **MongoDB** – Primary database.
- **Cloudinary** – Product and business image storage.
- **Socket.IO** – Planned real-time communication.
- **Git and GitHub** – Version control and collaboration.

### Testing

- **Vitest** – Unit and component testing.
- **Playwright** – End-to-end testing.

---

## System Architecture

TradeLink follows a modular monolithic architecture.

The frontend communicates with the backend through RESTful APIs. The backend handles authentication, authorization, validation, business logic, and database operations.

```text
              TRADELINK
                  |
         React + TypeScript
                  |
             REST API
                  |
         Node.js + Express
                  |
          Backend Modules
                  |
     +------------+------------+
     |            |            |
    Auth        Products      Users
     |            |            |
 Businesses     RFQs       Quotations
     |            |            |
     +------------+------------+
                  |
              Orders
                  |
               MongoDB
                  |
          External Services
          /              \
     Cloudinary       Notifications
```

---

## Project Structure

The project uses a monorepo structure to organize frontend, backend, and documentation.

```text
tradelink-b2b-marketplace/
│
├── client/
│   └── src/
│       ├── assets/
│       ├── components/
│       ├── layouts/
│       ├── pages/
│       │   ├── public/
│       │   ├── buyer/
│       │   ├── supplier/
│       │   └── admin/
│       ├── hooks/
│       ├── services/
│       ├── context/
│       ├── types/
│       └── utils/
│
├── server/
│   └── src/
│       ├── config/
│       ├── middleware/
│       ├── modules/
│       │   ├── auth/
│       │   ├── users/
│       │   ├── businesses/
│       │   ├── products/
│       │   ├── categories/
│       │   ├── rfqs/
│       │   ├── quotations/
│       │   ├── orders/
│       │   ├── reviews/
│       │   ├── notifications/
│       │   └── admin/
│       ├── utils/
│       ├── app.ts
│       └── server.ts
│
├── docs/
│   ├── SRS.md
│   ├── architecture.md
│   ├── database-design.md
│   └── api-documentation.md
│
├── .gitignore
└── README.md
```

---

## Getting Started

Follow these instructions to set up the project locally once the frontend and backend applications have been initialized.

### Prerequisites

Make sure you have installed:

- Node.js (LTS version).
- npm.
- MongoDB or a MongoDB Atlas account.
- Git.
- A code editor such as Visual Studio Code.

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/tradelink-b2b-marketplace.git
```

### 2. Navigate to the Project

```bash
cd tradelink-b2b-marketplace
```

### 3. Install Frontend Dependencies

```bash
cd client
npm install
```

### 4. Install Backend Dependencies

Open another terminal:

```bash
cd server
npm install
```

### 5. Configure Environment Variables

Create `.env` files using the required environment variables documented below.

### 6. Run the Application

Start the backend:

```bash
cd server
npm run dev
```

Start the frontend in another terminal:

```bash
cd client
npm run dev
```

The frontend and backend development commands will be finalized when the project configuration is established.

---

## Environment Variables

The backend will require environment variables similar to the following:

```env
PORT=5000
NODE_ENV=development

MONGODB_URI=your_mongodb_connection_string

JWT_ACCESS_SECRET=your_access_token_secret
JWT_REFRESH_SECRET=your_refresh_token_secret

CLIENT_URL=http://localhost:5173

CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret
```

Never commit actual secrets, passwords, API keys, or database credentials to GitHub.

A `.env.example` file should contain placeholder values only.

---

## Main Workflows

### Buyer Workflow

```text
Register
   |
Create Business Profile
   |
Browse Products
   |
Select Product
   |
Create RFQ
   |
Receive Quotations
   |
Compare Offers
   |
Accept Quotation
   |
Manage Order
```

### Supplier Workflow

```text
Register
   |
Create Business Profile
   |
Submit Verification
   |
Publish Products
   |
Receive RFQs
   |
Submit Quotations
   |
Manage Orders
   |
Update Order Status
```

### Administrator Workflow

```text
Login
   |
Admin Dashboard
   |
Manage Users and Businesses
   |
Review Verification Requests
   |
Manage Products and Categories
   |
Monitor Platform Activities
```

---

## Security

Security is an important consideration in TradeLink.

The application is designed to incorporate:

- Secure password hashing.
- Authentication and authorization.
- Role-based access control.
- Backend resource ownership verification.
- Request validation.
- Protected API endpoints.
- Rate limiting.
- Secure handling of environment variables.
- Appropriate access restrictions for business and transaction information.

---

## Future Enhancements

The following features are considered for future versions:

- Integrated payment services.
- Logistics and delivery integrations.
- Real-time buyer-supplier messaging.
- AI-powered supplier recommendations.
- Wholesale price trend analysis.
- Demand forecasting.
- Advanced business analytics.
- Mobile applications.
- Multi-branch business management.
- Expansion into additional Ethiopian cities and product categories.

---

## Project Documentation

TradeLink's software requirements and technical documentation will be maintained in the `docs/` directory.

- **Software Requirements Specification (SRS):** Defines functional and non-functional requirements.
- **System Design Document (SDD):** Describes system architecture and design decisions.
- **Database Design:** Documents collections, schemas, and relationships.
- **API Documentation:** Describes backend endpoints and request/response formats.

---

## Contributing

This project is being developed as a portfolio project.

Contributions, suggestions, and constructive feedback are welcome.

For proposed improvements:

1. Fork the repository.
2. Create a feature branch.
3. Make your changes.
4. Test your implementation.
5. Submit a pull request.

---

## License

A license has not yet been selected. Usage and redistribution permissions will be defined before the project is released as an open-source project.

---

**TradeLink – Connecting businesses. Simplifying wholesale trade.**
