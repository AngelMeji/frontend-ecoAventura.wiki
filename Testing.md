# Technical Testing Documentation: EcoAventura Platform

This section details the EcoAventura platform’s automated testing ecosystem, covering both the backend business logic and the frontend interface integrity. The goal is to ensure system stability, data security, and a regression-free user experience.

## 1. Integration and Functionality Testing (Backend)

Backend tests are designed to validate REST API endpoints, role-based access control (RBAC), and data persistence.

### 1.1 Technology Stack
* **Framework:** Laravel Testing (based on PHPUnit).
* **Test Database:** The `DatabaseTransactions` trait is used to ensure that each test is atomic and does not corrupt the database after execution.

### 1.2 Module Coverage (Feature Tests)
Critical tests have been implemented for the following components:
* **Security and Authentication:** `PasswordUpdateTest`: Validation of password changes, rejection of old credentials, and invalid lengths.
* **AdminTest:** Administrator management and system protection (e.g., preventing a super-admin from deleting themselves).
* **Resource Management:**
    * `PlaceTest`: CRUD flow for places, validation of image uploads (.webp), and category association.
    * `CategoryTest`: Control of the tourism catalog restricted to administrative roles.
* **User Interaction:**
    * `UserTest`: Profile management, account blocking, and avatar uploads.
    * `FavoriteTest` and `ReviewTest`: Validation of social interactions (favorites and reviews) for authenticated users only.
* **Business Flows:**
    * `PartnerRequestTest`: Lifecycle of partner requests, from creation to administrative approval/rejection.

### 1.3 Running Backend Tests
To facilitate deployment and local testing, a unified command has been configured in Composer:
```bash
composer test-db
```
This command automatically performs a fresh database migration (`migrate:fresh --seed`) and runs the complete PHPUnit suite.

---

## 2. Unit and Component Testing (Frontend)

The frontend uses a unit testing approach to ensure that user interface components respond correctly to states and interactions.

### 2.1 Technology Stack
* **Framework:** Vitest (v4.1.0).
* **Testing Library:** React Testing Library.
* **DOM Environment:** `jsdom`.
* **Mocks:** Extensive use of `vitest.mock` for isolating API services.

### 2.2 Structure and Configuration
* **Global Setup:** Located in `src/setupTests.ts`. Includes mocks for non-native browser APIs in `jsdom` such as `IntersectionObserver` and `matchMedia`.
* **Mocking Strategy:** Calls to `authService`, `placesService`, and `partnerService` are intercepted, in addition to simulating the navigation context of `react-router-dom` and translations from `LanguageContext`.

### 2.3 Test Coverage (111 Cases / 25 Files)
1. **Authentication:** Validation of login and registration forms, and role-based redirects.
2. **Administrative and User Views:** Conditional rendering of dashboards, asynchronous loading on the Home page, and review management in `PlaceDetail`.
3. **Shared Components (Common):** Logic for confirmation modals, system alerts, and accessibility.
4. **Layout:** State persistence in the Header, Footer, and route containers.

### 2.4 Frontend Execution Commands
* **Console Mode:** `npm run test`
* **UI Mode (Interactive):** `npm run test:ui` (Recommended for visual debugging).

---

## 3. Response and Quality Standards

To ensure consistency between both environments, all tests must validate the following HTTP status codes and criteria:

| Status Code | Test Scenario |
| :--- | :--- |
| **200/201** | **OK / Created**: Successful read and create operations. |
| **403** | **Forbidden**: Attempt to access resources without sufficient permissions (RBAC). |
| **422** | **Unprocessable Entity**: Form validation failures or incorrect data types. |
