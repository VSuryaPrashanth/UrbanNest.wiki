# **<center><u>Folder Structure</u></center>**

To ensure maintainability and scalability of the application, the folder structure for both the **frontend** (React) and **backend** (Node.js) is organized as follows:

---

#### **1. Client: Structure of the React Frontend**
The React frontend is structured to manage components, assets, and utilities effectively.

```
 client
├──  .env_sample
├──  .eslintrc.cjs
├──  .gitignore
├──  dist
│  ├──  assets
│  │  ├──  defaultPP-D0m93DkQ.png
│  │  ├──  index-BIKiTg-q.js
│  │  ├──  index-DY9-Svk2.css
│  │  ├──  logo-DBeKnw1a.png
│  │  └──  welcome-BOjCqAiG.jpg
│  ├──  index.html
│  ├──  logo.png
│  ├──  logo_1.png
│  └── 󰕙 vite.svg
├──  node_modules
│  ├──  .bin
│  ├──  @alloc
│  :
├──  index.html
├──  package-lock.json
├──  package.json
├──  postcss.config.js
├──  public
│  ├──  logo.png
│  ├──  logo_1.png
│  └── 󰕙 vite.svg
├──  README.md
├──  src
│  ├──  api
│  │  ├──  auth.js
│  │  └──  property.js
│  ├──  App.jsx
│  ├──  AppContext.jsx
│  ├──  assets
│  │  ├──  defaultPP.png
│  │  ├──  logo.png
│  │  ├──  logofull.png
│  │  ├── 󰕙 react.svg
│  │  └──  welcome.jpg
│  ├──  components
│  │  ├──  AddProperty.jsx
│  │  ├──  CustomSwitch.jsx
│  │  ├──  CustomSwitchBig.jsx
│  │  ├──  EditProperty.jsx
│  │  ├──  Find.jsx
│  │  ├──  Header.jsx
│  │  ├──  Liked.jsx
│  │  ├──  Loader.jsx
│  │  ├──  LoaderFull.jsx
│  │  ├──  Login.jsx
│  │  ├──  PropertyCard.jsx
│  │  ├──  Rent.jsx
│  │  └──  Signup.jsx
│  ├──  hooks
│  │  └──  useOutsideClick.js
│  ├──  index.css
│  ├──  main.jsx
│  └──  pages
│     ├──  Dashboard.jsx
│     └──  Welcome.jsx
├──  tailwind.config.js
├──  vercel.json
└──  vite.config.js
```

---

#### **2. Server: Organization of the Node.js Backend**
The backend is structured to keep models, routes, controllers, and middleware separated, ensuring modularity and ease of testing.

```
 .
├──  .env_sample
├──  .gitignore
├──  controllers
│  ├──  propertyController.js
│  └──  userController.js
├──  node_modules
│  ├──  .bin
│  ├──  @alloc
│  :
├──  index.js
├──  middlewares
│  ├──  authHandler.js
│  └──  errorHandler.js
├──  models
│  ├──  propertyModel.js
│  └──  userModel.js
├──  package-lock.json
├──  package.json
├──  routes
│  ├──  propertyRoutes.js
│  └──  userRoutes.js
├──  utils
│  ├──  connectDB.js
│  └──  imageUpload.js
└──  vercel.json
```

---

### Key Features of Folder Structure:
1. **Modularity**:
   - Separation of concerns between authentication, property management, and booking management.
   - Each module (e.g., **users**, **properties**, **bookings**) has its own model, routes, and controller.

2. **Scalability**:
   - As the application grows, new features can be added by creating new modules within the **controllers**, **models**, and **routes** folders.

3. **Code Reusability**:
   - Common components and utilities in the **frontend** (e.g., `Navbar`, `PropertyCard`) and **backend** (e.g., `authMiddleware`, `errorHandler`) are reused across the app.

4. **Ease of Deployment**:
   - Frontend and backend are separated, making it easy to deploy on platforms like Netlify (frontend) and Heroku or AWS (backend).

By adhering to this structure, development, testing, and maintenance of the **House Rent App** remain efficient and organized.