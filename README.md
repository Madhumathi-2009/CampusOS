# CampusOS — Complete College Management Platform

**Institution:** SDNB Vaishnav College for Women, Chennai, Tamil Nadu, India  
**Project:** PromptX – Think It. Build It. Deploy It.  
**Tagline:** Smart Campus. Connected Learning.

CampusOS is a role-based, full-stack college management platform built with **React, Vite, Tailwind CSS, Lucide React, Firebase Authentication, Cloud Firestore, Firebase Storage, and Firebase Cloud Functions**.

---

## 1. Key Capabilities & Roles

CampusOS supports 8 explicitly authorized institutional roles with multi-responsibility support:

1. **Student** — 3-card dashboard (`Academic Performance`, `Attendance Percentage`, `Leaderboard Rank`), 24-hour dashboard highlights for newly published assignments/quizzes/notices/events, plus 15 dedicated modules.
2. **Class Representative (CR)** — Explicitly assigned & revocable per class; publishes versioned class timetables, records latecomers, and optionally submits initial attendance (locked immediately upon submission; cannot edit submitted attendance or create assignments/quizzes/marks).
3. **Faculty** — Scoped to assigned subjects & classes; marks attendance, requests attendance corrections (HOD approval), publishes assignments & quizzes, evaluates submissions, enters examination marks (`Draft → Submit → Review → Approved/Returned → Published`), and views class scores for their own subject only.
4. **Class Mentor** — Scoped to assigned class; views complete student profiles, cross-subject performance, attendance/latecomer records, complaints, and approves/rejects student leave applications.
5. **Head of Department (HOD)** — Department-scoped oversight, faculty/student directory, attendance correction approvals, department complaints management, academic monitoring & CSV reports, and examination marks review (when configured).
6. **Campus Administrator** — Hall directory management, conflict-checked hall booking approvals/rejections, and campus-wide notices/events.
7. **Technical Administrator** — Appointed/revoked exclusively by Super Admin; verifies and approves student/staff registrations, assigns departments/classes/subjects/CRs/mentors/HODs, and monitors audit logs.
8. **Super Admin** — Bootstrapped via one-time secure backend setup (no public Super Admin registration); manages Technical Administrators and configures institutional governance settings—including the **configurable Examination Marks Approval Authority** (`systemSettings/academicWorkflow.marksApprovingRole`).

---

## 2. Installation & Local Development

### Prerequisites
- Node.js 20+ and npm
- Firebase CLI (`npm install -g firebase-tools`) for deploying rules, functions, and hosting

### Install Dependencies
```bash
npm install
```

For Firebase Cloud Functions (when deploying or running emulators):
```bash
cd functions
npm install
cd ..
```

### Run Local Development Server
```bash
npm run dev
```

> **Note on Local Sandbox Preview:** When `.env` Firebase credentials are not configured yet, CampusOS does **not** pretend to connect to a live database. Instead, the login page explains the missing Firebase configuration and allows entering an explicit **Local Sandbox Preview** (stored in browser `localStorage`) so all 8 role portals and workflows can be inspected locally.

---

## 3. Firebase Configuration & Environment Variables

1. Create a Firebase project in the Firebase Console and enable:
   - **Authentication** (Email/Password provider)
   - **Cloud Firestore**
   - **Firebase Storage**
   - **Cloud Functions** (Node 20)
   - **Firebase Hosting**
2. Copy `.env.example` to `.env` and populate your Firebase Web App credentials:
```env
VITE_FIREBASE_API_KEY=...
VITE_FIREBASE_AUTH_DOMAIN=...
VITE_FIREBASE_PROJECT_ID=...
VITE_FIREBASE_STORAGE_BUCKET=...
VITE_FIREBASE_MESSAGING_SENDER_ID=...
VITE_FIREBASE_APP_ID=...
VITE_USE_FIREBASE_EMULATORS=false
```

---

## 4. Database Setup & Super Admin Bootstrap

1. Deploy Firestore Security Rules, Composite Indexes, and Storage Rules:
```bash
firebase deploy --only firestore:rules,firestore:indexes,storage
```
2. Configure Cloud Functions secrets/environment variables for one-time Super Admin bootstrap:
   - `BOOTSTRAP_SUPER_ADMIN_EMAIL`: Authorized institutional Super Admin email address
   - `BOOTSTRAP_SECRET`: One-time bootstrap secret token
3. Deploy Cloud Functions:
```bash
firebase deploy --only functions
```
4. Register or sign in with the authorized `BOOTSTRAP_SUPER_ADMIN_EMAIL` account and invoke the `bootstrapSuperAdmin` callable function once to initialize `systemSettings/bootstrap` and `systemSettings/academicWorkflow`.

---

## 5. Firestore Collections Architecture

- `users`, `studentProfiles`, `staffProfiles`
- `departments`, `courses`, `classes`, `academicYears`, `subjects`
- `facultyAssignments`, `roleAssignments`
- `attendance`, `attendanceCorrectionRequests`, `timetables`
- `assignments`, `assignmentSubmissions`, `quizzes`, `quizAttempts`
- `examinations`, `examinationMarks`, `marksApprovalRequests`
- `leaveApplications`, `latecomers`, `complaints`
- `notices`, `events`, `halls`, `hallBookings`
- `notifications`, `auditLogs`, `systemSettings`

---

## 6. Testing & Verification

Run all unit, RBAC workflow, UI, and security rule audit tests:
```bash
npm test
```

Run only security & RBAC tests:
```bash
npm run test:security
```

Build production bundle:
```bash
npm run build
```

---

## 7. Deployment (Firebase Hosting)

```bash
npm run build
firebase deploy
```
