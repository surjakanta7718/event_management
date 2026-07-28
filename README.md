# Event Management System - Backend

A RESTful backend API for the **Event Management System**, built using **Node.js, Express.js, and MongoDB**. This backend provides authentication, user management, vendor management, event product management, order handling, and admin functionalities.

---

## 🚀 Tech Stack

- Node.js
- Express.js
- MongoDB
- Mongoose
- JWT (JSON Web Token)
- Multer (File Upload)
- bcrypt.js (Password Hashing)
- dotenv
- Express Middleware

---

## 📂 Project Structure

```
backend/
│── config/
│   ├── db.js                 # MongoDB connection
│   └── multer.js             # Multer configuration for file uploads
│
│── controllers/
│   ├── adminController.js    # Admin operations
│   ├── authController.js     # Login & Registration
│   ├── userController.js     # User operations
│   └── vendorController.js   # Vendor operations
│
│── middleware/
│   ├── auth.js               # JWT Authentication Middleware
│   └── errorHandler.js       # Global Error Handler
│
│── models/
│   ├── User.js               # User Schema
│   ├── Product.js            # Event Product Schema
│   └── Order.js              # Order Schema
│
│── routes/
│   ├── auth.js               # Authentication Routes
│   ├── admin.js              # Admin Routes
│   ├── user.js               # User Routes
│   └── vendor.js             # Vendor Routes
│
│── .env.example              # Environment Variables Example
│── package.json
│── package-lock.json
│── server.js                 # Application Entry Point
```

---

# ✨ Features

## Authentication

- User Registration
- User Login
- JWT Authentication
- Password Encryption using bcrypt
- Protected Routes

---

## User Features

- Register Account
- Login
- Browse Event Products
- Place Orders
- View Order History
- Update Profile

---

## Vendor Features

- Vendor Registration
- Add Products/Services
- Update Product Details
- Delete Products
- View Customer Orders
- Manage Product Availability

---

## Admin Features

- Manage Users
- Manage Vendors
- Manage Products
- View All Orders
- Dashboard Statistics
- Remove Users/Vendors

---

## Product Management

- Create Product
- Update Product
- Delete Product
- Fetch All Products
- Fetch Product by ID
- Upload Product Images

---

## Order Management

- Create Order
- Track Orders
- View Order Details
- Order Status Management

---

# Database Models

## User

- Name
- Email
- Password
- Role (Admin/User/Vendor)
- Profile Information

---

## Product

- Product Name
- Description
- Category
- Price
- Image
- Vendor
- Availability

---

## Order

- User
- Ordered Products
- Total Price
- Payment Status
- Order Status
- Date

---

# API Routes

## Authentication

| Method | Endpoint | Description |
|----------|------------|----------------|
| POST | /api/auth/register | Register User |
| POST | /api/auth/login | Login User |

---

## User Routes

| Method | Endpoint | Description |
|----------|------------|----------------|
| GET | /api/user/profile | Get Profile |
| PUT | /api/user/profile | Update Profile |
| POST | /api/user/order | Place Order |
| GET | /api/user/orders | Get User Orders |

---

## Vendor Routes

| Method | Endpoint | Description |
|----------|------------|----------------|
| POST | /api/vendor/product | Add Product |
| GET | /api/vendor/products | View Products |
| PUT | /api/vendor/product/:id | Update Product |
| DELETE | /api/vendor/product/:id | Delete Product |

---

## Admin Routes

| Method | Endpoint | Description |
|----------|------------|----------------|
| GET | /api/admin/users | Get All Users |
| DELETE | /api/admin/user/:id | Delete User |
| GET | /api/admin/vendors | Get All Vendors |
| GET | /api/admin/orders | View All Orders |

---

# Authentication Flow

```
Client
   │
   │ Login/Register
   ▼
Auth Controller
   │
   ▼
Generate JWT Token
   │
   ▼
Client Stores Token
   │
   ▼
Protected API Requests
   │
   ▼
Auth Middleware
   │
   ▼
Requested Controller
```

---

# Installation

## Clone Repository

```bash
git clone https://github.com/yourusername/event-management-system.git
```

---

## Navigate to Backend

```bash
cd backend
```

---

## Install Dependencies

```bash
npm install
```

---

## Create Environment File

Create a `.env` file.

Example:

```env
PORT=5000

MONGO_URI=your_mongodb_connection_string

JWT_SECRET=your_secret_key

NODE_ENV=development
```

---

## Run Server

Development Mode

```bash
npm run dev
```

Production

```bash
npm start
```

---

# Dependencies

- express
- mongoose
- jsonwebtoken
- bcryptjs
- multer
- dotenv
- cors
- nodemon

---

# Middleware Used

- JWT Authentication
- Error Handling Middleware
- File Upload Middleware (Multer)
- JSON Parsing Middleware

---

# Security

- JWT Authentication
- Password Hashing
- Protected Routes
- Environment Variables
- Centralized Error Handling

---

# Future Enhancements

- Payment Gateway Integration
- Email Notifications
- OTP Verification
- Event Ticket Generation
- QR Code Entry Validation
- Real-time Notifications
- Event Analytics Dashboard
- Review & Rating System

---

# Author

Developed using the MERN Stack.

```
Backend:
Node.js • Express.js • MongoDB • JWT • Multer
```

## License

This project is licensed under the MIT License.
