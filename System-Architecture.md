# General Diagrams (Component Diagrams, Deployment Diagram, Class Diagram, Flowchart)

## Component Diagram:

<img width="1600" height="1000" alt="image" src="https://github.com/user-attachments/assets/37250354-70a2-479a-b421-20af3767fdfe" />

## Deployment Diagram

<img width="552" height="361" alt="image" src="https://github.com/user-attachments/assets/46174bd6-9683-4391-9cfb-25eb5602334b" />


## Flowchart

<img width="398" height="453" alt="Diagrama_de_Flujo_login" src="https://github.com/user-attachments/assets/bb3621f6-141a-4a45-8163-ba8c4bfb5363" />
<img width="725" height="571" alt="Diagrama_de_Flujo_CrearLugar" src="https://github.com/user-attachments/assets/c44df7b5-4ad9-4994-95b4-4d8cff9704f4" />

## Class Diagram

<img width="1600" height="728" alt="image" src="https://github.com/user-attachments/assets/b40a6b60-3595-419b-ae9f-3e031c7e8dca" />

# Architectural Style (Monolith, Microservices)

The **EcoAventura** project currently uses a **monolithic architecture with client-server separation**, where the frontend and backend are developed in separate repositories but operate as a single integrated application.
The backend, built with **Laravel**, centralizes business logic and data management through a **REST API**, while the frontend, developed in **React**, consumes this API for user interaction and presentation.
This decision allows for a more organized and maintainable implementation during the current phase of the project. In future versions, migrating to a **microservices architecture** will be considered to improve scalability and modular maintenance.

# Main Components and Their Responsibility

**Responsibility:**
User interface for tourists and visitors.

**Technologies:**
HTML, CSS, JavaScript (React).

**Features:**

* Display of ecotourism routes
* Municipality pages with tourist information
* Interactive map with points of interest
* User registration and login
* Comment form

# Tools Used

HTML5 / CSS3 / JavaScript / React / Laravel