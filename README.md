# 🥛 Daily Needs Store Admin Panel — Backend

A Node.js + Express + MongoDB backend for managing a dairy store's inventory.  
Includes authentication (JWT) and product management APIs.

---

## 📌 Features
- **Super Admin authentication** (Register / Login)
- **JWT token protection** for product routes
- **Product management** (Add, Update, Delete, List)
- **Stock status** auto-updates based on quantity
- **MongoDB** (Mongoose) as database

---

## ⚙️ Tech Stack
- **Backend**: Node.js, Express.js
- **Database**: MongoDB (Mongoose)
- **Auth**: JWT + bcrypt
- **Testing**: Postman

---

## 🚀 Getting Started

## Backend Run on -- http://localhost:5000

🔑 Authentication
All product routes require a valid JWT token.
Obtain a token by logging in (/api/auth/login).

Header Format: Authorization: Bearer <your_token_here>

📡 API Endpoints
Auth Routes
Base URL: /api/auth

1️⃣ Register Super Admin
POST- http://localhost:5000/api/auth/register
{
  "name": "Admin Name",
  "email": "admin@example.com",
  "password": "yourpassword"
}

Response - 
{
  "user": { "id": "64f123...", "name": "Admin Name", "email": "admin@example.com" },
  "token": "eyJhbGciOiJIUzI1NiIs..."
}

2️⃣ Login Super Admin
POST- http://localhost:5000/api/auth/login
{
  "email": "admin@example.com",
  "password": "yourpassword"
}

Response -
{
  "user": { "id": "64f123...", "name": "Admin Name", "email": "admin@example.com" },
  "token": "eyJhbGciOiJIUzI1NiIs..."
}

Product Routes (Protected)
Base URL: http://localhost:5000/api/products
⚠ Requires JWT token in Authorization header.

3️⃣ Get All Products
GET- http://localhost:5000/api/products
Headers -
Authorization: Bearer <token>

Response - 
{
  "products": [
    {
      "_id": "64f456...",
      "name": "Milk",
      "category": "Dairy",
      "price": 60,
      "quantity": 10,
      "status": "In Stock"
    }
  ],
  "meta": {
    "totalItems": 1,
    "lowStockItems": 0,
    "totalInventoryValue": 600
  }
}

4️⃣ Add New Product
POST- http://localhost:5000/api/products
{
  "name": "Milk",
  "category": "Dairy",
  "price": 60,
  "quantity": 5
}

6️⃣ Delete Product
DELETE- http://localhost:5000/api/products/:id

🧪 Testing with Postman
Register/Login to get token.

Copy the token from the response.

In Postman, go to Authorization → Bearer Token and paste your token.

Test product routes.

📂 Project Structure :
backend/
│── config/        # DB connection
│── controllers/   # Route logic
│── middleware/    # JWT auth middleware
│── models/        # Mongoose models
│── routes/        # API routes
│── server.js      # Main entry point
│── .env           # Environment variables 


