# DocuSecure – Document Access Control System

## Project Overview

DocuSecure is a secure document management and access control system developed using Node.js, Express.js and MongoDB.

It allows users to request access to documents and enables administrators to approve or reject those requests.

The system protects documents using JWT authentication and role-based access control.

## Features

- User Registration and Login
- JWT Authentication
- Admin and User Roles
- Secure Document Upload
- Document Management
- User Access Requests
- Admin Approval and Rejection
- Protected Document Downloads
- Profile Management
- Password Management
- File Type Validation
- Maximum File Size: 10 MB

## Technologies Used

- Node.js
- Express.js
- MongoDB
- Mongoose
- JWT
- bcryptjs
- Multer
- CORS
- dotenv

## File Upload Restrictions

Supported formats:
- PDF
- DOC
- DOCX
- PPT
- PPTX

Maximum file size: 10 MB.

## Installation and Setup

### 1. Clone Repository

```bash
git clone https://github.com/Sundaresan7818/-Document-Control-backend-.git
```

### 2. Navigate to Project

```bash
cd -Document-Control-backend-
```

### 3. Install Dependencies

```bash
npm install
```

### 4. Configure Environment Variables

Create a `.env` file in the backend root directory.

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key
```

Replace the example values with your actual credentials.

Never upload your `.env` file to GitHub.

### 5. Start the Server

```bash
npm run dev
```

For production:

```bash
npm start
```

## Security Features

- JWT-based authentication
- Password hashing
- Role-based access control
- Protected API routes
- Secure document downloads
- Admin-controlled document approval
- File upload validation

## Live Backend

https://document-control-backend-1v36.onrender.com

## GitHub Repository

https://github.com/Sundaresan7818/-Document-Control-backend-

## Future Enhancements

- Swagger API Documentation
- Email Notifications
- Advanced Audit Logging
- Security Monitoring

## Project Information

**Project Name:** DocuSecure – Document Access Control System

**Project:** FSD-16

**Backend:** Node.js, Express.js and MongoDB