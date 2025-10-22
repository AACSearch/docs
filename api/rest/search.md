# REST API Search

## Overview

The Search API provides powerful full-text search capabilities across your indexed documents. It supports various search types, filters, sorting, and advanced features like faceting and highlighting.

## Base Endpoint

```
POST /api/v1/search
```

## Basic Search

### Simple Text Search

```bash
curl -X POST https://api.example.com/api/v1/search \
  -H "Authorization: Bearer sk_live_abc123def456ghi789" \
  -H "Content-Type: application/json" \
  -d '{
    "query": "machine learning",
    "limit": 10
  }'
```

#### Response

```json
{
  "status": "success",
  "data": {
    "results": [
      {
        "id": "doc_123",
        "title": "Introduction to Machine Learning",
        "content": "Machine learning is a subset of artificial intelligence...",
        "score": 0.95,
        "metadata": {
          "author": "Jane Doe",
          "category": "Technology",
          "tags": ["AI", "ML", "Data Science"]
        },
        "created_at": "2025-10-15T10:30:00Z",
        "updated_at": "2025-10-20T14:20:00Z"
      },
      {
        "id": "doc_456",
        "title": "Advanced Machine Learning Techniques",
        "content": "Deep learning and neural networks are advanced...",
        "score": 0.89,
        "metadata": {
          "author": "John Smith",
          "category": "Technology",
          "tags": ["Deep Learning", "Neural Networks"]
        },
        "created_at": "2025-10-18T09:15:00Z",
        "updated_at": "2025-10-19T16:45:00Z"
      }
    ],
    "total": 156,
    "page": 1,
    "limit": 10,
    "took_ms": 23
  }
}
```

## Request Parameters

### Required Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `query` | string | Search query text (required) |

### Optional Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `limit` | integer | 10 | Number of results to return (max: 100) |
| `offset` | integer | 0 | Number of results to skip for pagination |
| `page` | integer | 1 | Page number (alternative to offset) |
| `sort` | string | relevance | Sort order: `relevance`, `created_at`, `updated_at`, `title` |
| `order` | string | desc | Sort direction: `asc` or `desc` |
| `fields` | array | all | Specific fields to return |
| `filters` | object | {} | Filter criteria |
| `highlight` | object | {} | Highlighting configuration |
| `facets` | array | [] | Fields to generate facets for |
| `boost` | object | {} | Field boosting configuration |
| `fuzzy` | boolean | false | Enable fuzzy matching |
| `operators` | string | OR | Query operators: `OR` or `AND` |

## Advanced Search Examples

### Pagination

```bash
curl -X POST https://api.example.com/api/v1/search \
  -H "Authorization: Bearer sk_live_abc123def456ghi789" \
  -H "Content-Type: application/json" \
  -d '{
    "query": "machine learning",
    "page": 2,
    "limit": 20
  }'
```

### Filtering

```bash
curl -X POST https://api.example.com/api/v1/search \
  -H "Authorization: Bearer sk_live_abc123def456ghi789" \
  -H "Content-Type: application/json" \
  -d '{
    "query": "machine learning",
    "filters": {
      "category": "Technology",
      "author": "Jane Doe",
      "tags": ["AI", "ML"],
      "created_at": {
        "gte": "2025-01-01T00:00:00Z",
        "lte": "2025-12-31T23:59:59Z"
      }
    }
  }'
```

#### Filter Operators

| Operator | Description | Example |
|----------|-------------|---------|
| `eq` | Equals | `{"status": {"eq": "published"}}` |
| `ne` | Not equals | `{"status": {"ne": "draft"}}` |
| `gt` | Greater than | `{"price": {"gt": 100}}` |
| `gte` | Greater than or equal | `{"price": {"gte": 100}}` |
| `lt` | Less than | `{"price": {"lt": 1000}}` |
| `lte` | Less than or equal | `{"price": {"lte": 1000}}` |
| `in` | In array | `{"category": {"in": ["Tech", "Science"]}}` |
| `nin` | Not in array | `{"category": {"nin": ["Spam", "Archived"]}}` |
| `contains` | String contains | `{"title": {"contains": "guide"}}` |
| `startsWith` | String starts with | `{"title": {"startsWith": "How to"}}` |
| `exists` | Field exists | `{"thumbnail": {"exists": true}}` |

### Sorting

```bash
curl -X POST https://api.example.com/api/v1/search \
  -H "Authorization: Bearer sk_live_abc123def456ghi789" \
  -H "Content-Type: application/json" \
  -d '{
    "query": "machine learning",
    "sort": "created_at",
    "order": "desc",
    "limit": 10
  }'
```

### Field Selection

```bash
curl -X POST https://api.example.com/api/v1/search \
  -H "Authorization: Bearer sk_live_abc123def456ghi789" \
  -H "Content-Type: application/json" \
  -d '{
    "query": "machine learning",
    "fields": ["id", "title", "created_at", "metadata.author"]
  }'
```

#### Response

```json
{
  "status": "success",
  "data": {
    "results": [
      {
        "id": "doc_123",
        "title": "Introduction to Machine Learning",
        "created_at": "2025-10-15T10:30:00Z",
        "metadata": {
          "author": "Jane Doe"
        }
      }
    ],
    "total": 156,
    "page": 1,
    "limit": 10
  }
}
```

### Highlighting

```bash
curl -X POST https://api.example.com/api/v1/search \
  -H "Authorization: Bearer sk_live_abc123def456ghi789" \
  -H "Content-Type: application/json" \
  -d '{
    "query": "machine learning",
    "highlight": {
      "enabled": true,
      "fields": ["title", "content"],
      "pre_tag": "<mark>",
      "post_tag": "</mark>",
      "fragment_size": 150,
      "number_of_fragments": 3
    }
  }'
```

#### Response

```json
{
  "status": "success",
  "data": {
    "results": [
      {
        "id": "doc_123",
        "title": "Introduction to Machine Learning",
        "content": "Machine learning is a subset of artificial intelligence...",
        "score": 0.95,
        "highlight": {
          "title": ["Introduction to <mark>Machine Learning</mark>"],
          "content": [
            "<mark>Machine learning</mark> is a subset of artificial intelligence...",
            "...applications of <mark>machine learning</mark> include computer vision...",
            "...the future of <mark>machine learning</mark> is promising..."
          ]
        }
      }
    ],
    "total": 156
  }
}
```

### Faceted Search

```bash
curl -X POST https://api.example.com/api/v1/search \
  -H "Authorization: Bearer sk_live_abc123def456ghi789" \
  -H "Content-Type: application/json" \
  -d '{
    "query": "machine learning",
    "facets": [
      {
        "field": "category",
        "size": 10
      },
      {
        "field": "author",
        "size": 5
      },
      {
        "field": "tags",
        "size": 20
      }
    ]
  }'
```

#### Response

```json
{
  "status": "success",
  "data": {
    "results": [...],
    "facets": {
      "category": {
        "buckets": [
          {"key": "Technology", "count": 89},
          {"key": "Science", "count": 45},
          {"key": "Business", "count": 22}
        ]
      },
      "author": {
        "buckets": [
          {"key": "Jane Doe", "count": 34},
          {"key": "John Smith", "count": 28},
          {"key": "Alice Johnson", "count": 19}
        ]
      },
      "tags": {
        "buckets": [
          {"key": "AI", "count": 76},
          {"key": "ML", "count": 65},
          {"key": "Data Science", "count": 54}
        ]
      }
    },
    "total": 156
  }
}
```

### Field Boosting

```bash
curl -X POST https://api.example.com/api/v1/search \
  -H "Authorization: Bearer sk_live_abc123def456ghi789" \
  -H "Content-Type: application/json" \
  -d '{
    "query": "machine learning",
    "boost": {
      "title": 3.0,
      "content": 1.0,
      "metadata.tags": 2.0
    }
  }'
```

### Fuzzy Search

```bash
curl -X POST https://api.example.com/api/v1/search \
  -H "Authorization: Bearer sk_live_abc123def456ghi789" \
  -H "Content-Type: application/json" \
  -d '{
    "query": "machne lerning",
    "fuzzy": true,
    "fuzzy_distance": 2
  }'
```

#### Response

```json
{
  "status": "success",
  "data": {
    "results": [
      {
        "id": "doc_123",
        "title": "Introduction to Machine Learning",
        "score": 0.87,
        "matched_query": "machine learning"
      }
    ],
    "total": 156,
    "corrected_query": "machine learning"
  }
}
```

### Boolean Operators

```bash
curl -X POST https://api.example.com/api/v1/search \
  -H "Authorization: Bearer sk_live_abc123def456ghi789" \
  -H "Content-Type: application/json" \
  -d '{
    "query": "(machine OR deep) AND learning NOT tutorial",
    "operators": "AND"
  }'
```

### Phrase Search

```bash
curl -X POST https://api.example.com/api/v1/search \
  -H "Authorization: Bearer sk_live_abc123def456ghi789" \
  -H "Content-Type: application/json" \
  -d '{
    "query": "\"machine learning algorithms\"",
    "phrase_slop": 2
  }'
```

### Complex Search Query

```bash
curl -X POST https://api.example.com/api/v1/search \
  -H "Authorization: Bearer sk_live_abc123def456ghi789" \
  -H "Content-Type: application/json" \
  -d '{
    "query": "machine learning",
    "filters": {
      "category": "Technology",
      "created_at": {
        "gte": "2025-01-01T00:00:00Z"
      },
      "metadata.views": {
        "gt": 1000
      }
    },
    "sort": "created_at",
    "order": "desc",
    "page": 1,
    "limit": 20,
    "fields": ["id", "title", "content", "metadata"],
    "highlight": {
      "enabled": true,
      "fields": ["title", "content"],
      "pre_tag": "<em>",
      "post_tag": "</em>"
    },
    "facets": [
      {"field": "category", "size": 10},
      {"field": "author", "size": 5}
    ],
    "boost": {
      "title": 2.5,
      "content": 1.0
    }
  }'
```

## Search Suggestions

### Get Search Suggestions

```bash
curl -X POST https://api.example.com/api/v1/search/suggest \
  -H "Authorization: Bearer sk_live_abc123def456ghi789" \
  -H "Content-Type: application/json" \
  -d '{
    "query": "mach",
    "limit": 5
  }'
```

#### Response

```json
{
  "status": "success",
  "data": {
    "suggestions": [
      {
        "text": "machine learning",
        "score": 0.95,
        "count": 156
      },
      {
        "text": "machine vision",
        "score": 0.78,
        "count": 45
      },
      {
        "text": "machine translation",
        "score": 0.72,
        "count": 34
      }
    ]
  }
}
```

## Autocomplete

```bash
curl -X POST https://api.example.com/api/v1/search/autocomplete \
  -H "Authorization: Bearer sk_live_abc123def456ghi789" \
  -H "Content-Type: application/json" \
  -d '{
    "query": "machine le",
    "field": "title",
    "limit": 10
  }'
```

#### Response

```json
{
  "status": "success",
  "data": {
    "completions": [
      "machine learning",
      "machine learning algorithms",
      "machine learning tutorial",
      "machine learning basics",
      "machine learning examples"
    ]
  }
}
```

## Similar Documents

```bash
curl -X POST https://api.example.com/api/v1/search/similar \
  -H "Authorization: Bearer sk_live_abc123def456ghi789" \
  -H "Content-Type: application/json" \
  -d '{
    "document_id": "doc_123",
    "limit": 5
  }'
```

#### Response

```json
{
  "status": "success",
  "data": {
    "similar": [
      {
        "id": "doc_456",
        "title": "Advanced Machine Learning Techniques",
        "similarity_score": 0.92
      },
      {
        "id": "doc_789",
        "title": "Deep Learning Fundamentals",
        "similarity_score": 0.87
      }
    ]
  }
}
```

## Search Analytics

### Track Search Query

```bash
curl -X POST https://api.example.com/api/v1/search/track \
  -H "Authorization: Bearer sk_live_abc123def456ghi789" \
  -H "Content-Type: application/json" \
  -d '{
    "query": "machine learning",
    "results_count": 156,
    "clicked_result": "doc_123",
    "user_id": "user_789"
  }'
```

#### Response

```json
{
  "status": "success",
  "message": "Search query tracked successfully"
}
```

## Error Responses

### Invalid Query

```json
{
  "status": "error",
  "error": {
    "code": "invalid_query",
    "message": "Query parameter is required",
    "field": "query"
  }
}
```

### Search Timeout

```json
{
  "status": "error",
  "error": {
    "code": "search_timeout",
    "message": "Search request timed out after 5000ms"
  }
}
```

### Invalid Filter

```json
{
  "status": "error",
  "error": {
    "code": "invalid_filter",
    "message": "Invalid filter operator: 'unknown'",
    "field": "filters.status"
  }
}
```

## Best Practices

1. **Use Pagination**: Always use `limit` and `page`/`offset` for large result sets
2. **Filter Early**: Apply filters to reduce the search space before sorting
3. **Limit Fields**: Use `fields` parameter to return only necessary data
4. **Cache Results**: Cache frequently searched queries to reduce API calls
5. **Use Facets Wisely**: Request only necessary facets to improve performance
6. **Optimize Highlighting**: Limit fragment size and number for better performance
7. **Monitor Performance**: Track `took_ms` in responses to identify slow queries
8. **Use Specific Queries**: More specific queries return better results faster
