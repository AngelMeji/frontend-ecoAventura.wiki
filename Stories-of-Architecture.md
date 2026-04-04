Architecture Stories - EcoAventura

This section documents the technical decisions and the evolution of the architecture for the **EcoAventura** project, ensuring a scalable, maintainable, and robust system.

---

##  Architecture Definition
The system follows a **Client-Server Separation** (Decoupled Architecture) approach, allowing for independence between frontend and backend development.

### Key Decisions:
1. **RESTful API:** Implementation of a JSON-based communication interface using **Laravel 11**.
2. **React Frontend:** Lightweight and dynamic client developed with **React + Vite**, optimized for a fast user experience.
3. **Independent Repositories:** Complete separation of frontend code (`ecoAventura-frontend`) and backend code (`ecoAventura-backend`).
4. **Modular Structure:** Folder organization based on responsibilities (Services, Models, Controllers/Views on the frontend; Controllers, Models, Middleware on the backend).
5. **Centralized Authentication:** Use of **Laravel Sanctum** for session management via Bearer Tokens.

---

##  Architectural Task Backlog

### Phase 1: Foundation (Completed ✅)
- [x] Initial configuration of Laravel and React.
- [x] Database design and initial migrations.
- [x] Implementation of environment variables (`.env`) for security.
- [x] Configuring CORS to allow communication between local ports.

### Phase 2: Security and Roles (Completed ✅)
- [x] Authentication system (Login/Registration).
- [x] Implementing middleware for route protection.
- [x] Role differentiation: **Administrator, User, and Partner**.
- [x] Data validation via Form Requests on the backend.

### Phase 3: Core Features (Completed ✅)
- [x] CRUD for tourist attractions (Places).
- [x] Integration of AI-powered chatbot.
- [x] Review and rating system.
- [x] Favorites management.

### Phase 4: Scalability (Completed ✅)
- [x] Structural preparation for future migration to microservices.
- [x] Cache implementation to optimize loading of popular locations.
- [x] WebSockets integration for instant notifications.

---

##  Implemented User Stories

- **Registration and Login:** As a user, I want to register and log in to access personalized features.
- **Discovery:** As a user, I want to view ecotourism routes and destinations in the 14 municipalities of Risaralda.
- **Interaction:** As a user, I want to submit comments and rate my experiences at destinations.
- **Operational Management:** As a partner, I want to register and update information about my tourist destinations.
- **Administrative Control:** As an administrator, I want to manage users and moderate content to maintain the platform’s integrity.

---

##  Impact of Architectural Decisions

###  Security
- **Middleware:** Protection of sensitive endpoints against unauthorized access.
- **Sanitization:** Strict validation of inputs to prevent SQL injection or XSS attacks.
- **Tokens:** Session lifetime controlled via secure tokens.

###  Performance
- **Asynchronous Requests:** Using **Axios** prevents the interface from freezing while data is loading.
- **Lazy Loading:** React components load efficiently.
- **Native JSON:** Optimized communication by eliminating server-side rendering overhead.

###  Availability
- **Modular Monolithic Architecture:** Facilitates initial deployment on shared servers or VPS.
- **Git Flow:** Strict version control to prevent deployments with errors.
- **Technical Documentation:** The use of `.md` files ensures that knowledge is transferable between developers.

---
*Technical documentation of the architecture backlog - EcoAventura Project.*


