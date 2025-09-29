# Authentication API Documentation

## Overview

This documentation covers the authentication endpoints for the Neighborhood Assistance Board platform. These endpoints handle user registration, login, logout, and password management functionality.

**Base URL**: `http://localhost:8000/api/`

**Authentication Method**: Token-based authentication

---

## Table of Contents

1. [User Registration](#1-user-registration)
2. [Check Email/Phone Availability](#2-check-emailphone-availability)
3. [User Login](#3-user-login)
4. [User Logout](#4-user-logout)
5. [Password Reset Flow](#5-password-reset-flow)
6. [Error Handling](#error-handling)
7. [Common Use Cases](#common-use-cases)

---

## 1. User Registration

### Endpoint
```
POST /api/auth/register/
```

### Authentication Required
No

### Description
Creates a new user account in the system.

### Request Headers
```
Content-Type: application/json
```

### Request Body
```json
{
  "name": "John",
  "surname": "Doe",
  "username": "johndoe",
  "email": "john.doe@example.com",
  "phone_number": "1234567890",
  "password": "SecurePass123!",
  "confirm_password": "SecurePass123!"
}
```

### Field Requirements

| Field | Type | Required | Constraints |
|-------|------|----------|-------------|
| `name` | string | Yes | Max 255 characters |
| `surname` | string | Yes | Max 255 characters |
| `username` | string | Yes | Unique, max 255 characters |
| `email` | string | Yes | Valid email format, unique |
| `phone_number` | string | Yes | Valid phone format (10-15 digits) |
| `password` | string | Yes | Min 8 chars, must include: uppercase, lowercase, number, special character |
| `confirm_password` | string | Yes | Must match password |

### Password Requirements
- Minimum 8 characters
- At least one uppercase letter (A-Z)
- At least one lowercase letter (a-z)
- At least one digit (0-9)
- At least one special character (!@#$%^&*(),.?":{}|<>)

### Success Response

**Status Code**: `201 Created`

```json
{
  "status": "success",
  "message": "Registration successful. Please log in to continue.",
  "data": {
    "user_id": 1,
    "name": "John",
    "email": "john.doe@example.com"
  }
}
```

### Error Responses

**Status Code**: `400 Bad Request`

**Scenario 1: Passwords don't match**
```json
{
  "status": "error",
  "message": "Registration failed.",
  "data": {
    "confirm_password": ["Passwords do not match."]
  }
}
```

**Scenario 2: Email already exists**
```json
{
  "status": "error",
  "message": "Registration failed.",
  "data": {
    "email": ["This email is already taken."]
  }
}
```

**Scenario 3: Weak password**
```json
{
  "status": "error",
  "message": "Registration failed.",
  "data": {
    "password": [
      "Password must be at least 8 characters long and include uppercase, lowercase, number, and special character."
    ]
  }
}
```

**Scenario 4: Invalid phone number**
```json
{
  "status": "error",
  "message": "Registration failed.",
  "data": {
    "phone_number": ["Invalid phone number format."]
  }
}
```

---

## 2. Check Email/Phone Availability

### Endpoint
```
GET /api/auth/check-availability/
```

### Authentication Required
No

### Description
Checks if an email or phone number is available for registration. Use this endpoint to provide real-time feedback to users during registration.

### Query Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `email` | string | No* | Email address to check |
| `phone_number` | string | No* | Phone number to check |

*At least one parameter must be provided

### Example Requests

**Check email availability:**
```
GET /api/auth/check-availability/?email=john.doe@example.com
```

**Check phone availability:**
```
GET /api/auth/check-availability/?phone_number=1234567890
```

### Success Responses

**Status Code**: `200 OK`

**Email is available:**
```json
{
  "status": "success",
  "message": "This email is available for registration.",
  "data": {
    "available": true
  }
}
```

**Email is taken:**
```json
{
  "status": "error",
  "message": "This email is already associated with an existing account.",
  "data": {
    "available": false
  }
}
```

### Error Response

**Status Code**: `400 Bad Request`

**No parameters provided:**
```json
{
  "status": "error",
  "message": "Please provide either email or phone_number parameter."
}
```

---

## 3. User Login

### Endpoint
```
POST /api/auth/login/
```

### Authentication Required
No

### Description
Authenticates a user and returns an authentication token.

### Request Headers
```
Content-Type: application/json
```

### Request Body
```json
{
  "email": "john.doe@example.com",
  "password": "SecurePass123!"
}
```

### Field Requirements

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `email` | string | Yes | User's registered email |
| `password` | string | Yes | User's password |

### Success Response

**Status Code**: `200 OK`

```json
{
  "status": "success",
  "message": "Login successful.",
  "data": {
    "token": "9944b09199c62bcf9418ad846dd0e4bbdfc6ee4b",
    "user_id": 1
  }
}
```

**Important**: Store the `token` value securely. You'll need to include it in the `Authorization` header for all authenticated requests.

### Error Responses

**Status Code**: `400 Bad Request`

**Missing credentials:**
```json
{
  "status": "error",
  "message": "Please provide both email and password."
}
```

**Status Code**: `401 Unauthorized`

**Invalid credentials:**
```json
{
  "status": "error",
  "message": "Invalid credentials."
}
```

**Account deactivated:**
```json
{
  "status": "error",
  "message": "Account is deactivated."
}
```

---

## 4. User Logout

### Endpoint
```
POST /api/auth/logout/
```

### Authentication Required
Yes

### Description
Logs out the current user by deleting their authentication token.

### Request Headers
```
Content-Type: application/json
Authorization: Token 9944b09199c62bcf9418ad846dd0e4bbdfc6ee4b
```

### Request Body
No body required

### Success Response

**Status Code**: `200 OK`

```json
{
  "status": "success",
  "message": "Logout successful."
}
```

### Error Response

**Status Code**: `401 Unauthorized`

**Missing or invalid token:**
```json
{
  "status": "error",
  "message": "Authentication credentials were not provided."
}
```

---

## 5. Password Reset Flow

The password reset process consists of three steps:

### Step 1: Request Password Reset

#### Endpoint
```
POST /api/auth/request-reset/
```

#### Authentication Required
No

#### Description
Initiates the password reset process. In production, this sends an email with a reset link. In development mode, the token is returned in the response.

#### Request Body
```json
{
  "email": "john.doe@example.com"
}
```

#### Success Response

**Status Code**: `200 OK`

```json
{
  "status": "success",
  "message": "If your email exists in our system, you will receive a password reset link shortly."
}
```

**Development Mode Only** (when `DEBUG=True`):
```json
{
  "status": "success",
  "message": "If your email exists in our system, you will receive a password reset link shortly.",
  "data": {
    "token": "abc123xyz789resettoken456def"
  }
}
```

#### Error Response

**Status Code**: `400 Bad Request`

```json
{
  "status": "error",
  "message": "Invalid email format.",
  "data": {
    "email": ["Enter a valid email address."]
  }
}
```

---

### Step 2: Verify Reset Token

#### Endpoint
```
GET /api/auth/verify-token/{token}/
```

#### Authentication Required
No

#### Description
Verifies if a password reset token is valid and not expired. Tokens are valid for 24 hours.

#### URL Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `token` | string | Yes | Reset token from Step 1 |

#### Example Request
```
GET /api/auth/verify-token/abc123xyz789resettoken456def/
```

#### Success Response

**Status Code**: `200 OK`

```json
{
  "status": "success",
  "message": "Token is valid.",
  "data": {
    "email": "john.doe@example.com",
    "token_expiry": "2025-05-16T14:00:00Z"
  }
}
```

#### Error Response

**Status Code**: `400 Bad Request`

**Invalid or expired token:**
```json
{
  "status": "error",
  "message": "Invalid or expired token. Please request a new password reset link."
}
```

---

### Step 3: Reset Password

#### Endpoint
```
POST /api/auth/reset-password/
```

#### Authentication Required
No

#### Description
Resets the user's password using a valid reset token.

#### Request Body
```json
{
  "token": "abc123xyz789resettoken456def",
  "new_password": "NewSecurePass456!",
  "confirm_password": "NewSecurePass456!"
}
```

#### Field Requirements

| Field | Type | Required | Constraints |
|-------|------|----------|-------------|
| `token` | string | Yes | Valid reset token |
| `new_password` | string | Yes | Same requirements as registration password |
| `confirm_password` | string | Yes | Must match new_password |

#### Success Response

**Status Code**: `200 OK`

```json
{
  "status": "success",
  "message": "Password has been reset successfully. You can now log in with your new password."
}
```

#### Error Responses

**Status Code**: `400 Bad Request`

**Passwords don't match:**
```json
{
  "status": "error",
  "message": "Invalid data provided.",
  "data": {
    "confirm_password": ["Passwords do not match."]
  }
}
```

**Weak password:**
```json
{
  "status": "error",
  "message": "Invalid data provided.",
  "data": {
    "new_password": [
      "Password must be at least 8 characters long and include uppercase, lowercase, number, and special character."
    ]
  }
}
```

**Invalid or expired token:**
```json
{
  "status": "error",
  "message": "Invalid or expired token. Please request a new password reset link."
}
```

---

## Error Handling

### Standard Error Response Format

All error responses follow this structure:

```json
{
  "status": "error",
  "message": "Human-readable error description",
  "data": {
    "field_name": ["Specific error for this field"]
  }
}
```

### Common HTTP Status Codes

| Code | Meaning | When It Occurs |
|------|---------|----------------|
| `200` | OK | Successful request |
| `201` | Created | Successful registration |
| `400` | Bad Request | Validation error, missing required fields |
| `401` | Unauthorized | Invalid credentials, missing auth token |
| `500` | Internal Server Error | Server-side error |

---

## Common Use Cases

### Use Case 1: User Registration Flow

```javascript
// 1. Check if email is available (optional but recommended)
const checkEmail = async (email) => {
  const response = await fetch(
    `http://localhost:8000/api/auth/check-availability/?email=${email}`
  );
  const data = await response.json();
  return data.data.available;
};

// 2. Register the user
const register = async (userData) => {
  const response = await fetch('http://localhost:8000/api/auth/register/', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
    },
    body: JSON.stringify({
      name: userData.name,
      surname: userData.surname,
      username: userData.username,
      email: userData.email,
      phone_number: userData.phoneNumber,
      password: userData.password,
      confirm_password: userData.confirmPassword
    })
  });
  
  const data = await response.json();
  
  if (data.status === 'success') {
    // Registration successful, redirect to login
    console.log('User registered:', data.data);
    return { success: true, data: data.data };
  } else {
    // Show validation errors
    console.error('Registration errors:', data.data);
    return { success: false, errors: data.data };
  }
};
```

---

### Use Case 2: User Login Flow

```javascript
const login = async (email, password) => {
  const response = await fetch('http://localhost:8000/api/auth/login/', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
    },
    body: JSON.stringify({ email, password })
  });
  
  const data = await response.json();
  
  if (data.status === 'success') {
    // Store token securely
    localStorage.setItem('authToken', data.data.token);
    localStorage.setItem('userId', data.data.user_id);
    
    console.log('Login successful');
    return { success: true, token: data.data.token, userId: data.data.user_id };
  } else {
    // Show error message
    console.error('Login failed:', data.message);
    return { success: false, message: data.message };
  }
};

// Making authenticated requests after login
const makeAuthenticatedRequest = async (endpoint) => {
  const token = localStorage.getItem('authToken');
  
  const response = await fetch(`http://localhost:8000/api/${endpoint}`, {
    method: 'GET',
    headers: {
      'Authorization': `Token ${token}`,
      'Content-Type': 'application/json'
    }
  });
  
  return await response.json();
};
```

---

### Use Case 3: Password Reset Flow

```javascript
// Step 1: Request password reset
const requestPasswordReset = async (email) => {
  const response = await fetch('http://localhost:8000/api/auth/request-reset/', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
    },
    body: JSON.stringify({ email })
  });
  
  const data = await response.json();
  console.log(data.message);
  
  // In development mode, you'll get the token in the response
  if (data.data && data.data.token) {
    return data.data.token;
  }
};

// Step 2: Verify the token (optional, useful for UX)
const verifyResetToken = async (token) => {
  const response = await fetch(
    `http://localhost:8000/api/auth/verify-token/${token}/`
  );
  
  const data = await response.json();
  return data.status === 'success';
};

// Step 3: Reset the password
const resetPassword = async (token, newPassword, confirmPassword) => {
  const response = await fetch('http://localhost:8000/api/auth/reset-password/', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
    },
    body: JSON.stringify({
      token,
      new_password: newPassword,
      confirm_password: confirmPassword
    })
  });
  
  const data = await response.json();
  
  if (data.status === 'success') {
    console.log('Password reset successful');
    return { success: true };
  } else {
    console.error('Password reset failed:', data.data);
    return { success: false, errors: data.data };
  }
};
```

---

### Use Case 4: Logout

```javascript
const logout = async () => {
  const token = localStorage.getItem('authToken');
  
  const response = await fetch('http://localhost:8000/api/auth/logout/', {
    method: 'POST',
    headers: {
      'Authorization': `Token ${token}`,
      'Content-Type': 'application/json'
    }
  });
  
  const data = await response.json();
  
  if (data.status === 'success') {
    // Clear stored credentials
    localStorage.removeItem('authToken');
    localStorage.removeItem('userId');
    
    console.log('Logout successful');
    return { success: true };
  }
};
```

---

## Testing Tips

### Using cURL

**Register a user:**
```bash
curl -X POST http://localhost:8000/api/auth/register/ \
  -H "Content-Type: application/json" \
  -d '{
    "name": "John",
    "surname": "Doe",
    "username": "johndoe",
    "email": "john.doe@example.com",
    "phone_number": "1234567890",
    "password": "SecurePass123!",
    "confirm_password": "SecurePass123!"
  }'
```

**Login:**
```bash
curl -X POST http://localhost:8000/api/auth/login/ \
  -H "Content-Type: application/json" \
  -d '{
    "email": "john.doe@example.com",
    "password": "SecurePass123!"
  }'
```

**Make authenticated request:**
```bash
curl -X GET http://localhost:8000/api/users/1/ \
  -H "Authorization: Token YOUR_TOKEN_HERE"
```

---

## Important Notes

1. **Token Storage**: Store authentication tokens securely. For web applications, consider using httpOnly cookies or secure storage mechanisms. For mobile apps, use platform-specific secure storage (Keychain on iOS, Keystore on Android).

2. **Token Lifetime**: Tokens do not expire by default. Implement token rotation or refresh mechanisms if needed for your application.

3. **CORS**: The backend is configured to accept requests from `http://localhost:5173` (Vite default) and the production server. If you're running on a different port, you may need to update CORS settings.

4. **Password Security**: Never store passwords in plain text. Always use the provided password validation before submission.

5. **Email Enumeration**: The availability check endpoint can be used to determine if an email exists in the system. This is by design for UX purposes, but be aware of potential privacy implications.

6. **Development vs Production**: In development mode (`DEBUG=True`), password reset tokens are returned in API responses. In production, these should only be sent via email.

---

## Support

If you encounter any issues or have questions:

1. Check that your request format matches the examples exactly
2. Verify that you're using the correct HTTP method (GET, POST, etc.)
3. Ensure Content-Type header is set to `application/json` for POST requests
4. Check the Django server logs for detailed error information
5. Contact the backend team with specific error messages and request details