# Requirements & Scope: MentorMatch Project

## 1. Project Overview
[cite_start]The **MentorMatch** platform, developed for OSU’S EECS Community of Practice (CoP), connects EECS students with mentors[cite: 13, 14]. [cite_start]The goal is to foster professional growth by matching participants based on shared identities and commonalities to overcome traditional relational hurdles[cite: 16, 17].

---

## 2. Core Features & Specifications
* [cite_start]**Identity-Based Matching:** Uses an algorithm to compare user-defined traits like gender and race to return the best matches[cite: 18, 19].
* [cite_start]**Secure Authentication:** Integration of O-Auth requiring valid OSU login credentials for account creation[cite: 237, 238].
* [cite_start]**Mutual Consent:** Matches are made only when both the mentor and mentee agree to the pairing[cite: 254].
* [cite_start]**Data Security:** The platform is built to protect against XSS, SQL Injections, and session handling vulnerabilities[cite: 241].
* **User Profiles:**
    * [cite_start]**Mentees:** Can select preferences including professional associations and expertise areas[cite: 209, 211, 213].
    * [cite_start]**Mentors:** Can manage matched students and browse unassigned students to reach out[cite: 99, 101, 168].

---

## 3. Key User Stories
| Role | User Story |
| :--- | :--- |
| **Mentee** | [cite_start]"As a mentee, I would like to review a list of mentors matched to me, check them individually for fit, and then choose that one"[cite: 94]. |
| **Mentee** | [cite_start]"As a student, I would like the ability to deselect my current mentor and choose a different one"[cite: 95]. |
| **Mentor** | [cite_start]"As a mentor, I would like to be able to see all of my matched students, including pending matches"[cite: 99]. |
| **Mentor** | [cite_start]"As a mentor, I would like to view students who have not yet been matched and reach out to them"[cite: 101]. |

---

## 4. System Flow

[cite_start]The system follows a structured flow where users register, provide details, and are then queried against the database to generate match lists[cite: 172, 174, 182].

---

## 5. Metrics & Standards
* [cite_start]**UX Maturity:** Currently evaluated at "Stage 3: Emergent," with a goal of streamlining navigation and ensuring UI consistency[cite: 71, 72].
* [cite_start]**Engagement:** The home page is designed to include testimonials to encourage registration[cite: 202].
* [cite_start]**Responsiveness:** Stretch goals include a mobile and embedded design for broader accessibility[cite: 50].

---

## 6. Project Risks
* [cite_start]**FERPA Compliance:** Handling sensitive student personal information requires strict adherence to legal regulations[cite: 85, 86, 260].
* [cite_start]**Security Infrastructure:** The project must be officially onboarded by OSU’s governing body before using real student data[cite: 261, 275].
* [cite_start]**Technical Debt:** The inherited codebase required significant updates as it did not work "out of the box"[cite: 265].

---

## 7. Resources & Links
* **[Requirements Document:](https://docs.google.com/document/d/1j6TG4arOsHkjIvyUhlcQrkGVz-LpGWBQ3qzzvjM82wo/edit?tab=t.0)** 
* **[Mentor Match Website:](https://eecs-cop-mentor-matching-site.web.app/update-profile)**