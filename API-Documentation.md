# 🛴 Scooter Rental System - API Documentation

## 1. 基础信息 (General Info)

* **Base URL**: `http://localhost:8080/api`
* **Authentication**: Bearer Token (JWT)
* **Data Format**: JSON
* **Standard Response Wrapper**:
所有接口返回的数据都包裹在以下结构中：
```json
{
  "code": 200,        // 200: 成功, 400: 客户端错误, 401: 未登录, 500: 服务器错误
  "message": "success",
  "data": { ... }     // 具体业务数据
}

```



---

## 2. 用户管理模块 (User Management)

**Backlog ID:** 1, 2, 3

### 2.1 用户注册 (Register)

* **URL**: `/users/register`
* **Method**: `POST`
* **Description**: 注册新用户账号。
* **Request Body**:
```json
{
  "username": "student1",
  "password": "password123",
  "email": "student1@leeds.ac.uk",
  "phone": "07123456789"
}

```


* **Response**:
```json
{
  "code": 200,
  "message": "User registered successfully",
  "data": { "userId": 101 }
}

```



### 2.2 用户登录 (Login)

* **URL**: `/users/login`
* **Method**: `POST`
* **Description**: 用户或管理员登录，返回 JWT Token。
* **Request Body**:
```json
{
  "username": "student1",
  "password": "password123"
}

```


* **Response**:
```json
{
  "code": 200,
  "data": {
    "token": "eyJhbGciOiJIUzI1NiJ9...",
    "userId": 101,
    "role": "USER"  // 或者 "ADMIN"
  }
}

```



---

## 3. 滑板车模块 (Scooter Management)

**Backlog ID:** 16, 17, 18, 10

### 3.1 获取地图车辆列表 (Get Available Scooters)

* **URL**: `/scooters/available`
* **Method**: `GET`
* **Permission**: User, Admin
* **Description**: 获取所有状态为 `AVAILABLE` 的滑板车，用于在 UniApp 地图上显示标记。
* **Response**:
```json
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
      "basePrice": 2.0,  // 起步价
      "pricePerMin": 0.15 // 每分钟价格
    },
    ...
  ]
}

```



### 3.2 获取车辆详情 (Get Scooter Details)

* **URL**: `/scooters/{id}`
* **Method**: `GET`
* **Permission**: User, Admin
* **Description**: 扫码后获取单个车辆的详细信息和价格。
* **Response**:
```json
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



### 3.3 [管理员] 管理车辆 (Add/Update Scooter)

* **URL**: `/admin/scooters`
* **Method**: `POST` (新增) / `PUT` (修改)
* **Permission**: **Admin Only**
* **Description**: 上架新车或修改车辆状态（如标记为维修中）。
* **Request Body**:
```json
{
  "id": 1, // 如果是新增则不需要此字段
  "model": "Ninebot Max",
  "latitude": 53.801277,
  "longitude": -1.548567,
  "status": "MAINTENANCE" // AVAILABLE, IN_USE, MAINTENANCE
}

```



---

## 4. 订单与租赁 (Booking & Rental)

**Backlog ID:** 4, 5, 6, 7, 8, 12, 22

### 4.1 创建订单/开始用车 (Start Ride)

* **URL**: `/bookings/start`
* **Method**: `POST`
* **Permission**: User
* **Description**: 用户选择车辆并开始计费。
* **Request Body**:
```json
{
  "userId": 101,
  "scooterId": 1,
  "planType": "PAY_AS_YOU_GO" // 选项: PAY_AS_YOU_GO, 1_HOUR, 1_DAY
}

```


* **Response**:
```json
{
  "code": 200,
  "data": {
    "bookingId": 5001,
    "startTime": "2023-10-27T10:00:00"
  }
}

```



### 4.2 结束用车/还车 (End Ride & Pay)

* **URL**: `/bookings/{bookingId}/end`
* **Method**: `POST`
* **Permission**: User
* **Description**: 结束行程，系统自动计算费用并完成支付（模拟）。
* **Request Body**:
```json
{
  "endLatitude": 53.805000,
  "endLongitude": -1.550000
}

```


* **Response**:
```json
{
  "code": 200,
  "data": {
    "bookingId": 5001,
    "endTime": "2023-10-27T10:45:00",
    "durationMinutes": 45,
    "totalCost": 8.75, // 已包含折扣逻辑
    "status": "COMPLETED"
  }
}

```



### 4.3 获取我的历史订单 (My Bookings)

* **URL**: `/bookings/my`
* **Method**: `GET`
* **Permission**: User
* **Description**: 用户在个人中心查看历史行程。
* **Response**:
```json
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



---

## 5. 故障上报 (Issues/Faults)

**Backlog ID:** 13, 14, 15

### 5.1 上报故障 (Report Issue)

* **URL**: `/issues`
* **Method**: `POST`
* **Permission**: User
* **Description**: 用户发现车辆有问题时提交反馈。
* **Request Body**:
```json
{
  "userId": 101,
  "scooterId": 1,
  "description": "Brake is loose",
  "category": "MECHANICAL"
}

```



### 5.2 [管理员] 获取故障列表 (Get Issues)

* **URL**: `/admin/issues`
* **Method**: `GET`
* **Permission**: **Admin Only**
* **Description**: 管理员查看所有待处理的故障，支持按优先级排序。

---

## 6. 数据统计 (Admin Statistics)

**Backlog ID:** 19, 20, 21

### 6.1 获取收入报表 (Get Income Report)

* **URL**: `/admin/reports/income`
* **Method**: `GET`
* **Permission**: **Admin Only**
* **Parameters**: `?type=daily` 或 `?type=weekly`
* **Description**: 获取特定时间段的收入数据，用于前端绘制图表。
* **Response**:
```json
{
  "code": 200,
  "data": {
    "labels": ["Mon", "Tue", "Wed", "Thu", "Fri", "Sat", "Sun"],
    "values": [120.5, 150.0, 90.0, 200.0, 250.0, 300.0, 280.0],
    "totalIncome": 1390.5
  }
}

```