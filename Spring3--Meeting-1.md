## Sprint 3 - Planning Meeting 1

**Date:** 2026-04-14

**Location:** offline

**Attendance:**

[√] Sinan Wu (Scrum Master)

[√] Zhonghan Ouyang

[√] Ziyu Li

[√] Haoling Ying

[√] Siyuan Bai

#### **Agenda**

------

Kick off Sprint 3, address critical mid-term review feedback regarding UI language consistency and asset realism, and plan the foundational architecture for the core sharing-scooter logic (QR access and telemetry).

#### **Decisions**

------

The team unanimously agreed that resolving mid-term feedback is the highest priority; no new features will be marked as complete until the UI is 100% unified in English and all cartoon/placeholder images are replaced with realistic scooter photos. The team also decided on the technical approach for the sharing business model, confirming that real-time GPS and battery depletion will be handled via simulated backend endpoints.

#### **Goals for Current Week:**

------

Eliminate all Chinese/English mixing in the application, update all visual assets to ensure realism (including clickable enlargement features), and establish the initial QR-to-ride workflow.

#### **Action Items**

------



- **Backend (Ziyu Li):** Develop backend endpoints to simulate real-time GPS coordinates and battery depletion during an active ride. Begin drafting the backend logic to receive QR scan data to trigger the unlock status and start the billing timer.
- **Frontend (Zhonghan Ouyang):** Conduct a comprehensive sweep to unify the UI to 100% English. Replace all placeholder/cartoon images with real scooter photos and implement the feature allowing users to click and enlarge images (and ideally view 3D/performance specs). Build the app's QR scanning interface.
- **Test (Haoling Ying):** Perform rigorous UI language consistency checks across all views. Begin preliminary testing on the QR scanning interface and ensure realistic assets render correctly on different devices.
- **Documentation (Siyuan Bai):** Draft the legal documentation, focusing on the mandatory "Terms of Service & Traffic Insurance Policy" and Waiver documents required for the updated registration flow.
- **Scrum Master (Sinan Wu):** Track the resolution progress of all mid-term feedback items closely and manage the UI flow integration for the new legal and insurance steps.