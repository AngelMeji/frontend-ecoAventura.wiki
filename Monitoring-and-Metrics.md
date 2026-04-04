# Monitoring and Testing Guide - EcoAventura Platform

This document describes the comprehensive strategy for ensuring the quality and proper functioning of the EcoAventura platform, integrating both the technical processes of **Automated Testing** and the mechanisms of **Administrative Monitoring**.

---

## 1. Platform Monitoring

Monitoring in EcoAventura is divided into two layers: administrative content management and technical error tracking.

### 1.1 Administrative Control Panel (Dashboard)
The system allows administrators to monitor platform activity in real time through specialized modules:
*   **Partner Monitoring (`AdminPartnerRequests`):** Tracking the lifecycle of new partners, allowing requests to be approved or rejected based on the quality of the proposed location.
*   **Content Moderation (`AdminReviewsTable`):** Viewing and managing user reviews. Allows hiding inappropriate comments to maintain the integrity of the community.
*   **Location Status:** Monitoring of tourist destinations, distinguishing between drafts, pending, and published.

### 1.2 Error Logging and Feedback
*   **Frontend Logs:** A localized alert system (in Spanish) and console logs (`console.error`) are used to capture and diagnose communication failures with the API.
*   **Real-Time Validation:** Forms (Login, Registration, PlaceForm) monitor user input and provide immediate feedback on validation errors, preventing the persistence of corrupt data.

---

## Automated Testing Ecosystem

Tests ensure that every code change does not introduce errors in existing functionalities.

### 2.1 Backend (Integration)
**Laravel Testing** with **PHPUnit** is used to validate business logic and security.
*   **Execution Command:** `composer test-db` (Performs a fresh migration and runs tests).
*   **Key Areas:** Authentication, role-based access control (RBAC), partner approval workflow, and image persistence (.webp).

### 2.2 Frontend (Unit and Component)
**Vitest** and **React Testing Library** are used to ensure the interface behaves correctly.
*   **Commands:**
    *   `npm run test`: Console execution.
    *   `npm run test:ui`: Interactive graphical interface for debugging.
*   **Coverage:** 111 test cases including form validation, secure routing, and user state persistence.

---

## 3. Stability Standards

For an update to be considered stable, it must meet the following criteria:
1.  **Zero Test Failures:** Both the backend and frontend test suites must pass 100%.
2.  **HTTP Status Validation:** Interactions must follow the standard (200 OK, 403 Forbidden for permission errors, 422 for data errors).
3.  **Localization:** All monitoring messages and alerts must be in Spanish.
