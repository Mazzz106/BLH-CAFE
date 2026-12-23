# BLH Café menu – setup (about 10 minutes, free)

1. Go to https://console.firebase.google.com → **Add project** (e.g. `blh-cafe`). Analytics can be off.
2. **Build → Firestore Database → Create database** (production mode, any region, e.g. `asia-south1`).
3. Firestore → **Rules** tab → paste the contents of `firestore.rules` → **Publish**.
4. **Build → Authentication → Get started → Sign-in method → Email/Password → Enable.**
5. Authentication → **Users → Add user**: email `staff@blhcafe.in`, password = your **staff PIN** (Firebase needs at least 6 characters, e.g. 6 digits). Change the PIN any time by resetting this user's password.
   (If you use a different email, change `STAFF_EMAIL` in `index.html` to match.)
6. **Project settings (gear) → General → Your apps → Web (</>)** → register an app → copy the `firebaseConfig` values into the `firebaseConfig` object near the top of the script in `index.html`.
7. Host `index.html` anywhere static: Firebase Hosting (`npm i -g firebase-tools`, `firebase init hosting`, `firebase deploy`), Netlify, Vercel, GitHub Pages or your own site.
8. Authentication → **Settings → Authorized domains**: add your site's domain.

## Using it
- Customers open the site and see only items that are on.
- Staff tap **Staff login** (bottom of the page), enter the PIN, and flip switches. Changes are live for everyone instantly – no save button.
- Staff can also add menu items and edit an item's name or price; these changes sync through Firestore.
- Staff can create categories before adding items to them.
- Until step 6 is done, the page shows the full menu and staff login is disabled.
