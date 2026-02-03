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

# 2. User Management Module

**Backlog IDs:** 1, 2, 3

## 2.1 User Registration

|  |  |
| --- | --- |
| **URL** | /users/register |
| **Method** | POST |
| **Description** | Register a new user account. |

**Request Body:**

|  |
| --- |
| { "username": "student1", "password": "password123", "email": "student1@leeds.ac.uk", "phone": "07123456789" } |

**Response:**

|  |
| --- |
| { "code": 200, "message": "User registered successfully", "data": { "userId": 101 } } |

## 2.2 User Login

|  |  |
| --- | --- |
| **URL** | /users/login |
| **Method** | POST |
| **Description** | User or admin login, returns JWT Token. |

**Request Body:**

|  |
| --- |
| { "username": "student1", "password": "password123" } |

**Response:**

|  |
| --- |
| { "code": 200, "data": { "token": "eyJhbGciOiJIUzI1NiJ9...", "userId": 101, "role": "USER" // or "ADMIN" } } |

# 3. Scooter Management Module

**Backlog IDs:** 16, 17, 18, 10

## 3.1 Get Available Scooters

|  |  |
| --- | --- |
| **URL** | /scooters/available |
| **Method** | GET |
| **Permission** | User, Admin |
| **Description** | Get all scooters with AVAILABLE status for display on the UniApp map. |

**Response:**

|  |
| --- |
| { "code": 200, "data": [ { "id": 1, "model": "Xiaomi Pro 2", "latitude": 53.801277, "longitude": -1.548567, "batteryLevel": 85, "status": "AVAILABLE", "basePrice": 2.0, // Starting price "pricePerMin": 0.15 // Price per minute }, ... ] } |

## 3.2 Get Scooter Details

|  |  |
| --- | --- |
| **URL** | /scooters/{id} |
| **Method** | GET |
| **Permission** | User, Admin |
| **Description** | Get detailed information and pricing for a specific scooter after scanning. |

**Response:**

|  |
| --- |
| { "code": 200, "data": { "id": 1, "model": "Xiaomi Pro 2", "location": "Leeds Station", "batteryLevel": 85, "status": "AVAILABLE" } } |

## 3.3 [Admin] Manage Scooter (Add/Update)

|  |  |
| --- | --- |
| **URL** | /admin/scooters |
| **Method** | POST (Create) / PUT (Update) |
| **Permission** | **Admin Only** |
| **Description** | Add a new scooter or update scooter status (e.g., mark as under maintenance). |

**Request Body:**

|  |
| --- |
| { "id": 1, // Omit this field for creating new scooter "model": "Ninebot Max", "latitude": 53.801277, "longitude": -1.548567, "status": "MAINTENANCE" // AVAILABLE, IN\_USE, MAINTENANCE } |

# 4. Booking & Rental Module

**Backlog IDs:** 4, 5, 6, 7, 8, 12, 22

## 4.1 Create Booking / Start Ride

|  |  |
| --- | --- |
| **URL** | /bookings/start |
| **Method** | POST |
| **Permission** | User |
| **Description** | User selects a scooter and starts billing. |

**Request Body:**

|  |
| --- |
| { "userId": 101, "scooterId": 1, "planType": "PAY\_AS\_YOU\_GO" // Options: PAY\_AS\_YOU\_GO, 1\_HOUR, 1\_DAY } |

**Response:**

|  |
| --- |
| { "code": 200, "data": { "bookingId": 5001, "startTime": "2023-10-27T10:00:00" } } |

## 4.2 End Ride & Payment

|  |  |
| --- | --- |
| **URL** | /bookings/{bookingId}/end |
| **Method** | POST |
| **Permission** | User |
| **Description** | End the ride, system automatically calculates cost and completes payment (simulated). |

**Request Body:**

|  |
| --- |
| { "endLatitude": 53.805000, "endLongitude": -1.550000 } |

**Response:**

|  |
| --- |
| { "code": 200, "data": { "bookingId": 5001, "endTime": "2023-10-27T10:45:00", "durationMinutes": 45, "totalCost": 8.75, // Includes discount logic "status": "COMPLETED" } } |

## 4.3 Get My Booking History

|  |  |
| --- | --- |
| **URL** | /bookings/my |
| **Method** | GET |
| **Permission** | User |
| **Description** | View personal booking history in user profile. |

**Response:**

|  |
| --- |
| { "code": 200, "data": [ { "bookingId": 4099, "scooterModel": "Xiaomi Pro 2", "startTime": "2023-10-20T14:00:00", "totalCost": 5.00, "status": "COMPLETED" } ] } |

# 5. Issue Reporting Module

**Backlog IDs:** 13, 14, 15

## 5.1 Report Issue

|  |  |
| --- | --- |
| **URL** | /issues |
| **Method** | POST |
| **Permission** | User |
| **Description** | Submit feedback when user discovers a scooter malfunction. |

**Request Body:**

|  |
| --- |
| { "userId": 101, "scooterId": 1, "description": "Brake is loose", "category": "MECHANICAL" } |

## 5.2 [Admin] Get Issue List

|  |  |
| --- | --- |
| **URL** | /admin/issues |
| **Method** | GET |
| **Permission** | **Admin Only** |
| **Description** | Admin views all pending issues, supports sorting by priority. |

# 6. Data Statistics Module (Admin)

**Backlog IDs:** 19, 20, 21

## 6.1 Get Income Report

|  |  |
| --- | --- |
| **URL** | /admin/reports/income |
| **Method** | GET |
| **Permission** | **Admin Only** |
| **Parameters** | ?type=daily or ?type=weekly |
| **Description** | Get revenue data for a specific time period for frontend charts. |

**Response:**

|  |
| --- |
| { "code": 200, "data": { "labels": ["Mon", "Tue", "Wed", "Thu", "Fri", "Sat", "Sun"], "values": [120.5, 150.0, 90.0, 200.0, 250.0, 300.0, 280.0], "totalIncome": 1390.5 } } |

# 7. Frontend Page Templates

*This section provides standardized templates for each page, including page name, user goals, UI elements, interaction logic, backend requirements, and edge case handling.*

## 7.1 Home/Map Page Template

|  |  |
| --- | --- |
| **Page Name** | Home / Map Page |
| **User Goal** | View nearby available scooter locations |

**UI Elements:**

* Map Component
* Scan QR Code Button
* Profile Center Icon
* Refresh Button (or swipe to refresh)

**Interaction Logic:**

* On page load, automatically call GET /scooters/available
* Click on scooter marker to show a bottom sheet with vehicle details card
* Click scan QR code button to open device camera

**Backend Requirements:**

* API: GET /scooters/available, GET /users/info

**Edge Case Handling:**

* If location permission denied, display a default location (e.g., university main entrance)
* If no scooters available, show a Toast message "No scooters nearby"

# 8. Implementation Guidelines

## 8.1 Frontend (UI) Development

* Add input validation with Regex (for email/phone formats)
* Add loading animations and Toast error prompts
* Implement password &#x201C;show/hide&#x201D; toggle functionality

## 8.2 Backend (Dev) Development

* Use BCrypt to hash passwords in database
* Standardize error response format (401 for invalid credentials, 400 for bad parameters, 500 for server errors)

## 8.3 Architecture

* Write a request.js wrapper to centralize Token storage handling
* Implement uni.getStorageSync for automatic login persistence

## 8.4 Testing (QA)

* Test cases: correct credentials, incorrect credentials, network failure
* Verify data to confirm passwords are properly hashed

## 8.5 Documentation

* Update API documentation with password validation rules (must contain uppercase, lowercase, and numbers)

# Appendix

## Status Codes Reference

|  |  |
| --- | --- |
| **Code** | **Description** |
| 200 | Success |
| 400 | Client error (bad request parameters) |
| 401 | Unauthorized (not logged in or invalid credentials) |
| 500 | Server error |

## Scooter Status Values

|  |  |
| --- | --- |
| **Status** | **Description** |
| AVAILABLE | Available for rental |
| IN\_USE | Currently being used by another user |
| MAINTENANCE | Under maintenance, unavailable for rental |

*--- End of Documentation ---*