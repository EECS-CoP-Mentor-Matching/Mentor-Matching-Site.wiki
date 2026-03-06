# Release Plan & Notes

This page tracks the release history and upcoming milestones for the Mentor Matching Website — a platform that connects mentors and mentees based on compatibility, similar in concept to a profile-matching app.

---

## Release Timeline

| Version | Description | Target Date |
|---|---|---|
| **v0.1 – Alpha** | Core features polished and delivered to project partner | March 2026 |
| **v0.2 – Beta** | User testing, bug fixes, and design improvements | End of Spring Term 2026 |

---
## Milestones
## v0.1 – Alpha Release

**Status:** ✅ Ready for handoff — delivering to project partner Monday, March 9th 2026  
**Goal:** Deliver a polished, fully functional version of the Mentor Matching Website to the project partner. All core features are working and refined, with a small number of known gaps documented separately for the next release cycle.

### Highlights

- **User Authentication** — Users can securely register, log in, and log out via Firebase Authentication. Role-based access is in place, correctly routing mentors, mentees, and admins to their respective portals.
- **Mentor Portal** — Mentors can create, view, and edit their profiles. The portal is functional and polished, with a known limitation around certain text fields in the Edit Profile section noted for future work.
- **Mentee Portal** — Mentees can create and manage their profiles and participate in the mentor matching process.
- **Mentor Matching** — Core matching functionality connects mentees with compatible mentors based on profile information.
- **Admin Page** — Administrators have access to a management interface for overseeing users and platform activity. Further formatting and functionality enhancements are planned for the Beta.
- **Automated Messaging** — In-app automated messages are in place to communicate key events to users (e.g., match confirmations, mentorship endings). A known issue with how some messages attribute who initiated the end of a mentorship is documented for the next release.
- **Firebase / Firestore Backend** — The app is fully connected to Firebase for authentication and data storage. Front-end security rules are implemented; enhanced Firestore security rules are planned for the Beta.

### Known Gaps

The following issues are documented and carried forward — see the [Handoff, Reflections, and Future Work](Handoff,-Reflections,-and-Future-Work) page for full details.

- Automated messages may incorrectly reference who initiated the end of a mentorship.
- Mentor Portal Edit Profile does not support editing all fields, including some text boxes.
- Active Profiles UI needs a design update to match the style and colors of the rest of the app.

---

## v0.2 – Beta Release *(Planned)*

**Status:** 🔵 Planned — End of Spring Term 2026  
**Goal:** Address known gaps from the Alpha, incorporate feedback from project partner testing, and deliver a more robust and cohesive product.

### Planned Work

- Fix all known gaps carried over from Alpha
- User testing with participants unfamiliar with the system
- Bug fixing based on testing feedback
- Improved design cohesiveness across all pages
- Enhanced Firestore security rules
- Automatic email notifications when users receive in-app messages
- Admin section for restoring deleted user profiles
- Code cleanup: reduce redundancy and improve naming conventions

---

*For a full list of future feature ideas, see the [Handoff, Reflections, and Future Work](Handoff,-Reflections,-and-Future-Work) page.*

# Demos
### Placeholder