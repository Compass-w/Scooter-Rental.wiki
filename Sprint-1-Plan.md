# Sprint 1 Plan: Foundation, Architecture & Authentication

**Duration:** Week 1 - Week 5
**Sprint Goal:** Establish the project's technical foundation, complete comprehensive system design, and implement a fully functional User Authentication module (Frontend & Backend).

---

## 1. Team Roles & Responsibilities

| Role | Member | Primary Focus for Sprint 1 |
| :--- | :--- | :--- |
| **Scrum Master** | Sinan Wu | Sprint planning, meeting coordination, and process management. |
| **Frontend Dev** | Zhonghan Ouyang | uni-app framework setup, Auth pages (Login/Signup), and Home UI skeleton. |
| **Backend Dev** | Ziyu Li | Spring Boot 3-tier architecture, Database schema, and Auth API implementation. |
| **Software Test** | Haoling Ying | API testing (Postman/Swagger), Unit testing, and Test Report generation. |
| **Documentation** | Siyuan Bai | UML diagrams, Wiki management, and Design Descriptions. |

---

## 2. Technical Stack & Infrastructure

* **Frontend:** uni-app (Vue 3), HBuilderX, SCSS.
* **Backend:** Java 17, Spring Boot 3.x, Maven, Spring Security.
* **Database:** PostgreSQL / MySQL (Schema defined in `init.sql`).
* **DevOps:** GitHub Actions for CI (Automated Maven builds).
* **Design Tools:** Figma (UI/UX), Overleaf (Reports).

---

## 3. Sprint Backlog (Tasks)

### 3.1 Architecture & Design (Completed)
* [x] **System Architecture:** High-level overview of the Client-Server architecture.
* [x] **Database Schema:** Detailed ER diagrams and initial SQL structure (`database/init.sql`).
* [x] **API Documentation:** RESTful endpoint definitions via Swagger/OpenAPI.
* [x] **UI/UX Design:** High-fidelity wireframes for all user-facing screens.
* [x] **UML Modeling:** Activity diagrams and process logic for the rental workflow.

### 3.2 Backend Implementation
* [x] **Project Scaffolding:** Set up Spring Boot with 3-tier architecture (Controller, Service, Mapper).
* [x] **Authentication Logic:** Implemented `AuthController` for Login, Signup, and Password Reset.
* [x] **Security Configuration:** Configured `SecurityConfig.java` for JWT/Session-based authentication.
* [x] **Data Mapping:** Created Entity classes (`User`, `Scooter`, `Booking`) and corresponding Mappers.

### 3.3 Frontend Implementation
* [x] **Project Setup:** Initialized uni-app project with standardized directory structure.
* [x] **Auth Pages:** Developed `login.vue`, `signup.vue`, and `forget-password.vue`.
* [x] **Home Framework:** Built the structural skeleton of `index.vue` and global navigation.
* [x] **Network Layer:** Encapsulated unified request utility in `utils/request.js`.

---

## 4. Definition of Done (DoD)

A task is considered "Done" when:
1.  **Code Quality:** Code is pushed to the main/dev branch and passes the GitHub Actions build.
2.  **Functionality:** User can successfully Register, Login, and reach the Home framework.
3.  **Documentation:** Corresponding UML diagrams and API specs are updated in the Wiki.
4.  **Testing:** Auth APIs are verified with a "Success" status in the Sprint 1 Test Report.

---

## 5. Key Deliverables for Review

1.  **Wireframes:** Detailed UI design for Mobile and Admin interfaces.
2.  **API Contract:** Standardized request/response formats for all services.
3.  **Database Script:** `init.sql` containing the relational structure.
4.  **UML Package:** Activity and Sequence diagrams for the core rental logic.