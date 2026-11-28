# Case Studies — Production Flutter Work

Most of what I ship lives in private company repositories, so the code can't be public. This repo documents that work instead: what each product does, how it is built, and **what I personally contributed**.

Commit counts are taken from each project's git history and are there to show the scale of my involvement, not to rank teammates.

| Project | Domain | Team | My share | Stack | Live |
|---|---|---|---|---|---|
| [Afiati](afiati.md) | Healthcare platform, 7 user roles | 8 developers | 180+ commits, 2nd most active | Bloc · gRPC · Firebase · Shorebird | [Play](https://play.google.com/store/apps/details?id=com.health.altromeda) · [App Store](https://apps.apple.com/eg/app/%D8%B9%D8%A7%D9%81%D9%8A%D8%AA%D9%8A/id6762403310) |
| [Rashed](rashed.md) | Home-services marketplace, 4 user roles | 5 developers | 150+ commits, most active | Bloc · gRPC · Firebase | [Play](https://play.google.com/store/apps/details?id=com.rashed.altromeda) |
| [Style](style.md) | Salon & field-service booking | 5 developers | 65+ commits | Riverpod · Freezed · gRPC · Hive | [Play](https://play.google.com/store/apps/details?id=com.nasmatelafia.style) · [App Store](https://apps.apple.com/eg/app/%D8%B3%D8%AA%D8%A7%D9%8A-%D9%84%D9%8A/id6766327981) |
| [Qarar](qarar.md) | Real estate & auctions | With a senior lead | Worked on the app from UI to store release | Bloc · Clean Architecture · Firebase | [Play](https://play.google.com/store/apps/details?id=com.sat.qarar) · [App Store](https://apps.apple.com/eg/app/%D9%82%D8%B1%D8%A7%D8%B1-%D8%B3%D8%A7%D8%AA/id6747779230) |
| [Haat](haat.md) | Food & grocery delivery, 3 apps | 3 developers, team lead | Architect of all 3 apps; built the customer app solo | Riverpod · Retrofit · Pusher · Zego | — |
| [Pukhar](pukhar.md) | On-demand laundry, customer + driver | Freelance | Rebrand and location-based ordering | Riverpod · Hive · Google Maps | — |
| [Money Manager](money-manager.md) | Fleet / driver finance tracking | 5 developers | 65+ commits | Bloc · Supabase · Firebase · Hive | — |

## What this adds up to

- **Technical leadership.** On Haat I designed the architecture shared by three apps, led the team building them, and built the customer app myself.
- **Multi-role apps in a single codebase.** Afiati serves patients, doctors, nurses, physiotherapists, pharmacies, hospitals, labs and medical suppliers from one Flutter project; Rashed serves clients, engineers, centers and organizations.
- **Both major state-management styles in production.** Bloc/Cubit with `get_it` + `injectable` on Afiati and Rashed; Riverpod with code generation and Freezed on Style and Haat.
- **More than REST.** gRPC + Protobuf clients on three shipped apps, plus Pusher / Socket.IO for realtime.
- **Release ownership.** GitHub Actions pipelines that build with Shorebird and deploy to Google Play, including code-push patches.
- **Payments, maps, notifications.** Payment-gateway checkout flows, Google Maps and geolocation, FCM with local notifications — the parts of an app that usually break in production.

## Code I can show

- [flutter-architecture-sample](https://github.com/ahmedmsaaid/flutter-architecture-sample) — how I structure a Flutter app: Cubit, Either-based errors, injectable DI, 32 tests
- [thaheen-task](https://github.com/ahmedmsaaid/thaheen-task) — offline-first LMS, Clean Architecture, 41 tests
- [quick_app](https://github.com/ahmedmsaaid/quick_app) — customer + captain delivery app, built solo (480 Dart files)
- [tanseeq_app](https://github.com/ahmedmsaaid/tanseeq_app) + [tanseeqBackEnd](https://github.com/ahmedmsaaid/tanseeqBackEnd) — Flutter app with my own Node/TypeScript API

## Contact

[LinkedIn](https://www.linkedin.com/in/ahmed-saaid-1656021b0/) · [Portfolio](https://flutter-glow-sphere.vercel.app/)
