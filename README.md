# StockEase

StockEase is a React mini-project landing page for Kirana and small retail store inventory management.

## Features shown on the landing page

- Product management
- Stock updates
- Expiry tracking
- Dashboard preview
- Alerts
- Billing with automatic stock reduction concept
- AI demand estimate concept
- Smart near-expiry discount suggestion concept
- Firebase email/password login and sign up UI
- Signed-in setup dashboard
- CSV upload preview for previous sales records
- Manual product entry with optional product image
- Three.js inventory shelf visual
- Minimal StockEase logo mark
- Scroll reveal animations

## Run locally

```bash
npm install
npm run dev
```

Open the local URL printed by Vite.

## Firebase setup

The login and sign-up form already calls Firebase Authentication. You only need to connect your Firebase project values.

1. Go to [Firebase Console](https://console.firebase.google.com/).
2. Click `Add project`.
3. Name it `stockease`, or use any name you prefer.
4. After the project opens, go to `Build > Authentication > Get started`.
5. Open the `Sign-in method` tab.
6. Enable `Email/Password`, then save it.
7. Go to `Project settings > General`.
8. In `Your apps`, click the Web app icon `</>`.
9. Register the app with a name like `stockease-web`.
10. Firebase will show a `firebaseConfig` object. Copy each value from that object.
11. In this project, copy `.env.example` to a new `.env` file.
12. Fill the values:

```bash
VITE_FIREBASE_API_KEY=your_api_key
VITE_FIREBASE_AUTH_DOMAIN=your_project_id.firebaseapp.com
VITE_FIREBASE_PROJECT_ID=your_project_id
VITE_FIREBASE_STORAGE_BUCKET=your_project_id.firebasestorage.app
VITE_FIREBASE_MESSAGING_SENDER_ID=your_sender_id
VITE_FIREBASE_APP_ID=your_app_id
```

13. Stop and restart `npm run dev`.
14. Open the site, go to the login section, choose `Sign up`, and create a test account.
15. In Firebase Console, check `Authentication > Users`. The new email should appear there.
16. After login or sign up, the app opens the store setup dashboard.

## How auth works in this app

- `src/lib/firebase.js` reads the `VITE_FIREBASE_*` values from `.env`.
- If any value is missing, `firebaseReady` becomes `false` and the form shows a setup message.
- `src/components/AuthPanel.jsx` uses `createUserWithEmailAndPassword` for sign up.
- The same file uses `signInWithEmailAndPassword` for login.
- `src/App.jsx` uses `onAuthStateChanged` so the page knows when a user is logged in.
- Logged-in users are sent to `src/components/StoreSetup.jsx`.
- Sign out calls Firebase `signOut(auth)`.

Until `.env` is configured, the page still renders, but login/signup will not work.

## Store setup flow

- `Import previous sales` accepts a CSV file, detects all product rows, previews the first few rows, and imports every detected item.
- `Set up manually` lets the shop owner add products one by one.
- Product images are optional and preview locally in the browser.
- Imported and manually added products are saved in Firestore at `users/{uid}/products`.
- Product image files are still preview-only. Add Firebase Storage if product images should be saved online.
- After setup, the app opens the main dashboard with alerts, overview numbers, category summary, margin highlights, and searchable inventory.

## Suggested next modules

- Products table with add/edit/delete and category filters
- Stock movement entries for purchase, sale, damage, return, and adjustment
- Batch-wise expiry dates
- Billing screen that creates invoices and reduces stock
- Dashboard charts for sales, low stock, and expiry alerts
- AI service for next-month demand prediction and discount suggestions
# StockEase
