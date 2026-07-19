# Mini Social Feed App (Production-Hardened Monorepo)

A production-ready, lightweight social media application featuring a secure Node.js + Express backend, robust MongoDB data layer, and a highly responsive React Native Expo mobile app optimized for both android phones and tablet form factors with FCM push notifications.

---

## 🚀 Tech Stack

### Backend
* **Runtime & Framework:** Node.js, Express.js (TypeScript)
* **Database:** MongoDB (with Mongoose ORM)
* **Security:** Helmet headers, Express Rate Limiter, CORS
* **Validation:** Zod Schema Validation
* **Push Notifications:** Firebase Admin SDK for FCM

### Mobile Client
* **Framework:** React Native, Expo Router (TypeScript)
* **State Management & Logic:** Custom React Hooks
* **Local Storage:** Expo SecureStore / Async Storage
* **Styling & Layout:** HSL CSS Token Engine (Adaptive Dark/Light theme)
* **Responsiveness:** Dynamic Window Dimensions with Device Breakpoint Selectors
* **Error Resilience:** Class-based Global Error Boundary

---

## 📂 Folder Structure

```text
mini-social-feed/ (Monorepo Root)
├── backend/                  # Node.js + Express API Backend
│   ├── src/
│   │   ├── common/           # Custom middlewares (auth, validation, error handler)
│   │   ├── config/           # Database and Firebase configurations
│   │   ├── modules/          # Domain-driven feature modules (auth, post, like, comment, user, notification)
│   │   └── server.ts         # Server entry point
│   ├── .env.example
│   ├── package.json
│   └── README.md
├── mobile/                   # React Native Expo Application
│   ├── assets/               # Branding resources & logos
│   ├── src/
│   │   ├── app/              # Expo Router layout & page screens
│   │   ├── constants/        # HSL Themes and Tokens
│   │   ├── hooks/            # Isolated business hook engines (useFeed, useResponsive, useNotifications)
│   │   ├── providers/        # Auth and Theme React context providers
│   │   ├── services/         # API Client and Push Notification services
│   │   └── shared/           # Core atomic UI design components (Card, Text, Input, Button, Skeletons)
│   ├── .env.example
│   ├── package.json
│   └── README.md
└── README.md                 # Project Monorepo Documentation (This File)
```

---

## ✨ Features

* **JWT Auth System:** Signup and login flow with secure password hashing via bcrypt.
* **Optimized Feed Engine:** Fast paginated posts sorted dynamically, backed by MongoDB indices.
* **Optimistic UI with Rollback:** Instant like/unlike interactions in the UI; state automatically reverts in case of connection dropouts.
* **Debounced Fuzzy Search:** Debounced username filter (150ms delay) to easily find posts.
* **Enterprise Security Checklist:** DDoS protection via Global & Auth Rate Limiters, Secure HTTP Headers, and start-up environment checks.
* **Tablet Responsiveness (LinkedIn-Style):** Content columns center inside a max-width layout (680px) on large screens, utilizing larger touch zones and fonts for iPad/Android Tablets.
* **Notification Routing:** Live push notifications that directly deep-link into target post details.

---

## 📱 APK Download & Firebase Setup

### APK Download
* **Google Drive Link:** [Download Production APK](https://drive.google.com/drive/folders/YOUR_FOLDER_ID_HERE) *(Make sure to replace this with your actual public download link)*

### Firebase Setup
1. Create a project in the Firebase Console.
2. Register an Android Application with your package name: `com.soriful.minisocialfeed`.
3. Download `google-services.json` and place it inside the `mobile/` root folder.
4. Go to Service Accounts in Firebase Settings, generate a new Private Key (JSON), and save it. Pass this JSON as a single-line string for `FIREBASE_CREDENTIALS_JSON` in the backend environment.

---

## ⚙️ Environment Variables

### Backend (`backend/.env`)
Create a `.env` in the `backend/` directory:
```env
PORT=5000
NODE_ENV=production
MONGO_URI=mongodb+srv://<username>:<password>@cluster.mongodb.net/<dbname>
JWT_SECRET=YOUR_MINIMUM_32_CHARACTER_LONG_SECRET_KEY
FIREBASE_CREDENTIALS_JSON={"type": "service_account", "project_id": "...", ...}
ALLOWED_ORIGINS=
```

### Mobile App (`mobile/.env`)
Create a `.env` in the `mobile/` directory:
```env
EXPO_PUBLIC_BASE_URL=https://your-backend-api-domain.com
```

---

## 🛠️ Quick Installation & Setup

### 1. Run the Backend
```bash
cd backend
npm install
npm run build
npm start
```
*(Server will start on port `5000`)*

### 2. Run the Mobile App
```bash
cd mobile
npm install
npx expo start
```
*(Press `a` to run on Android emulator or scan QR code via Expo Go)*

---

## 📖 API Documentation Summary

| Endpoint | Method | Authentication | Description |
| :--- | :--- | :--- | :--- |
| `/api/auth/signup` | POST | Public | Registers a new account and returns a JWT token. |
| `/api/auth/login` | POST | Public | Standard login; registers the device's FCM token. |
| `/api/posts` | POST | Protected | Publishes a new text-only update. |
| `/api/posts` | GET | Public | Returns paginated list of posts (newest first). |
| `/api/posts/:id/like` | POST | Protected | Toggles like/unlike on a post. |
| `/api/posts/:id/comment` | POST | Protected | Appends a comment to a target post. |
| `/api/users/profile` | GET | Protected | Retrieves current user profile details. |

---

## 📸 Interface Screenshots

*Adaptive layouts transition dynamically from phone width to tablet viewports:*

| Mobile Feed (Dark Theme) | Tablet Feed (Light Theme) |
| :---: | :---: |
| *Full-width cards* | *Centered content columns (680px)* |

---

## 👤 Author
* **Developer Name:** Soriful Islam
* **GitHub Profile:** [@Developer-Soriful](https://github.com/Developer-Soriful)
* **LinkedIn:** [Developer Soriful](https://www.linkedin.com/in/developer-soriful/)
