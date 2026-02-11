# Quick Start

Get started with the Login System API in under 5 minutes.

---

## Prerequisites

- An API key
- HTTP client (curl, Postman, or code)

---

## Step 1 - Register a User
```bash
curl -X POST https://api.example.com/v1/auth/register \
-H "Content-Type: application/json" \
-d '{"name":"jane", "email":"jane@test.com","password":"pass@123!"}'
```
## Step 2 - Login
```
bash

curl -X POST https://api.example.com/v1/auth/login \
-H "Content-Type:application/json" \
-d '{"email":"jane@test.com", "password":"Pass123!"}'

```

## Step 3 - Uss Token
```
bash
curl https://api.example.com/v1/profile \
- H "Authorization: Bearer YOUR_TOKEN"

```

You are now authenticated