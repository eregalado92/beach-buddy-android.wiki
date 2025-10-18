# Beach Buddy — Wiki Home

> Android-first app to check tides, wind, swell, UV, and advisories for South Florida beaches and free-divers, with alerts and a simple session log.

## Project Description
Beach Buddy is a location-aware Android app that aggregates beach and ocean conditions into a clean dashboard, lets users set threshold-based alerts (e.g., wind < 10 mph, swell < 2 ft), and log sessions with notes and photos. Target users: casual beach visitors, surfers, and free divers in South Florida (initial).

## Problem Addressing
**Pain points:** info scattered across sites, conditions change hourly, logs are unstructured.  
**Solution:** single dashboard (today + next 24–48h), configurable alerts, one-tap session logging with auto-prefilled conditions.  
**Success (MVP):** plan in <30s; ≥5 logs/user in 2 weeks; at least one meaningful alert/week.
- [External Data & Endpoints](./External-Data-&-Endpoints)

## Platform
- **Primary:** Android (API 24+). Built with **React Native (Expo)** using TypeScript.
- **Device features:** Geolocation, notifications, camera (for log photos).
- **Backend:** Firebase (Auth, Firestore, Storage, Cloud Functions, FCM).
- [Functional Scope](./Functional-Scope)


## Functionality
**MVP**
- Onboarding/Auth, pick a home spot
- Conditions dashboard (now + next 24–48h) with color badges
- Create alert rules & receive push notifications
- Log a session (prefilled from latest conditions, add notes/photos)
- Settings: units, home spot, notification toggles
- [Data Model & Security](./Data-Model-&-Security)


**Stretch**
- Nearby spots map, offline cache, basic analytics (“best windows”), iOS build (if time)

---

## Pages
- [[Architecture]]
- [[Design]]
- [[Milestones]]
- [[Testing]]
- [[Risks]]
