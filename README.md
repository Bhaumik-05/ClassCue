# 🎓 ClassCue

### Your College Day, Organized.

**A smart academic companion for Android.**  
Manage your college timetable, assignments, deadlines, and reminders — all in one place.

![Flutter](https://img.shields.io/badge/Flutter-Mobile%20App-02569B?style=for-the-badge&logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-Language-0175C2?style=for-the-badge&logo=dart&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-Backend-FFCA28?style=for-the-badge&logo=firebase&logoColor=black)
![Android](https://img.shields.io/badge/Android-Platform-3DDC84?style=for-the-badge&logo=android&logoColor=white)

📚 **Plan your classes** · ✅ **Track your assignments** · 🔔 **Stay on time**

---

## 📱 Meet ClassCue

College life moves quickly. Between lectures, practicals, assignments, and submission dates, it is easy to lose track of what needs to be done.

**ClassCue** is a Flutter-based Android application built to make everyday academic planning simpler. It brings a student's timetable, assignment list, deadlines, and reminders together in a single mobile experience.

Instead of switching between multiple apps or relying on manual notes, students can use ClassCue to organize their academic routine and stay aware of upcoming activities.

## ✨ Features

| Feature | What it offers |
|---|---|
| 🔐 **Secure authentication** | Register and log in using email/password or Google Sign-In. |
| 🔑 **Password reset** | Request a password-reset link through the registered email address. |
| 🗓️ **Dynamic timetable** | Add, view, edit, and delete classes with subject, faculty, day, time, and class type. |
| 📚 **Assignment tracker** | Create, update, and delete assignments with deadlines. |
| ✅ **Completion tracking** | Mark assignments as completed or pending. |
| ⏰ **Class reminders** | Receive a local notification before a scheduled class. |
| 🚨 **Deadline alerts** | Identify pending assignments approaching their deadline within 24 hours. |
| 🔔 **Push notifications** | Use Firebase Cloud Messaging (FCM) for push notification functionality. |
| ☁️ **Cloud storage** | Store user-specific timetable and assignment records in Cloud Firestore. |

## 🏫 Designed for the college routine

### 🗓️ Timetable management
- Add classes with subject and faculty details.
- Select the day, start time, and end time.
- Identify classes as **Lecture** or **Lab / Practical**.
- View, edit, and delete timetable entries.
- Validate class timing and detect overlapping classes.

### 📖 Assignment management
- Add assignments with title, subject, and deadline.
- Edit or delete existing assignments.
- Mark assignments as completed or pending.
- Track upcoming and overdue work.

### 🔔 Academic reminders
- Schedule local notifications before classes.
- Identify pending assignments due within the next 24 hours for deadline reminders.
- Use timezone-aware date and time handling.
- Handle Android notification permissions.

### 🔐 Authentication
- Create an account using name, email, and password.
- Sign in using registered credentials.
- Continue with Google Sign-In.
- Request a password-reset link by email.
- Log out through Firebase Authentication.

## 📸 App screenshots

The following screenshots are taken from the **Screenshots section (pages 26–27)** of the ClassCue project report.

| Splash screen | Create account |
|:---:|:---:|
| ![ClassCue splash screen](assets/screenshots/splash.png) | ![ClassCue create account screen](assets/screenshots/signup.png) |

| Login | Reset password |
|:---:|:---:|
| ![ClassCue login screen](assets/screenshots/login.png) | ![ClassCue reset password screen](assets/screenshots/reset-password.png) |

| Home dashboard | Assignment tracker |
|:---:|:---:|
| ![ClassCue home dashboard](assets/screenshots/home-dashboard.png) | ![ClassCue assignments screen](assets/screenshots/assignments.png) |

| Timetable | Time picker |
|:---:|:---:|
| ![ClassCue timetable screen](assets/screenshots/timetable.png) | ![ClassCue time picker](assets/screenshots/time-picker.png) |

## 🔔 How reminders work

| Reminder | Example | Behavior |
|---|---|---|
| **Class reminder** | Class starts at 10:00 AM | A reminder configured for 10 minutes before is scheduled for 9:50 AM. |
| **Assignment deadline reminder** | Assignment deadline is approaching | Pending assignments due within the next 24 hours are identified for a reminder. |

**Timezone handling:** ClassCue uses the device's local timezone for date and time processing. If the device timezone cannot be obtained, `Asia/Kolkata` is used as the fallback timezone.

**Notification note:** Notification delivery depends on device permissions. Firebase Cloud Messaging delivery also depends on connectivity and Firebase service availability.

## 🛠️ Technology stack

| Technology | Purpose |
|---|---|
| **Flutter** | Mobile application framework and UI |
| **Dart** | Main programming language |
| **Firebase Authentication** | Email/password and Google authentication |
| **Cloud Firestore** | Cloud storage for user-specific academic records |
| **Firebase Cloud Messaging** | Push notification functionality |
| **flutter_local_notifications** | Local notification scheduling and display |
| **Timezone** | Timezone-aware notification scheduling |
| **Google Sign-In** | Google account authentication |
| **Android Studio** | Android configuration, debugging, and device testing |
| **Firebase Console** | Firebase service configuration |
| **Git & GitHub** | Version control and source-code hosting |

## ☁️ Firestore data organization

Academic records are organized under the authenticated user's Firebase UID:

```text
users/
└── {uid}/
    ├── classes/
    │   └── {classId}
    └── assignments/
        └── {assignmentId}
```

This structure associates timetable and assignment records with the corresponding user account.

## 🚀 Getting started

### Prerequisites

- [Flutter SDK](https://docs.flutter.dev/get-started/install)
- [Android Studio](https://developer.android.com/studio)
- Android SDK and an Android emulator, or a physical Android device
- A [Firebase project](https://console.firebase.google.com/)
- Git

### 1. Clone the repository

```bash
git clone https://github.com/Bhaumik-05/ClassCue.git
cd ClassCue
```

### 2. Install dependencies

```bash
flutter pub get
```

### 3. Configure Firebase

ClassCue uses Firebase Authentication, Cloud Firestore, and Firebase Cloud Messaging.

1. Create a project in the [Firebase Console](https://console.firebase.google.com/).
2. Register an Android application using the Android application ID configured in this project.
3. Configure Firebase for Flutter by following the [FlutterFire setup guide](https://firebase.google.com/docs/flutter/setup).
4. Enable **Email/Password** and **Google** sign-in providers in Firebase Authentication.
5. Create a Cloud Firestore database and configure suitable security rules.
6. Configure Firebase Cloud Messaging and the Android notification permissions required by the app.

> **Important:** Use your own Firebase project configuration. Do not upload private service-account credentials, signing keys, or other secrets to a public repository.

### 4. Run on Android

Connect an Android device or start an emulator:

```bash
flutter run
```

### 5. Build a release APK

```bash
flutter build apk --release
```

The APK is typically generated at:

```text
build/app/outputs/flutter-apk/app-release.apk
```

## 🧪 Testing

The project report documents functional testing, validation testing, load testing, and assignment-write stress testing.

| Test area | Test configuration / coverage | Reported result |
|---|---|:---:|
| Authentication | Registration, login, Google Sign-In, password reset, logout | ✅ Passed |
| Timetable | Add, edit, delete, time validation, overlap detection | ✅ Passed |
| Assignments | Add, edit, delete, completion status | ✅ Passed |
| Class reminders | Reminder scheduling and cancellation | ✅ Passed |
| Assignment reminders | Deadline reminder scheduling and cancellation | ✅ Passed |
| User load | 1,000 seeded users | ✅ Passed |
| Assignment write stress | 300 assignment writes for one test user | ✅ Passed |

The report describes a load test using 1,000 seeded users and a separate stress test that created 300 assignment records for one test user. These are the reported test configurations and outcomes, not a claim of production-scale capacity under concurrent real-world traffic.

## 🧩 Application modules

1. **User Authentication** — registration, login, logout, password reset, and Google Sign-In.
2. **Timetable Management** — create and manage weekly class schedules.
3. **Assignment Management** — manage assignment details and completion status.
4. **Class Reminder** — schedule local reminders before classes.
5. **Assignment Deadline Reminder** — identify pending assignments due within 24 hours.
6. **Push Notification** — handle Firebase Cloud Messaging.
7. **Local Notification & Scheduling** — schedule device notifications with timezone-aware timing.
8. **Firebase Data Management** — store and retrieve user-specific academic data.

## 🔮 Future enhancements

The project report identifies the following possible extensions:

- Custom reminder intervals for assignment deadlines.
- Google Calendar and external calendar integration.
- Timetable sharing with classmates.
- Academic progress dashboard.
- Recurring weekly class schedules.
- AI-based academic planning and workload recommendations.
- AI-powered assignment breakdown and study suggestions.
- Web application for multi-device access.
- Backup and data export.
- Enhanced notification preferences.

## 🎓 Academic project

| Detail | Information |
|---|---|
| **Project** | ClassCue |
| **Subject** | Smart Device Programming |
| **Programme** | B.Tech Computer Engineering |
| **Semester** | V |
| **Department** | Department of Computer Engineering |
| **Institution** | Faculty of Technology, Dharmsinh Desai University, Nadiad |
| **Academic year** | 2026–2027 |
| **Project guide** | Prof. Ashish K. Gor, Associate Professor, CE Department |

### 👨‍💻 Project team

| Student | Roll number |
|---|---|
| **Mevawala Raj Tarpankumar** | CE105 |
| **Modi Bhaumik Kamleshkumar** | CE106 |

## 📚 Documentation

- [Flutter Documentation](https://docs.flutter.dev/)
- [Dart Documentation](https://dart.dev/guides)
- [Firebase Documentation](https://firebase.google.com/docs)
- [Firebase Authentication](https://firebase.google.com/docs/auth)
- [Cloud Firestore](https://firebase.google.com/docs/firestore)
- [Firebase Cloud Messaging](https://firebase.google.com/docs/cloud-messaging)
- [Flutter Local Notifications](https://pub.dev/packages/flutter_local_notifications)
- [Google Sign-In for Flutter](https://pub.dev/packages/google_sign_in)
- [Android Developers](https://developer.android.com/docs)

## 🔗 Repository

[**Bhaumik-05/ClassCue on GitHub**](https://github.com/Bhaumik-05/ClassCue)

---

### 💜 ClassCue
**A little more organized. A little less stressful. A better college day.**

*Built with Flutter and Firebase for students.*
