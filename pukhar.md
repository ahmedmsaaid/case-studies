# Pukhar (بخار) — On-Demand Laundry

**Client:** InoQio Tech Solutions (freelance) · **Period:** Aug 2026 · **Platforms:** Android, iOS

A laundry ordering service with a customer app and a driver app. I took over an existing codebase, rebranded it for the client, and added location-based ordering.

## What I built

**Customer app**
- Rebranded the app to Pukhar.
- Location-based services: map picker, latitude/longitude address handling, and an out-of-zone state when no store covers the customer's location.
- Address selection UI and payment methods fetched dynamically from the backend.
- Shipping schedule: optional time preferences and 24-hour schedules.
- A global "No Internet" screen with connectivity handling.
- FAQ bottom sheet and dashboard section updates.
- Fixed Bearer-token handling in the request interceptor.
- Arabic translation updates.

**Driver app**
- Customer and store location models, navigation destination, and driver order APIs.

## Stack

Riverpod · Dio · Hive · Google Maps · Firebase Auth and Messaging · Google and Facebook sign-in · `intl` localization

## What I'd point to in an interview

Working in someone else's codebase on a short timeline: 12 commits in under three weeks, each one a scoped, described change (`feat(location): …`, `fix(auth): …`) rather than a rewrite.
