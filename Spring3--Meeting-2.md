# Sprint 3 - Planning Meeting 2

**Date:** 2026-04-17

**Location:** offline

**Attendance:**

[√] Sinan Wu (Scrum Master)

[√] Zhonghan Ouyang

[√] Ziyu Li

[√] Haoling Ying

[√] Siyuan Bai

## **Agenda**

Review the progress of the core sharing logic, plan the development of the Administrator fleet management portal (Admin Dashboard), and define the logic for geofenced returns, automated billing, and timeout edge cases.

## **Decisions**

The team outlined the architecture for the Admin Live Map Dashboard to track active trips and battery levels in real-time. It was decided that scooters dropping below 20% battery will automatically be flagged into a "Needs Charging" queue. Furthermore, strict geofencing validations will be enforced on the backend before a user can successfully end a ride, and automated credit card holds will be applied for ignored overdue rentals.

## **Goals for Current Week:**

Complete the Admin portal UI and backend APIs, implement the automated billing engine and timeout penalties, and execute boundary testing for geofenced parking zones to ensure the core flow is unbroken.

## **Action Items**

- **Backend (Ziyu Li):** Build the Admin fleet APIs (Live Map data, Charging queue, Faulty ticketing). Create the automated billing engine to calculate final fees based on time plus distance/electricity difference, and add validation to ensure user GPS coordinates match valid parking zones before ending a ride.
- **Frontend (Zhonghan Ouyang):** Build the visual map view for the Admin dashboard showing all deployed scooters with real-time GPS locations, battery percentages, and maintenance/charging queues.
- **Test (Haoling Ying):** Execute strict boundary testing for geofenced returns. Test all Admin logic (fault reporting and charging queues) and verify edge cases including low battery warnings and timeout processing/penalties.
- **Documentation (Siyuan Bai):** Update the database schema documentation to reflect new fields for telemetry (GPS/battery) and maintenance tickets. Finalize all Sprint 3 system documentation.
- **Scrum Master (Sinan Wu):** Coordinate integration between the frontend Admin UI and backend APIs. Ensure the core "QR Scan -> Ride -> Geofenced Return -> Auto-Billing" flow functions seamlessly to meet the Definition of Done (DoD).