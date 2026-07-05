# Secure Health Vault

Secure Health Vault is a full-stack health record management system designed for patients, doctors, and administrators. It helps users securely upload medical records, manage access permissions, book appointments, track audit activity, and communicate through a simple web interface.

## Features
- Role-based access for patients, doctors, and admins
- Secure upload and management of medical records
- Access sharing and permission control
- Appointment scheduling and management
- Audit logs, notifications, and activity tracking
- Doctor verification workflow for admin approval
- Suggestion box and messaging support

## Tech Stack
- Frontend: React, React Router, Tailwind CSS, Axios
- Backend: Node.js, Express.js, MongoDB, Mongoose, JWT, Multer
- Other: CORS, dotenv, bcryptjs

## Project Structure
- backend/: API server, routes, middleware, models, and utilities
- frontend/: React client application and pages

## Getting Started

### 1. Install dependencies
```bash
cd backend
npm install

cd ../frontend
npm install
```

### 2. Configure environment variables
Create a `.env` file inside the `backend` folder with values such as:
```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key
CLIENT_URL=http://localhost:3000
ADMIN_EMAIL=admin@securehealthvault.com
ADMIN_PASSWORD=Admin@123
```

### 3. Run the application
```bash
cd backend
npm start
```

In a second terminal:
```bash
cd frontend
npm start
```

Then open: http://localhost:3000

## Usage
- Sign up or log in as a patient, doctor, or admin
- Upload and view medical records
- Share records with authorized users
- Manage appointments and access requests
- Review audit logs and notifications from the admin panel

## Notes
Make sure MongoDB is running before starting the backend server.
