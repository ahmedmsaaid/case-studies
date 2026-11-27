# Rashed (راشد) — Home-Services Marketplace

**Company:** Altromedia · **Period:** Aug 2025 – Sep 2026 · **Platforms:** Android, iOS
**Live:** [Google Play](https://play.google.com/store/apps/details?id=com.rashed.altromeda)

A marketplace where clients book maintenance and technical services from individual engineers, service centers and organizations. Four account types share one Flutter app.

## Scale

- ~760 Dart files, version 1.0.6 (18 store builds)
- 5 developers; I am the most active contributor with 150+ commits, from the first week of the project
- Roles: client, engineer, center, organization

## What I built

**Foundation (first month)**
- Project setup: colors, localization, responsive sizing.
- API layer: endpoints, error handling and caching.
- A shared response model used across features.

**Authentication for every role**
- Login and registration for clients, engineers, centers and organizations.
- OTP send and verify; later reworked the verification logic and request models.

**Role flows**
- Client: booking with tabbed navigation, chat screen, profile, translation.
- Engineer: profile, service details, work schedule management.
- Center and organization: complete flows, facility details, settings.
- Delete-account flow.

**Notifications**
- Integrated Firebase Messaging with local notifications.
- Consolidated four separate per-role notification implementations into one shared system.

**Later work**
- Unified location-permission request used across all flows.
- Date filtering and API parameter formatting.

## Stack

| Area | Choice |
|---|---|
| State | Bloc / Cubit |
| DI | `get_it` + `injectable` |
| Networking | Dio (REST) and gRPC + Protobuf |
| Error handling | `dartz` Either, typed failures |
| Notifications | Firebase Messaging, Awesome Notifications |
| Media | Camera, audio recording and playback, file picker |
| Delivery | GitHub Actions, Shorebird code push |

## What I'd point to in an interview

The notification consolidation. Each role had grown its own notification code; I replaced them with a single system, which removed duplicated logic and made later changes a one-place edit.
