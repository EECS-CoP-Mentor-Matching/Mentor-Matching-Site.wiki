
***
### Decision Log
***

* Should profiles be temporarily stored after deletion? (Charles Simmons, 01/16/2026)
> Option A:

Store the user's profile for a short time (30 days or so) in a separate, secure database.  If the user accidentally deleted their account or changes their mind, this gives us an easy option to restore it.  If the user does not reach out in a reasonable time frame, then their account is permanently deleted from this database as well.

> Option B:

User account deletion happens immediately and is irreversible.  From a security standpoint, this also has some merit as it is less data to store, and once it's gone, it's gone.  However, this could be inconvenient if the user does want their account back to how it was; if they make a new account, we can not guarantee that it will be matched to the same mentors/mentees.

> Choice and Reasoning: 

We will plan to pursue option A as it will offer a rather helpful restore option that can get our users right back to where they were, and make the system overall more error-proof.  To address security concerns, accounts will only be temporarily stored, and will be using the same secure database type as the main accounts for FERPA compliance.  Additionally, the restore ability will probably be restricted to administrator users, such that requests to restore can be vetted and the users verified.