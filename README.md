<h1 align="center">
  🛒 SalesSavvy
</h1>

<p align="center">
  <strong>The Modern Enterprise eCommerce Solution</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Spring_Boot-F2F4F9?style=for-the-badge&logo=spring-boot" alt="Spring Boot">
  <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React">
  <img src="https://img.shields.io/badge/MySQL-005C84?style=for-the-badge&logo=mysql&logoColor=white" alt="MySQL">
  <img src="https://img.shields.io/badge/Redux-593D88?style=for-the-badge&logo=redux&logoColor=white" alt="Redux">
  <img src="https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white" alt="Tailwind CSS">
</p>

## 📖 Project Overview

**SalesSavvy** is a full-stack, scalable eCommerce web application engineered to deliver a seamless shopping experience. Built with a robust **Java Spring Boot** backend and a dynamic **React** frontend, it emphasizes clean architecture, strict security standards, and an exceptional user experience. It features JWT-based stateless authentication, a comprehensive shopping cart, and secure checkout powered by **Razorpay**.

## ✨ Key Features

- **Modern & Responsive UI**: Built with React and Tailwind CSS for a pixel-perfect, mobile-friendly experience with micro-animations.
- **Secure Authentication**: Stateless JWT (JSON Web Token) authentication managed by custom Spring Security filters.
- **Advanced State Management**: Centralized, predictable application state using Redux Toolkit to prevent unwanted view refreshes.
- **Payment Integration**: Secure, real-time transaction processing using the Razorpay API.
- **Robust Error Handling**: Clean backend exceptions mapped directly to polished frontend toast notifications.
- **Cart & Checkout**: Persistent cart management and a streamlined, multi-step checkout flow.

## 👥 User Roles

1. **Customer**: Can browse products, manage their cart, place orders securely, and view order history.
2. **Admin**: (Planned/Implemented) Can manage inventory, oversee incoming orders, and view platform analytics.

## 💻 Technology Stack

### Frontend
- **Framework**: React (Vite)
- **State Management**: Redux Toolkit
- **Styling**: Tailwind CSS
- **Routing**: React Router DOM (`react-router-dom`)
- **HTTP Client**: Axios (configured with `credentials: 'include'`)

### Backend
- **Framework**: Java Spring Boot 3.x
- **Security**: Spring Security & JWT
- **ORM**: Hibernate / Spring Data JPA
- **Database**: MySQL
- **Payment Gateway**: Razorpay API
- **Build Tool**: Maven

## 🏛 System Architecture

SalesSavvy follows a modern client-server architecture with a strict separation of concerns, ensuring high cohesion and low coupling:

1. **Presentation Layer (React)**: Handles UI/UX, routing, and dispatches actions to Redux slices for optimistic state updates. Runs locally on `http://localhost:5174`.
2. **Controller Layer (Spring Boot)**: Exposes RESTful API endpoints (e.g., `/api/products`). Handles HTTP request validation and DTO mapping. Runs on `http://localhost:9090`.
3. **Service Layer**: Contains the core business logic, isolating database operations from HTTP context.
4. **Data Access Layer (Repository)**: Interfaces with the MySQL database using Spring Data JPA.
5. **Database (MySQL)**: Persistent, relational storage for entities connected via `jdbc:mysql://localhost:3306/salessavvy`.

## 📁 Project Folder Structure

```text
SaleSavvy/
├── backend/                     # Spring Boot Application
│   ├── src/main/java/com/demo/
│   │   ├── controllers/         # REST API Endpoints
│   │   ├── dto/                 # Data Transfer Objects
│   │   ├── entities/            # JPA Entities (Models)
│   │   ├── repositories/        # Database Interfaces
│   │   ├── filter/              # Custom Security Filters (e.g. AuthenticationFilter)
│   │   └── services/            # Business Logic
│   └── src/main/resources/
│       └── application.properties # Backend Config
└── frontend/                    # React Application (Vite)
    ├── src/
    │   ├── assets/              # Static media
    │   ├── components/          # Reusable UI Components (Alerts, Buttons)
    │   ├── features/            # Redux Slices (State Management)
    │   ├── pages/               # Page-Level Components
    │   ├── services/            # API Client Config
    │   └── App.jsx              # Main App Router
    └── tailwind.config.js       # Design System Tokens
```

## 🗄 Database Design Overview

Core entities mapped to MySQL via Hibernate:
- `users`: Stores encrypted credentials, roles, and profiles.
- `products`: Stores product metadata, pricing, and stock levels.
- `cart_items`: Links users to products pending purchase (Many-to-One relationships).
- `orders` / `payment_details`: Records completed transactions, linked directly to Razorpay responses.

## 🔌 API Endpoints Documentation (Overview)

| Method | Endpoint | Description | Access |
|--------|----------|-------------|--------|
| POST | `/api/auth/register` | Register a new user account | Public |
| POST | `/api/auth/login` | Authenticate and receive JWT | Public |
| POST | `/api/auth/logout` | Invalidate session / Clear token | Private |
| GET | `/api/products` | Retrieve available products | Public |
| GET | `/api/cart` | Get the authenticated user's cart | Private |
| POST | `/api/orders/create` | Initiate a Razorpay order session | Private |

## 🔐 Authentication Flow (JWT)

1. **Login**: User submits credentials to `/api/auth/login`.
2. **Validation**: Spring Security validates the hash against the MySQL database.
3. **Token Generation**: The backend generates a signed JWT.
4. **Client Storage**: The token is stored securely on the frontend (and passed via headers or secure cookies).
5. **Route Guarding**: The custom `AuthenticationFilter` intercepts incoming requests to protected routes, validates the token signature, and sets the `SecurityContext`.
6. **Logout**: Frontend dispatches a logout action that securely wipes local Redux state and destroys the token context.

## 💳 Payment Integration (Razorpay)

1. Frontend initiates checkout, requesting an order creation from the backend.
2. Backend communicates with the Razorpay API to generate a secure, unique `order_id`.
3. Frontend injects the Razorpay checkout script and opens the modal using the `order_id` and test key (`rzp_test_...`).
4. Upon successful payment, Razorpay returns a `payment_id` and cryptographic `signature`.
5. Frontend sends these details back to the Spring Boot API, which verifies the signature before confirming the order in the database.

## 🚀 Installation and Setup

### Prerequisites
- Node.js (v18+)
- Java JDK 17+
- MySQL Server (running on port 3306)
- Maven

### 1. Database Setup
Create the MySQL database before starting the backend:
```sql
CREATE DATABASE salessavvy;
```

### 2. Backend Configuration & Setup
1. Navigate to the backend directory.
2. Update `src/main/resources/application.properties`:
```properties
# Database Configuration
spring.datasource.url=jdbc:mysql://localhost:3306/salessavvy
spring.datasource.username=root
spring.datasource.password=your_mysql_password
spring.jpa.hibernate.ddl-auto=update

# Razorpay Test Keys
razorpay.key.id=rzp_test_your_key_here
razorpay.key.secret=your_secret_here

# JWT Security
jwt.secret=your_super_secret_key_for_jwt_signing
```
3. Run the Spring Boot application using Maven:
```bash
mvn spring-boot:run
```
*The backend API will start on `http://localhost:9090`.*

### 3. Frontend Configuration & Setup
1. Navigate to the frontend directory.
2. Create a `.env` file in the frontend root:
```env
VITE_API_BASE_URL=http://localhost:9090/api
VITE_RAZORPAY_KEY_ID=rzp_test_your_key_here
```
3. Install dependencies and start the Vite development server:
```bash
npm install
npm run dev
```
*The frontend application will start on `http://localhost:5174`.*

## 📸 Screenshots

*(Add your screenshots to a `screenshots` folder and replace the placeholders below)*

| Home Page / Dashboard | Product Listing |
|-----------------------|-----------------|
| `![Home Page](./screenshots/home.png)` | `![Product Details](./screenshots/products.png)` |

| Cart Management | Checkout Flow |
|-----------------|---------------|
| `![Cart](./screenshots/cart.png)` | `![Checkout](./screenshots/checkout.png)` |

## 🔮 Future Enhancements

- **Microservices Migration**: Decoupling the monolith into independent User, Product, and Order services.
- **AI Product Recommendations**: Integrating a machine learning model to suggest products based on cart history.
- **OAuth2 SSO**: Allowing seamless social logins via Google and GitHub.

## 🧩 Challenges and Solutions

- **Challenge**: Managing complex cross-origin resource sharing (CORS) with secure, credentials-inclusive requests.
- **Solution**: Configured a precise Spring Security CORS filter (`allowCredentials(true)`) mapped specifically to `http://localhost:5174`, alongside Axios interceptors on the frontend.
- **Challenge**: Preventing unwanted React view re-renders during asynchronous cart additions.
- **Solution**: Leveraged Redux Toolkit's `createAsyncThunk` to handle API calls, ensuring UI components only subscribe to specific state slices, resulting in snappy, optimistic UI updates.

## 👨‍💻 Author

**Keshav Kumar Patgar**
- GitHub: [@KeshavPatgar](https://github.com/KeshavPatgar)
- LinkedIn: [Keshav Kumar Patgar](https://www.linkedin.com/in/keshavpatgar)

---
*If you find this project interesting or helpful, please consider giving it a ⭐!*
