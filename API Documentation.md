# **<center><u>API Documentation for Urban Nest</u></center>**

#### Base URL:
```
http://localhost:5000/api
```

---

### **1. User Endpoints**

#### **1.1 User Registration**
- **Endpoint:** `/users/register`
- **Method:** `POST`
- **Description:** Register a new user as a renter or owner.
- **Request Body:**
  ```json
  {
    "name": "Alice",
    "email": "alice@example.com",
    "password": "securepassword",
    "type": "renter" // or "owner"
  }
  ```
- **Response:**
  - **Success:** `201 Created`
    ```json
    {
      "message": "User registered successfully",
      "user": {
        "_id": "user_id",
        "name": "Alice",
        "email": "alice@example.com",
        "type": "renter"
      }
    }
    ```
  - **Failure:** `400 Bad Request`
    ```json
    { "message": "Email already exists" }
    ```

#### **1.2 User Login**
- **Endpoint:** `/users/login`
- **Method:** `POST`
- **Description:** Log in an existing user.
- **Request Body:**
  ```json
  {
    "email": "alice@example.com",
    "password": "securepassword"
  }
  ```
- **Response:**
  - **Success:** `200 OK`
    ```json
    {
      "message": "Login successful",
      "token": "jwt_token",
      "user": {
        "_id": "user_id",
        "name": "Alice",
        "email": "alice@example.com",
        "type": "renter"
      }
    }
    ```
  - **Failure:** `401 Unauthorized`
    ```json
    { "message": "Invalid credentials" }
    ```

---

### **2. Property Endpoints**

#### **2.1 Add Property**
- **Endpoint:** `/properties/add`
- **Method:** `POST`
- **Description:** Add a new property (Owner only).
- **Headers:** 
  ```json
  {
    "Authorization": "Bearer jwt_token"
  }
  ```
- **Request Body:**
  ```json
  {
    "type": "apartment",
    "adType": "rent",
    "isAvailable": true,
    "address": "123 Main St, Cityville",
    "ownerContact": "1234567890",
    "amount": 1500,
    "images": ["image_url1", "image_url2"],
    "additionalInfo": "Spacious 2-bedroom apartment"
  }
  ```
- **Response:**
  - **Success:** `201 Created`
    ```json
    {
      "message": "Property added successfully",
      "property": { /* property details */ }
    }
    ```
  - **Failure:** `403 Forbidden`
    ```json
    { "message": "Access denied" }
    ```

#### **2.2 Get All Properties**
- **Endpoint:** `/properties`
- **Method:** `GET`
- **Description:** Fetch all properties available for rent.
- **Response:**
  - **Success:** `200 OK`
    ```json
    [
      {
        "_id": "property_id",
        "type": "apartment",
        "adType": "rent",
        "isAvailable": true,
        "address": "123 Main St, Cityville",
        "ownerContact": "1234567890",
        "amount": 1500,
        "images": ["image_url1", "image_url2"],
        "additionalInfo": "Spacious 2-bedroom apartment"
      },
      ...
    ]
    ```

---

### **3. Booking Endpoints**

#### **3.1 Create Booking**
- **Endpoint:** `/bookings/create`
- **Method:** `POST`
- **Description:** Create a new booking for a property.
- **Headers:**
  ```json
  {
    "Authorization": "Bearer jwt_token"
  }
  ```
- **Request Body:**
  ```json
  {
    "propertyId": "property_id",
    "ownerId": "owner_id",
    "username": "Alice"
  }
  ```
- **Response:**
  - **Success:** `201 Created`
    ```json
    {
      "message": "Booking created successfully",
      "booking": { /* booking details */ }
    }
    ```
  - **Failure:** `400 Bad Request`
    ```json
    { "message": "Property not available" }
    ```

#### **3.2 Get User Bookings**
- **Endpoint:** `/bookings/user`
- **Method:** `GET`
- **Description:** Fetch all bookings for the logged-in user.
- **Headers:**
  ```json
  {
    "Authorization": "Bearer jwt_token"
  }
  ```
- **Response:**
  - **Success:** `200 OK`
    ```json
    [
      {
        "_id": "booking_id",
        "propertyId": "property_id",
        "ownerId": "owner_id",
        "username": "Alice",
        "status": "pending"
      },
      ...
    ]
    ```

---

### **4. Admin Endpoints**

#### **4.1 Approve Owner Account**
- **Endpoint:** `/admin/approve-owner`
- **Method:** `PATCH`
- **Description:** Approve a user as an owner.
- **Headers:**
  ```json
  {
    "Authorization": "Bearer admin_jwt_token"
  }
  ```
- **Request Body:**
  ```json
  {
    "userId": "user_id"
  }
  ```
- **Response:**
  - **Success:** `200 OK`
    ```json
    { "message": "Owner account approved successfully" }
    ```
  - **Failure:** `404 Not Found`
    ```json
    { "message": "User not found" }
    ```

#### **4.2 Monitor Activities**
- **Endpoint:** `/admin/activity`
- **Method:** `GET`
- **Description:** Fetch recent activities (user registrations, bookings, etc.).
- **Headers:**
  ```json
  {
    "Authorization": "Bearer admin_jwt_token"
  }
  ```
- **Response:**
  - **Success:** `200 OK`
    ```json
    [
      { /* activity details */ },
      ...
    ]
    ```

---

### **5. Miscellaneous**

#### **5.1 Get Property Details**
- **Endpoint:** `/properties/:id`
- **Method:** `GET`
- **Description:** Fetch detailed information about a specific property.
- **Response:**
  - **Success:** `200 OK`
    ```json
    { /* property details */ }
    ```
  - **Failure:** `404 Not Found`
    ```json
    { "message": "Property not found" }
    ```

--- 
