<div align="center">

# 🌮 Foodie — Food Delivery & Restaurant Management

### *Seamless Online Food Ordering, Real-Time Order Tracking & Restaurant POS System*

[![Vue.js](https://img.shields.io/badge/Vue.js-3.2.13-4FC08D?style=for-the-badge&logo=vuedotjs&logoColor=white)](https://vuejs.org/)
[![Node.js](https://img.shields.io/badge/Node.js-18+-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)](https://nodejs.org/)
[![Express.js](https://img.shields.io/badge/Express.js-4.18.1-000000?style=for-the-badge&logo=express&logoColor=white)](https://expressjs.com/)
[![MySQL](https://img.shields.io/badge/MySQL-8.0-4479A1?style=for-the-badge&logo=mysql&logoColor=white)](https://www.mysql.com/)
[![Vuex](https://img.shields.io/badge/Vuex-4.0.2-4FC08D?style=for-the-badge&logo=vuedotjs&logoColor=white)](https://vuex.vuejs.org/)
[![Vue Router](https://img.shields.io/badge/Vue_Router-4.1.2-4FC08D?style=for-the-badge&logo=vue.js&logoColor=white)](https://router.vuejs.org/)
[![Axios](https://img.shields.io/badge/Axios-0.27.2-5A29E4?style=for-the-badge&logo=axios&logoColor=white)](https://axios-http.com/)

> **Foodie (Project-FD)** is an end-to-end full-stack web application designed for modern food ordering and restaurant operations. It features a responsive customer-facing storefront, dynamic menu filtering, interactive shopping cart, secure checkout, live multi-stage order tracking, dining table reservations, an administrative order dispatch console with dark mode, and an integrated restaurant point-of-sale (POS) subsystem.

[**Report Bug**](https://github.com/Aryansinha123/FoodDelivery/issues) · [**Request Feature**](https://github.com/Aryansinha123/FoodDelivery/issues)

---

</div>

## 📑 Table of Contents

- [Overview](#-overview)
- [Key Features](#-key-features)
- [Tech Stack](#-tech-stack)
- [System Architecture](#-system-architecture)
- [Project Structure](#-project-structure)
- [Application Flow Diagrams](#-application-flow-diagrams)
  - [1. User Authentication Flow](#1-user-authentication-flow)
  - [2. Menu Discovery & Cart Management Flow](#2-menu-discovery--cart-management-flow)
  - [3. Checkout & Order Placement Flow](#3-checkout--order-placement-flow)
  - [4. Real-Time Order Lifecycle & Status Progression](#4-real-time-order-lifecycle--status-progression)
  - [5. Table Reservation Flow](#5-table-reservation-flow)
  - [6. Admin Dispatch & Management Flow](#6-admin-dispatch--management-flow)
- [Database Relationship Schema](#-database-relationship-schema)
- [API Reference](#-api-reference)
  - [Food Endpoints](#food-endpoints)
  - [User & Authentication Endpoints](#user--authentication-endpoints)
  - [Cart Endpoints](#cart-endpoints)
  - [Booking / Reservation Endpoints](#booking--reservation-endpoints)
  - [Order Status & Bill Details Endpoints](#order-status--bill-details-endpoints)
- [Getting Started](#-getting-started)
  - [Prerequisites](#prerequisites)
  - [1. Database Setup](#1-database-setup)
  - [2. Backend Setup](#2-backend-setup)
  - [3. Frontend Setup](#3-frontend-setup)
- [Admin Portal & Credentials](#-admin-portal--credentials)
- [Restaurant POS Module](#-restaurant-pos-module)
- [Contributing](#-contributing)
- [License](#-license)
- [Author](#-author)

---

## 🌟 Overview

**Foodie** bridges the gap between hungry diners and restaurant operations. Built with a decoupled architecture — a reactive **Vue 3** single-page application on the frontend and an asynchronous **Node.js Express** REST engine backed by **MySQL** on the backend — the platform delivers sub-second menu searches, cart synchronization, order placement, and live visual delivery milestone tracking.

Beyond customer ordering, the system provides an **Admin Control Center** for live kitchen fulfillment, order status progression, and item management, as well as a specialized **Restaurant POS** sub-module for on-premise billing, cashiers, and dine-in workflows.

---

## ✨ Key Features

| Domain | Key Capabilities |
|---|---|
| 🍔 **Menu & Discovery** | Categorized menu catalog (Tacos, Burritos, Nachos, Sides, Desserts, Beverages), keyword search, price & rating sorting, quick-view modal preview |
| 🛒 **Cart & Pricing** | Persistent user carts, live item increment/decrement, tax & discount computation, delivery fee rules |
| 💳 **Checkout & Billing** | Flexible delivery scheduling ("Now" or scheduled time), address validation, payment method selector (Cash on Delivery / Card), automated bill generation |
| 📍 **Live Order Tracking** | 5-phase visual progress tracker (`Confirmed` ➔ `Preparing` ➔ `Checking` ➔ `Delivering` ➔ `Delivered`), order history, line-item receipt breakdown |
| 🪑 **Table Reservation** | Online dining table booking with guest counts, date-time selector, table allocation, and custom dining notes |
| 🛡️ **User Accounts** | User registration, login verification, profile management, and session state persistence via Vuex |
| 📊 **Admin Dashboard** | Live kitchen queue, status advancement controls, order payment toggle, cancellation management, dark/light theme switch |
| 🧾 **Restaurant POS** | Dedicated on-premise Point-of-Sale module for dine-in operations, cashier registers, and receipt generation |

---

## 🛠 Tech Stack

### Frontend
- **Framework:** [Vue.js 3](https://vuejs.org/) (Composition / Options API, SFC)
- **State Management:** [Vuex 4](https://vuex.vuejs.org/) (Centralized reactive store for user session and menu catalog)
- **Routing:** [Vue Router 4](https://router.vuejs.org/) (SPA routing with dynamic routes and navigation guards)
- **HTTP Client:** [Axios](https://axios-http.com/) (Centralized base URL and request handlers)
- **UI & Styling:** Custom CSS3 & Scss, Bootstrap grid utilities, FontAwesome 6 icons, responsive layouts
- **Notifications:** `vue-basic-alert`

### Backend
- **Runtime:** [Node.js](https://nodejs.org/) (ES Modules `type: "module"`)
- **Web Framework:** [Express.js 4](https://expressjs.com/) (Modular routing, JSON body parsers, CORS middleware)
- **Database Driver:** [mysql2](https://github.com/sidorares/node-mysql2) (Prepared statements, connection pooling)
- **Development Tooling:** [Nodemon](https://nodemon.io/) (Hot-reloading runtime)

### Database
- **Engine:** [MySQL](https://www.mysql.com/) relational database (`db_restaurant`)
- **Architecture:** Normalized relational schema with primary keys, foreign key constraints, and junction tables (`cart`, `billdetails`)

---

## 🏛 System Architecture

```mermaid
flowchart LR
    subgraph ClientLayer [Frontend Client - Vue 3 SPA]
        UI[Vue Components and Views]
        Store[Vuex State Store]
        Router[Vue Router]
        AxiosClient[Axios HTTP Client]
        UI --- Store
        UI --- Router
        Store --- AxiosClient
        UI --- AxiosClient
    end

    subgraph APILayer [REST API Backend - Express.js]
        ExpressApp[Express App and Middleware]
        RouteHandlers[Route Controllers]
        ModelLayer[Data Access Models]
        ExpressApp --> RouteHandlers
        RouteHandlers --> ModelLayer
    end

    subgraph StorageLayer [Relational Database]
        DB[(MySQL Database)]
        ModelLayer --> DB
        DB --> ModelLayer
    end

    AxiosClient -->|JSON REST API| ExpressApp
```

---

## 📁 Project Structure

```
Project-FD/
├── backend/                              # Express.js REST API Server
│   ├── config/
│   │   └── database.js                   # MySQL connection configuration (mysql2)
│   ├── controllers/                      # Business logic controllers
│   │   ├── billdetails.js                # Order line-item queries & inserts
│   │   ├── billstatus.js                 # Order tracking lifecycle & status transitions
│   │   ├── booktable.js                  # Table reservation handling
│   │   ├── cart.js                       # User cart items CRUD & quantities
│   │   ├── food.js                       # Menu items CRUD & category fetching
│   │   └── user.js                       # Authentication & account creation
│   ├── models/                           # Direct SQL abstraction models
│   │   ├── BillDetailsModel.js           # billdetails table queries
│   │   ├── BillStatusModel.js            # billstatus table queries
│   │   ├── BookTableModel.js             # booktable table queries
│   │   ├── CartModel.js                  # cart table queries
│   │   ├── FoodModel.js                  # food table queries
│   │   └── UserModel.js                  # user table queries
│   ├── routes/
│   │   └── routes.js                     # Unified Express router definition
│   ├── index.js                          # Server entry point, CORS, static server
│   └── package.json                      # Backend dependencies & start scripts
│
├── frontend/                             # Vue.js 3 Single Page Application
│   ├── public/                           # HTML template & static assets
│   │   ├── delivery-icon.svg
│   │   ├── logo-main.jpg
│   │   └── index.html
│   ├── src/
│   │   ├── admin/                        # Administrative console
│   │   │   ├── Admin.vue                 # Admin passcode authentication gate
│   │   │   ├── Dashboard.vue             # Dispatch board, dark mode, order actions
│   │   │   └── pswd.txt                  # Admin access credentials reference
│   │   ├── assets/                       # Images, food photos, global styles
│   │   │   ├── css/global_style.css
│   │   │   └── images/                   # Category graphics (tacos, burritos, etc.)
│   │   ├── components/                   # Reusable UI components
│   │   │   ├── Favorites.vue             # Favorite items drawer
│   │   │   ├── FooterComponent.vue       # Site footer
│   │   │   ├── NavBar.vue                # Navigation bar with dynamic cart count
│   │   │   ├── OrderDetails.vue          # Order receipt line-items modal
│   │   │   └── QuickView.vue             # Food item preview modal
│   │   ├── pages/                        # View components
│   │   │   ├── About.vue                 # Brand story & culinary values
│   │   │   ├── Cart.vue                  # Shopping cart management
│   │   │   ├── Checkout.vue              # Checkout, delivery details & billing
│   │   │   ├── Home.vue                  # Homepage with promotional banners
│   │   │   ├── Login.vue                 # Customer login page
│   │   │   ├── Menu.vue                  # Interactive menu with filters & search
│   │   │   ├── MyOrder.vue               # Live multi-step order tracker
│   │   │   ├── Promo.vue                 # Special deals & discounts
│   │   │   ├── Register.vue              # New user sign-up
│   │   │   ├── Table.vue                 # Table booking form
│   │   │   └── Thank.vue                 # Post-order confirmation screen
│   │   ├── resources/
│   │   │   └── db_restaurant.sql         # Base database schema & seed dataset
│   │   ├── router/
│   │   │   └── index.js                  # Vue Router configuration
│   │   ├── store/
│   │   │   └── index.js                  # Vuex store (user session, food catalog)
│   │   ├── App.vue                       # Root Vue component
│   │   ├── axios.js                      # Axios global configuration & base URL
│   │   └── main.js                       # Vue application bootstrapper
│   ├── package.json                      # Frontend dependencies & CLI scripts
│   └── vue.config.js                     # Vue CLI build settings
│
├── Restaurant-module/                    # Standalone Restaurant POS System
│   ├── RestaurantPOS/                    # On-premise POS interface (Admin/Cashier)
│   │   ├── DATABASE FILE/                # POS database schema (rposystem.sql)
│   │   └── Restro/                       # POS frontend & backend implementation
│   ├── dashboard.html                    # Quick restaurant dashboard mockup
│   └── index.html                        # Restaurant module entry point
│
├── Documentation/                        # Architectural Diagrams & Specifications
│   ├── ER DFD.pdf                        # Entity Relationship & Data Flow Diagrams
│   ├── SRS.pdf                           # Software Requirements Specification
│   └── WBS.pdf                           # Work Breakdown Structure
│
├── LICENSE                               # MIT License
└── README.md                             # Project documentation
```

---

## 🔄 Application Flow Diagrams

### 1. User Authentication Flow

```mermaid
flowchart TD
    A([User Visits Application]) --> B{Has Existing Account?}
    B -- No --> C[Open /register]
    C --> D[Submit: Name, Email, Phone, Password, Gender, DOB]
    D --> E[POST /api/users/]
    E --> F[Insert user record into database]
    F --> G[Account Created and Redirect to /login]

    B -- Yes --> H[Open /login]
    H --> I[Submit: Email and Password]
    I --> J[GET /api/users/:email]
    J --> K{User Exists and Password Matches?}
    K -- No --> L[Show Authentication Error Alert]
    K -- Yes --> M[Commit user payload to Vuex Store]
    M --> N[Persist user session in localStorage]
    N --> O[Redirect to Menu or Home]
```

---

### 2. Menu Discovery & Cart Management Flow

```mermaid
flowchart TD
    A([Customer visits /menu]) --> B[Vuex triggers action getFoodsData]
    B --> C[GET /api/foods]
    C --> D[Query all foods from database]
    D --> E[Render items with pricing, category tags and ratings]

    E --> F{Customer Interaction}
    F -- Filter or Search --> G[Filter by Category: taco, burrito, nachos, sides, dessert, drink]
    F -- Quick View --> H[Open QuickView Modal preview]
    F -- Add to Cart --> I{User Logged In?}

    I -- No --> J[Prompt Login Alert and Redirect to /login]
    I -- Yes --> K[GET /api/cartItem/:user_id/:food_id]
    K --> L{Item in Cart?}
    L -- Already Exists --> M[PUT /api/cartItem - Increment item quantity]
    L -- New Item --> N[POST /api/cartItem - Insert new cart row]
    M --> O[Update Vuex Cart Count Badge]
    N --> O
```

---

### 3. Checkout & Order Placement Flow

```mermaid
flowchart TD
    A([Customer proceeds to /checkout]) --> B[Fetch Cart items for current user]
    B --> C[Calculate Subtotal, Delivery Fee and Discount]
    C --> D[Enter Delivery Address, Phone, Schedule Time and Payment Method]
    D --> E[Customer clicks Order Now]
    
    E --> F[GET /api/billstatus/new - Fetch latest bill_id]
    F --> G[Compute new bill_id = latest_id + 1]
    
    G --> H[POST /api/billstatus - Record order status: 1 Confirmed, unpaid]
    H --> I[POST /api/billdetails - Insert line items and quantities]
    
    I --> J[DELETE /api/cartItem/:user_id - Clear shopping cart]
    J --> K[Redirect to /thank with Order Confirmation Details]
```

---

### 4. Real-Time Order Lifecycle & Status Progression

```mermaid
flowchart TD
    S1[Status 1: Confirmed - Kitchen received order] --> S2[Status 2: Preparing - Chef cooking meal]
    S2 --> S3[Status 3: Checking - Quality check and packaging]
    S3 --> S4[Status 4: Delivering - Driver on the way]
    S4 --> S5[Status 5: Delivered - Order completed]

    S1 -. Cancel .-> S0[Status 0: Cancelled]
    S2 -. Cancel .-> S0
    S3 -. Cancel .-> S0

    S1 --> V[Customer View in /myorder]
    S2 --> V
    S3 --> V
    S4 --> V
    S5 --> V

    A[Admin Dashboard] -->|Advance Status| S2
    A -->|Advance Status| S3
    A -->|Advance Status| S4
    A -->|Advance Status| S5
    A -->|Cancel Order| S0
```

---

### 5. Table Reservation Flow

```mermaid
flowchart TD
    A([Diner opens /table]) --> B[Fill Reservation Form: Name, Phone, Guests, Tables, Date and Notes]
    B --> C[Click Book A Table]
    C --> D{User Authenticated?}
    D -- No --> E[Attach guest user_id = 0]
    D -- Yes --> F[Attach logged-in user_id]
    E --> G[POST /api/booking]
    F --> G
    G --> H[Insert record into MySQL booktable]
    H --> I[Return success acknowledgment]
    I --> J[Display instant confirmation banner to diner]
```

---

### 6. Admin Dispatch & Management Flow

```mermaid
flowchart TD
    A([Admin navigates to /admin]) --> B[Enter Administrative Passcode]
    B --> C{Passcode Correct?}
    C -- No --> D[Access Denied Toast]
    C -- Yes --> E[Set Admin Session in Vuex Store]
    E --> F[Redirect to /admin/dashboard]
    
    F --> G[Fetch all orders via GET /api/billstatus]
    G --> H[Render Reactive Orders Table]
    
    H --> I{Admin Actions}
    I -- Advance Status --> J[Click Action Button - PUT /api/billstatus/:id]
    I -- Confirm Payment --> K[Click Paid Button - PUT /api/billstatus/paid/:id]
    I -- Cancel Order --> L[Click Cancel Button - PUT /api/billstatus/cancel/:id]
    I -- Personalize UI --> M[Switch Light Mode or Dark Mode]
```

---

## 🗄 Database Relationship Schema

```mermaid
erDiagram
    USER ||--o{ CART : "places items in"
    USER ||--o{ BOOKTABLE : "reserves"
    USER ||--o{ BILLSTATUS : "owns orders"
    FOOD ||--o{ CART : "is referenced by"
    FOOD ||--o{ BILLDETAILS : "is billed in"
    BILLSTATUS ||--|{ BILLDETAILS : "contains line items"

    USER {
        int user_id PK
        string user_name
        string user_email UK
        string user_phone
        string user_password
        string user_birth
        string user_gender
    }

    FOOD {
        int food_id PK
        string food_name
        string food_star
        string food_vote
        string food_price
        string food_discount
        string food_desc
        string food_status
        string food_type
        string food_category
        string food_src
    }

    CART {
        int user_id FK
        int food_id FK
        int item_qty
    }

    BOOKTABLE {
        int book_id PK
        string book_name
        string book_phone
        int book_people
        int book_tables
        int user_id FK
        string book_when
        string book_note
    }

    BILLSTATUS {
        int bill_id PK
        int user_id FK
        string bill_phone
        string bill_address
        string bill_when
        string bill_method
        int bill_discount
        int bill_delivery
        int bill_total
        string bill_paid
        int bill_status
    }

    BILLDETAILS {
        int bill_id FK
        int food_id FK
        int item_qty
    }
```

---

## 📡 API Reference

Base Server URL: `http://localhost:8001/api`

### Food Endpoints

| Method | Endpoint | Description | Request Body |
|---|---|---|---|
| `GET` | `/foods` | Retrieve all food items from the catalog | None |
| `GET` | `/foods/:id` | Retrieve specific food details by ID | None |
| `POST` | `/foods` | Create a new food catalog item | `{ food_name, food_price, food_star, ... }` |
| `PUT` | `/foods/:id` | Update food title and price | `{ food_name, food_price }` |
| `DELETE`| `/foods/:id` | Delete a food item by ID | None |

### User & Authentication Endpoints

| Method | Endpoint | Description | Request Body |
|---|---|---|---|
| `GET` | `/users/:email` | Look up user account credentials by email | None |
| `POST` | `/users/` | Register a new customer user profile | `{ user_name, user_email, user_phone, user_password, user_birth, user_gender }` |

### Cart Endpoints

| Method | Endpoint | Description | Request Body |
|---|---|---|---|
| `GET` | `/cartItem/:id` | Get all cart items for a user ID | None |
| `GET` | `/cartItem/:user_id/:food_id` | Check specific food item in a user's cart | None |
| `POST` | `/cartItem` | Add a new food item to cart | `{ user_id, food_id, item_qty }` |
| `PUT` | `/cartItem` | Update item quantity in cart | `{ user_id, food_id, item_qty }` |
| `DELETE`| `/cartItem/:user_id/:food_id` | Remove a specific item from cart | None |
| `DELETE`| `/cartItem/:id` | Clear entire cart for a given user ID | None |

### Booking / Reservation Endpoints

| Method | Endpoint | Description | Request Body |
|---|---|---|---|
| `POST` | `/booking` | Submit a table reservation | `{ book_name, book_phone, book_people, book_tables, user_id, book_when, book_note }` |

### Order Status & Bill Details Endpoints

| Method | Endpoint | Description | Request Body |
|---|---|---|---|
| `GET` | `/billstatus` | Fetch all orders across the system (Admin) | None |
| `GET` | `/billstatus/new` | Fetch the highest existing `bill_id` | None |
| `GET` | `/billstatus/user/:id` | Fetch all order histories for a customer ID | None |
| `GET` | `/billstatus/bill/:id` | Fetch order summary for a specific bill ID | None |
| `POST` | `/billstatus` | Create a new order billing header | `{ bill_id, user_id, bill_phone, bill_address, bill_when, bill_method, bill_discount, bill_delivery, bill_total, bill_paid, bill_status }` |
| `PUT` | `/billstatus/:id` | Advance order status to the next milestone (`+1`) | None |
| `PUT` | `/billstatus/paid/:id` | Mark order payment as settled (`bill_paid = 'true'`) | None |
| `PUT` | `/billstatus/cancel/:id`| Cancel order (`bill_status = 0`, `bill_paid = 'false'`) | None |
| `GET` | `/billdetails/:id` | Fetch all line items for an order by bill ID | None |
| `POST` | `/billdetails` | Insert an itemized order line item | `{ bill_id, food_id, item_qty }` |

---

## 🚀 Getting Started

### Prerequisites

- **Node.js**: v16.x, v18.x, or v20.x
- **npm** or **yarn**
- **MySQL Server** (Local MySQL, XAMPP, WAMP, or cloud MySQL instance)

---

### 1. Database Setup

1. Start your local MySQL service (e.g. through MySQL Server, XAMPP, or Docker).
2. Connect to MySQL client:
   ```bash
   mysql -u root -p
   ```
3. Create the database and import the seed schema:
   ```sql
   CREATE DATABASE db_restaurant;
   USE db_restaurant;
   ```
4. Run the SQL script located at `frontend/src/resources/db_restaurant.sql`:
   ```bash
   mysql -u root -p db_restaurant < frontend/src/resources/db_restaurant.sql
   ```
   > **Note:** If your MySQL instance runs on port `3306` (standard) rather than `3307`, update the port in `backend/config/database.js`:
   ```javascript
   const db = mysql.createConnection({
       host: "localhost",
       user: "root",
       password: "your_password",
       database: "db_restaurant",
       port: 3306 // or 3307
   });
   ```

---

### 2. Backend Setup

1. Open a terminal and navigate to the backend directory:
   ```bash
   cd backend
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Start the development server with Nodemon:
   ```bash
   npm start
   ```
   The backend API will initialize on `http://localhost:8001`. You should see:
   ```
   Server is running on port 8001.
   Successfully connected to the database.
   ```

---

### 3. Frontend Setup

1. Open a second terminal and navigate to the frontend directory:
   ```bash
   cd frontend
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Start the Vue development server:
   ```bash
   npm run serve
   ```
4. Open your browser and navigate to:
   ```
   http://localhost:8080
   ```

---

## 🔐 Admin Portal & Credentials

The application includes an internal operations dashboard for restaurant managers and kitchen staff:

- **Admin URL:** `http://localhost:8080/admin`
- **Default Access Passcode:** `25082002`

### Admin Features:
- **Order Pipeline Tracking:** Real-time visibility into all customer orders with customer details, delivery addresses, and payment indicators.
- **Milestone Advancement:** One-click transition for orders through kitchen preparation, packaging, dispatch, and completion.
- **Payment & Cancellation Controls:** Quickly toggle payment status or cancel problematic orders.
- **Theme Personalization:** Toggle between dark mode and light mode interfaces.

---

## 🍽 Restaurant POS Module

In addition to the online web ordering portal, this repository includes an integrated **Point of Sale (POS)** subsystem located in the [`Restaurant-module/`](./Restaurant-module/) directory:

- **Features:** Cashier terminal, table-side ordering, invoice printing, and on-premise inventory tracking.
- **Database:** Dedicated standalone schema located in `Restaurant-module/RestaurantPOS/DATABASE FILE/rposystem.sql`.
- **Quick Preview:** Open `Restaurant-module/index.html` or `Restaurant-module/dashboard.html` directly in any web browser for a static preview of the POS administrative interface.

---

## 🤝 Contributing

Contributions make the open-source community an amazing place to learn, inspire, and create. Any contributions you make are **greatly appreciated**!

1. Fork the Project
2. Create your Feature Branch:
   ```bash
   git checkout -b feature/AmazingFeature
   ```
3. Commit your Changes:
   ```bash
   git commit -m 'feat: Add some AmazingFeature'
   ```
4. Push to the Branch:
   ```bash
   git push origin feature/AmazingFeature
   ```
5. Open a Pull Request

---

## 📄 License

Distributed under the **MIT License**. See [`LICENSE`](./LICENSE) for more information.

---

## 👤 Author

**Aryan Sinha**

[![GitHub](https://img.shields.io/badge/GitHub-Aryansinha123-181717?style=flat-square&logo=github)](https://github.com/Aryansinha123)

---

<div align="center">

**Foodie** — Crafted with ❤️ for food lovers and restaurateurs everywhere.

</div>
