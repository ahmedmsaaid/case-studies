# Style (Stylist) — Salon & Field-Service Booking

**Company:** Altromedia · **Period:** Jan 2026 – Jul 2026 · **Platforms:** Android, iOS
**Live:** [Google Play](https://play.google.com/store/apps/details?id=com.nasmatelafia.style) · [App Store](https://apps.apple.com/eg/app/%D8%B3%D8%AA%D8%A7%D9%8A-%D9%84%D9%8A/id6766327981)

An on-demand booking app for salons and independent service providers. Customers browse providers and offers and book services; providers manage their profile, services, offers and bookings. The app also has a store, a community feed and live streaming.

## Scale

- ~660 Dart files, version 1.0.12
- 5 developers; 65+ commits from me, starting with the initial commit

## What I built

- **Project bootstrap:** initial app, styles, assets and code generation setup.
- **Home** for the customer side.
- **Provider profile:** the provider's own management view and the public view customers see, with review submission.
- **Service management** inside the provider profile, and offer management.
- **Booking flow:** service-selection state and a session-based booking flow.
- **Settings:** account settings, country selection, user settings, About Us, Privacy Policy, Contact Us.
- Refactored profile delete operations and dynamic user-ID handling.

## Stack

| Area | Choice |
|---|---|
| State | Riverpod with `riverpod_annotation` code generation |
| Models | Freezed + `json_serializable` |
| Networking | Retrofit over Dio, and gRPC + Protobuf |
| Storage | Hive CE, `flutter_secure_storage` |
| Auth | Firebase Auth, JWT |
| Notifications | Firebase Messaging, Awesome Notifications |
| Delivery | GitHub Actions, Shorebird code push |

## What I'd point to in an interview

This was the Riverpod counterpart to the Bloc projects I worked on at the same company. The booking flow keeps selection state across several screens for the length of one booking session, which is a good example of scoping providers correctly rather than making everything global.
