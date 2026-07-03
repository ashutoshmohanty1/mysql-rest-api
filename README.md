# MySQL REST API CRUD Application

A RESTful API built with **Node.js**, **Express.js**, and **MySQL** that performs complete CRUD (Create, Read, Update, Delete) operations for user management.

---

## 📌 Features

- ➕ Create a new user
- 📄 Retrieve all users
- 🔍 Retrieve a user by ID
- ✏️ Update user information
- ❌ Delete a user
- 🔗 MySQL database integration
- ⚙️ Environment variable configuration using dotenv
- 🌐 RESTful API architecture
- 🧪 API testing with Postman

---

## 🛠️ Tech Stack

- **Backend:** Node.js, Express.js
- **Database:** MySQL
- **Packages:**
  - express
  - mysql2
  - dotenv
  - cors
  - nodemon

---

## 📁 Project Structure

```
mysql-rest-api/
│
├── config/
│   └── db.js
│
├── controllers/
│   └── userController.js
│
├── routes/
│   └── userRoutes.js
│
├── .env
├── .gitignore
├── app.js
├── package.json
├── package-lock.json
└── README.md
```

---

## ⚙️ Installation

### Clone the repository

```bash
git clone https://github.com/ashutoshmohanty1/mysql-rest-api.git
```

### Navigate to the project

```bash
cd mysql-rest-api
```

### Install dependencies

```bash
npm install
```

### Create a `.env` file

```env
PORT=5000

DB_HOST=localhost
DB_USER=root
DB_PASSWORD=your_mysql_password
DB_NAME=user_api
```

### Start the development server

```bash
npm run dev
```

---

## 🗄️ Database Setup

Create the database:

```sql
CREATE DATABASE user_api;
```

Select the database:

```sql
USE user_api;
```

Create the users table:

```sql
CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    age INT NOT NULL
);
```

---

## 🚀 API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/users` | Create a new user |
| GET | `/api/users` | Get all users |
| GET | `/api/users/:id` | Get a user by ID |
| PUT | `/api/users/:id` | Update a user |
| DELETE | `/api/users/:id` | Delete a user |

---

## 📥 Sample Request

### POST `/api/users`

```json
{
  "name": "Ashutosh",
  "email": "ashu@gmail.com",
  "age": 23
}
```

### Success Response

```json
{
  "success": true,
  "message": "User created successfully",
  "userId": 1
}
```

---

## 🧪 Testing

All API endpoints were tested successfully using **Postman**.

---

## 📚 Learning Outcomes

- REST API Development
- Express.js Routing
- MySQL Database Integration
- SQL CRUD Operations
- Environment Variable Management
- Error Handling
- API Testing with Postman

---

## 👨‍💻 Author

**Ashutosh Mohanty**

- GitHub: https://github.com/ashutoshmohanty1

---

## 📄 License

This project is created for learning purposes and internship task submission.