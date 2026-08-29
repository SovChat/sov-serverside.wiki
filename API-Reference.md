
# API Reference

This document describes all HTTP endpoints exposed by the Sov-serverside API. All responses are in JSON format.

## Authentication

All endpoints requiring authentication must include the following HTTP headers:

- **`X-User-Id`**: The identifier of the user making the request.
- **`X-Password`**: The plaintext password (used to verify user identity).

If authentication fails, the server returns a `401 Unauthorized` response.

---

## Server Information

### `GET /health`

Retrieve basic server information. This endpoint does not require authentication.

**Response**

```json
{
  "status": "ok",
  "name": "Sov Group",
  "memberCount": 8
}
```

---

## Member Management

### `POST /members/apply`

Submit an application to join the group. This endpoint does not require authentication.

**Request Body**

```json
{
  "userId": "alice",
  "publicKey": "base64PublicKey"
}
```

**Response**

```json
{
  "success": true,
  "message": "Application submitted, waiting for admin approval."
}
```

### `GET /members/list`

List all current members. This endpoint does not require authentication.

**Response**

```json
{
  "members": [
    {
      "userId": "alice",
      "publicKey": "base64PublicKey",
      "joinedDate": "2026-08-30"
    }
  ]
}
```

### `POST /members/approve`

Approve a pending member. Requires **admin** authentication.

**Request Body**

```json
{
  "userId": "alice"
}
```

**Response**

```json
{
  "success": true
}
```

### `POST /members/reject`

Reject a pending member. Requires **admin** authentication.

**Request Body**

```json
{
  "userId": "alice"
}
```

**Response**

```json
{
  "success": true
}
```

### `GET /members/pending`

List all pending applications. Requires **admin** authentication.

**Response**

```json
{
  "pending": [
    {
      "userId": "alice",
      "requestDate": "2026-08-30"
    }
  ]
}
```

### `POST /members/leave`

Leave the group. Requires authentication.

**Request Body**

```json
{
  "userId": "alice"
}
```

**Response**

```json
{
  "success": true
}
```

### `POST /members/set-password`

Set or change a user's password. Requires authentication.

If the requester is the user themselves, they must provide their old password in the `X-Password` header. If the requester is an admin, the old password is not required.

**Request Body**

```json
{
  "userId": "alice",
  "newPassword": "newPassword123"
}
```

**Response**

```json
{
  "success": true
}
```

---

## Chat Messaging

### `POST /chat/send`

Send an encrypted message. Requires authentication.

**Request Body**

```json
{
  "senderId": "alice",
  "ciphertext": "base64Ciphertext",
  "encryptedKeys": {
    "userId": "encryptedKey"
  }
}
```

**Response**

```json
{
  "success": true
}
```

### `GET /chat/messages`

Retrieve chat history. Requires authentication.

**Query Parameters**

- `date` (optional): Filter by date (e.g., `2026-08-30`). Defaults to today.
- `since` (optional): Filter by timestamp.

**Response**

```json
{
  "messages": [
    "2026-08-30 12:00:00|alice|ciphertext|encryptedKeysJson"
  ]
}
```

---

## File Management

### `POST /files/upload`

Upload an encrypted file. Requires authentication.

**Request Body** (multipart/form-data)

- `file`: The binary file content.
- `date`: The date.
- `fileId`: The client-generated ID.

**Response**

```json
{
  "success": true,
  "path": "files/2026-08-30/abc123.enc"
}
```

### `POST /files/upload-key`

Upload an encrypted file key. Requires authentication.

**Request Body** (multipart/form-data)

- `keysFile`: The binary key file.
- `date`: The date.
- `fileId`: The client-generated ID.

**Response**

```json
{
  "success": true
}
```

### `GET /files/download`

Download an encrypted file. Requires authentication.

**Query Parameters**

- `path`: The file path (e.g., `files/2026-08-30/abc123.enc`).

**Response**

Returns the file binary content with `Content-Disposition: attachment`.

---

## Error Responses

All errors return a JSON object with an error message:

```json
{
  "error": "Unauthorized"
}
```

Common error codes include:

- **400**: Bad Request (e.g., invalid path, wrong JSON format)
- **401**: Unauthorized (e.g., incorrect password)
- **404**: Not Found (e.g., file doesn't exist)
- **500**: Internal Server Error

---

## Accessing the API via Browser

Some API endpoints can be accessed directly from your browser by visiting the local server URL. This is especially useful for quick testing and debugging.

Assuming your server is running on `localhost:8443`, you can access the following endpoints directly in your browser:

- **Health Check**:
  Visit: `http://localhost:8443/health`
  
  This will display a JSON response:
  
  ```json
  {
    "status": "ok",
    "name": "Sov Group",
    "memberCount": 8
  }
  ```

- **Members List**:
  Visit: `http://localhost:8443/members/list`
  
  This will display all current members with their public keys and join dates.

- **Pending Members (Admin Only)**:
  Visit: `http://localhost:8443/members/pending`
  
  *Note: This endpoint requires the browser to be logged in as an admin. In a browser environment, this is usually achieved by setting the `X-User-Id` and `X-Password` headers via a browser extension, or by using a tool like `Postman`.*

> **⚠️ Important Note**:
> Because most API endpoints require the `X-User-Id` and `X-Password` headers, you **cannot** directly access them by simply typing the URL into your browser. 
> 
> For browser-based testing, we recommend using a dedicated API testing tool like **Postman**, **Insomnia**, or **Hoppscotch**. These tools allow you to easily set custom headers and visualize the JSON responses.