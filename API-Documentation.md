# 🛴 Scooter Rental System - API Documentation

1. General Information

​Base URL: http://localhost:8080/api
​Authentication: Bearer Token (JWT)
​Data Format: JSON
​Standard Response Wrapper:
All API responses follow this structure:
jsonjson复制{
  "code": 200,
  "message": "success",
  "data": {}
}

2. User Management Module
​Backlog IDs: 1, 2, 3

2.1 User Registration
​Endpoint: POST /users/register
​Purpose: Register a new user account
​Request Body:
jsonjson复制{
  "username": "student1",
  "password": "password123",
  "email": "studentl@leeds.ac.uk",
  "phone": "07123456789"
}​Response:
jsonjson复制{
  "code": 200,
  "message": "User registered successfully",
  "data": {"userId": 101}
}

2.2 User Login
​Endpoint: POST /users/login
​Purpose: User or admin login, returns JWT Token
​Request Body:
jsonjson复制{
  "username": "student1",
  "password": "password123"
}​Response:
jsonjson复制{
  "code": 200,
  "data": {
    "token": "eyJhbGciOiJIUzI1NiJ9...",
    "userId": 101,
    "role": "USER"
  }
}

3. Scooter Management Module
​Backlog IDs: 16, 17, 18, 10

3.1 Get Available Scooters
​Endpoint: GET /scooters/available
​Permissions: User, Admin
​Purpose: Get all scooters with AVAILABLE status for map display
​Response:
jsonjson复制{
  "code": 200,
  "data": [{
    "id": 1,
    "model": "Xiaomi Pro 2",
    "latitude": 53.801277,
    "longitude": -1.548567,
    "batteryLevel": 85,
    "status": "AVAILABLE",
    "basePrice": 2.0,
    "pricePerMin": 0.15
  }]
}

3.2 Get Scooter Details
​Endpoint: GET /scooters/{id}
​Permissions: User, Admin
​Purpose: Get detailed scooter information after scanning
​Response:
jsonjson复制{
  "code": 200,
  "data": {
    "id": 1,
    "model": "Xiaomi Pro",
    "location": "Leeds Station",
    "batteryLevel": 85,
    "status": "AVAILABLE"
  }
}

3.3 Admin Scooter Management
​Endpoint: POST/PUT /admin/scooters
​Permissions: Admin Only
​Purpose: Add new scooters or update scooter status
​Request Body:
jsonjson复制{
  "id": 1,
  "model": "Ninebot Max",
  "latitude": 53.801277,
  "longitude": -1.548567,
  "status": "MAINTENANCE"
}

4. Booking & Rental Module
​Backlog IDs: 4, 5, 6, 7, 8, 12, 22

4.1 Create Booking / Start Ride
​Endpoint: POST /bookings/start
​Permissions: User
​Purpose: Start scooter rental and begin billing
​Request Body:
jsonjson复制{
  "userId": 101,
  "scooterId": 1,
  "planType": "PAY_AS_YOU_GO"
}​Response:
jsonjson复制{
  "code": 200,
  "data": {
    "bookingId": 5001,
    "startTime": "2023-10-27T10:00:00"
  }
}

4.2 End Ride & Payment
​Endpoint: POST /bookings/{bookingId}/end
​Permissions: User
​Purpose: End ride and calculate payment
​Request Body:
jsonjson复制{
  "endLatitude": 53.805000,
  "endLongitude": -1.550000
}​Response:
jsonjson复制{
  "code": 200,
  "data": {
    "bookingId": 5001,
    "endTime": "2023-10-27T10:45:00",
    "durationMinutes": 45,
    "totalCost": 8.75,
    "status": "COMPLETED"
  }
}

4.3 Get Booking History
​Endpoint: GET /bookings/my
​Permissions: User
​Purpose: View personal booking history
​Response:
jsonjson复制{
  "code": 200,
  "data": [{
    "bookingId": 4099,
    "scooterModel": "Xiaomi Pro 2",
    "startTime": "2023-10-20T14:00:00",
    "totalCost": 5.00,
    "status": "COMPLETED"
  }]
}

5. Issue Reporting Module
​Backlog IDs: 13, 14, 15

5.1 Report Issue
​Endpoint: POST /issues
​Permissions: User
​Purpose: Submit scooter malfunction reports
​Request Body:
jsonjson复制{
  "userId": 101,
  "scooterId": 1,
  "description": "Brake is loose",
  "category": "MECHANICAL"
}

5.2 Admin Get Issue List
​Endpoint: GET /admin/issues
​Permissions: Admin Only
​Purpose: View all pending issues with priority sorting

6. Data Statistics Module (Admin)
​Backlog IDs: 19, 20, 21

6.1 Get Income Report
​Endpoint: GET /admin/reports/income?type=daily
​Permissions: Admin Only
​Purpose: Get revenue data for charts
​Response:
jsonjson复制{
  "code": 200,
  "data": {
    "labels": ["Mon", "Tue", "Wed", "Thu", "Fri", "Sat", "Sun"],
    "values": [120.5, 150.0, 90.0, 200.0, 250.0, 300.0, 280.0],
    "totalIncome": 1390.5
  }
}

7. Frontend Page Templates

7.1 Home/Map Page Template
​Page Name: Home/Map Page
​User Goal: View nearby available scooter locations
​UI Elements:
Map Component
Scan QR Code Button
Profile Center Icon
Refresh Button
​Interaction Logic:
Auto-load available scooters on page load
Click scooter markers for details
QR code scanning opens camera
​Backend APIs:
GET /scooters/available
GET /users/info
​Edge Cases:
Default location when permission denied
"No scooters nearby" message when empty

8. Implementation Guidelines
Frontend Development
Input validation with Regex patterns
Loading animations and error prompts
Password visibility toggle
Backend Development
BCrypt password hashing
Standardized error responses (401, 400, 500)
Architecture
Request wrapper for token management
Automatic login persistence
Testing
Credential validation tests
Network failure scenarios
Password hashing verification
Documentation
Password rules: uppercase, lowercase, numbers required
Appendix
Status Codes
​200: Success
​400: Client error (bad parameters)
​401: Unauthorized
​500: Server error
Scooter Status Values
​AVAILABLE: Ready for rental
​IN_USE: Currently rented
​MAINTENANCE: Unavailable for service