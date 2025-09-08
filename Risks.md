# Risks & Mitigations

- **External APIs limit/change** → Use mocks; abstract `ConditionsService`.
- **Push notification complexity** → Start with local notifications; add FCM later.
- **Time constraints** → MVP first (dashboard + one alert type + logs).
- **Data accuracy/latency** → Cache with timestamps; show “last updated”.
- **Privacy concerns** → Minimal PII, opt-in location, clear privacy policy.
