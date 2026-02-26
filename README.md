# Badger Burrow (Expo / React Native)

Badger Burrow is a UW-focused student community mobile app built with **React Native + Expo**, designed to help students **connect and get involved** through:

- **Marketplace Listings** (buy/sell & bidding-style listings)
- **Events** (create/join events + add to device calendar)
- **Study Groups** (create/join study groups)
- **Account/Auth** (Firebase authentication + profile/account screen)

The app was developed and tested using **Expo Go** (scan-to-run on a physical device). :contentReference[oaicite:0]{index=0}

---

## Tech Stack

- **Expo + React Native** (app runtime) :contentReference[oaicite:1]{index=1}
- **Firebase** (Auth, Firestore, Storage) :contentReference[oaicite:2]{index=2}
- **Expo Calendar** (adds events to the user’s device calendar) :contentReference[oaicite:3]{index=3}
- **Cloudinary** (image uploads via cloud name + unsigned preset config) :contentReference[oaicite:4]{index=4}

---

## App Flow (High Level)

The root `App` component listens for Firebase auth state:

- If logged out → **Sign In / Sign Up**
- If logged in → **Home**, with navigation to **Listings**, **Study Groups**, **Events**, and **Account** :contentReference[oaicite:5]{index=5}

Expo registers the app through `registerRootComponent(App)` so it runs correctly in **Expo Go** or a native build. :contentReference[oaicite:6]{index=6}

---

## Getting Started

### 1) Prerequisites

- **Node.js** installed
- **Expo Go** app installed on your phone (iOS/Android)

### 2) Install dependencies

From the project root:

```bash
npm install
```
