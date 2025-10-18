- [Data Model & Security](./Data-Model-&-Security)
# Data Model & Security

This page documents Firestore collections, indexes, and access control for Beach Buddy.

## Collections
- `users/{uid}`: profile, homeSpot, units, notificationPrefs
- `alerts/{uid}/{alertId}`: metric (wind\|swell\|uv), operator, threshold, quietHours, enabled
- `sessions/{uid}/{sessionId}`: spot, startedAt, notes, photoUrl, conditionsSnapshot
- `conditionsCache/{spotId}/{timestamp}`: tide\|wind\|swell\|uv, advisory, expiresAt (server-only writes)

## Indexes (proposed)
- `alerts`: composite on (`uid`, `enabled`)
- `sessions`: composite on (`uid`, `startedAt DESC`)
- `conditionsCache`: composite on (`spotId`, `timestamp DESC`)

## Security Policy (summary)
- Auth required for all user data.
- Users can only read/write their own `alerts` and `sessions`.
- `conditionsCache` is **read-only** to clients; only Cloud Functions may write.
- Storage: session photos live under `userContent/{uid}/sessions/{sessionId}/...` and are owner-only.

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

    // users: each user reads/writes only their doc
    match /users/{uid} {
      allow read, write: if isOwner(uid);
    }

    // alerts nested by owner uid
    match /alerts/{uid}/{alertId} {
      allow read, write: if isOwner(uid);
    }

    // sessions nested by owner uid
    match /sessions/{uid}/{sessionId} {
      allow read, write: if isOwner(uid);
    }

    // conditionsCache is server-managed (read-only to clients)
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

