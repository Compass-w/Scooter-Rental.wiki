<head></head>
Test Case ID | Feature | Status | Defect ID | Note
-- | -- | -- | -- | --
TC-001 | User Registration | ❌ FAIL | BUG-001 | Critical blocker. User cannot proceed after checking TOS.




BUG-001: Unable to complete registration after accepting Terms of Service
•	Severity:  Critical 
•	Description: When the user fills in all information and checks the "Terms of Service" box, clicking the "Create Account" button does not proceed. The system continues to prompt the user to check the service policy, even though it is already checked.
•	Steps to Reproduce:
1.	Navigate to the Registration page.
2.	Enter a valid Username (e.g., QA_User_01).
3.	Enter a valid Email and Phone Number.
4.	Enter a valid Password.
5.	Click the checkbox to accept "Terms of Service and Privacy Policy".
6.	Click the "Create Account" button.
•	Expected Result: Registration should be successful, and the user should be redirected to the Login page or Dashboard.
•	Actual Result: The page does not redirect. The system displays an error/tooltip prompting the user to check the Terms of Service again.
•	Evidence:
<img width="400" height="215" alt="image" src="https://github.com/user-attachments/assets/21102bfc-3df7-4571-b57a-d6e5f51c61d7" />


<head></head>
Test Case ID | Feature | Status | Defect ID | Note
-- | -- | -- | -- | --
TC-001 (Re-test) | User Registration | ✅ PASS | - | Regression Passed. User can now register successfully.
TC-002 | Password Validation | ❌ FAIL | BUG-002 | New issue found in UI tooltip.



BUG-002: False error message "Missing required fields" on Password input
•	Severity: Critical 
•	Description: When entering the password, the input field incorrectly triggers a validation error stating "Missing required fields" or similar, even when characters are being typed.
•	Steps to Reproduce:
1.	Navigate to the Registration page.
2.	Click on the "Phone Number" or "Password" field.
3.	Begin typing the password.
4.	Observe the tooltip/error message floating above the input field.
•	Expected Result: The error message should only appear if the field is empty or the format is wrong (e.g., too short). It should not appear while typing valid characters.
•	Actual Result: A "Missing key field" or similar error tooltip obscures the input field or appears incorrectly during input.
•	Evidence:
<img width="481" height="258" alt="image" src="https://github.com/user-attachments/assets/cfc06f2f-9a28-4534-b458-2577efd71dab" />
