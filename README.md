# SprintFlow — Agile Sprint Board

Real-time collaborative Agile Sprint Board with **Google Authentication** and **Firebase Firestore** real-time sync. Deploy to Render in minutes.

---

## 🗂 Project Structure

```
sprintflow/
├── server.js              ← Express static file server
├── package.json           ← Node dependencies
└── public/
    ├── index.html         ← Full app (single-page)
    └── firebase-config.js ← 🔴 YOU MUST EDIT THIS
```

---

## ⚙️ Step 1 — Set Up Firebase

1. Go to [https://console.firebase.google.com](https://console.firebase.google.com)
2. Click **"Create a project"** (or open an existing one)
3. Go to **Project Settings → General → Your apps** → click **"Add app"** → choose **Web (</>)**
4. Give it a name like "SprintFlow", click **Register app**
5. Copy the `firebaseConfig` object shown — paste the values into `public/firebase-config.js`

### Enable Google Sign-In
1. In Firebase Console → **Authentication** → **Sign-in method**
2. Click **Google** → toggle **Enable** → Save

### Enable Firestore
1. In Firebase Console → **Firestore Database** → **Create database**
2. Choose **Start in test mode** (for development) → Select a region → Done

### Firestore Security Rules (for production)
Paste this in Firestore → Rules tab:
```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{userId} {
      allow read: if request.auth != null;
      allow write: if request.auth.uid == userId;
    }
    match /sprints/{sprintId} {
      allow read: if request.auth != null;
      allow write: if request.auth != null;
    }
    match /tasks/{taskId} {
      allow read: if request.auth != null;
      allow write: if request.auth != null;
    }
  }
}
```

### Add Authorized Domain (for Render)
1. Firebase Console → **Authentication → Settings → Authorized domains**
2. Add your Render URL: `your-app-name.onrender.com`

---

## 🚀 Step 2 — Deploy to Render

### Option A: Deploy via GitHub (recommended)
1. Push this folder to a GitHub repository
2. Go to [https://render.com](https://render.com) → **New → Web Service**
3. Connect your GitHub repo
4. Configure:
   - **Name:** `sprintflow` (or anything)
   - **Environment:** `Node`
   - **Build Command:** `npm install`
   - **Start Command:** `npm start`
5. Click **Create Web Service**
6. Wait ~2 minutes → your app is live at `https://your-app.onrender.com`

### Option B: Deploy via Render CLI / zip upload
1. Zip the entire `sprintflow/` folder
2. Render → New → Web Service → Upload zip

---

## 🖥 Local Development

```bash
cd sprintflow
npm install
npm start
# Open http://localhost:3000
```

---

## ✨ Features

| Feature | Status |
|---|---|
| Google OAuth Sign-In | ✅ Firebase Auth |
| Guest / Demo mode | ✅ localStorage fallback |
| Real-time task sync | ✅ Firestore onSnapshot |
| Drag & drop Kanban | ✅ 5-column board |
| Sprint management | ✅ Create & switch sprints |
| Role-based access | ✅ Admin / Member |
| Analytics dashboard | ✅ Bar chart + burndown |
| Task CRUD | ✅ Create, edit, delete |
| Priority & due dates | ✅ |
| Team members view | ✅ |
| Responsive UI | ✅ Mobile-friendly |

---

## 📐 Architecture

```
Browser (index.html)
    │
    ├── Firebase Auth (Google OAuth)
    │       └── onAuthStateChanged → show board
    │
    ├── Firestore (real-time listeners)
    │       ├── /sprints  → onSnapshot
    │       └── /tasks    → onSnapshot (per sprint)
    │
    └── Express (server.js)
            └── serves /public statically on Render
```

---

## 🔑 firebase-config.js template

```js
const firebaseConfig = {
  apiKey:            "AIzaSy...",
  authDomain:        "your-project.firebaseapp.com",
  projectId:         "your-project",
  storageBucket:     "your-project.appspot.com",
  messagingSenderId: "123456789",
  appId:             "1:123456789:web:abcdef"
};
```
