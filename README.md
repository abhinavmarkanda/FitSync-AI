# FitSync AI — Train Smarter. Recover Better.

FitSync AI is a full-stack AI-powered fitness, nutrition, form analysis, and recovery intelligence platform built with **Flutter** (Android/iOS) and **Spring Boot 3 / Java 21 / PostgreSQL**.

---

## Key Features

- **Authentication & Security:** Email/password registration and login, JWT access + rotating refresh tokens, Google Sign-In (`google_sign_in` + server-side OIDC RS256 verification + password-verified account linking), TOTP Two-Factor Authentication with recovery codes, and biometric app unlock (`local_auth`).
- **AI Coach & Voice AI:** Streaming AI Coach conversations persisted in PostgreSQL, personalized workout & nutrition plan generation, and Voice AI transcription via Groq Whisper.
- **Gemini Meal Scanner & Nutrition Tracking:** Meal logging, food database, macro targets, and AI meal photo scanning.
- **Workout Advisor & Live Tracking:** Exercise library, custom & AI-generated routines, live workout session tracking, post-workout summary with Muscle Recovery Preview, and workout history.
- **AI Form Analysis:** Live camera and recorded exercise form evaluation.
- **Recovery Intelligence & Health Sync:** Morning Check-In, recovery score, workout conflict detection, missed-day recovery plans, Health Connect (Android), and manual tracking mode.
- **Progress, Goals, Search & Notifications:** Daily/weekly/monthly analytics, goals, achievements, streaks, global search, and persistent notification center.
- **FitSync AI Pro Membership:** Free Plan (₹0), Monthly Pro (₹299/month), and Yearly Pro (₹1,999/year) with 14-day free trial eligibility, Google Play Billing / Apple In-App Purchase integration (`in_app_purchase`), server-side verification, store webhooks, and daily usage/entitlement enforcement.

---

## Technology Stack

| Layer | Technology |
| --- | --- |
| **Frontend** | Flutter (Dart `^3.10.7`), Material 3, `http`, `flutter_secure_storage`, `image_picker`, `google_sign_in`, `in_app_purchase`, `google_fonts` |
| **Backend** | Java 21, Spring Boot 3.5.16, Spring Security (JWT), Spring Data JPA, Hibernate, Flyway |
| **Database** | PostgreSQL (`fitsync_db`) with Flyway migrations (`V1`–`V21`) |
| **AI Providers** | Groq API (`openai/gpt-oss-120b`, Whisper `whisper-large-v3-turbo`), Google Gemini API |
| **Testing** | JUnit 5 / Mockito / Spring MockMvc (`427` tests), Flutter Test (`87` tests) |

---

## Repository Structure

```text
FitSync-AI/
├── backend/                  # Spring Boot 3 REST API, Flyway migrations & JUnit tests
│   ├── src/main/java/        # Feature modules (auth, user, profile, workout, nutrition, recovery, aicoach, formanalysis, progress, goals, health, search, notification, subscription)
│   ├── src/main/resources/   # application.yml & db/migration/V1..V21__*.sql
│   ├── src/test/             # Backend unit & integration tests
│   ├── pom.xml               # Maven build configuration
│   └── mvnw / mvnw.cmd       # Maven wrapper
├── frontend/                 # Flutter mobile application
│   ├── lib/                  # Core theme/config/navigation & feature modules
│   ├── android/              # Android Gradle & manifest configuration
│   ├── ios/                  # iOS Runner & Info.plist configuration
│   ├── assets/               # Onboarding & app assets
│   ├── test/                 # Flutter unit & widget tests
│   └── pubspec.yaml          # Flutter dependencies
├── .env.example              # Environment variable template (placeholders only)
├── .gitignore                # Git exclusions for Flutter, Java, Maven, IDEs & secrets
└── README.md                 # Project documentation
```

---

## Prerequisites

- **Java 21+**
- **PostgreSQL 14+**
- **Flutter SDK (Dart `^3.10.7`)** & Android Studio / Android SDK
- *(Optional)* Groq API key, Gemini API key, Google OAuth Client IDs, and Google Play / App Store billing credentials

---

## Database Setup (PostgreSQL)

1. Create the database:
   ```sql
   CREATE DATABASE fitsync_db;
   ```
2. Flyway automatically applies all schema migrations (`V1` through `V21`) on backend startup.

---

## Environment Variables

Copy `.env.example` to `.env` (never commit `.env`) or export variables in your shell before starting the backend:

- `SERVER_ADDRESS` (`0.0.0.0`), `SERVER_PORT` (`8080`)
- `DB_URL` (`jdbc:postgresql://localhost:5432/fitsync_db`), `DB_USERNAME`, `DB_PASSWORD`
- `JWT_SECRET` (minimum 32-character secret)
- `GROQ_API_KEY`, `GEMINI_API_KEY`
- `GOOGLE_OAUTH_CLIENT_IDS` (comma-separated Web/iOS OAuth Client IDs)
- `GOOGLE_PLAY_PACKAGE_NAME`, `GOOGLE_PLAY_SERVICE_ACCOUNT_JSON`, `GOOGLE_PLAY_RTDN_AUDIENCE`
- `APPLE_APP_BUNDLE_ID`, `APPLE_APP_STORE_ISSUER_ID`, `APPLE_APP_STORE_KEY_ID`, `APPLE_APP_STORE_PRIVATE_KEY`, `APPLE_APP_STORE_USE_SANDBOX`

---

## Running the Project

### 1. Start Backend (`backend/`)
```powershell
cd backend
$env:DB_PASSWORD = "<your_postgres_password>"
$env:GROQ_API_KEY = "<your_groq_api_key>"
.\mvnw.cmd spring-boot:run
```

Run backend tests:
```powershell
cd backend
.\mvnw.cmd test
```

### 2. Run Frontend (`frontend/`)
```powershell
cd frontend
flutter pub get
# Emulator (defaults to http://10.0.2.2:8080 on Android):
flutter run

# Physical Android device on the same Wi-Fi LAN:
flutter run --dart-define=API_BASE_URL=http://<YOUR_LAN_IP>:8080
```

Run Flutter static analysis & tests:
```powershell
cd frontend
flutter analyze --no-pub
flutter test --no-pub -j 1
```

Build Android debug APK:
```powershell
cd frontend
flutter build apk --debug --no-pub --dart-define=API_BASE_URL=http://<YOUR_LAN_IP>:8080
```
