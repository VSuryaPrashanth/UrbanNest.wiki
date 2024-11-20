# **<center><u>Setup Instructions</u></center>**

To set up and run the **Urban Nest** locally, follow the steps below:

---

## **1. Prerequisites**

Ensure you have the following installed on your system:

### Software Dependencies:
- **Node.js and npm**:  
  Install the latest version of [Node.js](https://nodejs.org/en/download/), which includes npm.
  ```bash
  node -v
  npm -v
  ```
  Ensure these commands return installed versions.

- **MongoDB**:  
  Install MongoDB Community Edition. You can either set it up locally or use [MongoDB Atlas](https://www.mongodb.com/try/download/community).

- **Git**:  
  Install Git to clone the project repository.  
  [Download Git](https://git-scm.com/downloads).

---

## **2. Clone the Repository**

To download the project files:

```bash
git clone https://github.com/VSuryaPrashanth/UrbanNest.git
cd Rentify
```

---

## **3. Client (Frontend) Setup**

### Steps:
1. Navigate to the frontend directory:
   ```bash
   cd client
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Configure EmailJS for Quote Emailing (Optional):  
   If you want to use EmailJS for emailing quotes, set up the following variables in a `.env` file inside the `client` directory. These variables can be obtained from your EmailJS account.

   ```bash
   // .env
   VITE_EMAILJS_SERVICE_NAME=<Your EmailJS Service Name>
   VITE_EMAILJS_TEMPLATE_NAME=<Your EmailJS Template Name>
   VITE_EMAILJS_PUBLIC_KEY=<Your EmailJS Public Key>
   ```

4. Update proxy settings (Optional):  
   To use a local server during development, modify `vite.config.js` in the `client` directory:

   ```javascript
   export default defineConfig({
       server: {
           proxy: {
               '/api': 'http://localhost:5000/',
           },
       },
       plugins: [react()],
   });
   ```

---

## **4. Server (Backend) Setup**

### Steps:
1. Navigate to the backend directory:
   ```bash
   cd server
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Configure environment variables:  
   Create a `.env` file in the `server` directory based on the `.env_sample` file. Include the following values:

   ```bash
   // .env
   MONGO_URI=<Your MongoDB Connection String>
   CLOUDINARY_CLOUD_NAME=<Your Cloudinary Cloud Name>
   CLOUDINARY_API_KEY=<Your Cloudinary API Key>
   CLOUDINARY_API_SECRET=<Your Cloudinary API Secret>
   PORT=5000
   JWT_SECRET=<Your JWT Secret>
   ```

   - **MONGO_URI**: Connection string for your MongoDB database (local or Atlas).
   - **Cloudinary Credentials**: For image uploads.
   - **JWT_SECRET**: A secret key for JSON Web Token (JWT) authentication.

---

## **5. Run the Application Locally**

### Steps:
1. **Start the Backend Server**:  
   Navigate to the backend directory and start the server:
   ```bash
   cd server
   npm run build
   npm start
   ```
   The backend will run at `http://localhost:5000`.

2. **Start the Frontend**:  
   Navigate to the client directory and start the frontend:
   ```bash
   cd client
   npm run build
   npm run preview
   ```
   The frontend will run at `http://localhost:3000`.

---

## **6. Verify and Test**

- Open your browser and navigate to `http://localhost:3000`.
- Test the features like property browsing, user registration, and booking functionalities.

---
