# Authentication API - Quick Guide

**Base URL:** `http://localhost:8000/api/`
**Auth:** Token-based

---

## Endpoints

### 1. Register
```
POST /auth/register/
```
Create user.

**Body:**
```json
{
  "name": "John",
  "surname": "Doe",
  "username": "johndoe",
  "email": "john@example.com",
  "phone_number": "1234567890",
  "password": "Pass123!",
  "confirm_password": "Pass123!"
}
```
- Password: min 8 chars, upper + lower + number + special
- Unique username, email, phone

**Response:** `201 Created`
```json
{"status": "success", "user_id": 1}
```

---

### 2. Check Email/Phone
```
GET /auth/check-availability/?email=john@example.com&phone=1234567890
```
**Response:**
```json
{"email": true, "phone": false}
```

---

### 3. Login
```
POST /auth/login/
```
**Body:** `{ "username": "johndoe", "password": "Pass123!" }`

**Response:**
```json
{"token": "abc123xyz"}
```

---

### 4. Logout
```
POST /auth/logout/
```
Header: `Authorization: Token <token>`

**Response:** `204 No Content`

---

### 5. Password Reset
- **Request Reset:** `POST /auth/password-reset/request/` `{ "email": "john@example.com" }`
- **Confirm Reset:** `POST /auth/password-reset/confirm/` `{ "token": "reset_token", "new_password": "Pass123!" }`

---

## Errors
- `400` Bad request (invalid data)
- `401` Unauthorized (invalid token)
- `404` Not found (user or token invalid)

---

## Typical Flow
1. Register → Verify email/phone
2. Login → Get token
3. Use token for protected endpoints
4. Logout when done
