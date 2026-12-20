# Meetly – Meet Your City (PWA) · by Muhammad Khizr

## Run in 3 steps
1. Firebase Console: create a project, enable Authentication > Email/Password, create Firestore, enable Storage.
2. Open `index.html` and paste your `firebaseConfig` (or paste it on the in-app setup screen for local testing).
3. Deploy (publishes the app AND the security rules):

    npm i -g firebase-tools
    firebase login
    firebase init     # choose Hosting + Firestore + Storage, pick your project, keep existing files
    firebase deploy

Open the https link in Chrome and choose "Install app". PWA install needs https.

## Files
index.html · manifest.json · sw.js · icon-192.png · icon-512.png · icon-maskable-512.png
firestore.rules · storage.rules · firebase.json · logo-1024.png
