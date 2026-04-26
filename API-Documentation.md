# 🛴 Scooter Rental System - API Documentation

API Documentation & Frontend Integration Guide

*Version 2.0 (Updated based on latest Sprint)*

# 1. General Information

**Base URL:** `http://<server-ip>:<port>/api`

**Authentication:** Bearer Token (JWT)

**Data Format:** JSON

**Standard Response Wrapper:**

*All API responses are wrapped in the following structure:*

JSON

JSON

```
{
  "code": 200, // 200: Success, 400: Client Error, 401: Unauthorized, 404: Not Found
  "msg": "Success", 
  "data": { ... } // Specific business data
}
```

------

# 2. Authentication Module

**Base URL:** `/auth` (Full: `/api/auth`)

## 2.1 User Registration

- **URL:** `/register`
- **Method:** `POST`
- **Description:** Register a new user account. Password must meet complexity requirements (8+ chars, letters, numbers, special characters).
- **Request Body:**

JSON

JSON

```
{
  "username": "student1",
  "passwordHash": "password123!", 
  "email": "student1@leeds.ac.uk",
  "phone": "07123456789"
}
```

- **Response (200 OK):**

JSON

JSON

```
{
  "code": 200,
  "msg": "Success",
  "data": { 
    "userId": 101 
  }
}
```

- **Response (400 Bad Request):**

JSON

JSON

```
{
  "code": 400,
  "msg": "Password must be at least 8 characters and include letters, numbers, and special characters",
  "data": null
}
```

## 2.2 User Login

- **URL:** `/login`
- **Method:** `POST`
- **Description:** User or admin login, returns JWT Token.
- **Request Body:**

JSON

JSON

```
{
  "username": "student1",
  "password": "password123!"
}
```

- **Response (200 OK):**

JSON

JSON

```
{
  "code": 200,
  "msg": "Success",
  "data": {
    "token": "fake-jwt-token-demo",
    "userId": 101,
    "username": "student1",
    "email": "student1@leeds.ac.uk",
    "role": "customer" 
  }
}
```

## 2.3 Forgot Password (Request Reset)

- **URL:** `/forgot-password`
- **Method:** `POST`
- **Description:** Request a password reset token by providing either email or userId.
- **Request Body:**

JSON

JSON

```
{
  "email": "student1@leeds.ac.uk"
}
```

- **Response (200 OK):**

JSON

JSON

```
{
  "code": 200,
  "msg": "Success",
  "data": {
    "resetToken": "abc-123-xyz",
    "expiresIn": 3600
  }
}
```

## 2.4 Verify Reset Token

- **URL:** `/verify-reset-token?token=abc-123-xyz`
- **Method:** `GET`
- **Description:** Verify if the reset token is valid before showing the new password form.
- **Response (200 OK):**

JSON

JSON

```
{
  "code": 200,
  "msg": "Success",
  "data": {
    "userId": 101,
    "email": "student1@leeds.ac.uk"
  }
}
```

## 2.5 Reset Password

- **URL:** `/reset-password`
- **Method:** `POST`
- **Description:** Consume the token and update the user's password.
- **Request Body:**

JSON

JSON

```
{
  "token": "abc-123-xyz",
  "newPassword": "NewPassword123!"
}
```

- **Response (200 OK):**

JSON

JSON

```
{
  "code": 200,
  "msg": "Success",
  "data": null
}
```

------

# 3. User Profile & Wallet Module

**Base URLs:** - User Profile: `/users` (Full: `/api/users`)

- Bank Cards: `/cards` (Full: `/api/cards`)

## 3.1 Get User Profile

- **URL:** `/{id}` (e.g., `/api/users/101`)
- **Method:** `GET`
- **Description:** Retrieve user details and automatically trigger/check achievement medals. (Password hash is masked).
- **Response (200 OK):**

JSON

JSON

```
{
  "code": 200,
  "msg": "Success",
  "data": {
    "userId": 101,
    "username": "student1",
    "email": "student1@leeds.ac.uk",
    "phone": "07123456789",
    "city": "Leeds",
    "avatarUrl": "https://example.com/avatar.jpg",
    "role": "customer"
  }
}
```

## 3.2 Update User Profile

- **URL:** `/update` (Full: `/api/users/update`)
- **Method:** `PUT`
- **Description:** Update the authenticated user's editable profile fields. Email conflicts will return a 400 error.
- **Request Body:**

JSON

JSON

```
{
  "userId": 101,
  "username": "student1_new",
  "email": "new@leeds.ac.uk",
  "phone": "07999000111",
  "city": "Leeds",
  "avatarUrl": "https://example.com/avatar.jpg"
}
```

- **Response (200 OK):**

JSON

JSON

```
{
  "code": 200,
  "msg": "Success",
  "data": {
    "userId": 101,
    "username": "student1_new",
    "email": "new@leeds.ac.uk",
    "phone": "07999000111",
    "city": "Leeds",
    "avatarUrl": "https://example.com/avatar.jpg",
    "role": "customer"
  }
}
```

## 3.3 Get Usage Stats

- **URL:** `/{id}/stats` (e.g., `/api/users/101/stats`)
- **Method:** `GET`
- **Description:** Returns an array of riding statistics (e.g., weekly riding minutes) for chart display.
- **Response (200 OK):**

JSON

JSON

```
{
  "code": 200,
  "msg": "Success",
  "data": [
    {
      "week": "2026-W16",
      "totalMinutes": 120,
      "totalRides": 5
    }
  ]
}
```

## 3.4 Get User Cards

- **URL:** `/user/{userId}` (Full: `/api/cards/user/101`)
- **Method:** `GET`
- **Description:** Retrieve all bank cards associated with a user ID. All card numbers returned are securely masked.
- **Response (200 OK):**

JSON

JSON

```
{
  "code": 200,
  "msg": "Success",
  "data": [
    {
      "cardId": 1,
      "userId": 101,
      "cardNumberMasked": "**** 4242",
      "brand": "Visa"
    }
  ]
}
```

## 3.5 Add Bank Card

- **URL:** `/add` (Full: `/api/cards/add`)
- **Method:** `POST`
- **Description:** Bind a new card. Backend automatically masks the card number to preserve only the last 4 digits.
- **Request Body:**

JSON

JSON

```
{
  "userId": 101,
  "cardNumberMasked": "4111 1111 1111 1111",
  "brand": "Visa"
}
```

- **Response (200 OK):**

JSON

JSON

```
{
  "code": 200,
  "msg": "Success",
  "data": "Bank card bound successfully"
}
```

## 3.6 Remove Bank Card

- **URL:** `/{cardId}` (e.g., `/api/cards/1`)
- **Method:** `DELETE`
- **Description:** Remove a saved bank card by its ID.
- **Response (200 OK):**

JSON

JSON

```
{
  "code": 200,
  "msg": "Success",
  "data": "Bank card removed successfully"
}
```

## 3.7 Get User Settings

- **URL:** `/{id}/settings` (e.g., `/api/users/101/settings`)
- **Method:** `GET`
- **Description:** Returns the user's notification and privacy toggle preferences.
- **Response (200 OK):**

JSON

JSON

```
{
  "code": 200,
  "msg": "Success",
  "data": {
    "notifications": true,
    "emailNotif": false,
    "location": true,
    "dataShare": true,
    "autoTopUp": false
  }
}
```

------

# 4. Scooter Management Module

**Base URL:** `/scooters` (Full: `/api/scooters`)

## 4.1 Get All Scooters

- **URL:** `/`
- **Method:** `GET`
- **Description:** Returns a list of all scooters from the database regardless of status.
- **Response (200 OK):**

JSON

JSON

```
{
  "code": 200,
  "msg": "Success",
  "data": [
    {
      "id": 1,
      "model": "Xiaomi Pro 2",
      "latitude": 53.801277,
      "longitude": -1.548567,
      "batteryLevel": 85,
      "status": "AVAILABLE",
      "basePrice": 1.00,
      "pricePerMin": 0.20
    },
    {
      "id": 2,
      "model": "Ninebot Max",
      "latitude": 53.801200,
      "longitude": -1.548500,
      "batteryLevel": 15,
      "status": "LOW_BATTERY",
      "basePrice": 1.50,
      "pricePerMin": 0.25
    }
  ]
}
```

## 4.2 Get Available Scooters

- **URL:** `/available`
- **Method:** `GET`
- **Description:** Get all scooters with `AVAILABLE` status for display on the map.
- **Response (200 OK):**

JSON

JSON

```
{
  "code": 200,
  "msg": "Success",
  "data": [
    {
      "id": 1,
      "model": "Xiaomi Pro 2",
      "latitude": 53.801277,
      "longitude": -1.548567,
      "batteryLevel": 85,
      "status": "AVAILABLE",
      "basePrice": 1.00,
      "pricePerMin": 0.20
    }
  ]
}
```

## 4.3 Add Scooter (Legacy Admin)

- **URL:** `/add`
- **Method:** `POST`
- **Description:** Add a new scooter to the system. Returns a customized simple payload map without data wrapping.
- **Request Body:**

JSON

JSON

```
{
  "model": "Ninebot Max",
  "latitude": 53.801277,
  "longitude": -1.548567,
  "batteryLevel": 100,
  "status": "AVAILABLE",
  "basePrice": 1.00,
  "pricePerMin": 0.20
}
```

- **Response (Special Format 200 OK):**

JSON

JSON

```
{
  "code": 200,
  "msg": "Success"
}
```

------

# 5. Booking & Rental Module

**Base URL:** `/bookings` (Full: `/api/bookings`)

## 5.1 Get Booking History

- **URL:** `/user/{userId}`
- **Method:** `GET`
- **Description:** List all past bookings for a user.
- **Response (200 OK):**

JSON

JSON

```
{
  "code": 200,
  "msg": "Success",
  "data": [
    {
      "bookingId": 4099,
      "userId": 101,
      "scooterId": 1,
      "startTime": "2026-04-20T14:00:00",
      "endTime": "2026-04-20T14:30:00",
      "totalCost": 5.00,
      "status": "COMPLETED"
    }
  ]
}
```

## 5.2 Cancel Booking

- **URL:** `/cancel`
- **Method:** `POST`
- **Description:** Cancel a ride that hasn't started.
- **Request Body:**

JSON

JSON

```
{
  "bookingId": 5001,
  "userId": 101
}
```

- **Response (200 OK):**

JSON

JSON

```
{
  "code": 200,
  "msg": "Success",
  "data": "Booking cancelled successfully"
}
```

## 5.3 Start Ride

- **URL:** `/start`
- **Method:** `POST`
- **Description:** User scans QR code to start rental. Includes new telemetry and policy acceptance fields.
- **Request Body:**

JSON

JSON

```
{
  "userId": 101,
  "scooterId": 1,
  "planType": "PAY_AS_YOU_GO",
  "scanToken": "qr-abc-123",
  "startBatteryLevel": 85,
  "liabilityAccepted": true,
  "electricityFeeEstimate": 2.50
}
```

- **Response (200 OK):**

JSON

JSON

```
{
  "code": 200,
  "msg": "Success",
  "data": {
    "bookingId": 5001,
    "startTime": "2026-04-22T10:00:00"
  }
}
```

## 5.4 End Ride & Payment

- **URL:** `/{bookingId}/end` (Standard) OR `/end` (Legacy compatibility)
- **Method:** `POST`
- **Description:** End the rental and process payment.
- **Request Body (For Legacy `/end` Route Only):**

JSON

```
{
  "bookingId": 5001
}
```

- **Response (200 OK):**

JSON

```
{
  "code": 200,
  "msg": "Success",
  "data": {
    "bookingId": 5001,
    "scooterId": 1,
    "durationMinutes": 45,
    "baseCost": 1.00,
    "overtimeChargeTotal": 0.00,
    "damageChargeTotal": 0.00,
    "electricityChargeTotal": 1.50,
    "totalCost": 11.50,
    "startBatteryLevel": 85,
    "returnBatteryLevel": 72,
    "startTime": "2026-04-22T10:00:00",
    "endTime": "2026-04-22T10:45:00",
    "bookingStatus": "COMPLETED",
    "paymentStatus": "PAID",
    "scooterStatus": "AVAILABLE"
  }
}
```

## 5.5 Extend Ride

- **URL:** `/{bookingId}/extend`
- **Method:** `POST`
- **Description:** Add extra time to an active booking.
- **Request Body:**

JSON

JSON

```
{
  "extraMinutes": 30
}
```

- **Response (200 OK):**

JSON

JSON

```
{
  "code": 200,
  "msg": "Success",
  "data": {
    "bookingId": 5001,
    "newDuration": 90,
    "status": "IN_USE"
  }
}
```

## 5.6 Record Telemetry

- **URL:** `/{bookingId}/telemetry`
- **Method:** `POST`
- **Description:** Receive ride heartbeat, battery, and location updates from the unlocked scooter session.
- **Request Body:**

JSON

JSON

```
{
  "currentBatteryLevel": 78,
  "latitude": 53.802000,
  "longitude": -1.548000
}
```

- **Response (200 OK):**

JSON

JSON

```
{
  "code": 200,
  "msg": "Success",
  "data": {
    "telemetryLogged": true,
    "timestamp": "2026-04-22T10:15:00"
  }
}
```

------

# 6. Issue Reporting Module

## 6.1 Submit Issue Report

- **URL:** `/api/issues`
- **Method:** `POST`
- **Description:** Submit a scooter fault report.
- **Request Body:**

JSON

JSON

```
{
  "userId": 101,
  "scooterId": 1,
  "description": "Brake is loose",
  "category": "MECHANICAL"
}
```

- **Response (200 OK):**

JSON

JSON

```
{
  "code": 200,
  "msg": "Success",
  "data": {
    "issueId": 201,
    "userId": 101,
    "scooterId": 1,
    "description": "Brake is loose",
    "category": "MECHANICAL",
    "status": "PENDING"
  }
}
```

## 6.2 Get Issue Reports

- **URL:** `/api/admin/issues`
- **Method:** `GET`
- **Description:** List all issue reports for the admin dashboard.
- **Response (200 OK):**

JSON

JSON

```
{
  "code": 200,
  "msg": "Success",
  "data": [
    {
      "issueId": 201,
      "userId": 101,
      "scooterId": 1,
      "description": "Brake is loose",
      "category": "MECHANICAL",
      "status": "PENDING",
      "priority": "HIGH"
    }
  ]
}
```

------

# 7. Admin Dashboard Module

**Base URL:** `/admin` (Full: `/api/admin`)

*This module provides comprehensive analytics, fleet management, issue workflows, and walk-in (POS) booking functions for staff.*

## 7.1 Get Dashboard Snapshot

- **URL:** `/dashboard`
- **Method:** `GET`
- **Description:** Returns an aggregated snapshot of fleet status, bookings, and revenue for admin charts.
- **Response (200 OK):**

JSON

JSON

```
{
  "code": 200,
  "msg": "Success",
  "data": {
    "totalRevenue": 1540.50,
    "activeUsers": 120,
    "scootersInUse": 45,
    "scootersMaintenance": 3
  }
}
```

## 7.2 Scooter Fleet Management

### Add Scooter

- **URL:** `/scooters`
- **Method:** `POST`
- **Request Body:**

JSON

JSON

```
{
  "model": "Ninebot Max",
  "batteryLevel": 100,
  "status": "AVAILABLE",
  "latitude": 53.801277,
  "longitude": -1.548567,
  "basePrice": 1.00,
  "pricePerMin": 0.20
}
```

- **Response (200 OK):**

JSON

JSON

```
{
  "code": 200,
  "msg": "Success",
  "data": { 
    "id": 2,
    "model": "Ninebot Max",
    "batteryLevel": 100,
    "status": "AVAILABLE",
    "latitude": 53.801277,
    "longitude": -1.548567,
    "basePrice": 1.00,
    "pricePerMin": 0.20
  }
}
```

### Update Scooter Configuration

- **URL:** `/scooters/{scooterId}`
- **Method:** `PUT`
- **Request Body:** JSON

JSON

```
{
  "model": "Ninebot Max Pro",
  "batteryLevel": 95,
  "status": "AVAILABLE",
  "latitude": 53.801500,
  "longitude": -1.548000,
  "basePrice": 1.50,
  "pricePerMin": 0.25
}
```

- **Response (200 OK):** JSON

JSON

```
{
  "code": 200,
  "msg": "Success",
  "data": {
    "id": 2,
    "model": "Ninebot Max Pro",
    "batteryLevel": 95,
    "status": "AVAILABLE",
    "latitude": 53.801500,
    "longitude": -1.548000,
    "basePrice": 1.50,
    "pricePerMin": 0.25
  }
}
```

### Override Scooter Status

- **URL:** `/scooters/{scooterId}/status`
- **Method:** `PATCH`
- **Request Body:**

JSON

JSON

```
{
  "status": "MAINTENANCE"
}
```

- **Response (200 OK):**

JSON

JSON

```
{
  "code": 200,
  "msg": "Success",
  "data": {
    "id": 2,
    "model": "Ninebot Max Pro",
    "batteryLevel": 95,
    "status": "MAINTENANCE",
    "latitude": 53.801500,
    "longitude": -1.548000
  }
}
```

### Get Maintenance Logs

- **URL:** `/scooters/{scooterId}/maintenance-logs`
- **Method:** `GET`
- **Response (200 OK):** JSON

JSON

```
{
  "code": 200,
  "msg": "Success",
  "data": [
    {
      "logId": 1,
      "scooterId": 2,
      "action": "Replaced rear brake",
      "cost": 25.50,
      "mechanicId": 99,
      "date": "2026-04-20T14:30:00"
    }
  ]
}
```

### Add Maintenance Log

- **URL:** `/scooters/{scooterId}/maintenance-logs`
- **Method:** `POST`
- **Request Body:**

JSON

JSON

```
{
  "action": "Replaced rear brake",
  "cost": 25.50,
  "mechanicId": 99
}
```

- **Response (200 OK):** JSON

JSON

```
{
  "code": 200,
  "msg": "Success",
  "data": {
    "logId": 2,
    "scooterId": 2,
    "action": "Replaced rear brake",
    "cost": 25.50,
    "mechanicId": 99,
    "date": "2026-04-26T10:15:00"
  }
}
```

## 7.3 Workflow & Support

- **URL:** `/issues/{issueId}`
- **Method:** `PATCH`
- **Description:** Update an issue report's priority, workflow status, or assignee.
- **Request Body:**

JSON

JSON

```
{
  "status": "RESOLVED",
  "priority": "HIGH"
}
```

- **Response (200 OK):** JSON

JSON

```
{
  "code": 200,
  "msg": "Success",
  "data": {
    "issueId": 201,
    "scooterId": 1,
    "description": "Brake is loose",
    "category": "MECHANICAL",
    "status": "RESOLVED",
    "priority": "HIGH",
    "reportedAt": "2026-04-21T09:00:00"
  }
}
```

## 7.4 Walk-In POS Bookings

### Get Staff Bookings

- **URL:** `/pos/bookings`
- **Method:** `GET`
- **Response (200 OK):** JSON

JSON

```
{
  "code": 200,
  "msg": "Success",
  "data": [
    {
      "staffBookingId": 10,
      "scooterId": 2,
      "customerName": "John Doe",
      "customerEmail": "john@example.com",
      "planType": "1_DAY",
      "status": "ACTIVE",
      "createdAt": "2026-04-26T11:00:00"
    }
  ]
}
```

### Create Walk-In Booking

- **URL:** `/pos/bookings`
- **Method:** `POST`
- **Request Body:**

JSON

JSON

```
{
  "scooterId": 2,
  "customerName": "John Doe",
  "customerEmail": "john@example.com",
  "planType": "1_DAY"
}
```

- **Response (200 OK):**

JSON

JSON

```
{
  "code": 200,
  "msg": "Success",
  "data": { 
    "staffBookingId": 10,
    "scooterId": 2,
    "customerName": "John Doe",
    "customerEmail": "john@example.com",
    "planType": "1_DAY",
    "status": "ACTIVE",
    "createdAt": "2026-04-26T11:30:00"
  }
}
```

### Send Confirmation Email

- **URL:** `/pos/bookings/{bookingId}/confirmation`
- **Method:** `POST`
- **Request Body:**

JSON

JSON

```
{
  "email": "john@example.com" 
}
```

- **Response (200 OK):**

JSON

JSON

```
{
  "code": 200,
  "msg": "Success",
  "data": {
    "staffBookingId": 10,
    "customerEmail": "john@example.com"
  }
}
```

## 7.5 Operations Assignments (Ops)

### Create Assignment

- **URL:** `/ops/assignments`
- **Method:** `POST`
- **Description:** Create deployment or collection assignment.
- **Request Body:**

JSON

JSON

```
{
  "staffId": 99,
  "scooterId": 2,
  "taskType": "COLLECTION",
  "targetLocation": "Leeds Station"
}
```

- **Response (200 OK):**

JSON

JSON

```
{
  "code": 200,
  "msg": "Success",
  "data": {
    "assignmentId": 50,
    "staffId": 99,
    "scooterId": 2,
    "taskType": "COLLECTION",
    "status": "PENDING"
  }
}
```

### Update Assignment Status

- **URL:** `/ops/assignments/{assignmentId}`
- **Method:** `PATCH`
- **Description:** Update operations assignment shift status.
- **Request Body:**

JSON

JSON

```
{
  "status": "COMPLETED"
}
```

- **Response (200 OK):**

JSON

JSON

```
{
  "code": 200,
  "msg": "Success",
  "data": {
    "assignmentId": 50,
    "staffId": 99,
    "scooterId": 2,
    "taskType": "COLLECTION",
    "status": "COMPLETED"
  }
}
```

------

# Appendix

## Status Codes Reference

| **Code** | **Description**                                              |
| -------- | ------------------------------------------------------------ |
| **200**  | Success                                                      |
| **400**  | Client error (bad parameters, missing fields, validation fail) |
| **401**  | Unauthorized (login failed or invalid token)                 |
| **404**  | Not Found (User, Scooter, or Booking ID invalid)             |
| **500**  | Server error                                                 |

## Common Scooter Status Values

| **Status**      | **Description**                     |
| --------------- | ----------------------------------- |
| **AVAILABLE**   | Ready for rental                    |
| **IN_USE**      | Currently rented by a user          |
| **MAINTENANCE** | Temporarily offline / under repair  |
| **LOW_BATTERY** | Battery below operational threshold |