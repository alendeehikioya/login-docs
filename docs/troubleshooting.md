# Troubleshooting

Common issures and hot to resolve them using the Login System API.

---

## Invalid Credentials

**Problem**
Login gails with a 401 Unauthorized error.

**Cause**
The email or password is incorrect, or the user does not exist.

**Solution**
Verify the credentials and ensure the user is registered before logging in.

---

## Missing Authorization Header

**Problem**
Requests return 403 Forbidden.

**Cause**
The Authorization header is not included.

**Solution**
Add the token to your request headers:
Authorization: Bearer YOUR_TOKEN

---

## Token Expired

**Problem**
Request fail after some time.

**Cause**
The access token has expired.

**Solution**
Login again to generate a new token

