# Online Voting System

A full-stack MERN (MongoDB, Express, React, Node.js) application for managing online elections and voting.

## Project Structure

```
backend/
  addStudent.js
  addUser.js
  config.env
  package.json
  resetUsers.js
  server.js
  middleware/
    auth.js
  models/
    Candidate.js
    Election.js
    PasswordReset.js
    User.js
    Vote.js
    VotingSettings.js
frontend/
  .gitignore
  package.json
  build/
    ...
```

## Features

- User authentication (JWT-based)
- Admin and student roles
- Election creation and management
- Candidate management
- Secure voting with eligibility checks
- Real-time vote updates (Socket.io)
- Password reset via email
- Voting settings and deadlines

## Getting Started

### Prerequisites

- Node.js (v18+ recommended)
- MongoDB Atlas account (or local MongoDB)
- npm

### Setup

1. **Clone the repository:**
   ```sh
   git clone <repo-url>
   cd project
   ```

2. **Configure environment variables:**
   - Edit `backend/config.env` with your MongoDB URI and email credentials.

3. **Install dependencies:**
   ```sh
   cd backend
   npm install
   cd ../frontend
   npm install
   ```

### Running the Application

#### Backend

```sh
cd backend
npm run dev
```

#### Frontend

```sh
cd frontend
npm start
```

- Backend runs on port `5003` by default.
- Frontend runs on port `3001`.

### Useful Scripts

- **Add admin/student user:**  
  Run `node addUser.js` or `node addStudent.js` in `backend/`.
- **Reset all users:**  
  Run `node resetUsers.js` in `backend/`.

## API Endpoints

- `/api/auth` - Authentication routes
- `/api/users` - User management
- `/api/candidates` - Candidate management
- `/api/votes` - Voting actions
- `/api/results` - Election results
- `/api/voting-settings` - Voting settings
- `/api/health` - Health check

## Technologies Used

- **Backend:** Express, Mongoose, JWT, Socket.io, Nodemailer
- **Frontend:** React, React Router, Axios, Tailwind CSS

## License


---

For more details, see [backend/server.js](backend/server.js) and [frontend/package.json](frontend/package.json)