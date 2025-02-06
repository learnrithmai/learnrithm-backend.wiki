# Learnrithm Backend Folder Structure Explained

This document provides a detailed explanation of the folder structure for the Learnrithm backend project.

## 📂 Project Structure Overview
```
/learnrithm-backend
  ├── /src
  │   ├── /config       # Configuration files (env, constants)
  │   ├── /controllers  # Business logic
  │   ├── /middlewares  # Middleware (auth, error handling)
  │   ├── /models       # Database models (Prisma schema)
  │   ├── /routes       # API routes
  │   ├── /services     # Service layer (external APIs, business services)
  │   ├── /utils        # Helper functions
  │   └── server.ts     # Entry point
  ├── .env              # Environment variables
  ├── .gitignore        # Ignore unnecessary files
  ├── package.json      # Dependencies and scripts
  └── tsconfig.json     # TypeScript configuration
```
---

## 📂 `/src` — Core Application
This folder contains all the core application logic, organized into different subfolders to maintain a clean and modular architecture.

### 📂 `/config`
**Purpose:** Contains configuration files and constants used throughout the application. This ensures that configurations are centralized and easy to manage.

**Examples:**
- `env.ts`: Load and validate environment variables.
- `database.ts`: Configuration for connecting to the database.
- `constants.ts`: Store static values like API keys and default settings.

---

### 📂 `/controllers`
**Purpose:** Contains the business logic for handling HTTP requests and responses. Controllers interact with services to perform actions and return results to the client.

**Examples:**
- `userController.ts`: Handles user-related operations (e.g., login, registration).
- `paymentController.ts`: Manages payment processing.

---

### 📂 `/middlewares`
**Purpose:** Middleware functions that process requests before they reach controllers. Used for tasks like authentication, error handling, and request validation.

**Examples:**
- `authMiddleware.ts`: Verifies JWT tokens for protected routes.
- `errorHandler.ts`: Handles errors and sends standardized responses.

---

### 📂 `/models`
**Purpose:** Defines database schemas and models using Prisma or other ORMs. These models represent how data is structured and stored in the database.

**Examples:**
- `user.model.ts`: Defines the user schema (fields like `id`, `name`, `email`).
- `payment.model.ts`: Represents payment records.

---

### 📂 `/routes`
**Purpose:** Defines API routes and maps them to corresponding controller functions. This helps organize and manage API endpoints.

**Examples:**
- `userRoutes.ts`: Defines routes for user operations (`/login`, `/register`).
- `paymentRoutes.ts`: Routes for payment-related actions (`/checkout`, `/refund`).

---

### 📂 `/services`
**Purpose:** Contains the core business logic and handles interactions with external systems or APIs. Services are called by controllers but don’t handle HTTP requests directly.

**Examples:**
- `userService.ts`: Functions for managing users (e.g., creating a new user, updating profile).
- `paymentService.ts`: Manages payment processing and external API integration (e.g., Paystack).

---

### 📂 `/utils`
**Purpose:** Utility functions and helpers that are reused across the application to avoid code duplication.

**Examples:**
- `hashPassword.ts`: Utility for hashing passwords.
- `sendEmail.ts`: Helper for sending emails via third-party services.

---

### 📄 `server.ts`
**Purpose:** The main entry point of the application. It initializes the Express server, connects to the database, and sets up middlewares and routes.

**What it Does:**
- Configures Express.
- Loads environment variables.
- Connects to the database.
- Mounts middlewares and routes.
- Starts the server on a specified port.

---

## 📄 `.env`
**Purpose:** Stores environment-specific variables such as database connection strings and API keys, ensuring sensitive information is not hardcoded in the application.

**Examples:**
```
PORT=5000
DATABASE_URL=your-database-url
JWT_SECRET=your-secret-key
```

---

## 📄 `.gitignore`
**Purpose:** Specifies files and directories that should be ignored by Git to prevent unnecessary files or sensitive data from being committed to the repository.

**Common Entries:**
```
node_modules/
.env
dist/
```

---

## 📄 `package.json`
**Purpose:** Contains metadata about the project, including dependencies, scripts, and configurations.

**Key Sections:**
- `dependencies`: Lists runtime dependencies (e.g., `express`, `prisma`).
- `devDependencies`: Lists development-only tools (`typescript`, `nodemon`).
- `scripts`: Defines command shortcuts for building, starting, and testing the application.

---

## 📄 `tsconfig.json`
**Purpose:** Configures TypeScript compilation options.

**Key Options:**
- `"target": "ES2020"`: Specifies the JavaScript version.
- `"outDir": "./dist"`: Output directory for compiled files.
- `"strict": true`: Enables strict type-checking.

---