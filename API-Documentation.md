# 🛴 Scooter Rental System - API Documentation


API Documentation & Frontend Integration Guide

*Version 1.0*

*February 2026*

# 1. General Information

**Base URL:** http://localhost:8080/api

**Authentication:** Bearer Token (JWT)

**Data Format:** JSON

**Standard Response Wrapper:**

*All API responses are wrapped in the following structure:*

|  |
| --- |
| { "code": 200, // 200: Success, 400: Client Error, 401: Unauthorized, 500: Server Error "message": "success", "data": { ... } // Specific business data } |

# 2. Authentication Module

**Backlog IDs:** 1, 2, 3

**Base URL:** `/auth` (Full: `/api/auth`)

## 2.1 User Registration

- **URL:** `/register`
- **Method:** `POST`
- **Description:** Register a new user account with encrypted password.
- **Request Body:**

JSON

```
{
  "username": "student1",
  "passwordHash": "password123",  // Note: Frontend sends plain password here
  "email": "student1@leeds.ac.uk",
  "phone": "07123456789"
}
```

- **Response (200 OK):**

JSON

```
{
  "code": 200,
  "message": "User registered successfully",
  "data": { "userId": 101 }
}
```

- **Response (400 Bad Request):**
  - *Occurs if username already exists.*

JSON

```
{
  "code": 400,
  "message": "Username already exists",
  "data": null
}
```

## 2.2 User Login

- **URL:** `/login`
- **Method:** `POST`
- **Description:** User or admin login, returns JWT Token.
- **Request Body:**

JSON

```
{
  "username": "student1",
  "password": "password123"
}
```

- **Response (200 OK):**

JSON

```
{
  "code": 200,
  "message": "Success",
  "data": {
    "token": "eyJhbGciOiJIUzI1NiJ9...",
    "userId": 101,
    "role": "customer" // or "manager"
  }
}
```

- **Response (401 Unauthorized):**
  - *Note: Frontend must catch HTTP 401 status.*

JSON

```
{
  "code": 401,
  "message": "Invalid username or password",
  "data": null
}
```

# 3. User Profile Module (New)

**Base URL:** `/users` (Full: `/api/users`)

## 3.1 Get User Profile

- **URL:** `/{id}` (e.g., `/api/users/101`)
- **Method:** `GET`
- **Permission:** User (Self), Admin
- **Description:** Retrieve user details (excluding password).
- **Response (200 OK):**

JSON

```
{
  "code": 200,
  "message": "Success",
  "data": {
    "userId": 101,
    "username": "student1",
    "email": "student1@leeds.ac.uk",
    "phone": "07123456789",
    "role": "customer",
    "createdAt": "2026-02-06T10:00:00"
  }
}
```
3.2 Update User Profile

- URL: /{id} (e.g., /api/users/101)
- Method: PUT
- Permission: User (Self), Admin
- Description: Update the authenticated user's editable profile fields.

Request Body:

    {
      "username": "student1_new",
      "email": "new@leeds.ac.uk",
      "phone": "07999000111",
      "city": "Leeds"
    }

Response (200 OK):

    {
      "code": 200,
      "message": "Profile updated",
      "data": {
        "userId": 101,
        "username": "student1_new",
        "email": "new@leeds.ac.uk",
        "phone": "07999000111",
        "city": "Leeds",
        "role": "customer",
        "createdAt": "2026-02-06T10:00:00"
      }
    }

---

3.3 Get Ride Statistics

- URL: /{id}/stats (e.g., /api/users/101/stats?period=Month)
- Method: GET
- Permission: User (Self), Admin
- Description: Returns aggregate ride statistics and a breakdown for the selected time period. Used to populate the profile header stats strip and period toggle.

Response (200 OK):

    {
      "code": 200,
      "message": "Success",
      "data": {
        "totalRides": 47,
        "totalKm": 213,
        "co2Saved": 38.4,
        "totalSpent": "94.20",
        "periodRides": 12,
        "periodKm": 67,
        "periodSpent": "26.80",
        "periodAvgDuration": 22
      }
    }

---

3.4 Get Wallet

- URL: /{id}/wallet (e.g., /api/users/101/wallet)
- Method: GET
- Permission: User (Self), Admin
- Description: Returns the user's wallet balance, auto top-up preference, and list of saved payment cards.

Response (200 OK):

    {
      "code": 200,
      "message": "Success",
      "data": {
        "balance": "12.50",
        "autoTopUp": true,
        "paymentMethods": [
          {
            "cardId": "c1",
            "brand": "Visa",
            "last4": "4242",
            "expires": "08/27",
            "isDefault": true
          },
          {
            "cardId": "c2",
            "brand": "Mastercard",
            "last4": "1234",
            "expires": "03/26",
            "isDefault": false
          }
        ]
      }
    }

---

3.5 Add Payment Card

- URL: /{id}/wallet/cards (e.g., /api/users/101/wallet/cards)
- Method: POST
- Permission: User (Self)
- Description: Add a new payment card to the user's wallet.

    {
      "number": "4111111111111111",
      "expires": "12/28",
      "cvv": "123"
    }

Response (201 Created):

    {
      "code": 201,
      "message": "Card added",
      "data": {
        "cardId": "c3",
        "brand": "Visa",
        "last4": "1111",
        "expires": "12/28",
        "isDefault": false
      }
    }

3.6 Set Default Payment Card

- URL: /{id}/wallet/cards/{cardId}/default (e.g., /api/users/101/wallet/cards/c2/default)
- Method: PATCH
- Permission: User (Self)
- Description: Set a saved card as the default payment method. Automatically unsets the previous default.

Response (200 OK):

    {
      "code": 200,
      "message": "Default card updated",
      "data": null
    }

---

3.7 Remove Payment Card

- URL: /{id}/wallet/cards/{cardId} (e.g., /api/users/101/wallet/cards/c2)
- Method: DELETE
- Permission: User (Self)
- Description: Remove a saved payment card. The default card cannot be deleted unless another card is set as default first.

Response (200 OK):

    {
      "code": 200,
      "message": "Card removed",
      "data": null
    }

---

3.8 Get Recent Trips

- URL: /{id}/trips (e.g., /api/users/101/trips?limit=3)
- Method: GET
- Permission: User (Self), Admin
- Description: Returns the user's most recent completed scooter trips.

Response (200 OK):

    {
      "code": 200,
      "message": "Success",
      "data": {
        "items": [
          {
            "tripId": 1,
            "from": "King's Cross",
            "to": "Shoreditch",
            "date": "2026-03-10T09:30:00",
            "duration": 24,
            "km": 3.2,
            "cost": "4.80",
            "status": "completed",
            "cardLast4": "4242"
          }
        ]
      }
    }

---

3.9 Get Bookings

- URL: /{id}/bookings (e.g., /api/users/101/bookings?status=upcoming)
- Method: GET
- Permission: User (Self), Admin
- Description: Returns the user's bookings filtered by status.

Response (200 OK) — upcoming:

    {
      "code": 200,
      "message": "Success",
      "data": {
        "items": [
          {
            "bookingId": 101,
            "from": "Victoria",
            "to": "Hyde Park Corner",
            "date": "2026-03-12T09:30:00",
            "cost": "3.20",
            "status": "upcoming"
          }
        ]
      }
    }

---

3.10 Cancel Booking

- URL: /{id}/bookings/{bookingId}/cancel (e.g., /api/users/101/bookings/101/cancel)
- Method: POST
- Permission: User (Self)
- Description: Cancel an upcoming booking. A £1.00 cancellation fee applies if cancelled less than 1 hour before the scheduled time.

Response (200 OK):

    {
      "code": 200,
      "message": "Booking cancelled",
      "data": null
    }

---

3.11 Get User Settings

- URL: /{id}/settings (e.g., /api/users/101/settings)
- Method: GET
- Permission: User (Self)
- Description: Returns the user's notification and privacy toggle preferences.

Response (200 OK):

    {
      "code": 200,
      "message": "Success",
      "data": {
        "notifications": true,
        "emailNotif": false,
        "location": true,
        "dataShare": true,
        "autoTopUp": false
      }
    }

---

3.12 Update User Settings

- URL: /{id}/settings (e.g., /api/users/101/settings)
- Method: PATCH
- Permission: User (Self)
- Description: Update one or more setting toggles. Only the fields provided will be changed.

    {
      "notifications": false,
      "autoTopUp": true
    }

Response (200 OK):

    {
      "code": 200,
      "message": "Settings updated",
      "data": null
    }




------

# 4. Scooter Management Module

**Backlog IDs:** 16, 17, 18, 10

**Base URL:** `/scooters` (Full: `/api/scooters`)

## 4.1 Get Available Scooters

- **URL:** `/available`
- **Method:** `GET`
- **Permission:** User, Admin
- **Description:** Get all scooters with `AVAILABLE` status for display on the UniApp map.
- **Response:**

JSON

```
{
  "code": 200,
  "data": [
    {
      "id": 1,
      "model": "Xiaomi Pro 2",
      "latitude": 53.801277,
      "longitude": -1.548567,
      "batteryLevel": 85,
      "status": "AVAILABLE",
      "basePrice": 2.0,
      "pricePerMin": 0.15
    },
    ...
  ]
}
```

## 4.2 Get Scooter Details

- **URL:** `/{id}`
- **Method:** `GET`
- **Permission:** User, Admin
- **Description:** Get detailed information and pricing for a specific scooter after scanning.
- **Response:**

JSON

```
{
  "code": 200,
  "data": {
    "id": 1,
    "model": "Xiaomi Pro 2",
    "location": "Leeds Station",
    "batteryLevel": 85,
    "status": "AVAILABLE"
  }
}
```

## 4.3 [Admin] Manage Scooter (Add/Update)

- **URL:** `/admin` (Full: `/api/admin/scooters`)
- **Method:** `POST` (Create) / `PUT` (Update)
- **Permission:** **Admin Only**
- **Description:** Add a new scooter or update scooter status.
- **Request Body:**

JSON

```
{
  "id": 1, // Omit this field for creating new scooter
  "model": "Ninebot Max",
  "latitude": 53.801277,
  "longitude": -1.548567,
  "status": "MAINTENANCE" // AVAILABLE, IN_USE, MAINTENANCE
}
```

------

# 5. Booking & Rental Module

**Backlog IDs:** 4, 5, 6, 7, 8, 12, 22

**Base URL:** `/bookings` (Full: `/api/bookings`)

## 5.1 Create Booking / Start Ride

- **URL:** `/start`
- **Method:** `POST`
- **Permission:** User
- **Description:** User selects a scooter and starts billing.
- **Request Body:**

JSON

```
{
  "userId": 101,
  "scooterId": 1,
  "planType": "PAY_AS_YOU_GO" // Options: PAY_AS_YOU_GO, 1_HOUR, 1_DAY
}
```

- **Response:**

JSON

```
{
  "code": 200,
  "data": {
    "bookingId": 5001,
    "startTime": "2023-10-27T10:00:00"
  }
}
```

## 5.2 End Ride & Payment

- **URL:** `/{bookingId}/end`
- **Method:** `POST`
- **Permission:** User
- **Description:** End the ride, system automatically calculates cost and completes payment (simulated).
- **Request Body:**

JSON

```
{
  "endLatitude": 53.805000,
  "endLongitude": -1.550000
}
```

- **Response:**

JSON

```
{
  "code": 200,
  "data": {
    "bookingId": 5001,
    "endTime": "2023-10-27T10:45:00",
    "durationMinutes": 45,
    "totalCost": 8.75, // Includes discount logic
    "status": "COMPLETED"
  }
}
```

## 5.3 Get My Booking History

- **URL:** `/my`
- **Method:** `GET`
- **Permission:** User
- **Description:** View personal booking history in user profile.
- **Response:**

JSON

```
{
  "code": 200,
  "data": [
    {
      "bookingId": 4099,
      "scooterModel": "Xiaomi Pro 2",
      "startTime": "2023-10-20T14:00:00",
      "totalCost": 5.00,
      "status": "COMPLETED"
    }
  ]
}
```

------

# 6. Issue Reporting Module

**Backlog IDs:** 13, 14, 15

## 6.1 Report Issue

- **URL:** `/issues`
- **Method:** `POST`
- **Permission:** User
- **Description:** Submit feedback when user discovers a scooter malfunction.
- **Request Body:**

JSON

```
{
  "userId": 101,
  "scooterId": 1,
  "description": "Brake is loose",
  "category": "MECHANICAL"
}
```

## 6.2 [Admin] Get Issue List

- **URL:** `/admin/issues`
- **Method:** `GET`
- **Permission:** **Admin Only**
- **Description:** Admin views all pending issues, supports sorting by priority.

------

# 7. Data Statistics Module (Admin)

**Backlog IDs:** 19, 20, 21

## 7.1 Get Income Report

- **URL:** `/admin/reports/income`
- **Method:** `GET`
- **Permission:** **Admin Only**
- **Parameters:** `?type=daily` or `?type=weekly`
- **Description:** Get revenue data for a specific time period for frontend charts.
- **Response:**

JSON

```
{
  "code": 200,
  "data": {
    "labels": ["Mon", "Tue", "Wed", "Thu", "Fri", "Sat", "Sun"],
    "values": [120.5, 150.0, 90.0, 200.0, 250.0, 300.0, 280.0],
    "totalIncome": 1390.5
  }
}
```

------

# Appendix

## Status Codes Reference

| **Code** | **Description**                                             |
| -------- | ----------------------------------------------------------- |
| **200**  | Success                                                     |
| **400**  | Client error (bad request parameters or duplicate username) |
| **401**  | Unauthorized (login failed or invalid token)                |
| **404**  | Not Found (User or Scooter ID invalid)                      |
| **500**  | Server error                                                |

## Scooter Status Values

| **Status**      | **Description**                           |
| --------------- | ----------------------------------------- |
| **AVAILABLE**   | Available for rental                      |
| **IN_USE**      | Currently being used by another user      |
| **MAINTENANCE** | Under maintenance, unavailable for rental |

*--- End of Documentation ---*