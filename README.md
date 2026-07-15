# Vertexly Backend

A scalable backend application built with Node.js, Express.js, and TypeScript, designed to power modern web applications with secure authentication, API management, database operations, and payment integration.

## Overview

Vertexly Backend provides a robust server-side architecture for handling user authentication, business logic, API services, and database operations. The project follows a modular structure to ensure scalability, maintainability, and performance.

## Features

- User Authentication & Authorization
- RESTful API Development
- JWT-Based Authentication
- Secure Password Hashing
- Database Integration
- Razorpay Payment Integration
- Error Handling & Validation
- Environment-Based Configuration
- Modular Architecture
- TypeScript Support

## Tech Stack

### Backend
- Node.js
- Express.js
- TypeScript

### Database
- MongoDB

### Authentication
- JWT (JSON Web Tokens)
- Bcrypt

### Payment Gateway
- Razorpay

### Tools
- Git
- GitHub
- Postman
- VS Code

## Project Structure

```text
src/
├── controllers/
├── routes/
├── models/
├── middleware/
├── services/
├── utils/
├── config/
└── app.ts
```

### Install Dependencies

```bash
npm install
```

### Configure Environment Variables

Create a `.env` file in the root directory:

```env
PORT=5000

MONGODB_URI=your_database_url

JWT_SECRET=your_jwt_secret

RAZORPAY_KEY_ID=your_key

RAZORPAY_SECRET=your_secret
```

### Run Development Server

```bash
npm run dev
```

### Build the Project

```bash
npm run build
```

### Start Production Server

```bash
npm start
```

## API Capabilities

- User Registration
- User Login
- Authentication & Authorization
- Profile Management
- Payment Processing
- Database Operations

## Security Features

- Password Hashing with Bcrypt
- JWT Authentication
- Protected Routes
- Secure Environment Variables
- Input Validation

## Future Enhancements

- Role-Based Access Control (RBAC)
- API Rate Limiting
- Docker Support
- Automated Testing
- CI/CD Integration
- Cloud Deployment

## Author

**Vidya Bag**

## License

This project is developed for learning, portfolio, and educational purposes.
