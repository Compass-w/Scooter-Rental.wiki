Test Case ID | Feature | Status | Defect ID | Note
TC-005 | User Registration | ❌ FAIL | BUG-005 | Validation failure. Invalid phone numbers are accepted by the UI.

BUG-005: Invalid phone number formats are accepted as valid during registration

Severity: High (Functional/Data Validation)

Description: On the signup page, the frontend form validation for the phone number field is incorrect or missing. When a user inputs an irregularly formatted or clearly invalid phone number string, the UI does not throw an error. Instead, it displays a green checkmark and a success hint, misleadingly indicating that the input is valid.

Steps to Reproduce:

Launch the ScooterGo web application (localhost:3000).

Navigate to the signup page .

Fill in the "Username" and "Email Address" fields with valid data.

In the "Phone Number" section, select a country code (e.g., +86 China or +44 UK).

Enter a non-standard, invalid phone number (e.g., 1098977276723).

Observe the validation feedback on the UI.

Expected Result: The system should validate the input against standard phone number formats for the selected country code. If the number is invalid, the UI should show a red error state with a prompt like "Invalid phone number format."

Actual Result: The UI displays a green checkmark and a success message indicating "Will be saved as [Country Code] [Invalid Number]" (e.g., "Will be saved as +86 1098977276723"), falsely accepting the invalid format.

Evidence:
<img width="1000"  alt="9249e10d7ef00c959180f25ebac2fd37" src="https://github.com/user-attachments/assets/3761e359-1e87-44c5-a6e6-0618c21204db" />

Test Case ID | Feature | Status | Defect ID | Note
TC-006 | Active Ride Dashboard | ❌ FAIL | BUG-006 | State mismatch. Newly unlocked ride shows zero remaining time.

BUG-006: Active ride dashboard immediately displays "00:00:00" and "Time's up" warning for a newly started ride

Severity: High (Functional/Core Flow)

Description: When a user successfully unlocks a scooter and starts a new ride, the active ride dashboard state is incorrectly initialized. Although the tags indicate "Ride in Progress," the main timer shows zero time remaining, and a critical warning banner appears prompting the user to extend or end the ride.

Steps to Reproduce:

Launch the ScooterGo web application (localhost:3000).

Log in with a valid user account.

Complete the process to unlock a scooter and start a new ride.

Navigate to the active ride dashboard (/#/pages/active-ride?source=trip).

Observe the "Time Remaining" counter and system banners.

Expected Result: Since the ride has just started, the dashboard should display the correct initial allocated time for the rental. The timer should count down from the starting duration, and no "Time's up" warning banners should be visible.

Actual Result: The timer incorrectly displays "00:00:00" in a red text state. Furthermore, a red warning banner appears stating "Time's up — extend or end your ride now," which severely conflicts with the "Ride in Progress" status and the fact that the ride was just initiated.

Evidence:
<img width="1000" height="1862" alt="303f29d2985b2842a864780424d85789" src="https://github.com/user-attachments/assets/54041495-c194-4092-9701-3aecff985a33" />

