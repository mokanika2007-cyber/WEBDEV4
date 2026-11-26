# Assignment 4 – Secure Notes API & Real-Time Chat System

## 📌 Project Overview

This project is a backend application developed using Node.js, Express.js, MongoDB and Socket.IO.

It provides secure user authentication, protected notes management and real-time communication using WebSockets.

## 🚀 Technologies Used

- Node.js
- Express.js
- MongoDB
- Mongoose
- JWT (JSON Web Token)
- bcryptjs
- Socket.IO
- CORS
- Postman / API testing tool

## ✨ Features

1. User Registration
2. User Login and Authentication
3. Password Hashing using bcrypt
4. JWT-based Authentication
5. Create Secure Notes
6. Fetch User Notes
7. Protected API Routes
8. Real-Time Communication using Socket.IO
9. Room-based Chat Functionality
10. Socket Authentication using JWT

## 📂 Project Structure

```text
Assignment-4/
│
├── routes/
│   ├── auth.js
│   └── notes.js
│
├── models/
│
├── middleware/
│
├── server.js
├── package.json
├── .env
└── README.md
```

*Note: Adjust the folder structure above if your actual project has different folders.*

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### 2. Open Project Directory

```bash
cd Assignment-4
```

### 3. Install Dependencies

```bash
npm install
```

### 4. Configure Environment Variables

Create a `.env` file:

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key
```

### 5. Start the Server

```bash
node server.js
```

Server URL:

```text
http://localhost:5000
```

## 🧪 API Testing

The following API endpoints were tested:

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/auth/signup` | Register user |
| POST | `/api/auth/login` | Login user |
| POST | `/api/notes` | Create a note |
| GET | `/api/notes` | Fetch notes |

## 📸 Screenshots & Practical Evidence

All screenshots related to project development, API testing, authentication and real-time communication are attached below.

### 1. User Registration

![User Registration](screenshots/ss1.png)

### 2. User Login and JWT Generation

![User Login](screenshots/ss2.png)

### 3. Notes Creation API

![Create Note](screenshots/ss3.png)

### 4. Fetch Notes API

![Fetch Notes](screenshots/ss4.png)

### 5. Socket.IO Connection

![Socket Connection](screenshots/ss5.png)

### 6. Real-Time Chat Event

![Chat Message](screenshots/ss6.png)

### 7. Server Terminal Output

![Server Terminal](screenshots/ss7.png)

## 🎯 Learning Outcomes

- Understanding REST APIs.
- Implementing authentication and authorization.
- Working with MongoDB and Mongoose.
- Implementing real-time communication.
- Understanding WebSocket connections.
- Testing APIs using Postman.

## 👨‍💻 Project Information

**Assignment:** Assignment 4  
**Project:** Secure Notes API & Real-Time Chat System  
**Technology:** Node.js, Express.js, MongoDB and Socket.IO

---

*Developed as part of the practical assignment to understand backend development, secure authentication and real-time communication.*