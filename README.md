# 🗳️ E-Voting System

A cross-platform voting app built with **Flutter** and **Firebase**. Students sign up with their enrollment number, vote in elections and public polls, and view results. Admins create and manage elections, post announcements and generate result reports.

## ✨ Features

**Voters**
- Sign up and log in (Firebase Authentication), with unique enrollment-number registration
- Browse and vote in elections, with one vote per user per election
- Vote in public polls
- "My Votes" history
- Profile page
- View official announcements

**Admins**
- Admin dashboard
- Create, edit and delete elections and add candidates
- Create and delete public polls
- Post, edit and delete announcements
- Results & Reports: candidate ranking, outcome summary, copy report to clipboard and download as PDF

## 🛠️ Tech Stack

| Layer | Technology |
|-------|------------|
| Framework | Flutter (Dart) |
| Authentication | Firebase Auth |
| Database | Cloud Firestore |
| Storage | Firebase Storage |
| Reports | `pdf` and `printing` packages |

**Firestore collections:** `users`, `elections`, `votes`, `public_polls`, `poll_votes`, `announcements`

## 📸 Screenshots

<!-- Add screenshots in a /screenshots folder, then uncomment: -->
<!-- <img src="screenshots/login.png" width="200"> <img src="screenshots/elections.png" width="200"> <img src="screenshots/results.png" width="200"> -->

## 🚀 Getting Started

### Prerequisites
- [Flutter SDK](https://docs.flutter.dev/get-started/install) (Dart SDK `^3.10.4`)
- A Firebase project

### Setup
1. Clone the repo
   ```bash
   git clone https://github.com/22smit/voting_system.git
   cd voting_system
   ```
2. Install dependencies
   ```bash
   flutter pub get
   ```
3. Connect your own Firebase project
   - Create a project in the [Firebase Console](https://console.firebase.google.com/)
   - Enable **Authentication** (Email/Password), **Cloud Firestore** and **Storage**
   - Run `flutterfire configure`, or place your own `google-services.json` in `android/app/`
4. Run the app
   ```bash
   flutter run
   ```

## 📁 Project Structure

```
lib/
├── main.dart               # App entry point
├── login_page.dart         # User and admin login
├── signup_page.dart        # Registration
├── home_page.dart          # Home
├── elections_page.dart     # Elections and voting
├── create_election_page.dart
├── public_polls_page.dart  # Public polls
├── my_votes_page.dart      # Voting history
├── results_page.dart       # Results and PDF reports
├── announcements_page.dart
├── admin_dashboard.dart    # Admin tools
└── profile_page.dart
```

## 🔮 Future Improvements
- Role-based admin access using Firebase custom claims
- Stricter Firestore security rules
- Election scheduling (start and end times)
- Push notifications for new elections

## 👤 Author

**Smit** — Computer Engineering student, LDRP Institute of Technology & Research
GitHub: [@22smit](https://github.com/22smit)
