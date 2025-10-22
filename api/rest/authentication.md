# REST API Authentication

## Overview

The API uses token-based authentication to secure all endpoints. All requests must include valid authentication credentials in the request headers.

## Authentication Methods

### API Key Authentication

The primary authentication method uses API keys that can be generated from your dashboard.

#### Headers Required

```
Authorization: Bearer YOUR_API_KEY
Content-Type: application/json
```

#### Example Request

```bash
curl -X GET https://api.example.com/api/v1/documents \
  -H "Authorization: Bearer sk_live_abc123def456ghi789" \
  -H "Content-Type: application/json"
```

#### Response (Success)

```json
{
  "status": "success",
  "data": {
    "documents": [
      {
        "id": "doc_123",
        "title": "Sample Document",
        "created_at": "2025-10-22T10:30:00Z"
      }
    ]
  }
}
```

#### Response (Unauthorized)

```json
{
  "status": "error",
  "error": {
    "code": "unauthorized",
    "message": "Invalid or missing API key"
  }
}
```

### OAuth 2.0 Authentication

For applications requiring user-specific access, OAuth 2.0 is supported.

#### Authorization Flow

1. **Authorization Request**

```bash
curl -X GET "https://api.example.com/oauth/authorize?response_type=code&client_id=YOUR_CLIENT_ID&redirect_uri=YOUR_REDIRECT_URI&scope=read write"
```

2. **Token Exchange**

```bash
curl -X POST https://api.example.com/oauth/token \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "grant_type=authorization_code" \
  -d "code=AUTH_CODE" \
  -d "client_id=YOUR_CLIENT_ID" \
  -d "client_secret=YOUR_CLIENT_SECRET" \
  -d "redirect_uri=YOUR_REDIRECT_URI"
```

#### Response

```json
{
  "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "token_type": "Bearer",
  "expires_in": 3600,
  "refresh_token": "rt_abc123def456",
  "scope": "read write"
}
```

3. **Using Access Token**

```bash
curl -X GET https://api.example.com/api/v1/documents \
  -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..." \
  -H "Content-Type: application/json"
```

#### Refresh Token

```bash
curl -X POST https://api.example.com/oauth/token \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "grant_type=refresh_token" \
  -d "refresh_token=rt_abc123def456" \
  -d "client_id=YOUR_CLIENT_ID" \
  -d "client_secret=YOUR_CLIENT_SECRET"
```

### JWT Authentication

JSON Web Tokens (JWT) can be used for stateless authentication.

#### Generating JWT

```bash
curl -X POST https://api.example.com/api/v1/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "user@example.com",
    "password": "secure_password"
  }'
```

#### Response

```json
{
  "status": "success",
  "data": {
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiJ1c2VyXzEyMyIsImlhdCI6MTYzNTA4MDAwMCwiZXhwIjoxNjM1MDgzNjAwfQ.signature",
    "expires_at": "2025-10-22T11:30:00Z",
    "user": {
      "id": "user_123",
      "email": "user@example.com",
      "name": "John Doe"
    }
  }
}
```

#### Using JWT

```bash
curl -X GET https://api.example.com/api/v1/documents \
  -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..." \
  -H "Content-Type: application/json"
```

## Required Headers

### Standard Headers

| Header | Required | Description |
|--------|----------|-------------|
| `Authorization` | Yes | Bearer token with your API key or JWT |
| `Content-Type` | Yes | `application/json` for JSON payloads |
| `Accept` | No | `application/json` (default if not specified) |
| `X-API-Version` | No | API version (e.g., `v1`, defaults to latest) |
| `X-Request-ID` | No | Unique identifier for request tracking |

### Example with All Headers

```bash
curl -X POST https://api.example.com/api/v1/search \
  -H "Authorization: Bearer sk_live_abc123def456ghi789" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json" \
  -H "X-API-Version: v1" \
  -H "X-Request-ID: req_unique_12345" \
  -d '{
    "query": "machine learning",
    "limit": 10
  }'
```

## Rate Limits

### Default Rate Limits

| Plan | Requests per Minute | Requests per Hour | Requests per Day |
|------|---------------------|-------------------|------------------|
| Free | 60 | 1,000 | 10,000 |
| Starter | 300 | 10,000 | 100,000 |
| Professional | 1,000 | 50,000 | 500,000 |
| Enterprise | Custom | Custom | Custom |

### Rate Limit Headers

Every API response includes rate limit information in the headers:

```
X-RateLimit-Limit: 1000
X-RateLimit-Remaining: 945
X-RateLimit-Reset: 1635083600
X-RateLimit-Window: 3600
```

| Header | Description |
|--------|-------------|
| `X-RateLimit-Limit` | Maximum requests allowed in the current window |
| `X-RateLimit-Remaining` | Number of requests remaining in the current window |
| `X-RateLimit-Reset` | Unix timestamp when the rate limit resets |
| `X-RateLimit-Window` | Time window in seconds |

### Rate Limit Exceeded Response

```bash
curl -X GET https://api.example.com/api/v1/documents \
  -H "Authorization: Bearer sk_live_abc123def456ghi789"
```

#### Response (429 Too Many Requests)

```json
{
  "status": "error",
  "error": {
    "code": "rate_limit_exceeded",
    "message": "Rate limit exceeded. Please retry after 300 seconds.",
    "retry_after": 300
  }
}
```

### Best Practices for Rate Limits

1. **Monitor Rate Limit Headers**: Check `X-RateLimit-Remaining` before making bulk requests
2. **Implement Exponential Backoff**: Wait increasingly longer periods between retries
3. **Use Webhooks**: Instead of polling, use webhooks for event-driven updates
4. **Batch Operations**: Use bulk endpoints when available to reduce request count
5. **Cache Responses**: Store frequently accessed data locally

### Example: Rate Limit Handling

```bash
# Script with rate limit handling
for i in {1..100}; do
  response=$(curl -w "\n%{http_code}" -s -X GET https://api.example.com/api/v1/documents/$i \
    -H "Authorization: Bearer sk_live_abc123def456ghi789")

  http_code=$(echo "$response" | tail -n 1)

  if [ "$http_code" -eq 429 ]; then
    echo "Rate limit exceeded. Waiting 60 seconds..."
    sleep 60
  fi
done
```

## API Key Management

### Creating API Keys

```bash
curl -X POST https://api.example.com/api/v1/keys \
  -H "Authorization: Bearer YOUR_MASTER_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Production API Key",
    "scopes": ["read", "write"],
    "expires_at": "2026-10-22T00:00:00Z"
  }'
```

#### Response

```json
{
  "status": "success",
  "data": {
    "key": {
      "id": "key_123",
      "name": "Production API Key",
      "key": "sk_live_abc123def456ghi789",
      "scopes": ["read", "write"],
      "created_at": "2025-10-22T10:30:00Z",
      "expires_at": "2026-10-22T00:00:00Z"
    }
  }
}
```

### Revoking API Keys

```bash
curl -X DELETE https://api.example.com/api/v1/keys/key_123 \
  -H "Authorization: Bearer YOUR_MASTER_KEY"
```

#### Response

```json
{
  "status": "success",
  "message": "API key successfully revoked"
}
```

### Listing API Keys

```bash
curl -X GET https://api.example.com/api/v1/keys \
  -H "Authorization: Bearer YOUR_MASTER_KEY"
```

#### Response

```json
{
  "status": "success",
  "data": {
    "keys": [
      {
        "id": "key_123",
        "name": "Production API Key",
        "key_prefix": "sk_live_abc...",
        "scopes": ["read", "write"],
        "last_used_at": "2025-10-22T10:15:00Z",
        "created_at": "2025-10-22T10:00:00Z",
        "expires_at": "2026-10-22T00:00:00Z"
      }
    ],
    "total": 1
  }
}
```

## Security Best Practices

1. **Keep API Keys Secret**: Never commit keys to version control or expose them in client-side code
2. **Use Environment Variables**: Store keys in environment variables or secure vaults
3. **Rotate Keys Regularly**: Generate new keys periodically and revoke old ones
4. **Use Scoped Keys**: Create keys with minimal required permissions
5. **Monitor Usage**: Regularly review API key activity for suspicious patterns
6. **Use HTTPS Only**: All API requests must use HTTPS encryption
7. **Implement IP Whitelisting**: Restrict API key usage to specific IP addresses when possible

## Error Codes

| Code | HTTP Status | Description |
|------|-------------|-------------|
| `unauthorized` | 401 | Missing or invalid authentication credentials |
| `forbidden` | 403 | Valid credentials but insufficient permissions |
| `invalid_api_key` | 401 | API key format is invalid |
| `expired_api_key` | 401 | API key has expired |
| `revoked_api_key` | 401 | API key has been revoked |
| `rate_limit_exceeded` | 429 | Too many requests in the time window |
| `invalid_token` | 401 | JWT token is invalid or malformed |
| `expired_token` | 401 | JWT token has expired |
