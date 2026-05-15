# 🚀 ChatApp API Documentation

Welcome to the API documentation for the Network Programming project. This server handles user authentication and chat functionalities.

---

## 🛠 Project Configuration

The server uses a `.env` file for database configuration. Ensure you have the following variables set:

```env
DB_URL=jdbc:mysql://your-host:3306/roacqgfa_ltm
DB_USER=your-username
DB_PASSWORD=your-password
```

---

## 🔐 Authentication Endpoints

### 1. User Registration
Creates a new user account.

- **Endpoint**: `/api/register`
- **Method**: `POST`
- **Content-Type**: `application/json`

#### Request Body
| Field | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `username` | `String` | Yes | Unique username (max 50 chars) |
| `password` | `String` | Yes | User's password (will be hashed with Argon2id) |
| `email` | `String` | Yes | Unique email address (max 100 chars) |

**Example Request:**
```json
{
  "username": "alice",
  "password": "secure_password_123",
  "email": "alice@example.com"
}
```

#### Responses
| Status Code | Description | Example Body |
| :--- | :--- | :--- |
| `200 OK` | Registration successful | `{"status": "success", "message": "Registration successful"}` |
| `400 Bad Request` | Username or Email exists | `{"status": "error", "message": "Registration failed. Username or Email might already exist."}` |
| `405 Method Not Allowed` | Only POST is allowed | `{"error": "Method Not Allowed"}` |
| `500 Internal Error` | Server-side issue | `{"error": "Internal Server Error"}` |

---

### 2. User Login
Authenticates a user and verifies credentials.

- **Endpoint**: `/api/login`
- **Method**: `POST`
- **Content-Type**: `application/json`

#### Request Body
| Field | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `username` | `String` | Yes | The account username |
| `password` | `String` | Yes | The account password |

**Example Request:**
```json
{
  "username": "alice",
  "password": "secure_password_123"
}
```

#### Responses
| Status Code | Description | Example Body |
| :--- | :--- | :--- |
| `200 OK` | Login successful | `{"status": "success", "message": "Login successful"}` |
| `401 Unauthorized` | Invalid credentials | `{"status": "error", "message": "Invalid username or password"}` |
| `405 Method Not Allowed` | Only POST is allowed | `{"error": "Method Not Allowed"}` |

---

### 3. Request Password Reset Code
Generates a 6-digit reset code for a user.

- **Endpoint**: `/api/forgotpwd`
- **Method**: `GET`
- **Content-Type**: `application/json`

#### Request Body
| Field | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `username` | `String` | Yes | The account username |

**Example Request:**
```json
{
  "username": "alice"
}
```

#### Responses
| Status Code | Description | Example Body |
| :--- | :--- | :--- |
| `200 OK` | Code generated | `{"status": "success", "message": "Mã xác nhận đã được tạo.", "code": "123456"}` |
| `400 Bad Request` | Missing username | `{"status": "error", "message": "Missing username in request body"}` |
| `404 Not Found` | User not found | `{"status": "error", "message": "Tài khoản không tồn tại"}` |

---

### 4. Reset Password
Verifies the reset code and updates the password.

- **Endpoint**: `/api/forgotpwd`
- **Method**: `POST`
- **Content-Type**: `application/json`

#### Request Body
| Field | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `code` | `String` | Yes | The 6-digit verification code |
| `password` | `String` | Yes | The new password |

**Example Request:**
```json
{
  "code": "123456",
  "password": "new_secure_password"
}
```

#### Responses
| Status Code | Description | Example Body |
| :--- | :--- | :--- |
| `200 OK` | Password updated | `{"status": "success", "message": "Đổi mật khẩu thành công"}` |
| `400 Bad Request` | Invalid/Expired code | `{"status": "error", "message": "Mã xác nhận không hợp lệ hoặc đã hết hạn"}` |

---

## 🗄️ Database Schema Overview

The database `roacqgfa_ltm` contains the following core tables:

### Users Table (`users`)
| Column | Type | Description |
| :--- | :--- | :--- |
| `id` | `BIGINT` | Primary Key, Auto-increment |
| `username` | `VARCHAR(50)` | Unique username |
| `password_hash` | `VARCHAR(255)` | Hashed password |
| `email` | `VARCHAR(100)` | Unique email |
| `avatar_url` | `TEXT` | URL to user's profile picture |
| `status_message` | `VARCHAR(255)` | Custom status (e.g., "Available") |
| `is_online` | `TINYINT(1)` | Online status (0 or 1) |
| `last_seen` | `TIMESTAMP` | Last activity time |

### Other Tables
- `conversations`: Stores private and group chat rooms.
- `messages`: Stores chat history (text, image, file, etc.).
- `friendships`: Manages friend requests and status (PENDING, ACCEPTED).
- `attachments`: Links files/images to messages.

---

## 🛡️ Security Details

- **Password Hashing**: Uses **BCrypt** with salt generation.
- **CORS**: The server currently allows all origins (`Access-Control-Allow-Origin: *`).
