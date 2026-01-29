# Secure Authentication System

A full-featured authentication system built with **Google OAuth 2.0** and **Email-based Sign Up / Sign In** with **email verification**.

This project demonstrates secure, real-world authentication flows used in modern web applications.

---

## 🚀 Features

- 🔐 User Sign Up & Sign In (Email + Password)
- 📧 Email Verification via secure token link
- 🔑 Google OAuth 2.0 authentication
- 🍪 JWT-based authentication with HTTP-only cookies
- 🕒 Token expiration & auto-cleanup
- 🛡️ Protected routes middleware
- 🗄️ MongoDB with Mongoose
- 🌐 RESTful API design

---

## 🧠 Authentication Flow

### Email & Password
1. User signs up
2. Verification email is sent
3. User clicks verification link
4. Account gets activated
5. User can sign in

### Google OAuth
1. User signs in with Google
2. Google token is verified on backend
3. User is created (if new) or logged in
4. JWT is issued

---

## 🛠️ Tech Stack

**Backend**
- Node.js
- Express.js
- MongoDB + Mongoose
- JWT
- Google OAuth 2.0

**Frontend**
- React
- Axios

---

## ⚙️ Environment Variables

Create a `.env` file in the root directory:

```env
MONGO_URI=your_mongodb_connection_string
JWT_KEY=your_jwt_secret
VITE_GOOGLE_CLIENT_ID=your_google_client_id
EMAIL_USER=your_email_address
EMAIL_PASS=your_email_password
