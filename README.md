# Project Management System

A full-stack Project Management System with a Node.js + Express backend and a React (Vite) frontend. The system provides user management (admin / teacher / student), project proposals, deadlines, file uploads, notifications, and role-based workflows.

> Workspace layout

- Backend/ — Express API, Mongoose models, services and scripts
- client/ — React (Vite) single page application

Table of contents

- About
- Key features
- Tech stack
- Prerequisites
- Setup (backend & frontend)
- Environment variables
- Running (development & production)
- Tests & utilities
- Project structure
- Contributing
- License & support

About

This repository implements a project supervision and submission workflow intended for academic projects. It includes features for user accounts, role-based access (admin, teacher, student), project proposals and files, deadlines, notifications and supervisor requests.

Key features

- User authentication (JWT)
- Role-based access for Admin / Teacher / Student
- Project proposals, file upload and download
- Deadline creation and enforcement
- Notifications and email integration
- Supervisor assignment and requests
- Scripts for initial admin seeding and file verification

Tech stack

- Backend: Node.js, Express, Mongoose (MongoDB)
- Authentication: JSON Web Tokens (JWT)
- Emails: nodemailer
- File uploads: multer / express-fileupload
- Frontend: React (Vite), Tailwind CSS

Prerequisites

- Node.js (>=16) and npm
- MongoDB (local or managed) or a MongoDB connection URI
- Git (recommended)

Setup

1. Clone the repository

PowerShell:

    git clone <repo-url>
    cd "Project-Management-System"

2. Backend setup

    cd Backend
    npm install

Create a copy of your environment file (create a `.env` in `Backend/` based on your own config). See the Environment variables section below.

Optional: create an initial administrator account using the included script:

    node createAdmin.js

3. Frontend setup

Open a new terminal and run:

    cd client
    npm install

During development run the client with the Vite dev server. When building for production, run `npm run build` and serve the built files from your preferred static host or integrate with the backend.

Environment variables

Store environment variables in `Backend/.env`. Common variables used by the backend include:

- PORT — server port (e.g. 5000)
- MONGO_URI — MongoDB connection string
- JWT_SECRET — secret key for signing JWT tokens
- EMAIL_HOST / EMAIL_PORT / EMAIL_USER / EMAIL_PASS — SMTP credentials for outgoing mail
- CLIENT_URL — frontend origin used in CORS or email links

Make sure sensitive secrets are not committed to source control.

Running the application

Backend (development):

    cd Backend
    npm run dev

Backend (production):

    cd Backend
    npm start

Frontend (development):

    cd client
    npm run dev

Frontend (production build):

    cd client
    npm run build

If you prefer to serve the client from the backend in production, build the client and copy the `dist` (or `build`) output into the backend static folder or configure Express to serve that directory.

API documentation

The backend route definitions are in `Backend/Routes/`. Controllers are located in `Backend/controllers/`. Review these files for concrete endpoints and expected payloads. Example route groups include:

- Auth / user routes — `userRoutes.js`, `authController.js`
- Admin — `AdminRoutes.js`, `adminController.js`
- Projects — `projectRoutes.js`, `projectController.js`
- Deadlines — `deadlineRoutes.js`, `deadlineController.js`
- Notifications — `notificationRoutes.js`, `notificationController.js`

Tests & utilities

The `Backend/` folder contains several test and utility scripts (for example `test-student.js`, `test-db.js`, `verify_files.js` under `scripts/` and `createAdmin.js`). These are simple node scripts you can run directly with `node` for quick checks.

Project structure (high level)

- Backend/
  - app.js, server.js — bootstrap and server entry
  - controllers/ — request handlers
  - models/ — Mongoose schemas
  - Routes/ — Express route definitions
  - services/ — business logic and external integrations (email, files)
  - middleware/ — authentication, error handling, validation
  - scripts/ — helper scripts (create admin, debug tools)

- client/
  - src/ — React app source
  - components/ — shared UI components and modal dialogs
  - pages/ — route pages for admin, teacher, student and auth flows
  - lib/axios.js — HTTP client wrapper

Security and best practices

- Never commit `.env` or credentials to the repository.
- Rotate secrets (JWT & email) and set strong passwords.
- Use HTTPS and secure cookie flags in production.
- Add rate limiting and input validation (the backend includes express-rate-limit and basic middleware).

Deployment notes

- Build the frontend (`npm run build` in `client`) and deploy to a static host (Netlify, Vercel, S3) or serve from the backend.
- Host the backend on any Node-compatible host (Heroku, Render, DigitalOcean, Azure). Provide a production MongoDB instance.
- Configure environment variables in your hosting provider.

Contributing

Contributions, bug reports and feature requests are welcome. Suggested workflow:

1. Fork the repository and create a feature branch (feature/short-description)
2. Add tests for new behavior
3. Open a pull request with a clear description of changes

License & contact

Add a LICENSE file if you plan to open-source the project. For internal projects, document ownership and maintainers here.

Maintainers

- Project maintainer: Add your contact or team email here


Thank you for using the Project Management System. If you need anything else, open an issue or contact the maintainers.
