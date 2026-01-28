Sprint 1 - Planning Meeting
Date: 2026-01-29 Location: Teams / Offline Lab Attendance: [√] Sinan Wu (Scrum Master) [√] Zhonghan Ouyang [√] Ziyu Li [√] Haoling Ying [√] Siyuan Bai

Agenda

Project Backlog Review: Analyze high-priority functional requirements from the client brief.

Tech Stack Confirmation: Finalize development tools and architecture.

Sprint 1 Goal Setting: Define the Minimum Viable Product (MVP) scope for the first sprint.

Task Allocation: Assign frontend (UniApp) and backend (Spring Boot) tasks.

Environment Setup: Resolve Git connectivity and software installation issues.

Decisions
1. Technology & Architecture
Architecture: B/S Architecture.


Frontend: UniApp (compiling to Android App for Users, H5 Web for Admin).

Backend: Java Spring Boot 3.x.


Database: PostgreSQL (deployed via Docker to ensure runnability).

Tools:

IDE: IntelliJ IDEA (Backend), HBuilderX (Frontend).

Collaboration: GitHub (Issues, Wiki, Projects).

2. Sprint 1 Goals (MVP Scope)
We selected the following high-priority items from the Project Backlog:

ID 1 (Priority 1): Support user accounts and user login (Backend Auth & Frontend Login Page).

ID 16 (Priority 1): Configure e-scooter details (Backend CRUD for Scooters).

ID 18 (Priority 2): Display the five scooter locations on a visual map (UniApp Map Component integration).

ID 5 (Priority 1): Book an e-scooter (Basic API implementation).

3. Task Allocation
Sinan Wu (Scrum Master):

Set up GitHub Repository settings (Branch protection rules).

Initialize GitHub Wiki and transfer Backlog items to Issue Tracker.

Zhonghan Ouyang & Ziyu Li (Backend Team):

Initialize Spring Boot project.

Write docker-compose.yml for PostgreSQL deployment.

Design Database Schema (Users, Scooters, Bookings tables).

Implement API ID 1 (Login/Auth) and ID 16 (Scooter Management).

Haoling Ying & Siyuan Bai (Frontend Team):

Initialize UniApp project in HBuilderX.

Implement Login Page UI.

Implement Map Page using <map> component to show dummy scooter markers (ID 18).

Action Items
[ ] All: Install necessary software (JDK 17, HBuilderX App Dev Edition, Node.js LTS, Docker) and ensure git clone works (using HTTPS or Proxy tools).

[ ] All: Complete individual Belbin assessments and upload to Gradescope.

[ ] Backend Team: Upload the initial API Documentation (Swagger/OpenAPI) to GitHub Wiki.

[ ] Frontend Team: Upload UI Wireframes (Login & Map) to GitHub Wiki.

[ ] Scrum Master: Create GitHub Issues for Sprint 1 tasks and assign members.