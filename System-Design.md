# System Design: MentorMatch Overview

This page provides the "Big Picture" of the MentorMatch system architecture, detailing how components interact and how data flows through the platform using Firebase services.

---

## 1. The Big Picture (System Architecture)
The MentorMatch system follows a **3-tier architecture** designed for scalability and clear separation of concerns, leveraging the Google Firebase ecosystem.

<img width="720" height="325" alt="Website Architecture" src="https://github.com/user-attachments/assets/fdb2d255-e8dc-4b67-b460-885530092774" />


* **Frontend:** A web-based User Interface (UI) built with **React**, HTML, and CSS.
* **Backend:** A **Node.js** server that handles the business logic and the matching algorithm.
* **Data & Identity Tier:** Hosted on **Google Firebase**, utilizing **Firestore** for data storage and **Firebase Authentication** for identity management.


---

## 2. Main Components & Communication
The system components communicate via standard web protocols to ensure a seamless user experience:

* **Client-Server:** The React frontend communicates with the Node.js backend using **RESTful API calls** over HTTPS.
* **Authentication Flow:** The system uses **Firebase Authentication** to manage user sign-ups and logins securely. This replaces the previous O-Auth/Auth0 implementation to unify the stack within the Firebase platform.
* **Matching Engine:** A core backend module that processes user survey data to calculate compatibility scores based on identity and professional traits.

---

## 3. Data Flow
Data moves through the system in a structured lifecycle to maintain security and accuracy:

<img width="917" height="236" alt="Website data flow" src="https://github.com/user-attachments/assets/77442a27-3cc1-467a-a89e-c2ae0d759864" />

1.  **Ingestion:** Users provide profile data (demographics, expertise, interests) via weighted survey forms.
2.  **Processing:** The system queries the **Firestore** database for potential matches and applies the matching algorithm.
3.  **Output:** A list of potential mentors/mentees is returned to the user, ranked by a percentage compatibility score.
4.  **Connection:** Upon mutual agreement, the system allows users to communicate via an **in-house messaging system** powered by Firestore to protect user privacy.


---

## 4. Key Design Assumptions & Constraints
* **Unified Firebase Stack:** It is assumed that using **Firebase Authentication** alongside **Firestore** will simplify development by providing built-in security and stability features.
* **Privacy & Compliance:** The system is designed to be **FERPA-compliant**; no actual student data is used in the Alpha phase, and the use of Firebase as a cloud host aligns with reputable security standards.
* **Inherited Foundation:** The design maintains the core architecture inherited from previous teams while modernizing the authentication and messaging components.
* **Input Sanitization:** To protect the database from attacks, all user inputs must be strictly sanitized or parameterized and Firebase Authentication will be used to ensure only valid student emails owned by students and OSU authorized personell are used.

---

## 5. Important Resources
* **Full Design Document:** [Mentor Match Design Document](https://github.com/user-attachments/files/24547008/Mentor.Match.Design.Document.1.pdf)

* **Firebase Documentation:** [Firebase Auth & Firestore Guides](https://firebase.google.com/docs)
* **Tech Stack Documentation:**
    * [React Docs](https://react.dev/)
    * [Node.js Docs](https://nodejs.org/)