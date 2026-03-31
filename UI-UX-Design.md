# User App / Mobile Web

**Target Users:** Students, Staff, Tourists  
**Design Principles:** Responsive [ID: 24], Accessibility [ID: 25]

## 1. Landing & Auth Page

**Core Features:**
* **User Login/Register:** Login via email/password [ID: 1].
* **Accessibility Toggle:** Top settings button, one-click switch to "High Contrast Mode" or "Large Text Mode" [ID: 25].

**✨ Distinction Features:**
* **Biometric Login:** Simulated fingerprint or FaceID login (frontend mock only).
* **SSO Integration:** "Login with Campus ID", simulating OAuth flow.

### Wireframes
<img width="682" height="1080" alt="Landing Page Wireframe" src="https://github.com/user-attachments/assets/f7f0dcba-2e1b-46ae-9bc4-83cf7f5e7ed4" />

---

## 2. Home & Map Dashboard

**Core Features:**
* **Visual Map:** Full-screen map displaying 5 scooter parking locations [ID: 18].
* **Scooter List:** Click the bottom drawer to display vehicle status (available/location) in a list mode [ID: 17].
* **Filter:** Filter to show only "Available" scooters.

**✨ Distinction Features:**
* **Real-time Battery Level:** Icons on the map have battery rings (e.g., green ring represents >80% battery).
* **Geo-fencing Display:** Red semi-transparent overlay on the map showing "No-ride zones".
* **Smart Recommendation:** Top prompt "Nearest scooter: 2 mins walk".

### Wireframes
<img width="682" height="4004" alt="Home Dashboard Wireframe" src="https://github.com/user-attachments/assets/682b111d-0c24-4dac-bc93-6d108f072e08" />

---

## 3. Booking & Options

**Core Features:**
* **Scooter Details:** Display ID, model, and current battery level.
* **Select Hire Period:** Provide dropdown menu or cards to select: 1 hour, 4 hours, 1 day, 1 week [ID: 4, 5].
* **Cost Calculator:** Dynamically display price based on the selected duration [ID: 4].
* **Payment Method:**
    * Use saved bank card [ID: 2].
    * Enter new card number for simulated payment [ID: 6].
* **Discount Logic:** Automatically detect user identity (student/senior) or historical frequency, displaying "10% discount applied" [ID: 22].

**✨ Distinction Features:**
* **CO2 Saved Preview:** "This trip is estimated to save 0.5kg of CO2 emissions".
* **Dynamic Pricing:** Display "Peak hour pricing" (prices are slightly higher during peak times, demonstrating system complexity).

---

## 4. Active Ride Dashboard

**Core Features:**
* **Status Update:** The backend will change the vehicle status from "Available" to "Unavailable" at this time [ID: 10].
* **Timer:** Countdown timer displaying remaining rental time.
* **Extend Booking:** "Extend" button to increase rental time and pay the difference [ID: 11].
* **Report Issue:** Click to report an issue when encountering a fault, fill in the description, and submit [ID: 13].

**✨ Distinction Features:**
* **Virtual Key:** A large "Lock/Unlock" button (simulating Bluetooth unlock).
* **Emergency Button:** One-click call to campus security or customer service.

---

## 5. User Profile

**Core Features:**
* **Booking History:** View past orders, supports viewing electronic receipts [ID: 8].
* **Cancel Booking:** Cancel reservations that have not yet started [ID: 12].
* **Wallet/Cards:** Manage bound bank card information [ID: 2], ensuring storage security (e.g., displaying **** 1234) [ID: 3].

**✨ Distinction Features:**
* **Gamification (Achievements):** Badge system, such as "Eco Guardian".
* **Usage Stats:** Charts displaying "My weekly ride duration", cooperating with [ID: 22] to prove frequent user status.

<br>

# Admin Dashboard / Web

**Target Users:** Operations Managers, Maintenance Staff  
**Design Principles:** Data Visualization, High Efficiency

## 1. Analytics Dashboard

**Core Features:**
* **Financial Stats:** Table displaying weekly revenue [ID: 19] and daily revenue [ID: 20].
* **Graphical Plot:** Use ECharts or Chart.js to draw revenue line/bar charts [ID: 21].
* **Popular Choice:** Statistics on which rental period (1 hour vs 1 day) is the most popular [ID: 19, 20].

**✨ Distinction Features:**
* **Heatmap:** Map heatmap, displaying high-frequency areas for renting and returning scooters.
* **Export Data:** "Export to CSV/PDF" button.

---

## 2. Fleet Management

**Core Features:**
* **Scooter Configuration:** Add/edit vehicle information, set base rates [ID: 16].
* **Status Override:** Forcibly change vehicle status (e.g., remote lock) [ID: 10].

**✨ Distinction Features:**
* **Battery Alert:** Automatically filter out scooters with < 20% battery, generating a "Needs charging list".
* **Maintenance Logs:** Record the maintenance history of each vehicle.

---

## 3. Issue Tracker

**Core Features:**
* **Feedback List:** List displaying faults submitted by users [ID: 13].
* **Priority Sorting:** Automatically/manually mark priority [ID: 14].
* **High Priority View:** Quickly filter all "High Priority" urgent faults [ID: 15].

**✨ Distinction Features:**
* **Workflow Status:** Fault status transition: Reported -> In Progress -> Fixed.
* **Auto-Assign:** Automatically assign to maintenance staff based on the type of fault.

---

## 4. Staff POS Mode

**Core Features:**
* **Walk-in Booking:** Administrator places orders on behalf of unregistered users [ID: 9].
* **Send Confirmation:** Enter the user's email to manually send a booking confirmation email [ID: 7].