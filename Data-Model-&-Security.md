# Data Model & Security

This page documents Firestore collections, indexes, and access control for **Beach Buddy**. It also includes copy-paste Firestore and Firebase Storage security rules.

_Last updated: 2025-10-18_

---

## Collections

- `users/{uid}`  
  Profile, homeSpot, units, notificationPrefs (quiet hours, push enabled).

- `alerts/{uid}/{alertId}`  
  `metric` (`wind` | `swell` | `uv`), `operator` (`<` | `<=` | `>` | `>=`), `threshold`, `quietHours`, `enabled`, `createdAt`, `updatedAt`.

- `sessions/{uid}/{sessionId}`  
  `spot`, `startedAt`, `notes`, `photoUrl?`, `conditionsSnapshot` (tide|wind|swell|uv/advisories at log time).

- `conditionsCache/{spotId}/{timestamp}` (server-managed)  
  Normalized conditions payload: `tide`, `wind`, `swell`, `uv`, `advisories[]`, `expiresAt`, `source`, `ttlMinutes`.  
  **Write access:** Cloud Functions only. **Clients:** read-only.

---

## Indexes (proposed)

- **alerts**: composite on (`uid`, `enabled`) for quick “active rules” lookups  
- **sessions**: composite on (`uid`, `startedAt DESC`) for profile timelines  
- **conditionsCache**: composite on (`spotId`, `timestamp DESC`) for most-recent fetches

> You’ll create these in the Firebase console once the app runs queries that require them.

---

## Security Policy (summary)

- Auth required for all user-owned data (users/alerts/sessions).  
- Users can only read/write **their own** `alerts` and `sessions`.  
- `conditionsCache` is **read-only** to clients; only Cloud Functions may write.  
- Storage: session photos live under `userContent/{uid}/sessions/{sessionId}/...` and are **owner-only**.

---

## Firestore Rules (v1)

```rules
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {

    function isSignedIn() {
      return request.auth != null;
    }

    function isOwner(uid) {
      return isSignedIn() && request.auth.uid == uid;
    }

    // users: each user reads/writes only their own document
    match /users/{uid} {
      allow read, write: if isOwner(uid);
    }

    // alerts: nested by owner uid
    match /alerts/{uid}/{alertId} {
      allow read, write: if isOwner(uid);
    }

    // sessions: nested by owner uid
    match /sessions/{uid}/{sessionId} {
      allow read, write: if isOwner(uid);
    }

    // conditions cache: server-managed, clients can only read
    match /conditionsCache/{spotId}/{ts} {
      allow read: if true;
      allow write: if false;
    }
  }
}

## Firebase Storage Rules (v1)
```rules
rules_version = '2';
service firebase.storage {
  match /b/{bucket}/o {

    function isSignedIn() {
      return request.auth != null;
    }

    // Session photos: userContent/{uid}/sessions/{sessionId}/...
    match /userContent/{uid}/sessions/{sessionId}/{file=**} {
      allow read, write: if isSignedIn() && request.auth.uid == uid;
    }

    // Default deny everything else
    match /{allPaths=**} {
      allow read, write: if false;
    }
  }
}
```

