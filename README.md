# Notes API — Secure Multi-User Backend Service

A RESTful backend API for managing personal notes, built to practice real-world backend engineering patterns: authentication, authorization, relational database design, and secure deployment.

**Live demo:** https://dev-journey-5rrq.onrender.com
_(Note: free-tier hosting may take ~50 seconds to respond on first request after inactivity)_

## Features

- User signup and login with hashed passwords (bcrypt)
- JWT-based authentication with route-level middleware protection
- Full CRUD for notes (Create, Read, Update, Delete)
- Ownership-based access control — users can only access, edit, or delete their own notes
- Input validation with proper error responses
- Environment-based configuration for secrets (no hardcoded credentials)
- Deployed on Render with a managed PostgreSQL database

## Tech Stack

- **Runtime:** Node.js
- **Framework:** Express.js
- **Database:** PostgreSQL
- **Auth:** JWT (jsonwebtoken), bcrypt for password hashing
- **Deployment:** Render

## API Endpoints

| Method | Endpoint     | Description                         | Auth Required |
| ------ | ------------ | ----------------------------------- | ------------- |
| POST   | `/signup`    | Create a new user account           | No            |
| POST   | `/login`     | Log in and receive a JWT token      | No            |
| POST   | `/notes`     | Create a new note                   | Yes           |
| GET    | `/notes`     | Get all notes belonging to the user | Yes           |
| PUT    | `/notes/:id` | Update a note (only if you own it)  | Yes           |
| DELETE | `/notes/:id` | Delete a note (only if you own it)  | Yes           |

Authenticated routes require an `Authorization: Bearer <token>` header.

## Database Schema

**users**

- `id` (Primary Key)
- `email` (Unique)
- `password` (hashed)
- `created_at`

**notes**

- `id` (Primary Key)
- `text`
- `user_id` (Foreign Key → users.id)
- `created_at`

## Running Locally

1. Clone the repo

```bash
   git clone https://github.com/gauravdotio/notes-api.git
   cd notes-api
```

2. Install dependencies

```bash
   npm install
```

3. Create a `.env` file with:

DB_USER=your_db_user
DB_HOST=localhost
DB_NAME=notesapp
DB_PASSWORD=your_db_password
DB_PORT=5432
JWT_SECRET=your_secret_key

4. Set up PostgreSQL tables:

```sql
   CREATE TABLE users (id SERIAL PRIMARY KEY, email VARCHAR(255) UNIQUE NOT NULL, password VARCHAR(255) NOT NULL, created_at TIMESTAMP DEFAULT NOW());

   CREATE TABLE notes (id SERIAL PRIMARY KEY, text VARCHAR(255) NOT NULL, created_at TIMESTAMP DEFAULT NOW(), user_id INTEGER REFERENCES users(id));
```

5. Start the server

```bash
   node index.js
```

## What I'd Improve Next

- Add refresh tokens so users don't need to re-login every hour
- Add pagination for the GET /notes endpoint
- Add automated tests (currently tested manually via curl/Postman)
- Add rate limiting on auth routes to prevent brute-force attempts

## Author

Built by Gaurav Rawat as part of a self-directed backend engineering learning path.
