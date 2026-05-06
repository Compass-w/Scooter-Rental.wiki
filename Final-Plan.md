**Sprint Duration:**`2026-04-29` to `2026-05-11`
**Sprint Goal:** Successfully deploy the Scooter-Rental application to a live cloud environment, finalize all academic and technical documentation, and execute final UI/UX polish and bug fixes for the final delivery.

---

## 👥 1. Team Roles & Responsibilities

| Role | Member | Key Focus for Final Sprint |
| --- | --- | --- |
| Scrum Master | Sinan Wu | Coordinate final submission timeline, oversee Alibaba Cloud deployment, ensure GitHub Wiki is fully populated. |
| Frontend Dev | Zhonghan Ouyang | Final UI polishing, responsive design checks, resolve any visual bugs found during live server testing. |
| Backend Dev | Ziyu Li | Cloud environment configuration (Docker/Nginx), production database setup, final API optimizations. |
| Software Test | Haoling Ying | End-to-End (E2E) testing on the live production server, performance checks, final regression testing. |
| Documentation | Siyuan Bai | Compile the Final Project Report, finalize all UML diagrams, write the comprehensive User Manual. |

---

## 🚨 2. CRITICAL: Final Delivery Action Items
⚠️ ATTENTION TEAM: This is our final push. Focus on stability, accuracy, and presentation. No new features should be added unless explicitly required to fix a critical bug.

- ☁️ **Production Stability:** Ensure the Alibaba Cloud deployment runs smoothly. The Docker Compose containers and Nginx reverse proxy must be configured to prevent downtime during evaluation.
- 📖 **Documentation Alignment:** The Final Report and all UML diagrams (especially Deployment and Component diagrams) must perfectly match the final deployed architecture. Any discrepancies will lose us marks.
- 🧹 **Code Freeze & Repository Cleanup:** Enforce a strict code freeze 48 hours before the deadline. Clean up dead code, resolve lingering GitHub Issues, and ensure the README and Wiki are perfectly formatted.

---

## 📋 3. Sprint Backlog (Tasks)

### 📌 Epic 1: Live Server Deployment & Operations

- [ ] **Server Provisioning:** Finalize Alibaba Cloud instance setup, security groups, and firewall rules.
- [ ] **Container Orchestration:** Deploy the application using Docker Compose (Frontend, Backend, Database).
- [ ] **Nginx Configuration:** Set up the Nginx reverse proxy, ensure routing is correct, and apply SSL certificates (HTTPS) if applicable.
- [ ] **Data Migration:** Seed the production database with realistic, robust test data (scooters, users, admin accounts, simulated ride history) for the final demo.

### 📌 Epic 2: System Polish & Bug Squashing

- [ ] **Production E2E Testing:** Test the entire core flow (QR Scan -> Sim Ride -> Geofenced Return -> Auto-Billing) directly on the live server to catch latency or environment-specific bugs.
- [ ] **UI/UX Refinement:** Conduct a final sweep for responsiveness, ensuring the app looks professional on both desktop and mobile viewports.
- [ ] **Error Handling Polish:** Ensure all unexpected errors on the live server return graceful, English-language error messages to the user rather than raw system crashes.

### 📌 Epic 3: Final Deliverables & Documentation

- [ ] **Diagram Finalization:** Update all PlantUML diagrams (Use Case, Activity, Component, Deployment) to reflect the exact state of the finished project.
- [ ] **User & Admin Manuals:** Draft clear, step-by-step instructions in the GitHub Wiki for both standard riders and fleet administrators.
- [ ] **Final Report Assembly:** Compile the final academic report (using Overleaf/LaTeX), ensuring formatting, tables, and references meet the strict module guidelines.
- [ ] **Submission Preparation:** Create a final release tag on GitHub, lock the `main` branch, and prepare the presentation slide deck for the final defense.

---

## ✅ 4. Definition of Done (DoD)

1. **Deployment:** The application is live, accessible via a public IP/domain, and stable under normal testing loads.
2. **Documentation:** All required academic reports, UML diagrams, and User Manuals are completed and uploaded to the GitHub Wiki.
3. **Quality Assurance:** Zero critical or high-priority bugs exist on the live server; the core rental and administrative flows function flawlessly.
4. **Codebase:** The `main` branch is fully merged and protected, the commit history is clean, and the GitHub repository is ready for examiner review.

---