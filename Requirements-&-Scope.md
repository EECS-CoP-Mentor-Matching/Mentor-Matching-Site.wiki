# Requirements & Scope: MentorMatch Project

## 1. Project Overview
The **MentorMatch** platform, developed for OSU’S EECS Community of Practice (CoP), connects EECS students with mentors.The goal is to foster professional growth by matching participants based on shared identities and commonalities to overcome traditional relational hurdles.

---

## 2. Core Features & Specifications
* **Identity-Based Matching:** Uses an algorithm to compare user-defined traits like gender and race to return the best matches.
* **Secure Authentication:** Integration of **Firebase Authentication** requiring valid OSU login credentials for account creation.
* **Mutual Consent:** Matches are made only when both the mentor and mentee agree to the pairing.
* **User Profiles:**
    * **Mentees:** Can select preferences including professional associations and expertise areas.
    * **Mentors:** Can manage matched students and browse unassigned students to reach out.
    * **Admins:** Can manage all users and user interaction.

---

## 3. Key User Stories
| Role | User Story |
| :--- | :--- |
| **Mentee** | "As a mentee, I would like to review a list of mentors matched to me, check them individually for fit, and then choose that one". |
| **Mentee** | "As a student, I would like the ability to deselect my current mentor and choose a different one". |
| **Mentor** | "As a mentor, I would like to be able to see all of my matched students, including pending matches". |
| **Mentor** | "As a mentor, I would like to view students who have not yet been matched and reach out to them". |

---

## 4. System Flow

The system follows a structured flow where users register, provide details, and are then queried against the database to generate match lists.

---

## 5. Resources & Links
* **
[Requirements Document - (Team) (1).pdf](https://github.com/user-attachments/files/24547015/Requirements.Document.-.Team.1.pdf)
** 
* **[Mentor Match Website](https://eecs-cop-mentor-matching-site.web.app/update-profile)**