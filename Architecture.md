# Architecture


## Front End
- **Navigation:** React Navigation (tabs + stack)
- **State/Data:** Zustand or Redux Toolkit; React Query for server/cache
- **Services:** `ConditionsService`, `AlertsService`, `LogsService`
- **Platform APIs:** Geolocation, Camera, Notifications

## Back End (Firebase)
- **Auth:** Email/password (later Google/Apple)
- **Firestore:** `users`, `spots`, `conditions`, `alertRules`, `logs`
- **Storage:** session photos
- **Cloud Functions:** scheduled fetches, compute indices, send pushes
- **FCM:** push notifications

## Data Models (sketch)
```json
users: { displayName, email, homeSpotRef, createdAt }
spots: { name, lat, lon, county, type: "beach" | "reef", createdBy? }
conditions: { spotRef, timestamp, tideFt, swellFt, windMph, uvIndex, flags: ["rip","jellyfish"] }
alertRules: { userRef, spotRef?, rule: { windLt, swellLt, uvLt, timeWindow }, active }
logs: { userRef, spotRef, startAt, durationMin, visibilityFt, notes, photos: [url] }

