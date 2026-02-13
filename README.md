# Silent Server Assignment — Fixed Authentication Flow

## Overview

This project is a backend authentication system built using **Node.js**, **Express**, **JWT**, and **cookie-based session handling**.
The original assignment contained multiple intentional bugs across the authentication flow. These bugs were identified, analyzed, and fixed to make the complete authentication lifecycle work correctly.

The system now supports:

* Login with email and password
* OTP verification with session handling
* JWT token generation
* Access to protected routes using JWT
* Proper middleware flow and error handling

---

## Tech Stack

* Node.js
* Express.js
* JSON Web Tokens (JWT)
* Cookie Parser
* Crypto module
* Environment variables (dotenv)

---

## Authentication Flow

The system follows this authentication sequence:

1. **Login**

   * Endpoint: `POST /auth/login`
   * Generates login session and OTP
   * Stores session and OTP in memory

2. **OTP Verification**

   * Endpoint: `POST /auth/verify-otp`
   * Verifies OTP
   * Sets session cookie (`session_token`)

3. **Token Generation**

   * Endpoint: `POST /auth/token`
   * Reads session cookie
   * Generates JWT access token

4. **Protected Route Access**

   * Endpoint: `GET /protected`
   * Requires JWT in Authorization header
   * Returns protected data and success flag

---

## Bugs Found and Fixes Applied

### 1. Logger Middleware Hanging Requests

**Problem:**
Middleware did not call `next()`, causing requests to hang forever.

**Fix:**
Added:

```js
next();
```

---

### 2. OTP Verification Failing Due to Type Mismatch

**Problem:**
OTP stored as string but compared using `parseInt()`.

**Broken code:**

```js
if (parseInt(otp) !== otpStore[loginSessionId])
```

**Fix:**

```js
if (otp !== otpStore[loginSessionId])
```

---

### 3. Token Endpoint Reading Wrong Source

**Problem:**
Token endpoint read Authorization header instead of session cookie.

**Fix:**

```js
const sessionId = req.cookies.session_token;
```

---

### 4. Auth Middleware Not Calling next()

**Problem:**
Middleware verified token but never passed control to next handler.

**Fix:**

```js
next();
```

---

### 5. Silent Failure in Token Generator

**Problem:**
Empty catch block swallowed errors silently.

**Fix:**

```js
catch (error) {
  console.error(error);
  throw error;
}
```

---

### 6. OTP Not Visible in Logs

**Problem:**
OTP was generated but not printed.

**Fix:**

```js
console.log(`[OTP] Session ${loginSessionId} generated with OTP: ${otp}`);
```

---

## Environment Setup

Create a `.env` file in root:

```
PORT=3000
JWT_SECRET=your_secret_key
APPLICATION_SECRET=your_application_secret
```

---

## Installation

Install dependencies:

```bash
npm install
```

Run server:

```bash
npm run dev
```

Server runs at:

```
http://localhost:3000
```

---

## API Endpoints

### Login

```
POST /auth/login
```

Body:

```json
{
  "email": "your@email.com",
  "password": "password123"
}
```

---

### Verify OTP

```
POST /auth/verify-otp
```

Body:

```json
{
  "loginSessionId": "session_id",
  "otp": "otp_from_console"
}
```

---

### Generate Token

```
POST /auth/token
```

Requires session cookie.

---

### Protected Route

```
GET /protected
```

Header:

```
Authorization: Bearer YOUR_JWT_TOKEN
```

---

## Expected Final Output

Successful request to protected route returns:

```json
{
  "message": "Access granted",
  "user": {...},
  "success_flag": "FLAG-XXXXXXXX"
}
```

---

## Security Improvements Implemented

* Proper JWT verification
* Secure cookie handling
* Correct middleware flow
* Proper error handling
* No silent failures
* Correct session validation

---

## Author

Akash Raina

GitHub: https://github.com/Champion7771

---

## Submission

This repository contains:

* Fixed authentication implementation
* Proper middleware flow
* Working JWT authentication
* output.txt with successful request logs

Assignment successfully completed.
