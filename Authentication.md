# **<center><u>Authentication</u></center>**

In the **Urban Nest** developed using the MERN stack, authentication and authorization are implemented to ensure secure access and role-based permissions for different types of users: Renter, Owner, and Admin. Below is a detailed explanation of the techniques and tools used:

---

### **Authentication Mechanism**
**Authentication** verifies the identity of a user before granting access to the system. The Urban Nest implements authentication using **JSON Web Tokens (JWT)**.

#### Steps Involved:
1. **User Registration:**
   - Users (Renters or Owners) register on the app by providing their email, name, password, and role (Renter/Owner).
   - The password is hashed using **bcryptjs** before being stored in the database for enhanced security.

2. **Login Process:**
   - Users log in by providing their email and password.
   - The provided password is verified against the hashed password stored in the database using **bcryptjs**.
   - Upon successful verification, a **JWT token** is generated using the user's unique ID and role.

3. **Token Generation:**
   - A JWT token is created using the **jsonwebtoken** library.
   - The token contains:
     - User ID (`_id`)
     - Role (`Renter`, `Owner`, or `Admin`)
   - The token is signed with a secret key stored securely in the `.env` file.
   - The token has an expiration time (e.g., 1 hour) to enhance security.

4. **Token Storage:**
   - The generated token is sent back to the client and stored in:
     - **LocalStorage** or **Cookies** on the frontend for session persistence.
   - The token is included in the `Authorization` header of subsequent API requests.

---

### **Authorization Mechanism**
**Authorization** determines the level of access and actions a user is allowed to perform based on their role.

#### Middleware for Role-Based Access:
- **Auth Middleware:**
  - A middleware function (`authMiddleware.js`) verifies the JWT token sent with the API request.
  - If the token is valid, the user is granted access; otherwise, a `401 Unauthorized` response is returned.

- **Role-Based Access Control (RBAC):**
  - After verifying the token, the middleware checks the user's role to determine access to specific routes:
    - **Renter:**
      - Can view property listings, send booking requests, and check booking statuses.
    - **Owner:**
      - Can add, update, or delete properties and manage their availability status.
    - **Admin:**
      - Approves new owners, monitors platform activities, and enforces policies.

---

### **Technical Implementation Details**

1. **Token Creation:**
   ```javascript
   const jwt = require('jsonwebtoken');

   const generateToken = (id, role) => {
       return jwt.sign({ id, role }, process.env.JWT_SECRET, { expiresIn: '1h' });
   };
   ```

2. **Authentication Middleware:**
   ```javascript
   const jwt = require('jsonwebtoken');
   const User = require('../models/userModel');

   const protect = async (req, res, next) => {
       let token;
       if (req.headers.authorization && req.headers.authorization.startsWith('Bearer')) {
           try {
               // Extract token
               token = req.headers.authorization.split(' ')[1];
               // Verify token
               const decoded = jwt.verify(token, process.env.JWT_SECRET);
               // Attach user info to request
               req.user = await User.findById(decoded.id).select('-password');
               next();
           } catch (error) {
               res.status(401).json({ message: 'Not authorized, token failed' });
           }
       } else {
           res.status(401).json({ message: 'No token, authorization denied' });
       }
   };
   ```

3. **Role-Based Authorization:**
   ```javascript
   const authorize = (...roles) => {
       return (req, res, next) => {
           if (!roles.includes(req.user.role)) {
               return res.status(403).json({ message: 'Access forbidden: insufficient permissions' });
           }
           next();
       };
   };
   ```

---

### **Security Measures**

1. **Password Hashing:**
   - All passwords are hashed using **bcryptjs** before being stored in MongoDB.
   ```javascript
   const bcrypt = require('bcryptjs');
   user.password = await bcrypt.hash(user.password, 10);
   ```

2. **Token Expiry:**
   - JWT tokens are configured to expire after a certain time (e.g., 1 hour), ensuring users reauthenticate periodically.

3. **Environment Variables:**
   - Sensitive data such as the JWT secret key is stored in a `.env` file and not hardcoded into the application.

4. **HTTPS:**
   - The app is designed to run on HTTPS in production to prevent token theft via insecure connections.

5. **CORS:**
   - The backend is configured with **CORS** to allow only specific domains to interact with the API.

---

### **Example Use Cases**

1. **Renter Accessing Properties:**
   - API request: `GET /api/properties`
   - Authorization header: `Bearer <JWT_TOKEN>`
   - Middleware verifies the token and grants access.

2. **Admin Approving an Owner:**
   - API request: `POST /api/admin/approve-owner`
   - Authorization header: `Bearer <ADMIN_JWT_TOKEN>`
   - Middleware checks for admin role and processes the request.

---

### **Conclusion**
The Urban Nest implements a secure and efficient authentication and authorization system using **JWT tokens** for stateless session management and **middleware** for role-based access. This architecture ensures that user data remains secure and each role has appropriate permissions, contributing to a robust and scalable application.