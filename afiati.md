# Afiati (عافيتي) — Healthcare Platform

**Company:** Altromedia · **Period:** Oct 2025 – present · **Platforms:** Android, iOS
**Live:** [Google Play](https://play.google.com/store/apps/details?id=com.health.altromeda) · [App Store](https://apps.apple.com/eg/app/%D8%B9%D8%A7%D9%81%D9%8A%D8%AA%D9%8A/id6762403310)

A healthcare platform that connects patients with doctors, hospitals, pharmacies and medical labs. One Flutter codebase serves seven different account types, each with its own navigation, home screen and workflows.

## Scale

- ~1,200 Dart files, version 1.2.30 (50 store builds)
- 8 developers; I am the second most active contributor with 180+ commits
- Roles: patient, doctor, nurse, physiotherapist, pharmacy, hospital, lab/center, medical supplier

## What I built

**Provider roles**
- The doctor app end to end in its first release: appointments, patient details, work schedule with detailed shift configuration.
- Nurse and physiotherapist roles, including role-specific profile resolution and report sharing.
- Medical supplier ordering flow.

**Patient side**
- A unified booking system across provider types, with payment-method selection.
- Medical records and prescriptions screens.
- Pharmacy orders and price-quote requests, including delivery and address logic.
- Insurance card checkout with contracted hospitals, and points redemption history.
- Reviews.

**Payments and ads**
- Payment gateway integration and order confirmation.
- Paid advertisement lifecycle for pharmacies: placement, filtering, payment, statistics.
- Lab order decision workflows and order status handling.

**Cross-cutting**
- Replaced hard-coded strings with centralized localization across modules; expanded multi-language support.
- Theme management and theme-aware styling.
- Centralized authentication persistence; fixed duplicate requests in the OTP flow.
- Status-code-aware error handling.

**Release engineering**
- Maintained the GitHub Actions workflow that builds a Shorebird release and deploys to Google Play, with selectable track and rollout status.
- Enabled minification for release builds and updated Firebase configuration.

## Stack

| Area | Choice |
|---|---|
| State | Bloc / Cubit |
| DI | `get_it` + `injectable` |
| Networking | Dio (REST) and gRPC + Protobuf |
| Error handling | `dartz` Either, typed failures |
| Backend services | Firebase Messaging, Remote Config |
| Storage | `flutter_secure_storage`, SharedPreferences |
| Other | Geolocator, PDF viewer, WebView, local notifications with time zones |
| Delivery | GitHub Actions, Shorebird code push |

## What I'd point to in an interview

Seven roles in one binary means the hard problems are structural: shared widgets that don't leak role logic, navigation that differs per role, and features (booking, orders, reviews) that several roles see from different sides. Most of my work on this project was in exactly that overlap.
