
### **Design**
```markdown
# Design & Wireframes

## Wireframes (ASCII)

[DASHBOARD]
┌───────────────────────────────────────┐
│ Beach Buddy          ☀  Mon 10:24 AM │
│ Spot: Palm Beach ▼                   │
│--------------------------------------│
│ NOW                 NEXT 24H         │
│ Tide: 0.8ft  ↑Good   ▸▸▸ timeline    │
│ Wind: 7 mph  ↓Good                   │
│ Swell: 1.6 ft  OK                    │
│ UV: 9  High  ⚠️                      │
│ Advisories: Rip Risk: Low            │
│--------------------------------------│
│  Create Alert     Log Session        │
└───────────────────────────────────────┘

[LOG SESSION]
┌───────────────────────────────────────┐
│ Log Session              Save         │
│ Spot: Palm Beach ▼                    │
│ Start: [Now]  Duration: [60] mins     │
│ Visibility: [20] ft                   │
│ Notes: [ add notes... ]               │
│ Photos: [+ Add]                       │
└───────────────────────────────────────┘

[ALERTS]
┌───────────────────────────────────────┐
│ Alerts                     + New      │
│ • Wind < 10 mph (Anytime)        On   │
│ • Swell < 2 ft (Weekends)        Off  │
│ • UV < 7 (11–3 PM)               On   │
└───────────────────────────────────────┘

## Visual System
- **Color:** teal/blue (good), amber (caution), red (avoid)
- **Type:** Roboto (Android system)
- **Icons:** simple line icons (Lucide/Feather style)
- **Accessibility:** AA contrast, 44dp targets, labels for controls
