# Lab 4: Secure Connect and Communication Platform

**Name:** Harsh  
**Roll Number:** 2501060217  
**Course:** Web Dev III  
**Assignment:** Lab 4 (Unit 4)  

---

## 📌 About This Project
This project is a secure, real-time backend application built from scratch using Node.js and Express. It demonstrates core backend security concepts, including user authentication, password hashing, JWT token management, protected API routes, and real-time bidirectional communication using Socket.IO.

## ✨ Key Features
- **Secure Authentication:** User signup and login with `bcrypt` password hashing.
- **JWT Protection:** Stateless session management using JSON Web Tokens.
- **Secure Notes API:** Protected CRUD operations that only allow users to access their own notes.
- **Real-Time Chat:** Live messaging functionality using Socket.IO.
- **Event-Driven Logging:** Uses Node.js `EventEmitter` to log key actions (like new users or new notes) directly to the server console.

---

## 🚀 How to Run the Project

1. **Install Dependencies:**  
   Open your terminal in the project folder and run:
   ```bash
   npm install

2. Set Up Environment Variables:
   PORT=5000
   MONGO_URI=mongodb://localhost:27017/secure_connect
   JWT_SECRET=super_secret_lab_key_2024

3. Start the server
    node server.js

📸 Expected Outputs
Fig 1: Signup and Login
User registration and successful JWT token generation.
(Insert your Postman screenshot of the login response here)
Fig 2: Protected Notes API
API is blocked without a token, but successfully creates a note when a valid JWT is provided.
(Insert your Postman screenshot of the note creation response here)
Fig 3: Real-Time Chat & Event Logging
Live chat functionality and server-side event logging.
(Insert your VS Code terminal screenshot showing the [general] Name: Message log here)
🛠️ Technologies Used
Node.js & Express.js
MongoDB & Mongoose
JSON Web Token (JWT) & bcrypt
Socket.IO
dotenv & Node.js EventEmitter