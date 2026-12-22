# VeliSeko RoadVision Administrator Website

This is a starter administrator portal that connects to your existing Firebase Web App.

## Included features
- Google administrator sign-in
- Overview counts for trucks, drivers, hazard reports and subscriptions
- Add and delete records in Firestore
- Responsive layout for phone and desktop

## Before you publish

### 1. Confirm Firebase Authentication
In Firebase Console:
1. Open **Authentication**.
2. Open **Sign-in method**.
3. Enable **Google**.
4. Save.

### 2. Create Cloud Firestore
1. Open **Build → Firestore Database**.
2. Choose **Create database**.
3. Choose a location suitable for your project.
4. Start in production mode.
5. Create the database.

### 3. Add your Firebase web configuration
1. Open **Project settings → General → Your apps**.
2. Select your Web App.
3. Choose **Config** under SDK setup and configuration.
4. Copy the six values into the `firebaseConfig` object near the bottom of `index.html`.
5. Do not paste a service-account key here. The web config is intended for browser apps; database access is controlled by security rules.

### 4. Set Firestore security rules
1. In Firebase, open **Firestore Database → Rules**.
2. Replace the starter rules with the contents of `firestore.rules`.
3. Replace `YOUR_ADMIN_EMAIL@gmail.com` with the exact Google account email that will administer RoadVision.
4. Publish the rules.

These rules deliberately restrict every Firestore collection to the one administrator email. Do not use open rules such as `allow read, write: if true`.

### 5. Test locally
You can open the page using a local development server. The easiest route is Firebase Hosting deployment below; alternatively use a local static server. Do not double-click the HTML file if the browser blocks module imports.

### 6. Publish with Firebase Hosting
Firebase Hosting has a free Spark allowance. Usage beyond free limits or other Firebase products may incur charges.

On a computer:
1. Install Node.js LTS from https://nodejs.org/
2. Open Terminal / Command Prompt.
3. Install Firebase CLI: `npm install -g firebase-tools`
4. Sign in: `firebase login`
5. In this project folder, run: `firebase init hosting`
6. Select **Use an existing project**, then choose **VeliSeko RoadVision**.
7. Set public directory to `public` if you create that folder and put `index.html` inside it. Or choose the folder containing `index.html`.
8. Configure as a single-page app: **No** is fine for this one-page portal.
9. Do not overwrite the prepared `index.html`.
10. Deploy: `firebase deploy --only hosting`

Firebase will provide a website address ending in `web.app`.

## Important limitations of this first version
This is an administrator record-management portal, not yet the full RoadVision operating platform. It does not yet receive live truck GPS positions, connect to a driver app, provide turn-by-turn navigation, detect potholes automatically, send alerts, or collect payments. Those require separate app, device, map, backend and payment integrations.

## Cost and security notes
- Do not upgrade to the Blaze plan just to try this portal unless Firebase explicitly requires it for a feature you choose.
- Do not enable Firebase Storage for this first version; this portal does not use file uploads.
- Never share your Google password, private service-account JSON, or billing details.
- Keep the administrator email and Firestore rules aligned. If the email in the rules is wrong, sign-in may work but database reads/writes will be denied.
