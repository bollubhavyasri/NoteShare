# NoteShare – Collaborative Notes Sharing Application

NoteShare is a MERN stack web application that allows users to create, manage, edit, and securely share notes with other registered users. It provides a collaborative environment where users can share notes with view-only or editing permissions, maintain edit history, and upload images to their notes.

## 1. Project Overview

NoteShare is designed to make personal note management and collaboration simple and efficient. Users can register, log in, create notes, update or delete their own notes, and share notes with other users.

The application uses MongoDB for data storage, Express.js and Node.js for backend services, and React for the frontend interface.

## 2. Features

### User Authentication
- User registration and login.
- Password hashing using bcryptjs.
- JWT-based authentication.
- Protected backend routes.
- Persistent user session.

### Note Management
- Create new notes.
- View personal notes.
- Edit existing notes.
- Delete notes.
- Upload images to notes.

### Note Sharing
- Share notes with registered users using their email addresses.
- Share notes with view-only permission.
- Grant editing permission to selected users.
- View notes shared by other users.
- Maintain edit history for notes.

### User Interface
- Separate My Notes and Shared Notes sections.
- Simple and user-friendly interface.
- Permission indicators for shared notes.

## 3. Technology Stack

| Component | Technology |
|---|---|
| Frontend | React.js |
| Frontend build tool | Vite |
| Styling | CSS |
| Backend | Node.js |
| Backend framework | Express.js |
| Database | MongoDB |
| ODM | Mongoose |
| Authentication | JSON Web Token (JWT) |
| Password security | bcryptjs |
| File uploads | Multer |
| Icons | Lucide React |
| AI development assistance | CodeZero AI IDE |
| Version control | Git and GitHub |

## 4. System Architecture

NoteShare follows a client-server architecture.

```text
             USER
               |
               v
       REACT FRONTEND
         (Vite + CSS)
               |
               | HTTP Requests
               | JWT Authentication
               v
       EXPRESS BACKEND
          (Node.js)
               |
       +-------+--------+
       |       |        |
       v       v        v
 Authentication Notes  Image
   Routes      Routes Uploads
       |       |        |
       +-------+--------+
               |
               v
          MONGODB
        (Mongoose)
               |
               v
       Stored User Data,
       Notes and Sharing
       Information
```

## 5. Project Structure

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
├── docs/
│   └── screenshots/
│       ├── 01-landing-page.png
│       ├── 02-login-page.png
│       ├── 03-signup-page.png
│       ├── 04-dashboard.png
│       ├── 05-my-notes.png
│       ├── 06-shared-notes.png
│       ├── 07-note-sharing-edit-history.png
│       ├── 08-note-dashboard.png
│       └── 09-createnote.png
│
├── index.html
├── package.json
├── .env.example
├── .gitignore
└── README.md
```

## 6. Installation and Setup

### Prerequisites

Install the following before running the project:

- Node.js and npm
- MongoDB Atlas account or local MongoDB installation
- Git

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

For MongoDB Atlas, replace the local MongoDB connection string with your own Atlas connection string.

**Important:** Generate your own strong JWT secret. Never upload your `.env` file, database credentials, or secret keys to GitHub.

The `.env.example` file is provided as a template.

### Step 4: Run the Application

Start both frontend and backend using:

```bash
npm run dev
```

The frontend will be available at:

```text
http://localhost:5173
```

The backend will run at:

```text
http://localhost:5000
```

### Alternative Commands

Run the backend separately:

```bash
npm run server
```

Run the frontend separately:

```bash
npm run client
```

## 7. Backend API Endpoints

The backend provides REST API endpoints for authentication and note management.

Base URL:

```text
http://localhost:5000/api
```

### Authentication Routes

| Method | Endpoint | Description |
|---|---|---|
| POST | `/signup` | Register a new user |
| POST | `/login` | Authenticate a user |
| GET | `/me` | Retrieve current user information |

### Notes Routes

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | Retrieve accessible notes |
| POST | `/` | Create a new note |
| PUT | `/:id` | Update a note |
| POST | `/:id/image` | Upload an image |
| POST | `/:id/share` | Share a note with another user |
| DELETE | `/:id` | Delete a note |

Protected routes require JWT authentication.

## 8. Image Upload

NoteShare supports image uploads for notes using Multer.

Current upload configuration:

- Maximum file size: 5 MB.
- Supported image types: JPEG, JPG, PNG, and GIF.
- Uploaded files are stored in the backend uploads directory.
- Images are displayed within the corresponding notes.

## 9. Application Screenshots

The following screenshots demonstrate the application's interface and major features.

### 9.1 Landing Page

![Landing Page](docs/screenshots/01-landing-page.png)

### 9.2 Login Page

![Login Page](docs/screenshots/02-login-page.png)

### 9.3 Signup Page

![Signup Page](docs/screenshots/03-signup-page.png)

### 9.4 Dashboard

![Dashboard](docs/screenshots/04-dashboard.png)

### 9.5 My Notes

![My Notes](docs/screenshots/05-my-notes.png)

### 9.6 Shared Notes

![Shared Notes](docs/screenshots/06-shared-notes.png)

### 9.7 Note Sharing and Edit History

![Note Sharing and Edit History](docs/screenshots/07-note-sharing-edit-history.png)

### 9.8 Note Dashboard

![Note Dashboard](docs/screenshots/08-note-dashboard.png)

### 9.9 Create Note

![Create Note](docs/screenshots/09-createnote.png)

## 10. Testing and Verification

The following functionality was manually tested during development.

| Test Case | Result |
|---|---|
| User registration | Passed |
| User login | Passed |
| Dashboard access | Passed |
| Create a note | Passed |
| Edit a note | Passed |
| Delete a note | Passed |
| Share a note with another user | Passed |
| View-only sharing permission | Passed |
| Can Edit sharing permission | Passed |
| Shared Notes visibility | Passed |
| Edit history | Passed |
| Image upload and display | Passed |
| Backend health endpoint | Passed |
| Production frontend build | Passed |

### Backend Health Check

The backend health endpoint can be accessed at:

```text
http://localhost:5000/api/health
```

Expected response:

```json
{
  "ok": true,
  "service": "NoteShare API"
}
```

### Production Build

To generate the frontend production build, run:

```bash
npm run build
```

The generated production files are stored in the `dist` directory.

*Testing note: The above results are based on manual functional testing and the production build. An automated test suite is not currently included.*

## 11. CodeZero AI Development Experience

CodeZero AI IDE was used as an AI-assisted development tool during the development and review of NoteShare.

The following activities were performed:

### Activity 1: Project Architecture and Security Review

- Used CodeZero to inspect the existing project structure.
- Reviewed frontend, backend, database models, routes, and authentication flow.
- Identified potential security concerns and architectural improvements.
- Used the findings to understand the application structure and identify areas requiring attention.

### Activity 2: Authentication and JWT Security Review

- Asked CodeZero to review authentication routes and JWT middleware.
- Examined token generation and verification.
- Identified the use of an insecure fallback JWT secret.
- Applied authentication configuration improvements manually.
- Independently checked the relevant configuration and authentication files.

### Activity 3: Frontend Functionality and Usability Review

- Asked CodeZero to inspect the React frontend.
- Reviewed API request handling, authentication flow, note creation, editing, sharing, and image uploads.
- Received suggestions concerning loading indicators, error handling, form validation, and user interface improvements.
- Reviewed the suggestions and used them to understand possible future improvements.

**AI usage approach:** CodeZero was used for code inspection, analysis, and recommendations. Changes were reviewed and applied manually rather than assuming AI-generated suggestions were automatically correct.

## 12. Limitations and Future Enhancements

Although the application implements its main note-management and sharing features, the following improvements can be considered in future versions:

- Add automated unit and integration tests.
- Improve frontend loading indicators and error messages.
- Add stronger email and form validation.
- Add request rate limiting.
- Improve uploaded file content validation.
- Add pagination for large collections of notes.
- Implement password reset functionality.
- Improve file storage for production deployment.
- Add more detailed sharing management options.

## 13. Conclusion

NoteShare demonstrates a collaborative note-sharing application developed using the MERN stack.

It combines user authentication, note management, image uploads, sharing permissions, and edit history in a single application. The project also provided practical experience with REST APIs, MongoDB integration, JWT authentication, Git/GitHub, and AI-assisted development using CodeZero.

## 14. GitHub Repository

**Project:** NoteShare – Collaborative Notes Sharing Application

**GitHub:** https://github.com/bollubhavyasri/NoteShare

**Developer:** Bhavya Sri