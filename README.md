# MatchCompass

## Google sign-in and cloud sync

MatchCompass can save the rank list, interview notes, scoring settings, and theme to the signed-in user's Firestore document. Without Firebase configuration, it continues to work with browser-only storage.

1. Create a Firebase project and register a Web app. In **Authentication → Sign-in method**, enable **Google** and configure the support email.
2. In **Authentication → Settings → Authorized domains**, add the domain serving this page (for GitHub Pages, usually `fqushair.github.io`, plus any custom domain).
3. Create a Cloud Firestore database. Deploy the repository's owner-only rules using the Firebase CLI:

   ```sh
   firebase login
   firebase use --add
   firebase deploy --only firestore:rules
   ```

4. Copy the Firebase Web app's `apiKey`, `authDomain`, `projectId`, and `appId` into `FIREBASE_CONFIG` near the top of the JavaScript in `index.html`. The Firebase web config is public client configuration, not a private credential; access to user data is enforced by `firestore.rules`.

The app uses Google sign-in through Firebase Authentication and stores each user's app data at `users/{uid}`. Firestore rules deny access unless the authenticated UID matches the document owner. Guest data remains in this browser; signing in for the first time uploads it when the account has no saved document. Existing account data is loaded from Firestore, while the guest copy remains available after signing out.

Deploy `firebase.json` and `firestore.rules` to the same Firebase project used by the Web app. Do not use open/test-mode Firestore rules in production.
