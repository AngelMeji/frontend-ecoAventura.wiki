#  Installation Guide - EcoAventura Frontend

Follow these steps to set up and run the **EcoAventura** frontend development environment.

---

##  Prerequisites

Before you begin, make sure you have the following installed:
- **Node.js** (Version 18 or higher recommended)
- **npm** (Included with Node.js) or **yarn**
- **Git**

---

##  Installation Steps

### 1. Clone the Repository
Open your terminal and run the following command:
```bash
git clone https://github.com/TU_USUARIO/ecoAventura-frontend.git
cd ecoAventura-frontend
```

### 2. Install Dependencies
Install all necessary packages for the project:
```bash
npm install
```

### 3. Set Environment Variables
Create a file named `.env` in the project root (or edit the existing one) and configure the API URL:

```env
VITE_API_URL=http://localhost:8000/api
```
*Note: Make sure the port matches the address where your Laravel backend is running.*

### 4. Run the Project
Start the Vite development server:
```bash
npm run dev
```
Once running, you can access the application at `http://localhost:5173` (or the port indicated by the terminal).

---

##  Useful Commands

- `npm run build`: Generates the production bundle in the `dist/` folder.
- `npm run lint`: Runs the linter to check code quality.
- `npm run preview`: Allows you to preview the production build locally.

---

##  Backend Configuration

**IMPORTANT:** For the frontend to work correctly, the backend server must be running. 

>  Detailed instructions for installing and configuring the **Backend (Laravel)** server can be found in the **Backend repository Wiki** or in its corresponding `README.md` file.

---
*Thank you for contributing to the development of EcoAventura!* 
