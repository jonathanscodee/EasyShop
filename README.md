# EasyShop E-Commerce API — Capstone 3

A full-stack e-commerce application built with Spring Boot (REST API) and a vanilla JavaScript frontend. The API serves product data, handles user authentication, manages shopping carts, and processes orders. The frontend is served directly from the API on port 8080.

---

## Tech Stack

- **Backend:** Java 17, Spring Boot, Spring Security (JWT), Spring Data JPA
- **Database:** MySQL
- **Frontend:** HTML, CSS, Vanilla JavaScript
- **Build Tool:** Maven
- **IDE:** IntelliJ IDEA

---

## Project Structure

```
capstone-starter-files/
├── capstone-api-starter/          # Spring Boot API
│   └── src/main/
│       ├── java/org/yearup/
│       │   ├── controllers/       # REST endpoints
│       │   ├── models/            # Entity classes
│       │   ├── repository/        # JPA repositories
│       │   ├── service/           # Business logic
│       │   └── security/         # JWT auth config
│       └── resources/
│           ├── application.properties
│           └── static/            # Frontend files (served at localhost:8080)
└── capstone-web-applications/
    └── capstone-client-easyshop/ # Original frontend source
```

---

## Prerequisites

- Java 17+
- MySQL 8+
- IntelliJ IDEA (Community or Ultimate)
- Maven (bundled via `mvnw`)

---

## Database Setup

1. Open MySQL and create the database:

```sql
CREATE DATABASE easyshop;
```

2. Run the SQL scripts in `capstone-api-starter/database/` to create tables and seed data.

---

## Configuration

Database credentials are set in `src/main/resources/application.properties`:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/easyshop
spring.datasource.username=root
spring.datasource.password=YourPasswordHere
```

Update the password to match your local MySQL setup.

---

## How to Run

1. Open `capstone-api-starter` in IntelliJ.
2. Open `ECommerceApplication.java`.
3. Click the green ▶ button on line 7 → **Run 'ECommerceApplication.main()'**.
4. Wait for the console to show: `Started ECommerceApplication in X seconds`.
5. Open your browser and go to: **http://localhost:8080/index.html**

The website and API both run on port 8080 — no separate server needed.

---

## API Endpoints

### Authentication
| Method | Endpoint | Description | Auth |
|--------|----------|-------------|------|
| POST | `/register` | Create a new account | None |
| POST | `/login` | Log in, returns JWT token | None |

### Categories
| Method | Endpoint | Description | Auth |
|--------|----------|-------------|------|
| GET | `/categories` | Get all categories | None |
| GET | `/categories/{id}` | Get category by ID | None |
| POST | `/categories` | Create category | Admin |
| PUT | `/categories/{id}` | Update category | Admin |
| DELETE | `/categories/{id}` | Delete category | Admin |

### Products
| Method | Endpoint | Description | Auth |
|--------|----------|-------------|------|
| GET | `/products` | Get all products (supports filters) | None |
| GET | `/products/{id}` | Get product by ID | None |
| POST | `/products` | Create product | Admin |
| PUT | `/products/{id}` | Update product | Admin |
| DELETE | `/products/{id}` | Delete product | Admin |

### Shopping Cart
| Method | Endpoint | Description | Auth |
|--------|----------|-------------|------|
| GET | `/cart` | Get current user's cart | User |
| POST | `/cart/products/{id}` | Add product to cart | User |
| PUT | `/cart/products/{id}` | Update product quantity | User |
| DELETE | `/cart` | Clear cart | User |

### Profile
| Method | Endpoint | Description | Auth |
|--------|----------|-------------|------|
| GET | `/profile` | Get current user's profile | User |
| PUT | `/profile` | Update profile | User |

### Orders
| Method | Endpoint | Description | Auth |
|--------|----------|-------------|------|
| POST | `/orders` | Checkout (converts cart to order) | User |

---

## Features Implemented

- **Categories** — full CRUD with admin-only write access
- **Products** — full CRUD + search/filter by category, price range, and color
- **Bug Fix #1** — removed incorrect featured-only filter so all products display
- **Bug Fix #2** — fixed product update to correctly persist stock quantity
- **Shopping Cart** — add, update quantity, and clear cart per user
- **User Profile** — view and update personal info
- **Checkout / Orders** — converts cart into a saved order with line items, then clears the cart
- **JWT Authentication** — stateless token-based auth with role-based access control

---

## API Documentation

Swagger UI is available at: **http://localhost:8080/swagger-ui.html**
