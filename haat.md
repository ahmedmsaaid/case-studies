# Haat — Food & Grocery Delivery (3 apps)

**Company:** High Code · **Period:** Apr 2025 – present (pre-launch) · **Team:** 3 developers · **Platforms:** Android, iOS
**My role:** Team lead and architect across all three apps; sole developer of the customer app

A delivery platform made of three Flutter apps:

| App | For | Size | My part |
|---|---|---|---|
| **Haat** | Customers | ~660 Dart files | Built the whole app |
| **Haat Store** | Vendors | ~730 Dart files, 71 test files | Architecture, supervision, code review |
| **Haat Delivery** | Drivers | ~560 Dart files | Architecture, supervision, code review |

## Architecture — designed once, used three times

I designed the architecture and set it up as the common base for all three apps, so a developer moving between them finds the same structure and the same conventions:

```
lib/
├── core/
│   ├── network/       # Retrofit clients, interceptors, typed errors
│   ├── cache/         # Hive boxes, secure storage
│   ├── pagination/    # one generic paginated list used by every feature
│   ├── routes/        # go_router configuration
│   ├── providers/     # app-wide Riverpod providers
│   ├── services/      # notifications, location, calls
│   ├── localizations/ # ar / en
│   └── theme/, styles/, widgets/, extensions/, helpers/
└── features/
    └── <feature>/     # data · domain · presentation
```

Decisions behind it:

- **Riverpod with code generation** for state, with **Freezed** models, so state and data classes are immutable and generated rather than hand-written.
- **Retrofit over Dio** so every endpoint is a typed method, with one place for auth headers, logging and error mapping.
- **A generic pagination layer** in `core`, instead of each list screen re-implementing loading, paging and empty states.
- **Feature-first folders** so three apps can share patterns without sharing a package.

## Customer app — built end to end

- **Auth:** phone with OTP, Google sign-in, onboarding
- **Discovery:** home, categories, trademarks, restaurants, search, offers, favourites
- **Ordering:** cart, checkout, payment, saved addresses with map selection
- **Fulfilment types:** delivery, pickup, and shipment
- **After ordering:** order history, live tracking on a map, reviews
- **Communication:** in-app chat over Pusher, and voice calls through Zego with a native incoming-call screen (CallKit)
- **Support** and notifications (FCM + local)
- **Offline support:** cached data with connectivity handling, so the app stays usable without a network

## Leading the store and delivery apps

- Defined the architecture and conventions both apps follow.
- Supervised feature work and reviewed code before release.
- Hands-on where it mattered:
  - **Store:** zone map picker with place search and zone filtering; dynamic phone country picker.
  - **Delivery:** Android 16 KB page-size support, aligning native libraries to meet Google Play's requirement for new devices.
- Prepared the stable releases of all three apps.

The store app covers orders, kitchen, inventory, POS, coupons, campaigns, performance reports and receipt printing. The delivery app covers the order queue, turn-by-turn navigation, QR scanning and an earnings dashboard.

## Stack

| Area | Choice |
|---|---|
| State | Riverpod with `riverpod_annotation` |
| Models | Freezed + `json_serializable` |
| Networking | Retrofit over Dio |
| Realtime | Pusher Channels |
| Calls | Zego Express Engine + `flutter_callkit_incoming` |
| Storage | Hive CE, `flutter_secure_storage` |
| Maps | Google Maps, Geolocator, Geocoding |
| Routing | `go_router` |
| Notifications | Firebase Messaging + local notifications |
| Store-app hardware | Sunmi and Bluetooth thermal printers, PDF printing |

## What I'd point to in an interview

Leading three apps at once is mostly an architecture problem. Getting the base right early meant the store and delivery apps were built by following patterns rather than by asking me questions, which is what left me free to build the customer app myself.
