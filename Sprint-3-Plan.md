# 🏃 Sprint 3 Plan: Fleet Management & Mid-Term Fixes
**Sprint Duration:**`2026-04-14` to `2026-04-28`**Sprint Goal:** Implement core sharing-scooter telemetry (GPS, battery, QR logic), build out the Administrator fleet management portal, and **resolve all mid-term review feedback (UI consistency and asset realism)**.

---

## 👥 1. Team Roles & Responsibilities

| Role | Member | Key Focus for Sprint 3 |
| --- | --- | --- |
| Scrum Master | Sinan Wu | Track mid-term feedback resolution, manage legal/insurance UI flow. |
| Frontend Dev | Zhonghan Ouyang | Unify UI to English, replace placeholders, build Admin dashboard UI. |
| Backend Dev | Ziyu Li | Simulated GPS/battery APIs, automated billing engine, Admin fleet APIs. |
| Software Test | Haoling Ying | Boundary testing (geofencing), UI language checks, Admin logic testing. |
| Documentation | Siyuan Bai | DB schema updates (telemetry/tickets), Terms of Service, Waiver docs. |

---

## 🚨 2. CRITICAL: Mid-Term Review Action Items
⚠️ ATTENTION TEAM: These items are our highest priority for this sprint. They must be resolved before any new feature development is marked as complete.
- 📷 **Asset Realism:** Replace ALL cartoon/placeholder images with **real scooter photos**. Ensure the rental interface allows clicking the image to enlarge (and ideally view 3D/performance specs).
- 🌐 **Language Consistency:** Eliminate all Chinese/English mixing in the software. Enforce **100% English only** for all buttons, labels, alerts, and placeholders to maintain professional consistency.
- 🛴 **Business Model Alignment (Sharing Scooters):**
  - **Telemetry:** Implement real-time GPS tracking (including mileage) and battery monitoring.
  - **Access:** Implement QR Code scanning to unlock (simulating data sent to the backend communication module).
  - **Geofencing:** Users MUST pass a location check (within a designated parking zone) to successfully return the scooter via the App.

---

## 📋 3. Sprint Backlog (Tasks)

### 📌 Epic 1: Core Sharing Logic (App & Backend)

- [ ] **Telemetry Simulation:** Develop backend endpoints to simulate real-time GPS coordinates and battery depletion during an active ride.
- [ ] **QR Unlock Flow:** Build the app's scanning interface; connect it to the backend to trigger the unlock status and start the billing timer.
- [ ] **Geofenced Returns:** Add backend validation to ensure user GPS coordinates match valid parking zones before ending the ride.
- [ ] **Automated Billing:** Create an engine to calculate final fees based on time + distance (electricity difference), simulating an auto-deduction from the registered credit card.

### 📌 Epic 2: Admin Portal (Fleet Management)

- [ ] **Live Map Dashboard:** Build a visual map view for Admins showing all deployed scooters with real-time GPS locations and battery percentages.
- [ ] **Charging Management:** Auto-flag scooters with < 20% battery, moving them to a "Needs Charging" queue for staff deployment.
- [ ] **Maintenance System:** Create a ticketing workflow to mark scooters as "Faulty" (removing them from the user map) and dispatch repair personnel.

### 📌 Epic 3: Safety, Legal & Edge Cases

- [ ] **Liability & Insurance:** Add a mandatory "Accept Terms of Service & Traffic Insurance Policy" step during user registration.
- [ ] **Timeout Processing:** Implement auto-reminders for overdue rentals and logic for automatic credit card holds/penalties if ignored.

---

## ✅ 4. Definition of Done (DoD)

1. **UI/UX Quality:** The app is completely unified in one language (English) and uses realistic scooter imagery exclusively.
2. **Feature Completeness:** The core flow is unbroken: `QR Scan -> Ride (simulating GPS/Battery) -> Geofenced Return -> Auto-Billing`.
3. **Admin Visibility:** The Administrator portal successfully tracks active trips, battery levels, and allows for fault reporting.
4. **Testing:** Edge cases (e.g., trying to return outside a zone, timeout penalties, low battery warnings) pass integration testing.

---

*Exported from [Voyager](https://github.com/Nagi-ovo/gemini-voyager)*  
*Generated on April 21, 2026 at 10:16 AM*