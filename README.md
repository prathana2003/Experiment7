# Experiment 7 - Role-Based Authorization (RBAC) with Spring Boot

## Overview
This project implements Role-Based Access Control (RBAC) in a Spring Boot application using Spring Security. It demonstrates how to protect API endpoints based on user roles (USER and ADMIN).

---

## Technologies Used
- Java 17
- Spring Boot 3.2.0
- Spring Security
- Spring Data JPA
- H2 In-Memory Database
- Maven
- Postman (for testing)

---

## Project Structure

```
src/
├── main/
│   ├── java/
│   │   └── com/example/experiment7/
│   │       ├── config/
│   │       │   └── SecurityConfig.java
│   │       ├── controller/
│   │       │   ├── AdminController.java
│   │       │   ├── PublicController.java
│   │       │   └── UserController.java
│   │       ├── entity/
│   │       │   └── User.java
│   │       ├── repository/
│   │       │   └── UserRepository.java
│   │       ├── service/
│   │       │   └── CustomUserDetailsService.java
│   │       └── Experiment7Application.java
│   └── resources/
│       ├── application.properties
│       └── data.sql
└── pom.xml
```

---

## Setup and Installation

### Prerequisites
- Java 17 or higher
- Maven
- IntelliJ IDEA (recommended)
- Postman

### Steps to Run
1. Clone or download the project
2. Open the project in IntelliJ IDEA
3. Make sure Maven dependencies are loaded (right-click `pom.xml` → Maven → Reload Project)
4. Run `Experiment7Application.java`
5. Application will start on `http://localhost:8080`

---

## User Roles and Credentials

| Username | Password    | Role       |
|----------|-------------|------------|
| user1    | password123 | ROLE_USER  |
| admin1   | password123 | ROLE_ADMIN |

---

## API Endpoints

| Endpoint                  | Method | Access Role       | Description              |
|---------------------------|--------|-------------------|--------------------------|
| `/api/public/hello`       | GET    | Everyone (No Auth)| Public endpoint          |
| `/api/user/profile`       | GET    | USER, ADMIN       | User profile endpoint    |
| `/api/admin/dashboard`    | GET    | ADMIN only        | Admin dashboard endpoint |

---

## Security Rules

| Scenario                          | HTTP Status         |
|-----------------------------------|---------------------|
| No authentication provided        | 401 Unauthorized    |
| Valid login but wrong role        | 403 Forbidden       |
| Valid login with correct role     | 200 OK              |

---

## Testing with Postman

### Test 1: Public Endpoint (No Login Required)
- **Method:** GET
- **URL:** `http://localhost:8080/api/public/hello`
- **Authorization:** No Auth
- **Expected Response:** `200 OK`
```json
"This is a public endpoint - no login required!"
```

### Test 2: USER Accessing User Endpoint
- **Method:** GET
- **URL:** `http://localhost:8080/api/user/profile`
- **Authorization:** Basic Auth → `user1` / `password123`
- **Expected Response:** `200 OK`
```json
"Welcome, authenticated user! You can see this."
```

### Test 3: USER Accessing Admin Endpoint (Should Fail)
- **Method:** GET
- **URL:** `http://localhost:8080/api/admin/dashboard`
- **Authorization:** Basic Auth → `user1` / `password123`
- **Expected Response:** `403 Forbidden`

### Test 4: ADMIN Accessing Admin Endpoint
- **Method:** GET
- **URL:** `http://localhost:8080/api/admin/dashboard`
- **Authorization:** Basic Auth → `admin1` / `password123`
- **Expected Response:** `200 OK`
```json
"Welcome, ADMIN! This is the admin dashboard."
```

### Test 5: No Authentication
- **Method:** GET
- **URL:** `http://localhost:8080/api/user/profile`
- **Authorization:** No Auth
- **Expected Response:** `401 Unauthorized`

---

## Key Concepts Learned

- **Authentication:** Verifying who the user is using username and password
- **Authorization:** Controlling what the user can access based on their role
- **401 Unauthorized:** Request has no valid credentials
- **403 Forbidden:** Request has valid credentials but insufficient role/permissions
- **Spring Security:** Framework used to secure the application
- **HTTP Basic Auth:** Simple authentication scheme using username and password

---

## Database

This project uses **H2 In-Memory Database** for simplicity.
- H2 Console: `http://localhost:8080/h2-console`
- JDBC URL: `jdbc:h2:mem:testdb`
- Username: `sa`
- Password: *(leave empty)*

---

## Screenshots

Screenshots are available in the `screenshots/` folder:
- `01-public-endpoint.png` - Public endpoint accessed without login
- `02-user-profile-success.png` - USER accessing user endpoint (200 OK)
- `03-user-admin-forbidden.png` - USER denied access to admin endpoint (403 Forbidden)
- `04-admin-dashboard-success.png` - ADMIN accessing admin endpoint (200 OK)

---

## Author
**Experiment 7 - RBAC Implementation**  
Spring Boot Security Assessment
