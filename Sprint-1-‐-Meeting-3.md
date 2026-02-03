# Sprint 1 - Planning Meeting 3
**Date:** 2026-02-03  
**Location:** Teams  
**Attendance:**
* [√] Sinan Wu (Scrum Master)
* [√] Zhonghan Ouyang
* [√] Ziyu Li
* [√] Haoling Ying
* [√] Siyuan Bai

## Agenda
1. Review UML Diagrams & Design Documents
2. Identify Design Issues & Architecture Gaps
3. Validate Tech Stack Compatibility
4. Refine Sprint 1 Implementation Plan

## Decisions
* **Diagram Approval**: All required UML diagrams completed and reviewed:
  - Use Case Diagram (ID 1, 16, 18) validated against Product Backlog
  - UI Wireframes for both App (UniApp) and Web (Admin) approved
  - Class Diagram showing Controller-Service-Entity layers finalized
  - Deployment Diagram illustrating Docker + UniApp multi-client architecture confirmed

* **Design Issues Identified & Resolved**:
  - **Issue 1**: Map component in Wireframe lacked scooter status indicators → Added color-coded markers (Green=Available, Red=In Use, Yellow=Low Battery)
  - **Issue 2**: Class Diagram missing DTO layer between Controller and Service → Added UserDTO, ScooterDTO to prevent entity exposure
  - **Issue 3**: Authentication flow in Use Case Diagram unclear → Added JWT token management to Login use case
  - **Issue 4**: Deployment Diagram didn't show API Gateway → Added Nginx reverse proxy container for routing

* **Architecture Validation**:
  - Confirmed Spring Boot 3.x supports JWT authentication library
  - Verified UniApp map component compatible with Gaode/Baidu Map API
  - Docker-compose networking strategy: Spring Boot and PostgreSQL on same bridge network
  - RESTful API naming convention standardized: `/api/v1/{resource}`

* **Sprint 1 Scope Refinement**:
  - ID 1 (User Login): Backend implements JWT; Frontend stores token in UniApp storage
  - ID 16 (Scooter Config): CRUD endpoints follow Class Diagram structure
  - ID 18 (Map Display): Frontend uses mock data first; backend API ready for Sprint 2 integration

## Action Items
* **Sinan Wu**: Update GitHub Wiki with all approved diagrams (Use Case, Wireframes, Class, Deployment)
* **Zhonghan Ouyang**: Implement AuthController and UserService based on Class Diagram; add JWT dependency to pom.xml
* **Ziyu Li**: Develop ScooterController CRUD following RESTful standards; create ScooterDTO
* **Haoling Ying**: Build UniApp Login page per Wireframe; integrate JWT storage logic
* **Siyuan Bai**: Implement Map component with mock scooter data; prepare for API integration
* **All Members**: Update docker-compose.yml to include Nginx (port 80 → Spring Boot 8080); test local environment by Feb 5
* **All Members**: Create GitHub Issues with "Sprint1" label for tasks; link to corresponding diagrams in Wiki
