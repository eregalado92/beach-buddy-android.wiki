# Term App Wireframes (Paper → Justinmind)

This page documents my wireframing process for the **Beach Buddy** Term App. Per the assignment, I first created **hand-drawn wireframes**, then recreated them as a **lo-fi clickable prototype** in Justinmind, and finally proposed an **alternative** layout with a short rationale.

---

## Paper Wireframes

### Home (paper)
<img src="https://github.com/user-attachments/assets/4039fddf-d302-4631-9bad-e9279440dec4" alt="Beach Buddy — Home wireframe (paper)" width="420">
*List-first layout with a top app bar, four list rows, an empty-state message for first run, and a FAB (“+”) for the primary Add action.*

### Add/Edit (paper)
<img src="https://github.com/user-attachments/assets/5e7a4923-1185-4881-bf54-4dfc46e1d304" alt="Beach Buddy — Add/Edit wireframe (paper)" width="420">
*Form with Title (required), Category, Date, and Notes. Save/Cancel at the bottom and inline validation hints.*

### Detail (paper)
<img src="https://github.com/user-attachments/assets/12db4815-e4d8-4c59-99c2-34f78ceee757" alt="Beach Buddy — Detail wireframe (paper)" width="420">
*Read-only sections for metadata and notes, overflow for Edit/Delete, and a primary CTA (“Mark complete”).*

---

## Justinmind Prototype (Lo-Fi)

**Prototype link:** [Click to view](PASTE-YOUR-JUSTINMIND-LINK)

### Home (lo-fi)
<img width="360" height="640" alt="01-home-lofi" src="https://github.com/user-attachments/assets/d4152fdf-f135-470e-a33e-870841c4795b" />

### Add/Edit (lo-fi)
<img width="360" height="640" alt="02-add-edit-lofi" src="https://github.com/user-attachments/assets/9031bc8c-4865-4922-a548-b78a0dc9f36c" />

### Detail (lo-fi)
<img width="360" height="640" alt="03-detail-lofi" src="https://github.com/user-attachments/assets/896e00b5-7229-4b0b-9461-74e629f48829" />

#### Interaction map
- **Home**
  - **FAB (+)** → *On Tap → Link To → Add_Edit*
  - **First list row (hotspot)** → *On Tap → Link To → Detail*
- **Add_Edit**
  - **Save / Cancel / Back** → *On Tap → Link To → Home*
- **Detail**
  - **Back** → *On Tap → Link To → Home*
  - **Mark complete (optional)** → *On Tap → Link To → Home*

---

## Alternative Wireframe (suggestion)

### Hand-drawn variation
<img src="PASTE-ALT-IMAGE-URL" alt="Alternative wireframe (paper)" width="420" />

**Rationale (example text you can keep):**  
This alternative keeps the content hierarchy but swaps the drawer/overflow access for a **bottom navigation** with 2–3 tabs (e.g., Home, Search/Filter, Profile). The **FAB** remains for the single primary action. The **Add** flow opens as a **full-height modal bottom sheet**, which keeps users in context and reduces back-stack depth. These changes improve discoverability for frequent destinations, reduce taps for the most common task, and create a faster, lighter flow on mobile.

---

## Notes & Edge Cases
- **Empty state:** First run shows an instructional message and a prominent **+** action.
- **Validation:** Title is required on Add/Edit; errors are shown inline under the field.
- **Orientation:** Primary screens are optimized for portrait; content scrolls naturally on small devices.
- **Offline/Error:** Home should support a retry if loading fails; Add/Edit should preserve unsaved input if connectivity is lost.

---

## Submission link for discussion
Paste this page’s URL at the end of your discussion post:
`https://github.com/<your-username>/beach-buddy-android/wiki/Wireframes-(Paper-+-Justinmind)`
