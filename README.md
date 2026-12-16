# NoteShare – Collaborative Notes Sharing Application

NoteShare is a MERN stack web application that allows users to create, manage, and securely share notes with other registered users. It supports collaborative note editing, view-only sharing, image uploads, and edit history.

The application provides a simple interface for managing personal notes and collaborating with other users through controlled sharing permissions.

## 1. Features

### User Authentication
- User registration and login.
- Secure password hashing using bcrypt.
- JWT-based authentication.
- Protected backend routes.
- Session persistence using browser local storage.

### Note Management
- Create new notes.
- View personal notes.
- Edit existing notes.
- Delete notes.
- Upload images to notes.
- Maintain note edit history.

### Note Sharing
- Share notes with registered users using their email addresses.
- Provide view-only or editing permissions.
- View notes shared by other users.
- Restrict editing based on sharing permissions.

## 2. Technology Stack

| Component | Technologies |
|---|---|
| Frontend | React, Vite, CSS |
| Backend | Node.js, Express.js |
| Database | MongoDB, Mongoose |
| Authentication | JWT, bcryptjs |
| File Upload | Multer |
| Icons | Lucide React |
| Development Tools | VS Code, CodeZero |
| Version Control | Git, GitHub |

## 3. Application Architecture

The application follows a client-server architecture.

```text
             USER
               |
               v
       REACT FRONTEND
         (Vite)
               |
               | HTTP Requests
               | JWT Authentication
               v
       EXPRESS BACKEND
               |
       -------------------
       |        |        |
       v        v        v
   AUTH API  NOTES API  UPLOAD API
       |        |        |
       -------------------
               |
               v
         MONGODB
          DATABASE
               |
       ----------------
       |              |
       v              v
    USERS           NOTES
```

## 4. Project Structure

```text
note-share-app/
│
├── src/
│   ├── main.jsx
│   └── styles.css
│
├── server/
│   ├── index.js
│   ├── models/
│   │   ├── User.js
│   │   └── Note.js
│   │
│   ├── routes/
│   │   ├── auth.js
│   │   └── notes.js
│   │
│   ├── middleware/
│   │   └── auth.js
│   │
│   ├── uploads/
│   └── seed.js
│
├── index.html
├── package.json
├── .env
├── .env.example
├── .gitignore
└── README.md
```

## 5. Installation and Setup

### Prerequisites

Install the following before running the project:

- Node.js and npm
- MongoDB local installation or MongoDB Atlas account
- Git
- Visual Studio Code

### Step 1: Clone the Repository

```bash
git clone https://github.com/bollubhavyasri/NoteShare.git
```

Navigate into the project folder:

```bash
cd NoteShare
```

### Step 2: Install Dependencies

```bash
npm install
```

### Step 3: Configure Environment Variables

Create a `.env` file in the root project directory.

Use the following configuration:

```env
PORT=5000

MONGO_URI=mongodb://127.0.0.1:27017/note_share_app

JWT_SECRET=replace-with-your-own-secure-random-secret

VITE_API_URL=http://localhost:5000/api
```

**MongoDB configuration:**

- For local MongoDB, use the connection string shown above.
- For MongoDB Atlas, replace `MONGO_URI` with your own Atlas connection string.
- Replace the JWT secret with a strong, randomly generated value.
- Never upload your actual `.env` file or credentials to GitHub.

The `.env.example` file is provided as a configuration template.

### Step 4: Run the Application

Start both frontend and backend:

```bash
npm run dev
```

The application runs at:

| Service | URL |
|---|---|
| React Frontend | http://localhost:5173 |
| Express Backend | http://localhost:5000 |
| Backend Health Check | http://localhost:5000/api/health |

Open the frontend URL in your browser.

### Alternative: Run Separately

Start the backend:

```bash
npm run server
```

Start the frontend in another terminal:

```bash
npm run client
```

## 6. Available Scripts

| Command | Description |
|---|---|
| `npm install` | Installs dependencies |
| `npm run dev` | Starts frontend and backend |
| `npm run server` | Starts backend server |
| `npm run client` | Starts React frontend |
| `npm run build` | Creates production frontend build |
| `npm start` | Starts backend server |
| `npm run seed` | Runs the database seed script |

## 7. API Endpoints

### Authentication APIs

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/auth/signup` | Register a new user |
| POST | `/api/auth/login` | Authenticate a user |
| GET | `/api/auth/me` | Retrieve current user |

### Notes APIs

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/notes` | Retrieve accessible notes |
| POST | `/api/notes` | Create a note |
| PUT | `/api/notes/:id` | Update a note |
| POST | `/api/notes/:id/image` | Upload an image |
| POST | `/api/notes/:id/share` | Share a note |
| DELETE | `/api/notes/:id` | Delete a note |

Protected endpoints require JWT authentication.

## 8. Database Models

### User Model

Stores registered user information:

- Username
- Email
- Password hash

Passwords are hashed using bcryptjs before being stored.

### Note Model

Stores note-related information:

- Title
- Content
- Image
- Owner information
- Shared users and their permissions
- Edit history
- Creation and update timestamps

MongoDB stores the application data using Mongoose schemas.

## 9. Image Upload

NoteShare supports image uploads for notes using Multer.

Current upload restrictions:

- Maximum file size: 5 MB.
- Supported image types: JPEG, JPG, PNG, and GIF.
- Uploaded files are stored in the backend uploads directory.

## 10. Manual Testing and Verification

The following application functionalities were manually tested:

| Test Case | Result |
|---|---|
| User registration | Passed |
| User login | Passed |
| Dashboard loading | Passed |
| Create a note | Passed |
| Edit a note | Passed |
| Delete a note | Passed |
| Share a note with another user | Passed |
| View-only sharing permission | Passed |
| Editing permission for shared users | Passed |
| Edit history | Passed |
| Image upload and display | Passed |
| Backend health endpoint | Passed |
| Production frontend build | Passed |

Testing was performed manually through the application interface and terminal. No automated test suite is currently included.

## 11. CodeZero AI Development Experience

CodeZero AI IDE, a VS Code extension by Frigga Labs, was used during development to review the application, identify potential issues, and improve understanding of the codebase.

### Activity 1: Application Architecture and Security Review

**Objective:** Understand the overall MERN application architecture and identify potential security concerns.

**How CodeZero helped:**
- Inspected frontend and backend project structure.
- Reviewed authentication and API communication.
- Examined MongoDB models and Express routes.
- Identified potential security considerations in authentication, CORS, file uploads, and session handling.

**Outcome:** Gained a better understanding of the application architecture and identified areas requiring security attention.

### Activity 2: JWT Authentication and Configuration Review

**Objective:** Review JWT authentication and environment variable configuration.

**Files inspected:**
- `server/routes/auth.js`
- `server/middleware/auth.js`
- `server/index.js`
- `.env.example`

**How CodeZero helped:**
- Identified an insecure fallback JWT secret.
- Reviewed token generation and verification.
- Examined environment variable usage.
- Suggested using a properly configured secret.

**Outcome:** The JWT fallback configuration was manually corrected, and the authentication configuration was reviewed independently.

### Activity 3: React Frontend Functionality and Usability Review

**Objective:** Review the React frontend for potential bugs, API integration issues, error handling, form validation, and usability improvements.

**File inspected:** `src/main.jsx`

**How CodeZero helped:**
- Reviewed frontend API request handling and suggested clearer network and server error messages.
- Identified opportunities for loading indicators during note loading, saving, and image uploads.
- Suggested improving authentication session restoration feedback.
- Recommended additional username, email, and password validation.
- Suggested clearer image upload restrictions and sharing information.
- Recommended improvements to edit history formatting and permission indicators.

**Outcome:** CodeZero provided recommendations without modifying project files. The findings were reviewed as suggestions for possible future improvements.

## 12. Limitations and Future Enhancements

The following improvements can be considered in future versions:

- Automated frontend and backend testing.
- Stronger email and input validation.
- Improved API error handling and user feedback.
- Better loading indicators for asynchronous operations.
- File content verification in addition to MIME-type checks.
- API rate limiting.
- Pagination for large note collections.
- Password reset functionality.
- Improved sharing management interface.
- Production deployment and cloud-based image storage.

## 13. Production Build

To generate an optimized production frontend build, run:

```bash
npm run build
```

The generated frontend files are stored in the `dist` directory.

## 14. GitHub Repository

**Repository:** https://github.com/bollubhavyasri/NoteShare

## 15. Developer

**Developed by:** Bollu Bhavya Sri

**Project:** NoteShare – Collaborative Notes Sharing Application

**Domain:** Full Stack Web Development (MERN Stack)