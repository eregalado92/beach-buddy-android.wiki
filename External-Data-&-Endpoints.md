# External Data & Endpoints

This page defines the external sources (NOAA/NWS + UV), normalized output shape, and Cloud Functions fetch/cache plan.

---

## Sources (Primary / Fallback)

| Domain | Purpose | Example Endpoint | Notes |
|---|---|---|---|
| **NOAA Tides & Currents** | Tide predictions (heights) | `https://api.tidesandcurrents.noaa.gov/api/prod/datagetter?product=predictions&application=beach-buddy&begin_date=YYYYMMDD&end_date=YYYYMMDD&datum=MLLW&station={STATION_ID}&time_zone=lst_ldt&interval=h&units=english&format=json` | Station per spot; hourly; english/metric switch |
| **NWS / NOAA Marine** | Wind, swell/seas, marine advisories | NWS Marine forecast (via gridpoints) e.g. `https://api.weather.gov/points/{lat},{lon}` → follow `forecast`/`forecastHourly`/`alerts` | Requires User-Agent header; follow redirects |
| **NWS Alerts** | Advisories (rip current, small craft, etc.) | `https://api.weather.gov/alerts/active?point={lat},{lon}` | Filter by marine-related events |
| **NWS UV** (primary) | UV index | Derived from NWS forecast (if available) or grid radiation fields | Use when present |
| **OpenUV** (fallback) | UV index | `https://api.openuv.io/api/v1/uv?lat={lat}&lng={lng}` | Requires API key; use only if NWS lacks UV |

> **Unit policy:** Internally normalize to SI (m/s, m, index) and convert to display units (mph/knots, ft/m) in the app.

---

## Normalized Output (what the app consumes)

```json
{
  "spotId": "palm-beach-pier",
  "timestamp": "2025-10-18T14:00:00Z",
  "tide": { "height_m": 0.62, "trend": "rising" },
  "wind": { "speed_ms": 4.5, "gust_ms": 6.0, "dir_deg": 80 },
  "swell": { "height_m": 0.8, "period_s": 9, "dir_deg": 110 },
  "uv": { "index": 7.2 },
  "advisories": [{ "event": "Rip Current Statement", "severity": "moderate" }],
  "ttlMinutes": 45,
  "source": { "tide": "noaa_tnc", "wind": "nws", "swell": "nws", "uv": "nws_or_openuv" }
}
