# Sprint 1 - Planning Meeting 5
**Date:** 2026-02-13
**Location:** Teams
**Attendance:**
* [√] Sinan Wu (Scrum Master)
* [√] Zhonghan Ouyang
* [√] Ziyu Li
* [√] Haoling Ying
* [√] Siyuan Bai


## Agenda
1. Technical Challenges & Decisions (技术挑战与决策)
1.1 Directory Structure Optimization (目录结构调整)
Issue: The src nested structure caused HBuilderX to fail in locating pages.json and manifest.json, leading to compilation errors.
Decision:

Adopt the HBuilderX Standard Structure by moving all source files from the src directory to the project root.

This ensures the marker/tutor can run the project immediately upon importing it without complex environment configuration, meeting the "Instructions for Deployment" criteria (15 marks).

1.2 Frontend-Backend API Alignment (前后端接口对齐)
Issue: The signup page sent a password field, whereas the backend User.java entity expected passwordHash.
Decision:

Update signup.vue to map the user input to passwordHash before calling the registerApi.

Refactor request.js to import base settings from api.config.js to eliminate hardcoded IP addresses, improving code maintainability.

## Goals
Complete the initial version (V1.0) of the homepage, ensuring all core navigation links are functional.