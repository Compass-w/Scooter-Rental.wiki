# Sprint 2 Plan: Core Booking Flow & Personal Profile

**Duration:** 2026-03-31 to 2026-04-13
**Sprint Goal:** The focus of this sprint is to implement the core scooter booking functionality, develop the scooter rental details page, and refine the personal profile page.

---

## 1. Team Roles & Responsibilities

| Role | Member | Primary Focus for Sprint 1 |
| :--- | :--- | :--- |
| **Scrum Master** | Sinan Wu | Sprint 2 planning, API integration coordination, and tracking booking flow progress. |
| **Frontend Dev** | Zhonghan Ouyang | uRental details page UI, frontend booking logic integration, and profile page styling. |
| **Backend Dev** | Ziyu Li | Booking system REST APIs, user profile data endpoints, and database transactions. |
| **Software Test** | Haoling Ying | Booking flow API testing (Postman), UI rendering verification, and Test Report generation. |
| **Documentation** | Siyuan Bai | API documentation for booking/profile, DB schema updates, and test case documentation. |

---

## 2. Technical Stack & Infrastructure

* **Frontend:** uni-app (Vue 3), HBuilderX, SCSS.
* **Backend:** Java 17, Spring Boot 3.x, Maven, Spring Security.
* **Database:** PostgreSQL / MySQL (Schema defined in `init.sql`).
* **DevOps:** GitHub Actions for CI (Automated Maven builds).
* **Design Tools:** Figma (UI/UX), Overleaf (Reports).

---

## 3. Sprint Backlog (Tasks)

### 3.1 Design & Documentation
* [x] **API Contract:** Document the newly created REST APIs for the booking flow and user profile management in the Wiki.
* [x] **Database Schema:** Update the ER diagram to reflect new tables or fields added for the booking/order system.
* [x] **Test Cases:** Draft manual and automated test scripts specifically for the "Search-Book" workflow.

### 3.2 Backend Implementation
* [x] **Scooter Details APIs:** Create endpoints to fetch individual scooter details, current location, and status.
* [x] **Booking System APIs:** Design and implement Spring Boot REST APIs for the booking system (e.g., 'POST /api/bookings/create').
* [x] **Profile APIs:** Handle transactions in PostgreSQL to securely change scooter status from "available" to "booked".

### 3.3 Frontend Implementation
* [x] **Rental Details Page:** Develop the UI to display scooter status, battery level, pricing, and unlock instructions.
* [x] **Booking Logic Integration:** Connect the "Book" button to the corresponding backend API and handle success/error states.
* [x] **Personal Profile UI** Refine the layout, styling, and data-binding of the personal homepage, populating it with real user data.

### 3.4 Testing & QA
* [x] **API Testing** Execute Postman integration tests for the new profile and booking endpoints.
* [x] **UI/E2E Testing:** Verify the end-to-end booking flow and check UI rendering on the rental details page across different screen sizes.
---

## 4. Definition of Done (DoD)

A task is considered "Done" when:
1.  **Code Quality:** Code is pushed to the main/dev branch and passes the GitHub Actions build.
2.  **Functionality:** User can successfully view scooter details, complete a booking, and see their updated data on the personal profile.
3.  **Documentation:** API specifications for bookings and updated ER diagrams are published in the Wiki.
4.  **Testing:** Booking and profile APIs pass Postman integration tests and are verified with a "Success" status in the Sprint 2 Test Report.

---

## 5. Key Deliverables for Review

1.  **Functional Features:** A working end-to-end booking flow and a data-populated personal profile page.
2.  **API Contract:** Standardized request/response formats for all booking and profile services.
3.  **Database Updates:** Updated SQL schema scripts accommodating booking/order records.
4.  **Test Report:** Documentation of manual and API test cases specific to Sprint 2 functionalities.