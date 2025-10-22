# Authentication

Learn how to securely authenticate your applications with AACSearch using API keys, JWT tokens, or OAuth 2.0.

## Table of Contents

- [Authentication Methods](#authentication-methods)
- [API Key Authentication](#api-key-authentication)
- [JWT Token Authentication](#jwt-token-authentication)
- [OAuth 2.0 Authentication](#oauth-20-authentication)
- [Environment Variables](#environment-variables)
- [Security Best Practices](#security-best-practices)
- [Rotating Keys](#rotating-keys)
- [Troubleshooting](#troubleshooting)

---

## Authentication Methods

AACSearch supports three authentication methods:

| Method | Use Case | Complexity | Security Level |
|--------|----------|------------|----------------|
| **API Key** | Simple applications, server-side | Low | Medium |
| **JWT Token** | Modern web apps, SPAs | Medium | High |
| **OAuth 2.0** | Enterprise applications | High | Very High |

---

## API Key Authentication

The simplest way to authenticate with AACSearch. Best for server-side applications and getting started quickly.

### Getting Your API Key

1. Log in to your [AACSearch Dashboard](https://aacsearch.com/dashboard)
2. Navigate to **Settings** → **API Keys**
3. Click **Create New API Key**
4. Give it a descriptive name (e.g., "Production App")
5. Copy the key immediately (it won't be shown again!)

### Using API Keys

#### JavaScript/TypeScript

```javascript
import { AACSearchClient } from '@aacsearch/sdk';

const client = new AACSearchClient({
  apiKey: 'aacs_sk_1234567890abcdef'
});
```

#### Python

```python
from aacsearch import AACSearchClient

client = AACSearchClient(
    api_key='aacs_sk_1234567890abcdef'
)
```

#### REST API (HTTP Headers)

```bash
curl -X POST https://api.aacsearch.com/v1/search \
  -H "Authorization: Bearer aacs_sk_1234567890abcdef" \
  -H "Content-Type: application/json" \
  -d '{"query": "laptop", "collection": "products"}'
```

#### REST API (Query Parameter)

```bash
curl "https://api.aacsearch.com/v1/search?api_key=aacs_sk_1234567890abcdef&query=laptop"
```

### API Key Types

#### Production Keys
- Prefix: `aacs_sk_prod_`
- Full access to production resources
- Rate limits: Based on your plan
- **Never expose in client-side code!**

#### Development Keys
- Prefix: `aacs_sk_dev_`
- Access to development/staging environments
- Higher rate limits for testing
- Separate from production data

#### Public Keys (Search-Only)
- Prefix: `aacs_pk_`
- Read-only access for search queries
- Safe to expose in frontend code
- Limited to search operations only

```javascript
// Safe to use in frontend
const client = new AACSearchClient({
  apiKey: 'aacs_pk_1234567890abcdef'  // Public key
});
```

---

## JWT Token Authentication

JSON Web Tokens provide enhanced security with expiration and claims.

### Getting JWT Tokens

#### Exchange API Key for JWT

```javascript
import { AACSearchClient } from '@aacsearch/sdk';

const client = new AACSearchClient({
  apiKey: 'aacs_sk_1234567890abcdef'
});

const token = await client.auth.createToken({
  expiresIn: '24h',
  scopes: ['search:read', 'analytics:read']
});

console.log(token.jwt); // Use this token
```

#### Python

```python
from aacsearch import AACSearchClient

client = AACSearchClient(api_key='aacs_sk_1234567890abcdef')

token = await client.auth.create_token(
    expires_in='24h',
    scopes=['search:read', 'analytics:read']
)

print(token.jwt)
```

### Using JWT Tokens

#### JavaScript/TypeScript

```javascript
const client = new AACSearchClient({
  jwt: 'eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...'
});
```

#### REST API

```bash
curl -X POST https://api.aacsearch.com/v1/search \
  -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..." \
  -H "Content-Type: application/json" \
  -d '{"query": "laptop"}'
```

### Token Scopes

Control what operations the token can perform:

| Scope | Description |
|-------|-------------|
| `search:read` | Perform search queries |
| `search:write` | Create and modify search indices |
| `documents:read` | Read documents |
| `documents:write` | Create, update, delete documents |
| `analytics:read` | Access analytics data |
| `analytics:write` | Write custom analytics events |
| `admin:*` | Full administrative access |

Example with multiple scopes:

```javascript
const token = await client.auth.createToken({
  expiresIn: '7d',
  scopes: [
    'search:read',
    'documents:write',
    'analytics:read'
  ],
  metadata: {
    userId: 'user_123',
    environment: 'production'
  }
});
```

### Token Refresh

Implement token refresh to avoid authentication failures:

```javascript
import { AACSearchClient } from '@aacsearch/sdk';

class AuthManager {
  constructor(apiKey) {
    this.apiKey = apiKey;
    this.token = null;
    this.expiresAt = null;
  }

  async getToken() {
    // Check if token is expired or will expire in next 5 minutes
    if (!this.token || Date.now() > this.expiresAt - 300000) {
      await this.refreshToken();
    }
    return this.token;
  }

  async refreshToken() {
    const client = new AACSearchClient({ apiKey: this.apiKey });
    const result = await client.auth.createToken({
      expiresIn: '24h'
    });

    this.token = result.jwt;
    this.expiresAt = result.expiresAt;
  }
}

// Usage
const authManager = new AuthManager('aacs_sk_1234567890abcdef');
const token = await authManager.getToken();
```

---

## OAuth 2.0 Authentication

Enterprise-grade authentication with full OAuth 2.0 flow support.

### OAuth Flow Types

#### Authorization Code Flow (Recommended)

Best for web applications with a backend.

```javascript
import { AACSearchClient } from '@aacsearch/sdk';

// Step 1: Redirect user to authorization URL
const authUrl = AACSearchClient.oauth.getAuthorizationUrl({
  clientId: 'your_client_id',
  redirectUri: 'https://yourapp.com/callback',
  scope: 'search:read documents:write',
  state: 'random_state_string'
});

// Redirect user to authUrl
window.location.href = authUrl;

// Step 2: Handle callback (in your /callback route)
const code = req.query.code;
const token = await AACSearchClient.oauth.exchangeCode({
  code,
  clientId: 'your_client_id',
  clientSecret: 'your_client_secret',
  redirectUri: 'https://yourapp.com/callback'
});

// Step 3: Use the access token
const client = new AACSearchClient({
  accessToken: token.accessToken
});
```

#### Client Credentials Flow

For server-to-server authentication:

```javascript
const token = await AACSearchClient.oauth.getClientCredentialsToken({
  clientId: 'your_client_id',
  clientSecret: 'your_client_secret',
  scope: 'search:read'
});

const client = new AACSearchClient({
  accessToken: token.accessToken
});
```

### Refresh Tokens

OAuth tokens typically expire after 1 hour. Use refresh tokens to get new access tokens:

```javascript
async function getValidToken() {
  if (isTokenExpired(currentToken)) {
    const newToken = await AACSearchClient.oauth.refreshToken({
      refreshToken: currentRefreshToken,
      clientId: 'your_client_id',
      clientSecret: 'your_client_secret'
    });

    currentToken = newToken.accessToken;
    currentRefreshToken = newToken.refreshToken;
  }

  return currentToken;
}
```

### OAuth Configuration

Configure OAuth in your dashboard:

1. Go to **Settings** → **OAuth Applications**
2. Click **Create OAuth Application**
3. Fill in:
   - Application name
   - Homepage URL
   - Callback URLs (whitelist)
   - Scopes required
4. Save and copy your Client ID and Secret

---

## Environment Variables

**Never hardcode API keys!** Use environment variables instead.

### Node.js

```bash
# .env file
AACSEARCH_API_KEY=aacs_sk_1234567890abcdef
AACSEARCH_ENVIRONMENT=production
```

```javascript
// Load with dotenv
require('dotenv').config();

const client = new AACSearchClient({
  apiKey: process.env.AACSEARCH_API_KEY,
  environment: process.env.AACSEARCH_ENVIRONMENT
});
```

### Python

```bash
# .env file
AACSEARCH_API_KEY=aacs_sk_1234567890abcdef
AACSEARCH_ENVIRONMENT=production
```

```python
import os
from dotenv import load_dotenv
from aacsearch import AACSearchClient

load_dotenv()

client = AACSearchClient(
    api_key=os.getenv('AACSEARCH_API_KEY'),
    environment=os.getenv('AACSEARCH_ENVIRONMENT')
)
```

### Next.js

```bash
# .env.local
NEXT_PUBLIC_AACSEARCH_PUBLIC_KEY=aacs_pk_1234567890abcdef
AACSEARCH_SECRET_KEY=aacs_sk_1234567890abcdef
```

```javascript
// Client-side (safe)
const client = new AACSearchClient({
  apiKey: process.env.NEXT_PUBLIC_AACSEARCH_PUBLIC_KEY
});

// Server-side
const client = new AACSearchClient({
  apiKey: process.env.AACSEARCH_SECRET_KEY
});
```

### Docker

```yaml
# docker-compose.yml
services:
  app:
    environment:
      - AACSEARCH_API_KEY=${AACSEARCH_API_KEY}
```

### Kubernetes

```yaml
# secret.yaml
apiVersion: v1
kind: Secret
metadata:
  name: aacsearch-secret
type: Opaque
stringData:
  api-key: aacs_sk_1234567890abcdef
```

```yaml
# deployment.yaml
env:
  - name: AACSEARCH_API_KEY
    valueFrom:
      secretKeyRef:
        name: aacsearch-secret
        key: api-key
```

---

## Security Best Practices

### 1. Never Expose Secret Keys in Frontend

❌ **Bad** (API key exposed in browser):
```javascript
// BAD: Secret key in frontend code
const client = new AACSearchClient({
  apiKey: 'aacs_sk_1234567890abcdef'  // Exposed to users!
});
```

✅ **Good** (Use public key in frontend):
```javascript
// GOOD: Public key in frontend
const client = new AACSearchClient({
  apiKey: 'aacs_pk_1234567890abcdef'  // Search-only access
});
```

### 2. Use Environment Variables

❌ **Bad**:
```javascript
const apiKey = 'aacs_sk_1234567890abcdef';  // Hardcoded
```

✅ **Good**:
```javascript
const apiKey = process.env.AACSEARCH_API_KEY;
```

### 3. Add .env to .gitignore

```bash
# .gitignore
.env
.env.local
.env.*.local
```

### 4. Use Different Keys for Environments

- Production: `aacs_sk_prod_...`
- Staging: `aacs_sk_staging_...`
- Development: `aacs_sk_dev_...`
- Testing: `aacs_sk_test_...`

### 5. Implement Rate Limiting

```javascript
import { RateLimiter } from '@aacsearch/sdk';

const limiter = new RateLimiter({
  maxRequests: 100,
  windowMs: 60000  // 100 requests per minute
});

client.use(limiter);
```

### 6. Use HTTPS Only

Always use HTTPS in production:

```javascript
const client = new AACSearchClient({
  apiKey: process.env.AACSEARCH_API_KEY,
  baseUrl: 'https://api.aacsearch.com',  // Always HTTPS
  enforceHttps: true
});
```

### 7. Implement Token Expiration

```javascript
const token = await client.auth.createToken({
  expiresIn: '1h',  // Short-lived tokens
  scopes: ['search:read']
});
```

### 8. Monitor API Key Usage

Check your [dashboard](https://aacsearch.com/dashboard) regularly for:
- Unusual request patterns
- Unauthorized access attempts
- Rate limit violations

---

## Rotating Keys

Regularly rotate your API keys for security:

### Step 1: Create New Key

```bash
# Using CLI
aacsearch keys create --name "Production Key 2024-Q1"
```

### Step 2: Update Applications

Update your environment variables with the new key.

### Step 3: Verify New Key Works

Test your application with the new key.

### Step 4: Revoke Old Key

```bash
# Using CLI
aacsearch keys revoke <old-key-id>
```

Or use the dashboard: **Settings** → **API Keys** → **Revoke**

### Automated Rotation

```javascript
// rotation-script.js
import { AACSearchClient } from '@aacsearch/sdk';

async function rotateKey() {
  const client = new AACSearchClient({
    apiKey: process.env.AACSEARCH_ADMIN_KEY
  });

  // Create new key
  const newKey = await client.keys.create({
    name: `Auto-rotated ${new Date().toISOString()}`,
    scopes: ['search:read', 'documents:write']
  });

  console.log('New key:', newKey.apiKey);

  // Update your secrets manager (AWS Secrets Manager, etc.)
  await updateSecretsManager('AACSEARCH_API_KEY', newKey.apiKey);

  // Wait for deployment to use new key (e.g., 1 hour)
  await sleep(3600000);

  // Revoke old key
  await client.keys.revoke(process.env.AACSEARCH_API_KEY);
}
```

---

## Troubleshooting

### Error: Invalid API Key

**Problem**: `AuthenticationError: Invalid API key`

**Solutions**:
1. Verify the key is correct (no extra spaces)
2. Check if the key has been revoked
3. Ensure you're using the right environment (production vs development)

```javascript
// Debug: Print key prefix
console.log('Key type:', apiKey.substring(0, 10));
```

### Error: Token Expired

**Problem**: `AuthenticationError: Token has expired`

**Solution**: Implement token refresh:

```javascript
client.on('tokenExpired', async () => {
  const newToken = await refreshToken();
  client.setToken(newToken);
});
```

### Error: Insufficient Permissions

**Problem**: `AuthorizationError: Insufficient permissions for this operation`

**Solution**: Check your token scopes:

```javascript
// Verify token scopes
const tokenInfo = await client.auth.verifyToken();
console.log('Scopes:', tokenInfo.scopes);
```

### Rate Limit Errors

**Problem**: `RateLimitError: Too many requests`

**Solution**: Implement retry with exponential backoff:

```javascript
async function searchWithRetry(query, maxRetries = 3) {
  for (let i = 0; i < maxRetries; i++) {
    try {
      return await client.search('products', { query });
    } catch (error) {
      if (error.code === 'RATE_LIMIT_EXCEEDED' && i < maxRetries - 1) {
        const delay = Math.pow(2, i) * 1000;  // Exponential backoff
        await sleep(delay);
        continue;
      }
      throw error;
    }
  }
}
```

### Network/Proxy Issues

If you're behind a corporate proxy:

```javascript
const { HttpsProxyAgent } = require('https-proxy-agent');

const client = new AACSearchClient({
  apiKey: process.env.AACSEARCH_API_KEY,
  httpAgent: new HttpsProxyAgent('http://proxy.company.com:8080')
});
```

---

## Testing Authentication

### Test API Key

```bash
curl -X GET https://api.aacsearch.com/v1/auth/verify \
  -H "Authorization: Bearer YOUR_API_KEY"
```

### Test JWT Token

```bash
curl -X GET https://api.aacsearch.com/v1/auth/verify \
  -H "Authorization: Bearer YOUR_JWT_TOKEN"
```

### SDK Test

```javascript
import { AACSearchClient } from '@aacsearch/sdk';

async function testAuth() {
  try {
    const client = new AACSearchClient({
      apiKey: process.env.AACSEARCH_API_KEY
    });

    const info = await client.auth.verify();
    console.log('✓ Authentication successful');
    console.log('Account:', info.account);
    console.log('Scopes:', info.scopes);
    console.log('Rate limit:', info.rateLimit);
  } catch (error) {
    console.error('✗ Authentication failed:', error.message);
  }
}

testAuth();
```

---

## Next Steps

- **[Quickstart Guide](./quickstart.md)** - Build your first search
- **[SDK Documentation](./sdk/)** - Explore SDK features
- **[Security Best Practices](./security/)** - Learn more about security
- **[API Reference](./api/)** - Complete API documentation

---

**Previous**: [Installation](./installation.md) | **Next**: [First Search](./first-search.md)
