# System Design: MentorMatch Overview

This page provides the "Big Picture" of the MentorMatch system architecture, detailing how components interact and how data flows through the platform using Firebase services.

---

## 1. The Big Picture (System Architecture)
[cite_start]The MentorMatch system follows a **3-tier architecture** designed for scalability and clear separation of concerns, leveraging the Google Firebase ecosystem[cite: 581, 582, 584].

* [cite_start]**Frontend:** A web-based User Interface (UI) built with **React**, HTML, and CSS[cite: 532, 639].
* [cite_start]**Backend:** A **Node.js** server that handles the business logic and the matching algorithm[cite: 534, 535, 639].
* [cite_start]**Data & Identity Tier:** Hosted on **Google Firebase**, utilizing **Firestore** for data storage and **Firebase Authentication** for identity management[cite: 529, 639].


---

## 2. Main Components & Communication
The system components communicate via standard web protocols to ensure a seamless user experience:

* [cite_start]**Client-Server:** The React frontend communicates with the Node.js backend using **RESTful API calls** over HTTPS[cite: 583].
* [cite_start]**Authentication Flow:** The system uses **Firebase Authentication** to manage user sign-ups and logins securely[cite: 529, 639]. This replaces the previous O-Auth/Auth0 implementation to unify the stack within the Firebase platform.
* [cite_start]**Matching Engine:** A core backend module that processes user survey data to calculate compatibility scores based on identity and professional traits[cite: 535, 540, 541].

---

## 3. Data Flow
Data moves through the system in a structured lifecycle to maintain security and accuracy:

1.  [cite_start]**Ingestion:** Users provide profile data (demographics, expertise, interests) via weighted survey forms[cite: 382, 384, 539].
2.  [cite_start]**Processing:** The system queries the **Firestore** database for potential matches and applies the matching algorithm[cite: 540, 543].
3.  [cite_start]**Output:** A list of potential mentors/mentees is returned to the user, ranked by a percentage compatibility score[cite: 541, 542].
4.  [cite_start]**Connection:** Upon mutual agreement, the system allows users to communicate via an **in-house messaging system** powered by Firestore to protect user privacy[cite: 634, 636].


---

## 4. Key Design Assumptions & Constraints
* [cite_start]**Unified Firebase Stack:** It is assumed that using **Firebase Authentication** alongside **Firestore** will simplify development by providing built-in security and stability features[cite: 587, 637].
* [cite_start]**Privacy & Compliance:** The system is designed to be **FERPA-compliant**; no actual student data is used in the Alpha phase, and the use of Firebase as a cloud host aligns with reputable security standards[cite: 512, 668].
* [cite_start]**Inherited Foundation:** The design maintains the core architecture inherited from previous teams while modernizing the authentication and messaging components[cite: 586, 661].
* [cite_start]**Input Sanitization:** To protect the database from attacks (such as SQL injection), all user inputs must be strictly sanitized or parameterized[cite: 669, 670].

---

## 5. Important Resources
* **Full Design Document:** [Link to Mentor Match Design Document.pdf]
* **Firebase Documentation:** [Firebase Auth & Firestore Guides](https://firebase.google.com/docs)
* [cite_start]**Database Schema:** See Appendix II (b) of the Design Doc for the message relationship diagram and data entities[cite: 431, 432].
* **Tech Stack Documentation:**
    * [React Docs](https://react.dev/)
    * [Node.js Docs](https://nodejs.org/)