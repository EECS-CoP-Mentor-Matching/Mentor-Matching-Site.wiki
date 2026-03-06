# Decision Log

This page tracks key decisions made by the EECS Mentor Match team during Winter Term 2026 related to the design and functionality of the website.

---

| # | Date | Decision | Context / Rationale |
|---|------|----------|-------------------|
| 1 | 1/29/2026 | Admin structure: top-level admin adds new admins via invite only | Suggested by Dr. Cate for security. Team agreed this is the best approach to prevent unauthorized admin access. |
| 2 | 1/29/2026 | Add "View Mentorships" feature to Admin portal | Team decided admins should be able to view all active mentorships in the program. |
| 3 | 1/29/2026 | Separate "account information" from "matching survey" data | Profile fields like name, pronouns, display name, timezone, DOB, role, and profile image to move to account settings; matching criteria to live in a separate survey. |
| 4 | 1/29/2026 | Define page visibility rules (public vs. logged-in users) | Team agreed to specify which pages are accessible to the public versus authenticated users. |
| 5 | 1/29/2026 | Add account timeout for security | Team agreed account timeout is a necessary security feature to implement. |
| 6 | 2/5/2026 | Move to a weighted, data-driven matching survey | Andrew proposed; team agreed to replace the current matching format with a weighted survey for more accurate pairing. |
| 7 | 2/5/2026 | Remove demographic information from `userProfile` collection | Demographic data (e.g., LGBTQ+, racial/ethnic identity) to be moved out of `userProfile` and into the `menteeProfile`/`mentorProfile` collections as survey questions instead. |
| 8 | 2/5/2026 | Create a new `matches` collection in Firestore | Needed so both mentor and mentee can access match data. Agreed data points: mentor ID, mentee ID, match ID, timestamp of match. |
| 9 | 2/19/2026 | Implement in-app messaging with external email notifications | Dr. Cate required that users be notified outside the app (e.g., via email) when they receive messages or matches, so they don't have to actively check the app. |
| 10 | 2/19/2026 | Non-OSU users should be able to register via admin-generated invite | Dr. Cate requested support for non-OSU users. Team agreed admins can generate a passkey or invite link to allow registration. |

---

*Decisions are drawn from team meeting minutes recorded during Winter Term 2026. For feature gaps and future plans, see the [Handoff, Reflections, and Future Work](Handoff,-Reflections,-and-Future-Work) page.*

> Choice and Reasoning: 

We will plan to pursue option A as it will offer a rather helpful restore option that can get our users right back to where they were, and make the system overall more error-proof.  To address security concerns, accounts will only be temporarily stored, and will be using the same secure database type as the main accounts for FERPA compliance.  Additionally, the restore ability will probably be restricted to administrator users, such that requests to restore can be vetted and the users verified.