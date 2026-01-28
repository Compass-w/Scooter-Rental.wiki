
# Sprint 1 - Planning Meeting2
**Date:** 2026-01-26 
**Location:** Teams 
**Attendance:**
* [√]  Sinan Wu (Scrum Master)
* [√]  Zhonghan Ouyang
* [√]  Ziyu Li
* [√]  Haoling Ying
* [√]  Siyuan Bai


## Agenda
1. Review Project Backlog & Confirm Tech Stack
2. Environment Setup & Tooling (Git/IDE)
3. Sprint 1 Goal Setting
4. Task Allocation

## Decisions
* Tech Stack Confirmed: Backend will use Java Spring Boot 3.x (instead of Flask) with PostgreSQL (via Docker). Frontend will use UniApp (HBuilderX) to generate Android App and H5 Web.
* Architecture: Adopting B/S architecture. User interface will be Mobile App (UniApp), Management interface will be Web (UniApp H5).
* Selected Backlog Items for Sprint 1:

ID 1 (User Login): Backend Auth API & Frontend Login Page.
ID 16 (Scooter Config): Backend CRUD for scooters.
ID 18 (Map Display): Frontend Map component integration using UniApp.

* Environment Strategy: All members must install JDK 17 and Node.js LTS. Database will be deployed using docker-compose to ensure runnability.

## Action Items
* [ ] Initialize Spring Boot project and create docker-compose.yml for PostgreSQL. 
* [ ] Initialize UniApp project in HBuilderX and implement basic Login/Map UI. 
* [ ] Set up GitHub Wiki (upload API Docs) and fix Git connection issues (HTTPS/Proxy). 
* [ ] Create GitHub Issues for selected backlog items (ID 1, 16, 18). 
* [ ] Complete Belbin assessment (All).