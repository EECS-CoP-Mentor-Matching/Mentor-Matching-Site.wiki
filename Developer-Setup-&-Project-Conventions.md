# Developer Setup & Project Conventions

This guide provides the essential steps to get the **MentorMatch** site running on your local machine and outlines our team's coding standards to ensure a consistent development experience for all contributors and TAs.

---

## 🚀 1. Step-by-Step Local Setup

### Prerequisites
Before you begin, ensure you have the following installed:
* **Node.js** (v16.x or higher)
* **npm** (included with Node.js)

**Getting the Code**
  * **Clone the repository**
      ```git clone [https://github.com/EECS-CoP-Mentor-Matching/Mentor-Matching-Site.git](https://github.com/EECS-CoP-Mentor-Matching/Mentor-Matching-Site.git)```
  * **Navigate to the project subdirectory:**
      ```cd Mentor-Matching-Site/mentor-matching-site```
  * **Install Dependencies**
      ```npm install```

**Running the Project**
  * **To run the project in bash type:**
    ```npm start```
 
## 📁 2. Repository Structure
To maintain a shared mental model, please follow this directory convention when adding new files:

| Folder / File | Description |
| :--- | :--- |
| `src/app/nav` | Reusable UI elements (Side Navbar, Top Navbar). |
| `src/app/` | Primary view components (Home, Mentee Portal, Mentor Portal, Match Profile, Admin Portal). |
| `src/firebaseConfig` | Configuration for Firestore and Firebase Auth initialization. |
| `src/app/App.css` | Global CSS (component specific css files are stored with their .tsx file) |
| `public/` | Static assets like the site logo, favicon, and base HTML. |
| `firebase.json` | Configuration for Firebase Hosting and security rules. |

---

## 🤝 3. Project Conventions

### Version Control Workflow
* **No Direct Pushes:** To avoid breaking the production build, never push directly to the `main` branch.
* **Feature Branches:** Use descriptive names (e.g., `feature/matching-algorithm` or `fix/auth-redirect`).
* **Pull Requests:** All changes must be reviewed via a PR before being merged.

### Coding Standards
* **React Patterns:** Use functional components and modern Hooks (`useState`, `useEffect`).
* **Firebase Security:** Do not hardcode secret keys. Authentication and database rules are managed via the Firebase console and `firebase.json`.
* **Naming Conventions:**
    * **PascalCase** for React components (e.g., `MatchCard.js`).
    * **camelCase** for functions, variables, and hooks.
    * **kabab-case** for CSS class names.

---

## 🛠 4. Troubleshooting
* **"Works on my machine" Fix:** If you experience dependency errors or version mismatches, run:
  ```bash
  rm -rf node_modules && npm install