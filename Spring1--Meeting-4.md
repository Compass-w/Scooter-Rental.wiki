# Sprint 1 - Development Sync & Integration Meeting

**Date:** 2026-02-08
**Location:** Teams

## Attendance
| Attendee | Role | Present |
| :--- | :--- | :--- |
| Sinan Wu | Scrum Master | [√] |
| Zhonghan Ouyang | Developer | [√] |
| Ziyu Li | Developer | [√] |
| Haoling Ying | Developer | [√] |
| Siyuan Bai | Developer | [√] |

## Agenda
1.  Review Frontend-Backend Interface Alignment
2.  Identify API Definition & Documentation Issues
3.  Validate Interface Compatibility Based on First Round of Testing
4.  Refine Implementation Plan for the Coming Week

## Decisions

### 1. Interface Documentation Approved & Synced
The "Sprint 1 API Interface Document v1.0" has been reviewed and approved. Key interface definitions include:
*   `POST /api/v1/auth/login`: Request body (`username`, `password`), response body includes `token`, `userInfo` (DTO).
*   `GET /api/v1/scooters`: Response body is `List<ScooterDTO>`, containing all status fields for map display.
*   `GET /api/v1/scooters/{id}`: Response body is `ScooterDTO`, for the configuration management detail page.
*   `PUT /api/v1/scooters/{id}`: Request body is `ScooterDTO`, used for updates.

### 2. Interface Issues Identified & Resolved
*   **Issue 1: Data Type Mismatch**
    *   **Problem:** Frontend expects `location` as `{lng, lat}` object; backend uses separate `longitude`/`latitude` fields.
    *   **Resolution:** Standardize conversion in the `ScooterDTO`.
*   **Issue 2: Missing Pagination Parameters**
    *   **Problem:** `GET /api/v1/scooters` for admin list lacked pagination.
    *   **Resolution:** Add `page`, `size` parameters to the interface document.
*   **Issue 3: Inconsistent Error Response Format**
    *   **Problem:** Varying structures for errors (auth failure, bad parameters).
    *   **Resolution:** Backend to use uniform `{code, message, data}` format for all API responses.
*   **Issue 4: Inconsistent Interface URLs**
    *   **Problem:** Some frontend calls used undocumented paths.
    *   **Resolution:** Use the GitHub Wiki document as the single source of truth.

### 3. First Integration Test Results Validation
*   **Test Outcome:** Basic login and scooter list retrieval are initially operational.
*   **Key Blocking Issues:**
    1.  **CORS Issue:** Requests from UniApp were blocked in local dev.
        *   **Decision:** Configure CORS in backend `WebConfig` for frontend dev server (`localhost:8081`).
    2.  **Mock Data vs. Real API Switching:** Map component uses mock data.
        *   **Decision:** Create a configurable API base URL for future switching.

### 4. Implementation Plan Refinement (Through Feb 15)
*   **Frontend Focus:** Complete login/state management with real APIs; switch map data to `GET /api/v1/scooters`.
*   **Backend Focus:** Finalize all `ScooterController` CRUD interfaces with unified DTO/response standards.
*   **Integration Goal:** Achieve full connectivity between frontend pages and backend APIs by **February 12**.

## Action Items
| Owner | Task |
| :--- | :--- |
| **Sinan Wu** | Update final "Sprint 1 API Interface Document v1.1" on GitHub Wiki; oversee CORS resolution. |
| **Zhonghan Ouyang** | Configure CORS policy in Spring Boot; implement global API response encapsulation (`Result<T>`). |
| **Ziyu Li** | Correct/complete `ScooterController` endpoints per approved doc; ensure proper `ScooterDTO` conversion. |
| **Haoling Ying** | Adjust frontend login logic for unified response format; implement token auto-injection for subsequent requests. |
| **Siyuan Bai** | Switch map data source to real `GET /api/v1/scooters` API; integrate management list with pagination. |
| **All Members** | Verify local environment with updated `docker-compose.yml`; complete basic interface integration by **2026-02-12**. |