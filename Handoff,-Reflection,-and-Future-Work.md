# Handoff, Reflections, and Future Work

---

## Known Gaps

These are issues currently present in the codebase that need to be addressed:

- **Automated Messages** currently need re-vamping and may incorrectly reference who initiated the end of a mentorship.
- In the **Mentor Portal** under *Edit Profile*, the mentor is not able to edit all areas, including text boxes.
- The **UI design for Active Profiles** needs to be redone to make it consistent with the style and colors of the other pages.

---

## Wishlist

Features and improvements we hope to implement in the future:

- We currently have a form in **Admin** which we hope to implement to allow changes to the actual user profile forms.
- **Email notifications** can be added now, but we want to implement them so they automatically go out to users when they receive a message in the app.
- We want to **update Firestore rules** to add greater security so unauthorized users cannot access user information they are not authorized to view. We have some front-end implementation in the app, but want to enforce security on the database side as well.
- We want to create an **Admin section for restoring a deleted user profile**.
- We want to create **greater functionality and formatting of the Admin page**.
- **Increase scalability and decrease redundancy** in our code.
- **Implement intuitive naming conventions** throughout the codebase.

---

## Next Steps

The recommended priorities for the next team:

1. Fix the known gaps listed above.
2. Implement **testing with users unfamiliar with the system** to find and fix bugs.
3. **Bug Fixing Extravaganza** — a dedicated sprint for resolving accumulated bugs.
4. Improve **design cohesiveness** throughout all pages.

---

## Lessons Learned

Reflections from the team on what we discovered during this project:

- As we became more familiar with our inherited codebase, we realized how many redundancies already existed. Because of this, we often unintentionally created our own redundancies. **Allocating time at the end of the year for code cleanup** would be very helpful for future teams inheriting this project.
- We have all become much more familiar with **Firebase**, **TypeScript**, and **JavaScript** through this project.

---

*This page was written as part of the project handoff to document the current state of the codebase and guide future contributors.*
