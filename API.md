# AACSearch REST API Documentation

Complete REST API reference for developers.

## Table of Contents

- [Getting Started](#getting-started)
- [Authentication](#authentication)
- [Search API](#search-api)
- [Indexing API](#indexing-api)
- [Collections API](#collections-api)
- [Analytics API](#analytics-api)
- [Error Codes](#error-codes)
- [Rate Limits](#rate-limits)

---

## Getting Started

### Base URL

```
Production: https://api.aacsearch.com/v1
Development: https://api-dev.aacsearch.com/v1
```

### Content Type

All requests must include:
```
Content-Type: application/json
```

### Quick Example

```bash
curl -X POST https://api.aacsearch.com/v1/search \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "collection": "products",
    "query": "laptop"
  }'
```

---

## Authentication

All API requests require authentication using an API key or JWT token.

### API Key Authentication

Include your API key in the `Authorization` header:

```bash
Authorization: Bearer aacs_sk_1234567890abcdef
```

### Get Your API Key

1. Log in to [AACSearch Dashboard](https://aacsearch.com/dashboard)
2. Navigate to **Settings** → **API Keys**
3. Click **Create New API Key**
4. Copy the key (it won't be shown again!)

### Example Request

```bash
curl -X GET https://api.aacsearch.com/v1/collections \
  -H "Authorization: Bearer aacs_sk_1234567890abcdef"
```

---

## Search API

### 1. Basic Search

Search for documents in a collection.

**Endpoint**: `POST /search`

**Request**:
```json
{
  "collection": "products",
  "query": "laptop",
  "limit": 10,
  "offset": 0
}
```

**Response** (200 OK):
```json
{
  "total": 42,
  "hits": [
    {
      "id": "prod_123",
      "title": "Dell XPS 13 Laptop",
      "description": "13-inch laptop with Intel i7 processor",
      "price": 999.99,
      "category": "Electronics",
      "_score": 8.5
    },
    {
      "id": "prod_456",
      "title": "MacBook Pro 16",
      "description": "16-inch laptop with M3 Pro chip",
      "price": 2499.99,
      "category": "Electronics",
      "_score": 7.8
    }
  ],
  "facets": {},
  "took": 23
}
```

**cURL Example**:
```bash
curl -X POST https://api.aacsearch.com/v1/search \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "collection": "products",
    "query": "laptop",
    "limit": 10
  }'
```

---

### 2. Advanced Search with Filters

**Endpoint**: `POST /search`

**Request**:
```json
{
  "collection": "products",
  "query": "laptop",
  "filters": {
    "category": "Electronics",
    "price": {
      "$gte": 500,
      "$lte": 1500
    },
    "inStock": true
  },
  "sort": {
    "field": "price",
    "order": "asc"
  },
  "limit": 20,
  "offset": 0
}
```

**Parameters**:

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `collection` | string | Yes | Collection name to search |
| `query` | string | Yes | Search query text |
| `filters` | object | No | Filter conditions |
| `sort` | object | No | Sort configuration |
| `limit` | integer | No | Results per page (default: 10, max: 100) |
| `offset` | integer | No | Pagination offset (default: 0) |

**Filter Operators**:

| Operator | Description | Example |
|----------|-------------|---------|
| `$eq` | Equal to | `{"category": {"$eq": "Electronics"}}` |
| `$ne` | Not equal to | `{"status": {"$ne": "inactive"}}` |
| `$gt` | Greater than | `{"price": {"$gt": 100}}` |
| `$gte` | Greater than or equal | `{"price": {"$gte": 100}}` |
| `$lt` | Less than | `{"price": {"$lt": 1000}}` |
| `$lte` | Less than or equal | `{"price": {"$lte": 1000}}` |
| `$in` | In array | `{"category": {"$in": ["Electronics", "Computers"]}}` |
| `$nin` | Not in array | `{"status": {"$nin": ["banned", "deleted"]}}` |

---

### 3. Faceted Search

Get aggregated facets (counts) for filtering.

**Request**:
```json
{
  "collection": "products",
  "query": "laptop",
  "facets": ["category", "brand", "price"]
}
```

**Response** (200 OK):
```json
{
  "total": 42,
  "hits": [...],
  "facets": {
    "category": [
      {"value": "Electronics", "count": 30},
      {"value": "Computers", "count": 12}
    ],
    "brand": [
      {"value": "Dell", "count": 15},
      {"value": "Apple", "count": 10},
      {"value": "HP", "count": 8}
    ],
    "price": [
      {"range": "0-500", "count": 5},
      {"range": "500-1000", "count": 20},
      {"range": "1000-2000", "count": 12},
      {"range": "2000+", "count": 5}
    ]
  },
  "took": 35
}
```

---

### 4. Autocomplete / Suggestions

Get search suggestions as user types.

**Endpoint**: `POST /suggest`

**Request**:
```json
{
  "collection": "products",
  "query": "lap",
  "limit": 5
}
```

**Response** (200 OK):
```json
{
  "suggestions": [
    {
      "text": "laptop",
      "score": 9.5
    },
    {
      "text": "laptop bags",
      "score": 7.2
    },
    {
      "text": "laptop stand",
      "score": 6.8
    }
  ]
}
```

**cURL Example**:
```bash
curl -X POST https://api.aacsearch.com/v1/suggest \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "collection": "products",
    "query": "lap",
    "limit": 5
  }'
```

---

### 5. Semantic Search

Use AI-powered semantic search for better relevance.

**Endpoint**: `POST /search/semantic`

**Request**:
```json
{
  "collection": "products",
  "query": "affordable laptop for students",
  "mode": "hybrid",
  "limit": 10
}
```

**Parameters**:

| Parameter | Type | Description |
|-----------|------|-------------|
| `mode` | string | `semantic` (vector only), `keyword` (BM25), or `hybrid` (both) |

**Response** (200 OK):
```json
{
  "total": 25,
  "hits": [
    {
      "id": "prod_789",
      "title": "Budget-Friendly Student Laptop",
      "description": "Perfect for college students with tight budgets",
      "price": 499.99,
      "_score": 0.92,
      "_semantic_score": 0.88
    }
  ]
}
```

---

## Indexing API

### 1. Index Single Document

Add or update a single document.

**Endpoint**: `POST /documents`

**Request**:
```json
{
  "collection": "products",
  "document": {
    "id": "prod_123",
    "title": "Dell XPS 13 Laptop",
    "description": "High-performance 13-inch laptop",
    "price": 999.99,
    "category": "Electronics",
    "brand": "Dell",
    "inStock": true,
    "tags": ["laptop", "ultrabook", "portable"]
  }
}
```

**Response** (201 Created):
```json
{
  "id": "prod_123",
  "status": "indexed",
  "collection": "products",
  "indexed_at": "2024-01-20T10:30:00Z"
}
```

**cURL Example**:
```bash
curl -X POST https://api.aacsearch.com/v1/documents \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "collection": "products",
    "document": {
      "id": "prod_123",
      "title": "Dell XPS 13 Laptop",
      "price": 999.99
    }
  }'
```

---

### 2. Batch Index Documents

Index multiple documents in one request (up to 1,000).

**Endpoint**: `POST /documents/batch`

**Request**:
```json
{
  "collection": "products",
  "documents": [
    {
      "id": "prod_123",
      "title": "Dell XPS 13",
      "price": 999.99
    },
    {
      "id": "prod_456",
      "title": "MacBook Pro",
      "price": 2499.99
    }
  ]
}
```

**Response** (202 Accepted):
```json
{
  "status": "accepted",
  "total": 2,
  "indexed": 2,
  "failed": 0,
  "batch_id": "batch_abc123",
  "estimated_time": "2s"
}
```

**cURL Example**:
```bash
curl -X POST https://api.aacsearch.com/v1/documents/batch \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "collection": "products",
    "documents": [...]
  }'
```

---

### 3. Update Document

Update specific fields in a document.

**Endpoint**: `PATCH /documents/:id`

**Request**:
```json
{
  "collection": "products",
  "updates": {
    "price": 899.99,
    "inStock": true
  }
}
```

**Response** (200 OK):
```json
{
  "id": "prod_123",
  "status": "updated",
  "updated_fields": ["price", "inStock"],
  "updated_at": "2024-01-20T10:35:00Z"
}
```

**cURL Example**:
```bash
curl -X PATCH https://api.aacsearch.com/v1/documents/prod_123 \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "collection": "products",
    "updates": {"price": 899.99}
  }'
```

---

### 4. Delete Document

Delete a single document.

**Endpoint**: `DELETE /documents/:id`

**Request Parameters**:
```
collection=products
```

**Response** (200 OK):
```json
{
  "id": "prod_123",
  "status": "deleted",
  "deleted_at": "2024-01-20T10:40:00Z"
}
```

**cURL Example**:
```bash
curl -X DELETE https://api.aacsearch.com/v1/documents/prod_123?collection=products \
  -H "Authorization: Bearer YOUR_API_KEY"
```

---

### 5. Delete Multiple Documents

Delete documents by filter.

**Endpoint**: `POST /documents/delete-by-query`

**Request**:
```json
{
  "collection": "products",
  "filters": {
    "inStock": false,
    "price": {"$lt": 50}
  }
}
```

**Response** (200 OK):
```json
{
  "status": "deleted",
  "deleted_count": 15,
  "deleted_at": "2024-01-20T10:45:00Z"
}
```

---

## Collections API

### 1. Create Collection

Create a new collection with schema.

**Endpoint**: `POST /collections`

**Request**:
```json
{
  "name": "products",
  "schema": {
    "fields": [
      {
        "name": "title",
        "type": "string",
        "searchable": true,
        "weight": 10
      },
      {
        "name": "description",
        "type": "string",
        "searchable": true,
        "weight": 5
      },
      {
        "name": "price",
        "type": "number",
        "filterable": true,
        "sortable": true
      },
      {
        "name": "category",
        "type": "string",
        "facetable": true
      },
      {
        "name": "inStock",
        "type": "boolean",
        "filterable": true
      },
      {
        "name": "tags",
        "type": "array",
        "searchable": true
      }
    ]
  }
}
```

**Field Types**:
- `string`: Text fields
- `number`: Integer or float
- `boolean`: true/false
- `date`: ISO 8601 date
- `array`: Array of values
- `object`: Nested object

**Field Attributes**:
- `searchable`: Include in full-text search
- `filterable`: Allow filtering
- `sortable`: Allow sorting
- `facetable`: Enable faceted search
- `weight`: Boost factor for relevance (1-100)

**Response** (201 Created):
```json
{
  "id": "col_abc123",
  "name": "products",
  "status": "active",
  "document_count": 0,
  "created_at": "2024-01-20T10:00:00Z"
}
```

---

### 2. List Collections

Get all collections for your account.

**Endpoint**: `GET /collections`

**Response** (200 OK):
```json
{
  "collections": [
    {
      "id": "col_abc123",
      "name": "products",
      "document_count": 1250,
      "size_bytes": 5242880,
      "created_at": "2024-01-20T10:00:00Z",
      "updated_at": "2024-01-22T15:30:00Z"
    },
    {
      "id": "col_def456",
      "name": "articles",
      "document_count": 3500,
      "size_bytes": 15728640,
      "created_at": "2024-01-15T08:00:00Z",
      "updated_at": "2024-01-22T16:00:00Z"
    }
  ]
}
```

---

### 3. Get Collection Details

Get detailed information about a collection.

**Endpoint**: `GET /collections/:name`

**Response** (200 OK):
```json
{
  "id": "col_abc123",
  "name": "products",
  "schema": {
    "fields": [...]
  },
  "document_count": 1250,
  "size_bytes": 5242880,
  "stats": {
    "searches_today": 5234,
    "avg_search_latency_ms": 45,
    "cache_hit_rate": 0.72
  },
  "created_at": "2024-01-20T10:00:00Z",
  "updated_at": "2024-01-22T15:30:00Z"
}
```

---

### 4. Delete Collection

Delete a collection and all its documents.

**Endpoint**: `DELETE /collections/:name`

**Response** (200 OK):
```json
{
  "name": "products",
  "status": "deleted",
  "documents_deleted": 1250,
  "deleted_at": "2024-01-22T16:00:00Z"
}
```

⚠️ **Warning**: This action is irreversible!

---

## Analytics API

### 1. Get Search Analytics

Get analytics for search queries.

**Endpoint**: `GET /analytics/search`

**Query Parameters**:

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `collection` | string | Yes | Collection name |
| `start_date` | string | No | Start date (ISO 8601) |
| `end_date` | string | No | End date (ISO 8601) |
| `granularity` | string | No | `hour`, `day`, `week`, `month` |

**Response** (200 OK):
```json
{
  "collection": "products",
  "period": {
    "start": "2024-01-01T00:00:00Z",
    "end": "2024-01-22T23:59:59Z"
  },
  "metrics": {
    "total_searches": 125430,
    "unique_users": 8234,
    "avg_results_per_search": 15.2,
    "zero_result_searches": 1250,
    "avg_latency_ms": 45
  },
  "top_queries": [
    {
      "query": "laptop",
      "count": 5432,
      "avg_ctr": 0.68
    },
    {
      "query": "headphones",
      "count": 3210,
      "avg_ctr": 0.72
    }
  ],
  "searches_over_time": [
    {
      "timestamp": "2024-01-22T00:00:00Z",
      "count": 4532
    }
  ]
}
```

**cURL Example**:
```bash
curl -X GET "https://api.aacsearch.com/v1/analytics/search?collection=products&start_date=2024-01-01" \
  -H "Authorization: Bearer YOUR_API_KEY"
```

---

### 2. Track Custom Event

Track custom events for analytics.

**Endpoint**: `POST /analytics/events`

**Request**:
```json
{
  "collection": "products",
  "event": "product_click",
  "properties": {
    "product_id": "prod_123",
    "query": "laptop",
    "position": 1,
    "user_id": "user_456"
  },
  "timestamp": "2024-01-22T16:30:00Z"
}
```

**Response** (201 Created):
```json
{
  "event_id": "evt_abc123",
  "status": "tracked",
  "tracked_at": "2024-01-22T16:30:00Z"
}
```

**Common Events**:
- `search`: User performed search
- `click`: User clicked result
- `add_to_cart`: User added to cart
- `purchase`: User completed purchase
- `view`: User viewed document

---

### 3. Get Performance Metrics

Get system performance metrics.

**Endpoint**: `GET /analytics/performance`

**Response** (200 OK):
```json
{
  "period": "last_24h",
  "metrics": {
    "avg_latency_ms": 45,
    "p50_latency_ms": 32,
    "p95_latency_ms": 89,
    "p99_latency_ms": 156,
    "requests_per_second": 523.5,
    "error_rate": 0.002,
    "cache_hit_rate": 0.72
  },
  "uptime_percentage": 99.99
}
```

---

## Error Codes

All error responses follow this format:

```json
{
  "error": {
    "code": "INVALID_REQUEST",
    "message": "The 'collection' parameter is required",
    "details": {
      "field": "collection",
      "reason": "missing_required_field"
    }
  }
}
```

### HTTP Status Codes

| Code | Status | Description |
|------|--------|-------------|
| 200 | OK | Request successful |
| 201 | Created | Resource created |
| 202 | Accepted | Request accepted (async) |
| 400 | Bad Request | Invalid request parameters |
| 401 | Unauthorized | Missing or invalid API key |
| 403 | Forbidden | Insufficient permissions |
| 404 | Not Found | Resource not found |
| 429 | Too Many Requests | Rate limit exceeded |
| 500 | Internal Server Error | Server error |
| 503 | Service Unavailable | Service temporarily unavailable |

### Error Codes

| Code | Description |
|------|-------------|
| `INVALID_REQUEST` | Request validation failed |
| `UNAUTHORIZED` | Authentication failed |
| `FORBIDDEN` | Insufficient permissions |
| `NOT_FOUND` | Resource not found |
| `RATE_LIMIT_EXCEEDED` | Too many requests |
| `COLLECTION_NOT_FOUND` | Collection does not exist |
| `DOCUMENT_NOT_FOUND` | Document does not exist |
| `INVALID_SCHEMA` | Schema validation failed |
| `SERVER_ERROR` | Internal server error |

---

## Rate Limits

Rate limits are enforced per API key.

### Limits by Plan

| Plan | Requests/Hour | Burst Limit |
|------|---------------|-------------|
| Free | 1,000 | 50/min |
| Starter | 10,000 | 200/min |
| Professional | 100,000 | 1,000/min |
| Enterprise | Custom | Custom |

### Rate Limit Headers

Every response includes rate limit headers:

```
X-RateLimit-Limit: 10000
X-RateLimit-Remaining: 9523
X-RateLimit-Reset: 1705939200
```

### Rate Limit Exceeded Response

```json
{
  "error": {
    "code": "RATE_LIMIT_EXCEEDED",
    "message": "Rate limit exceeded. Try again in 60 seconds.",
    "retry_after": 60
  }
}
```

**Retry-After** header is included:
```
Retry-After: 60
```

---

## Best Practices

### 1. Use Batch Operations

Instead of indexing documents one by one:

❌ **Bad**:
```javascript
for (const doc of documents) {
  await indexDocument(doc);  // 1000 requests
}
```

✅ **Good**:
```javascript
await indexBatch(documents);  // 1 request
```

### 2. Cache Search Results

Implement caching for frequently searched queries:

```javascript
const cacheKey = `search:${collection}:${query}`;
let results = cache.get(cacheKey);

if (!results) {
  results = await search(collection, query);
  cache.set(cacheKey, results, 300); // 5 min TTL
}
```

### 3. Use Pagination

Always use pagination for large result sets:

```javascript
// Get page 2 with 20 results
const results = await search({
  collection: 'products',
  query: 'laptop',
  limit: 20,
  offset: 20
});
```

### 4. Handle Errors Gracefully

```javascript
try {
  const results = await search(collection, query);
} catch (error) {
  if (error.code === 'RATE_LIMIT_EXCEEDED') {
    // Wait and retry
    await sleep(error.retry_after * 1000);
    return search(collection, query);
  }
  throw error;
}
```

### 5. Use Filters Before Searching

Filters are faster than query matching:

```javascript
// Apply filters first
const results = await search({
  collection: 'products',
  query: 'laptop',
  filters: {
    inStock: true,
    price: { $lte: 1000 }
  }
});
```

---

## Code Examples

### JavaScript/Node.js

```javascript
const axios = require('axios');

const client = axios.create({
  baseURL: 'https://api.aacsearch.com/v1',
  headers: {
    'Authorization': `Bearer ${process.env.AACSEARCH_API_KEY}`,
    'Content-Type': 'application/json'
  }
});

// Search
async function search(collection, query) {
  const response = await client.post('/search', {
    collection,
    query
  });
  return response.data;
}

// Index document
async function indexDocument(collection, document) {
  const response = await client.post('/documents', {
    collection,
    document
  });
  return response.data;
}

// Usage
const results = await search('products', 'laptop');
console.log(results);
```

### Python

```python
import requests
import os

class AACSearchClient:
    def __init__(self, api_key):
        self.base_url = 'https://api.aacsearch.com/v1'
        self.headers = {
            'Authorization': f'Bearer {api_key}',
            'Content-Type': 'application/json'
        }

    def search(self, collection, query, **kwargs):
        response = requests.post(
            f'{self.base_url}/search',
            headers=self.headers,
            json={
                'collection': collection,
                'query': query,
                **kwargs
            }
        )
        response.raise_for_status()
        return response.json()

    def index_document(self, collection, document):
        response = requests.post(
            f'{self.base_url}/documents',
            headers=self.headers,
            json={
                'collection': collection,
                'document': document
            }
        )
        response.raise_for_status()
        return response.json()

# Usage
client = AACSearchClient(os.getenv('AACSEARCH_API_KEY'))
results = client.search('products', 'laptop')
print(results)
```

### cURL

```bash
# Search
curl -X POST https://api.aacsearch.com/v1/search \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "collection": "products",
    "query": "laptop",
    "limit": 10
  }'

# Index document
curl -X POST https://api.aacsearch.com/v1/documents \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "collection": "products",
    "document": {
      "id": "prod_123",
      "title": "Dell XPS 13",
      "price": 999.99
    }
  }'

# Get collections
curl -X GET https://api.aacsearch.com/v1/collections \
  -H "Authorization: Bearer YOUR_API_KEY"
```

---

## Support

- **Documentation**: [https://docs.aacsearch.com](https://docs.aacsearch.com)
- **API Status**: [https://status.aacsearch.com](https://status.aacsearch.com)
- **Support Email**: support@aacsearch.com
- **Community Discord**: [https://discord.gg/aacsearch](https://discord.gg/aacsearch)

---

**Related Documentation**:
- [Architecture Overview](./ARCHITECTURE.md)
- [User Guide](./USER_GUIDE.md)
- [Quickstart Guide](./quickstart.md)
- [Authentication Guide](./authentication.md)
