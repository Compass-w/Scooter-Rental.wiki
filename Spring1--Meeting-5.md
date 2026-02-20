# Sprint 1 - Planning Meeting 5

**Date:** 2026-02-13
**Location:** Teams

**Attendance:**
- [√] Sinan Wu (Scrum Master)
- [√] Zhonghan Ouyang
- [√] Ziyu Li
- [√] Haoling Ying
- [√] Siyuan Bai

## Agenda
*   Review Technical Challenges & Decisions
*   Confirm Sprint 1 Goals for this week

## Decisions
### Technical Challenges & Decisions:
*   **1.1 Directory Structure Optimization:**
    *   **Issue:** The nested `src` directory structure caused HBuilderX compilation errors, as it could not locate essential configuration files (`pages.json`, `manifest.json`). This hindered immediate project execution.
    *   **Decision:** Adopt the **HBuilderX Standard Structure**. All source files will be moved from the `src` directory to the project root. This ensures the project can be imported and run by the marker/tutor without any complex environment setup, directly addressing the "Instructions for Deployment" assessment criteria.
*   **1.2 Frontend-Backend API Alignment:**
    *   **Issue 1:** The `signup.vue` page was sending a field named `password`, but the backend `User.java` entity expected `passwordHash`, causing registration failures.
    *   **Decision:** Update `signup.vue` to map the user input to the `passwordHash` key before calling the registration API.
    *   **Issue 2:** The `request.js` utility contained hardcoded backend server IP addresses.
    *   **Decision:** Refactor `request.js` to import base URL configuration from a dedicated `api.config.js` file, centralizing settings and improving maintainability.

### Goals for Current Week:
*   Complete the **initial version (V1.0) of the homepage**, ensuring all core navigation elements and links are fully functional and correctly routed.

## Action Items
*   **Ziyu Li:** Execute the directory restructuring. Move all necessary files from `src` to the project root and verify that HBuilderX can compile and run the UniApp project successfully.
*   **Haoling Ying:** Update the `signup.vue` page logic to send `passwordHash` to the backend. Create/update the `api.config.js` file and refactor `request.js` to use it.
*   **Siyuan Bai:** Lead the development of the homepage V1.0 according to the approved wireframes, ensuring all navigation components are implemented.
*   **Zhonghan Ouyang:** Verify the backend registration API correctly handles the `passwordHash` field from the updated frontend request.
*   **All Members:** Test the integrated signup flow and the new project structure in your local environments by **Feb 15**.