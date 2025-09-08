# Testing Plan

## Strategy
- **Unit:** services (threshold evaluator, condition normalizer)
- **Integration:** log flow (prefill + photo upload + Firestore write)
- **Device:** emulator + one budget Android phone (≤4GB RAM)
- **Acceptance:** scenario scripts

## Scenarios
1) Plan a session from fresh install in <30s.
2) Create alert (wind < 10 mph) and receive a push notification.
3) Log a session with one photo; verify Firestore write.
