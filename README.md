# Campus Connect - Login Implementation Guide

This document provides a professional, step-by-step breakdown of the Login Page implementation for the Campus Connect portal, covering both Frontend and Backend logic.

## 📁 Perfect Folder Structure (Login Related)

The following structure highlights only the files necessary for the login functionality:

```text
/ (Project Root)
├── backend/
│   ├── .env                # Environment variables (JWT_SECRET, MONGO_URI)
│   ├── auth.js             # Authentication logic (Login, JWT, Bcrypt)
│   ├── db.js               # MongoDB connection configuration
│   └── server.js           # Express server setup & API routes
└── frontend/
    └── src/
        └── pages/
            ├── Login.jsx   # React Login Component (State & UI)
            └── Login.css   # Premium Styling for Login Page
```

---

## � Implementation Summary (Tabular Form)

For an easy understanding of how the frontend and backend interact, here is a detailed breakdown:

| Feature            | Frontend (Client-Side)                | Backend (Server-Side)                     |
| :----------------- | :------------------------------------ | :---------------------------------------- |
| **Primary File**   | `pages/Login.jsx`                     | `auth.js`                                 |
| **Logic Type**     | UI, State & API Calls                 | Validation, DB Query & Security           |
| **Technology**     | React, Axios, CSS                     | Express, MongoDB, Bcrypt, JWT             |
| **Input Handling** | Collects `ID`, `Password`, `Role`     | Validates required fields & role type     |
| **Security**       | Stores token in `localStorage`        | Generates & Signs JWT (8h expiry)         |
| **User Data**      | Displays profile info on dashboard    | Fetches from `students` or `faculty` DB   |
| **Error Handling** | Displays alerts (e.g., "Wrong Creds") | Returns `401` or `500` status codes       |
| **Navigation**     | Redirects to `/student` or `/faculty` | Provides `success: true` flag in response |

---

## �🚀 Step-by-Step Implementation

### Phase 1: Backend (Server-Side)

The backend handles credential verification, password hashing, and token generation.

#### 1. Server Configuration (`server.js`)

The entry point defines the `/api/auth` route and connects it to the authentication router.

- **Tools used**: `express`, `cors`, `dotenv`.
- **Action**: It listens on a specified port (default 5000) and routes authentication requests to `auth.js`.

#### 2. Authentication Logic (`auth.js`)

This is the core of the login system.

- **Input Validation**: Ensures `uniqueId`, `password`, and `role` are provided.
- **User Retrieval**: Dynamically switches between `students` and `faculty` collections based on the selected role.
- **Security**:
  - Uses `bcryptjs` to compare the entered password with the hashed password in the database.
  - Supports plain text comparison for initial seeding (not recommended for production).
- **Token Generation**: Upon successful login, it generates a **JWT (JSON Web Token)** containing user details (ID, name, role, branch/department).
- **Response**: Returns the JWT and user object to the frontend.

---

### Phase 2: Frontend (Client-Side)

The frontend provides a premium user experience with role-based login and real-time feedback.

#### 1. User Interface (`Login.jsx` & `Login.css`)

- **Aesthetics**: A split-screen design with a "Luxury Dark/Blue" aesthetic.
- **Interactive Elements**:
  - **Role Selector**: Custom buttons to switch between "Student" and "Professor" roles.
  - **Dynamic Inputs**: Labels and placeholders change based on the selected role.
  - **Password Toggle**: An "eye" icon to show/hide the password.
  - **Loading States**: A spinner appears on the sign-in button during API calls.
- **SVG Driven**: All icons (Logo, ID, Lock, Shield) are implemented as inline SVGs for perfect scaling and performance.

#### 2. API Integration (Axios)

- **State Management**: Uses React `useState` for handling inputs, errors, and loading states.
- **Request**: Sends a POST request to `http://localhost:5000/api/auth/login` with the user's credentials.
- **Local Storage**: On success, the JWT and user data are stored in `localStorage` for persistent sessions.
- **Navigation**: Uses `useNavigate` to redirect students to `/student/dashboard` and faculty to `/faculty/dashboard`.

---

## 🛠️ Key Technologies Used

| Layer        | Technologies                                                  |
| :----------- | :------------------------------------------------------------ |
| **Frontend** | React.js, Axios, React Router, Vanilla CSS, Lucide-style SVGs |
| **Backend**  | Node.js, Express.js, MongoDB                                  |
| **Security** | JWT (jsonwebtoken), Bcrypt.js                                 |

---

## 🔒 Security Best Practices Implemented

1. **Password Hashing**: Passwords stored in the database are hashed to prevent exposure.
2. **Role-Based Access**: The backend identifies the user role and restricts access to specific data.
3. **JWT Authentication**: Secure, stateless session management using signed tokens.
4. **Input Sanitization**: Trimming IDs and validating all fields before processing.

---

> [!IMPORTANT]
> To run the login system, ensure the Backend is running on `port 5000` and the Frontend is on `port 3000`. The MongoDB connection must be active for user retrieval.
