# API Documentation

This document describes the API endpoints for the Network Programming project server.

## Authentication Endpoints

### 1. User Registration
Register a new user in the system.

- **Endpoint**: `/api/register`
- **Method**: `POST`
- **Content-Type**: `application/json`

#### Request Body
| Field | Type | Description |
| :--- | :--- | :--- |
| `username` | `String` | Unique username for the account |
| `password` | `String` | User's password (will be hashed using Argon2id) |
| `dob` | `String` | Date of Birth (e.g., "YYYY-MM-DD") |

**Example Request:**
```json
{
  "username": "johndoe",
  "password": "securepassword123",
  "dob": "1990-01-01"
}
```

#### Responses
- **200 OK**: Registration successful.
  ```json
  {
    "status": "success",
    "message": "Registration successful"
  }
  ```
- **400 Bad Request**: Registration failed (e.g., username already exists).
  ```json
  {
    "status": "error",
    "message": "Registration failed. Username might already exist."
  }
  ```
- **405 Method Not Allowed**: Method other than POST was used.
  ```json
  {
    "error": "Method Not Allowed"
  }
  ```
- **500 Internal Server Error**: Unexpected server-side error.
  ```json
  {
    "error": "Internal Server Error"
  }
  ```

---

### 2. User Login
Authenticate a user and start a session.

- **Endpoint**: `/api/login`
- **Method**: `POST`
- **Content-Type**: `application/json`

#### Request Body
| Field | Type | Description |
| :--- | :--- | :--- |
| `username` | `String` | The account username |
| `password` | `String` | The account password |

**Example Request:**
```json
{
  "username": "johndoe",
  "password": "securepassword123"
}
```

#### Responses
- **200 OK**: Authentication successful.
  ```json
  {
    "status": "success",
    "message": "Login successful"
  }
  ```
- **401 Unauthorized**: Invalid credentials.
  ```json
  {
    "status": "error",
    "message": "Invalid username or password"
  }
  ```
- **405 Method Not Allowed**: Method other than POST was used.
  ```json
  {
    "error": "Method Not Allowed"
  }
  ```
- **500 Internal Server Error**: Unexpected server-side error.
  ```json
  {
    "error": "Internal Server Error"
  }
  ```

## Security Note
Passwords are hashed using **Argon2id** (iterations=10, memory=65536 KB, parallelism=1) before being stored in the database.
