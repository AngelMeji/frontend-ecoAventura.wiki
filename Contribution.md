# Branches and Workflow
1. main :
The project’s main, stable branch.
It contains only code that is ready for production or deployment.
No development work is done directly here; only previously tested branches are merged.

2. develop :
The integration branch.
This is where features are integrated before moving to production.
Everything is tested and validated before being merged into main.

#  Contribution Guide - EcoAventura

Thank you for your interest in contributing to **EcoAventura**! We want this project to be an incredible tool for ecotourism, and your help is essential.

---

##  How can you help?

Here are some ideas for contributions the project needs:

### 1. Chatbot (AI) Improvements
- Refine the AI prompts in the backend to provide more natural responses.
- Improve the chat interface in the frontend to support Markdown or images.

### 2. UI/UX & Design
- Implement **Dark Mode** on all missing views.
- Improve page transition animations.
- Optimize the display of location photo galleries.

### 3. User Features
- **Real-time notifications** system (using WebSockets or polling).
- Advanced search filters (price range, hiking difficulty, etc.).
- Share locations on social media.

### 4. Backend & API
- Implement stricter validations on forms.
- Create new statistical reports for the admin panel.
- Optimize image loading with lazy loading or compression.

---


##  Workflow (For GitHub)

Follow these steps to collaborate in an organized manner:

### 1. Preparation
1. **Fork** the original repository on GitHub.
2. Clone your fork locally:
   ```bash
   git clone https://github.com/TU_USUARIO/ecoAventura-frontend.git
   ```
3. Create a new branch for your improvement:
   ```bash
   git checkout -b feature/name-of-your-improvement
   ```

### 2. Development
1. Make your changes and ensure the project compiles (`npm run dev`).
2. Make clear and descriptive commits:
   ```bash
   git add .
   git commit -m “feat: add difficulty filter system”
   ```

### 3. Submission
1. Push your changes to your repository:
   ```bash
   git push origin feature/name-of-your-improvement
   ```
2. Go to the original repository on GitHub and open a **Pull Request (PR)**.
3. Clearly describe what changes you made and why.

---
### 1. The “Issues” Method (Recommended)
Before writing any code, it’s best to use the **Issues** section on GitHub to discuss what you want to do:

- **Report a Bug:** If something isn’t working, open an Issue describing the bug, how to reproduce it, and what should happen.
- **Suggest an Improvement (Feature Request):** If you have a great idea, open an Issue so the team can give you feedback before you start working.
- **Assign Yourself a Task:** Look for open issues tagged with `help wanted` or `good first issue`. Comment on the issue saying you’d like to work on it so we can assign it to you.

### 2. Workflow (Fork & Pull Request)
Once the issue has been discussed, follow these steps:

1. **Fork** the original repository.
2. Clone your fork locally:
   ```bash
   git clone https://github.com/TU_USUARIO/ecoAventura-frontend.git
   ```
3. Create a new branch referencing the issue:
   ```bash
   git checkout -b issue-42-short-description
   ```
4. Make your changes and write clear commit messages:
   ```bash
   git add .
   git commit -m “fix: resolves the loading error on the dashboard (close #42)”
   ```
5. Push your changes and open a **Pull Request**. Mention the issue in the description so it closes automatically when your code is accepted.

---

##  Golden Rules
- **Clean Code:** Follow existing naming conventions (camelCase for variables in TS).
- **Respect:** Maintain a friendly tone in comments and discussions.
- **Documentation:** If you add a new feature, update the `README.md` or `API_REFERENCE.md` if necessary.

---
*Let’s make EcoAventura the best ecotourism platform together!* 
 
