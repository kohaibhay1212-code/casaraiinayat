# Student, teacher, and admin sign-in setup

## Firebase Console
1. In **Authentication → Sign-in method**, enable **Email/Password** and **Google**.
2. Add the website's deployed host to **Authentication → Settings → Authorized domains**. Add the live preview host too if testing Google sign-in in the preview.
3. For local development, create a Firebase service account with access to Firebase Authentication and Firestore, and keep its JSON only in the server-side `FIREBASE_SERVICE_ACCOUNT_JSON` value in `.env.local`. For Firebase App Hosting, the Admin SDK uses Application Default Credentials; grant the App Hosting runtime service account the required Firebase Authentication Admin and Firestore permissions instead of uploading a key file.
4. Set `ADMIN_PANEL_USERNAME`, `ADMIN_PANEL_PASSWORD`, and a long random `ADMIN_PANEL_SESSION_SECRET` for the `/admin` panel gate. The preview defaults to the credentials specified for this build; replace them before any public deployment. Student creation now uses this server-checked panel session and Firebase Admin SDK.
5. `ADMIN_EMAILS` remains for Google-protected admin overview/session endpoints. It is not used for the student-creation form after the panel-login flow was added.
6. Deploy `firestore.rules` with `firebase deploy --only firestore:rules`. Student records are intentionally not readable/writable directly from browsers; the authenticated server routes use Admin SDK.

Copy `.env.example` to `.env.local` for local setup and replace every placeholder with real server credentials. Keep `.env.local` private. For App Hosting, set `ADMIN_EMAILS` in the backend's environment settings after creating the backend.

## Student accounts
The **Add a student** page creates an Email/Password Firebase Authentication account using the admission number's internal mapped email and the temporary password entered by the administrator (at least 8 characters). On first sign-in, the student must set a new password. The password is managed by Firebase Authentication and is **not saved or hashed into the Firestore student document**. The student's profile (name, admission number, class, optional section, phone, optional address, attendance counts, UID, and password-change flag) is stored in `students` under a document ID equal to the normalized admission number. Passwords are excluded from that document.

The server allows an existing unlinked student record with the same admission number to be attached to a new Auth account. Existing `password` and `passwordHash` fields are deleted from that record during linking. The form rejects an admission number already linked to an account.

## Teacher sign-in
Teacher sign-in uses Google Authentication. It currently accepts any Google account, as requested; that verifies a Google identity but does not verify that the account belongs to a teacher. Restrict it to a school email domain or approved teacher list before adding teacher-only data or actions.
