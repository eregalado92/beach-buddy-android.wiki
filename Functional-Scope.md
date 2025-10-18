- [Functional Scope](./Functional-Scope)
# Functional Scope

Author: Emilio Regalado  
Project: **Beach Buddy — Android-first (Expo React Native)**  
Last updated: {{10/18/2025}}

---

## 1) Project Description
Beach Buddy is a location-aware Android app that aggregates beach and ocean conditions (tide, wind, swell, UV, advisories) into a clean dashboard, lets users set threshold-based alerts, and log sessions (notes + photos). Initial region: **South Florida** (Palm Beach, Broward, Miami-Dade).

**Success (MVP):** user can plan in < 30s; ≥ 5 logs/user within 2 weeks; ≥ 1 useful alert/week.

---

## 2) Problem Addressing
**Pain points:** info scattered across sites; conditions change hourly; personal thresholds vary; logs are unstructured.  
**Solution:** unified dashboard (now + next 24–48h), configurable alerts, one-tap session logging with auto-prefilled conditions.

---

## 3) Platform
- **Primary:** Android, API 24+ (Android 7.0+)  
- **Framework:** Expo React Native (TypeScript)  
- **Device features:** Geolocation, notifications (FCM), camera (for photos)

---

## 4) Front / Back End Support
**Frontend:** RN + React Navigation; UI uses cards/badges; forms for alerts and logging.  
**State/Data:** React Query for server/cache; **Zustand** (chosen) for local UI state.  
**Backend:** Firebase Auth, Firestore, Storage, Cloud Functions, **FCM** for pushes.  
**External data:** NOAA/NWS (tide/wind/swell/advisories), UV index provider (OpenUV or NWS UV).  
**Cloud Functions:** fetch + cache external data per spot; normalize units; enforce rate limits.

---

## 5) Functionality (MVP)
**5.1 Onboarding & Auth**
- Email/password via Firebase Auth
- Pick **home spot** (e.g., “Palm Beach”); choose units (mph|knots, ft|m)

**5.2 Conditions Dashboard**
- **Now**: tide, wind, swell, UV, advisory badge  
- **Next 24–48h**: compact timeline/summary  
- Quick actions: **Create Alert** • **Log Session**

**5.3 Alerts**
- Create/edit thresholds:  
  - Wind **< 10 mph** (example)  
  - Swell **< 2 ft** (example)  
  - UV **< 7** (example)  
- Quiet hours window; enable/disable per rule  
- Push notification via FCM when rule satisfied

**5.4 Session Logs**
- Prefilled snapshot from latest conditions  
- Fields: date/time, spot, notes, visibility/conditions, optional **photo**  
- Saves to Firestore; list visible under Profile

**5.5 Profile / Settings**
- Home spot selector  
- Units (mph↔knots, ft↔m)  
- Notification toggles; sign out

**Stretch (post-MVP)**
- Nearby spots map  
- Offline cache (read-only)  
- “Best windows” basic analytics  
- iOS build if time permits

---

## 6) Design (Wireframes)
See: **[Design / Wireframes](./Design-/-Wireframes)**  
Screens delivered: Overview, Dashboard, Alert Edit, Log (placeholder).  
TBD: Alerts List, Settings.

---

## 7) Data Model (Firestore)
**Collections (proposed):**
- `users/{uid}`: profile, homeSpot, units, notification prefs
- `alerts/{uid}/{alertId}`: metric (`wind|swell|uv`), operator, threshold, quietHours, enabled
- `sessions/{uid}/{sessionId}`: spot, startedAt, notes, photoUrl, conditionsSnapshot
- `conditionsCache/{spotId}/{timestamp}`: normalized tide|wind|swell|uv, advisory, expiresAt

**Indexes:**  
- `alerts` by `uid + enabled`  
- `sessions` by `uid + startedAt desc`  
- `conditionsCache` by `spotId + timestamp desc`

---

## 8) Security (Highlights)
- **Auth required** for all user data reads/writes.  
- Users can only read/write their own `alerts` and `sessions`.  
- `conditionsCache` is **read-only** to clients; writes allowed only via Cloud Functions service account.  
- Storage rules: photos under `userContent/{uid}/sessions/{sessionId}/…`, owner-only access.

---

## 9) External Data & APIs
- **NOAA/NWS** endpoints for marine conditions; Cloud Functions handle API keys, retries, and unit normalization.  
- **UV index** via NWS or OpenUV (fallback).  
- Cache TTL: **30–60 min**; per-spot rate limiting in Functions.

---

## 10) Offline Behavior
- App remains usable for viewing **last cached conditions** and **local session draft**; alerts require connectivity.  
- React Query persists last successful fetch; invalidates on reconnect.

---

## 11) Notifications
- Push via **FCM**; per-alert **quiet hours** (e.g., 11 PM–6 AM).  
- Daily check window: every 15–30 min (server-side) while thresholds unmet; immediate push when met.

---

## 12) Testing
- **Unit/UI:** Jest + React Native Testing Library  
- **Integration:** Functions emulators; Firestore emulator for rules  
- **Manual:** Device tests for geolocation permissions, background notifications, camera upload

---

## 13) Risks & Mitigations
- **API limits / downtime** → server cache + exponential backoff  
- **Geolocation accuracy** → allow manual spot selection override  
- **Push delivery variance** → user-visible test notification + alert status  
- **Timeline** → scope lock on MVP; stretch items deferred

---

## 14) Milestones (from now to final)
- **W1:** Dashboard UI pass; mock data; Firestore schema  
- **W2:** Auth + Profile; Settings units/home spot  
- **W3:** Alerts create/edit + FCM wiring  
- **W4:** Replace mocks with live fetch via Functions; caching  
- **W5:** Session logs + photo upload; emulator tests  
- **W6:** Polish, bugfix, presentation, README/Wiki finalize

---

## 15) Changelog
Full week-by-week: **[CHANGELOG](https://github.com/eregalado92/beach-buddy-android/blob/main/CHANGELOG.md)**

---

## 16) Tech specifics — Confirmation Checklist ✅
_(Marked with **[x]** where confirmed; you can revise later.)_

**Frontend**
- [x] Framework: Expo React Native (TypeScript)
- [x] Navigation: React Navigation
- [x] UI: **custom React Native components** (StyleSheet-based; keep deps minimal)

**State & Data**
- [x] Client state: **Zustand**  ☐  Redux Toolkit
- [x] Server cache/fetching: React Query
- [x] Forms/validation: basic RN + minimal helpers (add a library only if needed)

**Backend (Firebase)**
- [x] Auth: Firebase Auth (email/password)
- [x] Database: Firestore
- [x] Storage: Firebase Storage (session photos)
- [x] Cloud Functions: Node (fetch/cache NOAA/NWS + UV)
- [x] Push: FCM

**Platforms & Device**
- [x] Primary target: Android API 24+
- [x] Device features: Geolocation, Notifications, Camera

**External Data**
- [x] Marine conditions: NOAA/NWS (tide, wind, swell, advisories) via Functions
- [x] UV: **NWS UV (primary)**; **OpenUV (fallback)** if needed
- [x] Cache TTL: 30–60 minutes per spot

**Environment & Builds**
- [x] EAS builds
- [x] `.env` keys documented in README
- [x] `.env.example` file committed with placeholders → **Action:** add file

**Testing**
- [x] Unit/UI: Jest + React Native Testing Library
- [ ] Emulator suite: Firestore/Functions emulators scripted → **Action:** add npm scripts
- [ ] Manual test checklist: geolocation perms, push test, camera upload

**Security Rules (high level)**
- [x] Auth required for user data
- [x] Users read/write only their docs (`alerts`, `sessions`)
- [x] `conditionsCache` read-only to clients (Functions write)
- [x] Storage path: `userContent/{uid}/sessions/{sessionId}/...`

**Decision log (TL;DR)**
- State manager chosen: **Zustand**
- UV source chosen: **NWS UV (primary), OpenUV fallback**
- UI component approach: **Custom RN components (StyleSheet)**
