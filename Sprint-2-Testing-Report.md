Bug Fixes Summary
1. Backend & API

PUT /api/users/update 500 Error: Resolved the 500 internal server error by restarting the backend process.

General Backend Fixes: Addressed multiple backend-specific issues to improve server stability.

2. Frontend & UI

Active-ride Page: Resolved a blank page issue in active-ride.vue by replacing missing component dependencies.

Page Layouts: Fixed functional and display issues on the myRide and book pages.

H5 Robustness: Added inline style fallbacks to critical layouts to ensure UI stability.

3. Core Functionality

Booking System: Addressed and resolved various booking-related problems.

Ride Entry: Polished the ride entry points and fixed navigation/display issues during city name synchronization to prevent blank pages.


Test Case ID | Feature | Status | Defect ID | Note

TC-003 | Fault Reporting | ❌ FAIL | BUG-003 | Critical blocker. User cannot submit fault reports for active rides.

BUG-003: Unable to submit fault report during a ride

Severity: Critical

Description: When a user attempts to report a vehicle fault by filling out the form and clicking the submit button, the system fails to process the request, preventing the report from being recorded.

Steps to Reproduce:
Choose a scooter and book a scooter.

Navigate to the Book&Details or My Ride pages.

Click on the "Report Issue" button.

Select a fault category and enter a description in the required fields.

Click the "Submit" button.

Expected Result: The fault report should be submitted successfully, and the user should see a "Submission Successful" confirmation message.

Actual Result: The page does not redirect or show a success message. The system either shows a request failed after clicking the button.

Evidence:
<img width="3388" height="1804" alt="141827902457dcf70be538d286ad99b0" src="https://github.com/user-attachments/assets/a3347637-d3ef-4efa-a91f-46c22a0306a3" />

TC-003 (Re-test) | Fault Reporting | ✅ PASS | BUG-003 | Bug Fixed. Users can now submit issue reports successfully; confirmation message displays as expected.
