# Notes App

A modern, dark-mode-first **College Notes Management Web App** with real-time cloud sync.

Designed for strict role separation, instant real-time cloud sync, and mobile-first usability:
- **Students (No Login Required):** Enter only your Full Name to get immediate read-only access to browse subject folders, search, view, and download notes.
- **Teachers (Protected Admin Portal):** Secure Email/Password authentication via Firebase Auth with full CRUD (Create/Delete Subject Folders, Upload PDFs/Images/Docs, Edit Titles/Descriptions, Delete Notes).
- **Real-Time Global Sync:** Powered by Firestore `onSnapshot` listeners + Firebase Storage so every uploaded note appears instantly on every student's screen.
- **Live Analytics:** Real-time **Total Students Counter**, **Total Notes**, and **Subject Folders** counters on the Teacher Dashboard.

---

## Folder Structure

```text
notes/
├── .github/
│   └── workflows/
│       └── build.yml               # GitHub Actions CI build check
├── src/
│   ├── components/
│   │   ├── CreateFolderModal.jsx   # Modal to add a subject folder
│   │   ├── FolderCard.jsx          # Subject folder card with live note count
│   │   ├── Navbar.jsx              # Glassmorphic header with live sync badge
│   │   ├── NoteCard.jsx            # Note card with View, Save, Edit & Delete
│   │   ├── ProtectedRoute.jsx      # Route guards for Student & Teacher
│   │   ├── SearchBar.jsx           # Search input + PDF/Image/Doc filter pills
│   │   ├── StatsWidget.jsx         # Live Student, Notes & Folder counters
│   │   ├── Toast.jsx               # Notification toast
│   │   └── UploadNoteModal.jsx     # File upload with progress bar + edit mode
│   ├── context/
│   │   └── AuthContext.jsx         # Student session + Firebase Teacher Auth
│   ├── firebase/
│   │   └── config.js               # Firebase initialization (+ Demo Mode fallback)
│   ├── pages/
│   │   ├── LandingPage.jsx         # Dual card welcome screen (Student / Teacher)
│   │   ├── StudentDashboard.jsx    # Read-only student library
│   │   ├── TeacherDashboard.jsx    # Admin CRUD & live analytics dashboard
│   │   └── TeacherLoginPage.jsx    # Protected teacher login & registration
│   ├── services/
│   │   ├── demoStore.js            # Local BroadcastChannel sync when .env is empty
│   │   └── notesService.js         # Firestore real-time listeners & Storage uploads
│   ├── utils/
│   │   └── formatters.js           # Date, size, file type & initials helpers
│   ├── App.jsx                     # Router & route definitions
│   ├── index.css                   # Tailwind base & custom dark scrollbar
│   └── main.jsx                    # React entry point
├── .env.example                    # Template for Firebase keys
├── .gitignore
├── firebase.json                   # Firebase Hosting, Firestore & Storage config
├── firestore.rules                 # Strict security rules (Student vs Teacher)
├── storage.rules                   # File upload restrictions (max 25 MB)
├── index.html
├── package.json
├── postcss.config.js
├── tailwind.config.js
└── vite.config.js
```

---

## Database Schema (Cloud Firestore)

1. **`users`**
   - `id`: Document ID (Firebase Auth UID for teachers)
   - `name`: String
   - `role`: `'student' | 'teacher'`
   - `email`: String *(teachers only)*
   - `passwordHash`: Handled securely by **Firebase Auth** (never store raw passwords in Firestore)
   - `createdAt`: Timestamp

2. **`folders`** (Subjects)
   - `id`: Document ID
   - `subjectName`: String
   - `teacherId`: String
   - `createdAt`: Timestamp

3. **`notes`**
   - `id`: Document ID
   - `title`: String
   - `description`: String
   - `fileUrl`: String *(Firebase Storage download URL)*
   - `storagePath`: String *(used to delete the cloud file when a note is deleted)*
   - `fileType`: `'PDF' | 'Image' | 'Doc'`
   - `folderId`: String
   - `uploadedBy`: String *(teacherId)*
   - `createdAt`: Timestamp

---

## Local Setup

### 1. Install Dependencies
```bash
npm install
```

### 2. Configure Firebase
1. Go to [Firebase Console](https://console.firebase.google.com/) and create a project named `notes`.
2. Enable:
   - **Authentication** → Sign-in method → **Email/Password**
   - **Cloud Firestore** → Create database (production or test mode)
   - **Firebase Storage** → Get started
3. Go to **Project Settings → General → Your Apps → Web (`</>`)**, copy the config keys.
4. Copy `.env.example` to `.env` and fill in your values:
```bash
cp .env.example .env
```

> **Instant Preview Mode:** Even before adding `.env` keys, the app runs seamlessly in local **Demo Sync Mode** using `localStorage` + `BroadcastChannel` so you can test both Student and Teacher views across browser tabs.

### 3. Deploy Security Rules
```bash
npm install -g firebase-tools
firebase login
firebase deploy --only firestore:rules,storage
```

### 4. Run Development Server
```bash
npm run dev
```
Open `http://localhost:5173`.

---

## Push Directly to GitHub

```bash
git init
git add .
git commit -m "Initial commit: Notes App web app"
git branch -M main
git remote add origin https://github.com/jdzynx/notes.git
git push -u origin main
```

---

## Deploy to Production

### Option A: Vercel (Recommended)
1. Push this repo to GitHub.
2. Import `notes` in [Vercel](https://vercel.com).
3. Add all `VITE_FIREBASE_*` variables from `.env` in **Project Settings → Environment Variables**.
4. Click **Deploy**.

### Option B: Firebase Hosting
```bash
npm run build
firebase deploy --only hosting
```

---


