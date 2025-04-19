# 🛠️ Backend Repository

Welcome to the backend of our thesis project!  
This repo handles the **server-side logic**, database interactions, and API routes that power our **Online Ordering System for Alas Delis and Spices** 🌶️🍽️

> ⚠️ **Note:** This is a work in progress. Expect updates, changes, and a little bit of chaos during development 😄

---
## 🚀 Features

- 🔐 JWT Authentication
- 📦 CRUD Operations
- 🧠 MVC Design Pattern
- 🛠️ Utility functions like response and error formatting
- 🧪 Tested using Insomnia or Postman
- 🧹 Clear error handling and async support
---

## 🧰 Technologies Used

| Tool               | Purpose                                |
|--------------------|----------------------------------------|
| **Node.js**        | Backend runtime (JavaScript server)    |
| **Express.js**     | Web framework for Node.js              |
| **MySQL2**         | Connect and query MySQL database       |
| **Git**            | Version control                        |
| **Insomnia**       | API testing tool                       |
| **VS Code**        | Code editor                            |

---
---

## 📁 Folder Structure

```bash
Backend/
├── controllers/       # Handles logic for routes
├── models/            # Database queries
├── routes/            # Route declarations
├── middlewares/       # Auth, error handling, response helpers
├── config/            # DB config and dotenv setup
├── utility/           # Extra helper functions
├── .env               # Environment variables
└── server.js          # App entry point
