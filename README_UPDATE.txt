MASUD FF updated package
- index.html and FFX.html now use the supplied FFX (5).html page.
- Previous FFX redirect page has been replaced.
- New admin.html is included and linked from the account menu.
- uid checker.jpg is included and used by the UID Checker tile.
- Existing Firebase config and supporting project files are retained.

IMPORTANT:
The supplied admin.html calls /api/admin/* endpoints. A compatible backend/server
must be deployed at the same origin for admin login and management actions to work.
The supplied FFX (5).html uses its own player-check API and configured external
links; those services must be available for live operation.


SEO + Google Login update
- Main page title and search description set for MasudFF.com.
- Open Graph/Twitter metadata, canonical URL, robots.txt and sitemap.xml added.
- Google sign-in on the existing Continue with Google button uses Firebase Authentication.
- First-time Google users get a Firestore users/{uid} record and zero-balance wallet; existing user records are preserved.

REQUIRED FIREBASE CONSOLE SETUP
1. Firebase Console > Authentication > Sign-in method > enable Google.
2. Authentication > Settings > Authorized domains: add masudff.com and www.masudff.com (if www is used).
3. Confirm https://masudff.com/ is serving this updated index.html and firebase-config.js.
4. After deployment, submit https://masudff.com/sitemap.xml in Google Search Console. Search results may take time to refresh; the title/description are suggestions to Google, not an instant guaranteed display.


ADMIN GOOGLE LOGIN UPDATE
- Admin login form in admin.html now uses Firebase Google sign-in, not a shared/password login.
- Only verified Google account masudbd10k@gmail.com is allowed through the client-side gate.
- Admin requests send the Firebase ID token as Authorization: Bearer <token>.
- The /api/admin/* backend MUST verify this Firebase ID token server-side (Firebase Admin SDK), require email == masudbd10k@gmail.com and email_verified == true, and reject all other users. Do not trust the browser-side gate alone.
- Existing Admin Panel interface/features are retained. Main app's built-in Admin Dashboard is already restricted by the same verified admin email and is available via its Admin button.
