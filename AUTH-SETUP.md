# V4.3 — Firebase sign-in setup (not deployed)
Existing production V4.2 is unchanged. This branch uses the supplied web app config for project twa-ecrew.

1. In Firebase Authentication, ensure Email/Password is enabled and add blackhorse7315.github.io to Authentication > Settings > Authorized domains if needed.
2. Create the reserved admin account in Authentication > Users with email `a109s-admin@twa-ecrew.invalid` and the administrator's chosen password. Do not commit the password to this repository. The login form maps username "admin" to that account.
3. Copy the account UID. In Firestore create collection `a109sAdmins`, document ID equal to the copied UID, field `enabled` boolean true. Only the project owner via console/Admin SDK should create this document. Never grant public writes.
4. Merge the two narrow rules in a109s-firestore-rules-snippet.txt into existing Firestore rules; do not replace rules for other ECrew apps. Review overlapping wildcard allows (rules are ORed). Test with Rules Playground/emulator: unauthenticated read/write denied; user may get/create only own profile, cannot read another profile or modify admin records; admin can get own admin document.
5. In branch, check user registration with verified email, existing project account enrollment, login, admin alias, logout, nav menu, local archive persistence, PDF and admin Manage Names. Use non-operational test data.
6. Only after successful checks, merge branch to main.

Data: Auth account and registration profile are in Firebase. Existing load sheet and crew directory/signature data remain local to the original browser. Admin sees legacy archive; newly created ordinary user archives are scoped to UID on browser. No existing local data is deleted or uploaded. This application-level role controls UI and local writes, not cryptographic protection of browser storage. Cloud synchronization and authorization of stored signatures are distinct future migration tasks. Passwords are handled by Firebase Authentication only.
