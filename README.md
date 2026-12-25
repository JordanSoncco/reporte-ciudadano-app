<div align="center">

# Civic Incident Reporting App (`reporte-ciudadano-app`)

**Cross-platform Flutter mobile application for reporting, tracking, and managing geolocated urban incidents.**  
Companion mobile client to the [**Laravel 13 & Sanctum REST API (`api-reporte-ciudadano`)**](https://github.com/JordanSoncco/api-reporte-ciudadano).

<p>
  <img src="https://img.shields.io/badge/Flutter-Cross--Platform-02569B?logo=flutter&logoColor=white" alt="Flutter" />
  <img src="https://img.shields.io/badge/Dart-3.11%2B-0175C2?logo=dart&logoColor=white" alt="Dart 3.11+" />
  <img src="https://img.shields.io/badge/Firebase-Auth-FFCA28?logo=firebase&logoColor=black" alt="Firebase Auth" />
  <img src="https://img.shields.io/badge/Backend-Laravel%2013%20Sanctum-FF2D20?logo=laravel&logoColor=white" alt="Laravel 13 Sanctum" />
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-F59E0B" alt="MIT License" /></a>
</p>

</div>

---

## Overview

**Reporte Ciudadano** enables citizens to photograph local infrastructure or public-safety issues, automatically capture GPS coordinates, submit multipart incident reports to a token-authenticated REST API, and manage their submissions in real time.

---

## Architecture

```mermaid
flowchart LR
    APP["Flutter Mobile App<br/>(reporte-ciudadano-app)"] -->|"Google Sign-In / Auth"| FB["Firebase Auth"]
    APP -->|"GPS / Camera / Sensors"| DEV["Device Hardware<br/>Geolocator · Image Picker · Notifications"]
    APP -->|"Bearer Token + Multipart REST"| API["Laravel 13 REST API<br/>(api-reporte-ciudadano / Sanctum)"]
    API --> MAPS["Google Maps Deep Links<br/>(url_launcher)"]
```

---

## Key Features

- **Authentication & Account Recovery:** Email/password login and registration, Google Sign-In backed by Firebase Auth, plus password recovery and reset flows.
- **Geolocated Incident CRUD:** Feed view (`home_screen.dart`), incident creation with camera/gallery photo upload (`crear_reporte_screen.dart`), edit flow (`editar_screen.dart`), and detail screen with direct Google Maps links (`detalle_screen.dart`).
- **Native Device Capabilities:** GPS coordinate capture (`geolocator`), multipart image capture/upload (`image_picker`), device sensors (`sensors_plus`), local push notifications (`flutter_local_notifications`), and persistent session tokens (`shared_preferences`).

### Key Dependencies (`pubspec.yaml`)

`http` · `firebase_core` · `firebase_auth` · `google_sign_in` · `geolocator` · `image_picker` · `url_launcher` · `sensors_plus` · `flutter_local_notifications` · `shared_preferences`

---

## Screens & Structure (`lib/`)

```text
lib/
├── main.dart                       # App entry point, Firebase init & routing
├── login_screen.dart               # Email/password & Google Sign-In
├── registro_screen.dart            # Citizen account registration
├── recuperar_password_screen.dart  # Request password recovery code
├── restablecer_password_screen.dart# Reset password flow
├── home_screen.dart                # Incident feed & status overview
├── crear_reporte_screen.dart       # New incident form (GPS + multipart photo)
├── editar_screen.dart              # Update existing incident & replace photo
└── detalle_screen.dart             # Full incident view, map launch & deletion
```

---

## Getting Started

### Prerequisites

- **Flutter SDK** compatible with **Dart `^3.11.4`**
- Android Studio / Xcode or target emulator/device
- Running instance of [**`api-reporte-ciudadano`**](https://github.com/JordanSoncco/api-reporte-ciudadano)
- Firebase project configured for Google Sign-In (`android/app/google-services.json`)

### Setup & Run

```bash
git clone https://github.com/JordanSoncco/reporte-ciudadano-app.git
cd reporte-ciudadano-app
flutter pub get
```

> **Configuration Note:** Before running against your own server, replace the hardcoded API base URL in `lib/*_screen.dart` with your deployed `api-reporte-ciudadano` endpoint (e.g., `http://<your-host>/api-backend/public/index.php/api`).

```bash
flutter run
```

---

## Related Repository

- Backend API: [**`api-reporte-ciudadano`**](https://github.com/JordanSoncco/api-reporte-ciudadano) — Laravel 13 + Sanctum REST API.

---

## Author & License

Developed by **Jordan Oliber Soncco Machaca**.  
Distributed under the **MIT** License. See [LICENSE](LICENSE) for details.
