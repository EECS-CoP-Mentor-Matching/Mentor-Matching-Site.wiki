# System Design: MentorMatch Overview

This page provides the "Big Picture" of the MentorMatch system architecture, detailing how components interact and how data flows through the platform.

---

## 1. The Big Picture (System Architecture)
The MentorMatch system is built on a **3-tier architecture** designed for scalability.

* **Frontend:** A web-based User Interface (UI) built with **React**, HTML, and CSS.
* **Backend:** A **Node.js** server that handles the business logic and matching algorithm.
* **Data Tier:** A secure database (hosted on [Firebase](https://en.wikipedia.org/wiki/Firebase)) and **Firebase Authentication** for identity management.



---

## 2. Main Components & Communication
The system components communicate via standard web protocols to ensure a seamless user experience:

* [cite_start]**Client-Server:** The React frontend communicates with the Node.js backend using **RESTful API calls** over HTTPS[cite: 18].
* [cite_start]**Authentication Flow:** The system uses **Auth0** and **O-Auth** to verify OSU credentials before allowing access to internal matching features[cite: 22, 23].
* [cite_start]**Matching Engine:** A core backend module that processes user survey data to calculate compatibility scores based on identity and professional traits[cite: 21, 23].

---

## 3. Data Flow
Data moves through the system in a structured lifecycle to maintain security and accuracy:

1.  [cite_start]**Ingestion:** Users provide profile data (demographics, expertise, interests) via multiple-choice surveys[cite: 23].
2.  [cite_start]**Processing:** The system queries the database for potential matches and applies the matching algorithm[cite: 19].
3.  [cite_start]**Output:** A list of potential mentors/mentees is returned to the user, ranked by a percentage compatibility score[cite: 23].
4.  [cite_start]**Connection:** Upon mutual agreement, the system updates the database to create a "Match Link" and reveals authorized contact information[cite: 19, 23].



[Image of a data flow diagram for a recommendation system]


---

## 4. Key Design Assumptions & Constraints
* [cite_start]**Closed Ecosystem:** It is assumed that all users have valid **OSU login credentials**[cite: 22].
* [cite_start]**Privacy First:** To comply with **FERPA**, no actual student data is used in the prototype/Alpha phase; sensitive information is only disclosed after mutual consent[cite: 23, 24].
* [cite_start]**Inherited Foundation:** The design assumes the continued use of the existing GCP hosting environment and Node.js/React stack inherited from the previous team[cite: 17].
* [cite_start]**Manual Connectivity:** The system facilitates the *match*, but it is assumed users will initiate communication externally once contact info is shared[cite: 23].

---

## 5. Important Resources
* **Full Design Document:** [Link to Mentor Match Design Document.pdf]
* **API Documentation:** (Coming Soon)
* [cite_start]**Database Schema (ER Diagram):** See Appendix V of the Requirements Doc for the `User`, `Mentor`, and `Mentee` entity relationships[cite: 19, 27].
* **Tech Stack Documentation:**
    * [React Docs](https://react.dev/)
    * [Node.js Docs](https://nodejs.org/)
    * [Auth0 Implementation Guide](https://auth0.com/docs/)