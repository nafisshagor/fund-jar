# Fund Jar

A cheerful fund-tracking website. Visitors see the total collected, progress toward a goal, and every contribution with the person's name, amount, reason, date and time. The admin signs in to add, edit and delete records and to set the goal, headline and currency.

It is a single `index.html` (HTML + CSS + a little JavaScript) that stores records in **Firebase Firestore** and uses **Firebase Authentication** for the admin login.

## Setup (about 10 minutes, free)

1. Go to <https://console.firebase.google.com> and **Create a project**.
2. **Add a web app** (the `</>` icon). Copy the `firebaseConfig` values it shows.
3. **Build → Firestore Database → Create database** (production mode, any region).
4. **Build → Authentication → Get started → Email/Password → Enable.**
   Then in the **Users** tab, **Add user** with your admin email and a password.
5. **Firestore → Rules**: paste the contents of `firestore.rules`, replace `admin@example.com` with your admin email, and **Publish**.
6. In `index.html`, find the `FIREBASE SETUP` block and:
   - paste your config values into `FIREBASE_CONFIG`
   - put your admin email in `ADMIN_EMAILS`
7. **Authentication → Settings → Authorized domains**: add your Vercel domain (e.g. `fund-jar.vercel.app`).
8. Commit and push. Vercel redeploys automatically.

The Firebase web config is safe to publish; the security comes from `firestore.rules`, which only lets the admin email write.

## Using it

- Open the site and click **Admin panel**, then sign in.
- Add contributions (name, amount, reason, date and time), edit or delete them, and set the jar's name, headline, goal and currency.
- Everyone else sees the jar, the total and the record book, live.

## Deploy

Imported into Vercel as a static site: no build command, output directory is the repo root.
