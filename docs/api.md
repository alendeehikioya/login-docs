# Login Systemm API

This API allows deelopers to register users, authenticate sessions, and reset passwords.

## Base URL
https://api.example.com/v1

---


## Authentication

All endpoints require an API token sent in the header.

Authorization: Bearer YOUR_API_KEY

---


## Register User

Creates a new user account.

**Endpoint**

POST /auth/register

**Request Body**

```
json
{
    "name":"John Dav",
    "email":"jd@example.com",
    "password":"Pa55@123"
}
```

**Response**
```
json
{
    "id":12,
    "email":"jd@example.com",
    "password":"Pa55@123"
}
```

---


## Reset Password
Sends a password reset link

**Endpoint**
POST /auth/reset

**Request Body**

```
json
{
    "email":"jd@example.com"
}
```

**Response**
```
json
{
    "message":"Reset link sent"
}
```
