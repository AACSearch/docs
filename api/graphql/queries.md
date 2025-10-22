# GraphQL API Queries

## Overview

This document provides comprehensive examples of GraphQL queries for searching documents, retrieving analytics, and accessing data from your search index.

## Basic Queries

### Get Single Document

Retrieve a specific document by ID.

```graphql
query GetDocument {
  document(id: "doc_123") {
    id
    title
    content
    metadata
    createdAt
    updatedAt
  }
}
```

#### cURL Example

```bash
curl -X POST https://api.example.com/graphql \
  -H "Authorization: Bearer sk_live_abc123def456ghi789" \
  -H "Content-Type: application/json" \
  -d '{
    "query": "query GetDocument { document(id: \"doc_123\") { id title content metadata createdAt updatedAt } }"
  }'
```

#### Response

```json
{
  "data": {
    "document": {
      "id": "doc_123",
      "title": "Introduction to Machine Learning",
      "content": "Machine learning is a subset of artificial intelligence...",
      "metadata": {
        "author": "Jane Doe",
        "category": "Technology",
        "tags": ["AI", "ML", "Data Science"]
      },
      "createdAt": "2025-10-15T10:30:00Z",
      "updatedAt": "2025-10-20T14:20:00Z"
    }
  }
}
```

### Get Multiple Documents

Retrieve a list of documents with pagination.

```graphql
query GetDocuments {
  documents(limit: 10, offset: 0) {
    id
    title
    createdAt
  }
}
```

#### cURL Example

```bash
curl -X POST https://api.example.com/graphql \
  -H "Authorization: Bearer sk_live_abc123def456ghi789" \
  -H "Content-Type: application/json" \
  -d '{
    "query": "query GetDocuments { documents(limit: 10, offset: 0) { id title createdAt } }"
  }'
```

#### Response

```json
{
  "data": {
    "documents": [
      {
        "id": "doc_123",
        "title": "Introduction to Machine Learning",
        "createdAt": "2025-10-15T10:30:00Z"
      },
      {
        "id": "doc_456",
        "title": "Deep Learning Fundamentals",
        "createdAt": "2025-10-18T09:15:00Z"
      }
    ]
  }
}
```

## Search Queries

### Basic Search

Perform a simple text search.

```graphql
query SearchDocuments {
  search(input: {
    query: "machine learning"
    limit: 10
  }) {
    documents {
      id
      title
      content
      score
      createdAt
    }
    total
    took
  }
}
```

#### cURL Example

```bash
curl -X POST https://api.example.com/graphql \
  -H "Authorization: Bearer sk_live_abc123def456ghi789" \
  -H "Content-Type: application/json" \
  -d '{
    "query": "query SearchDocuments { search(input: { query: \"machine learning\", limit: 10 }) { documents { id title content score createdAt } total took } }"
  }'
```

#### Response

```json
{
  "data": {
    "search": {
      "documents": [
        {
          "id": "doc_123",
          "title": "Introduction to Machine Learning",
          "content": "Machine learning is a subset of artificial intelligence...",
          "score": 0.95,
          "createdAt": "2025-10-15T10:30:00Z"
        },
        {
          "id": "doc_456",
          "title": "Advanced Machine Learning Techniques",
          "content": "Deep learning and neural networks are advanced...",
          "score": 0.89,
          "createdAt": "2025-10-18T09:15:00Z"
        }
      ],
      "total": 156,
      "took": 23
    }
  }
}
```

### Search with Filters

Search with additional filtering criteria.

```graphql
query SearchWithFilters {
  search(input: {
    query: "machine learning"
    limit: 10
    filters: {
      category: "Technology"
      "metadata.published": true
    }
  }) {
    documents {
      id
      title
      score
      metadata
    }
    total
  }
}
```

#### cURL Example

```bash
curl -X POST https://api.example.com/graphql \
  -H "Authorization: Bearer sk_live_abc123def456ghi789" \
  -H "Content-Type: application/json" \
  -d '{
    "query": "query SearchWithFilters { search(input: { query: \"machine learning\", limit: 10, filters: { category: \"Technology\", \"metadata.published\": true } }) { documents { id title score metadata } total } }"
  }'
```

### Search with Highlighting

Get search results with highlighted matches.

```graphql
query SearchWithHighlights {
  search(input: {
    query: "machine learning"
    limit: 5
    highlight: {
      enabled: true
      fields: ["title", "content"]
      preTag: "<mark>"
      postTag: "</mark>"
      fragmentSize: 150
      numberOfFragments: 3
    }
  }) {
    documents {
      id
      title
      score
      highlights {
        field
        fragments
      }
    }
    total
  }
}
```

#### cURL Example

```bash
curl -X POST https://api.example.com/graphql \
  -H "Authorization: Bearer sk_live_abc123def456ghi789" \
  -H "Content-Type: application/json" \
  -d @- <<'EOF'
{
  "query": "query SearchWithHighlights { search(input: { query: \"machine learning\", limit: 5, highlight: { enabled: true, fields: [\"title\", \"content\"], preTag: \"<mark>\", postTag: \"</mark>\", fragmentSize: 150, numberOfFragments: 3 } }) { documents { id title score highlights { field fragments } } total } }"
}
EOF
```

#### Response

```json
{
  "data": {
    "search": {
      "documents": [
        {
          "id": "doc_123",
          "title": "Introduction to Machine Learning",
          "score": 0.95,
          "highlights": [
            {
              "field": "title",
              "fragments": ["Introduction to <mark>Machine Learning</mark>"]
            },
            {
              "field": "content",
              "fragments": [
                "<mark>Machine learning</mark> is a subset of artificial intelligence...",
                "...applications of <mark>machine learning</mark> include computer vision...",
                "...the future of <mark>machine learning</mark> is promising..."
              ]
            }
          ]
        }
      ],
      "total": 156
    }
  }
}
```

### Search with Facets

Get aggregated facet data along with search results.

```graphql
query SearchWithFacets {
  search(input: {
    query: "machine learning"
    limit: 10
    facets: [
      { field: "metadata.category", size: 10 }
      { field: "metadata.author", size: 5 }
      { field: "metadata.tags", size: 20 }
    ]
  }) {
    documents {
      id
      title
      score
    }
    total
    facets {
      field
      buckets {
        key
        count
      }
    }
  }
}
```

#### cURL Example

```bash
curl -X POST https://api.example.com/graphql \
  -H "Authorization: Bearer sk_live_abc123def456ghi789" \
  -H "Content-Type: application/json" \
  -d @- <<'EOF'
{
  "query": "query SearchWithFacets { search(input: { query: \"machine learning\", limit: 10, facets: [{ field: \"metadata.category\", size: 10 }, { field: \"metadata.author\", size: 5 }, { field: \"metadata.tags\", size: 20 }] }) { documents { id title score } total facets { field buckets { key count } } } }"
}
EOF
```

#### Response

```json
{
  "data": {
    "search": {
      "documents": [...],
      "total": 156,
      "facets": [
        {
          "field": "metadata.category",
          "buckets": [
            {"key": "Technology", "count": 89},
            {"key": "Science", "count": 45},
            {"key": "Business", "count": 22}
          ]
        },
        {
          "field": "metadata.author",
          "buckets": [
            {"key": "Jane Doe", "count": 34},
            {"key": "John Smith", "count": 28},
            {"key": "Alice Johnson", "count": 19}
          ]
        },
        {
          "field": "metadata.tags",
          "buckets": [
            {"key": "AI", "count": 76},
            {"key": "ML", "count": 65},
            {"key": "Data Science", "count": 54}
          ]
        }
      ]
    }
  }
}
```

### Search with Sorting

Sort search results by different fields.

```graphql
query SearchWithSorting {
  search(input: {
    query: "machine learning"
    limit: 10
    sort: CREATED_AT
    order: DESC
  }) {
    documents {
      id
      title
      score
      createdAt
    }
    total
  }
}
```

### Fuzzy Search

Search with fuzzy matching for typo tolerance.

```graphql
query FuzzySearch {
  search(input: {
    query: "machne lerning"
    limit: 10
    fuzzy: true
  }) {
    documents {
      id
      title
      score
    }
    total
  }
}
```

### Field Boosting

Boost specific fields to prioritize matches.

```graphql
query SearchWithBoosting {
  search(input: {
    query: "machine learning"
    limit: 10
    boost: {
      title: 3.0
      content: 1.0
      "metadata.tags": 2.0
    }
  }) {
    documents {
      id
      title
      score
    }
    total
  }
}
```

## Query with Variables

### Parameterized Search

Use variables for dynamic queries.

```graphql
query SearchDocuments($searchQuery: String!, $limit: Int!, $filters: JSON) {
  search(input: {
    query: $searchQuery
    limit: $limit
    filters: $filters
  }) {
    documents {
      id
      title
      content
      score
      metadata
    }
    total
    took
  }
}
```

#### cURL Example with Variables

```bash
curl -X POST https://api.example.com/graphql \
  -H "Authorization: Bearer sk_live_abc123def456ghi789" \
  -H "Content-Type: application/json" \
  -d @- <<'EOF'
{
  "query": "query SearchDocuments($searchQuery: String!, $limit: Int!, $filters: JSON) { search(input: { query: $searchQuery, limit: $limit, filters: $filters }) { documents { id title content score metadata } total took } }",
  "variables": {
    "searchQuery": "machine learning",
    "limit": 20,
    "filters": {
      "category": "Technology",
      "metadata.published": true
    }
  }
}
EOF
```

### Conditional Fields

Include fields conditionally based on variables.

```graphql
query GetDocument($id: ID!, $includeContent: Boolean!, $includeMetadata: Boolean!) {
  document(id: $id) {
    id
    title
    content @include(if: $includeContent)
    metadata @include(if: $includeMetadata)
    createdAt
  }
}
```

#### cURL Example

```bash
curl -X POST https://api.example.com/graphql \
  -H "Authorization: Bearer sk_live_abc123def456ghi789" \
  -H "Content-Type: application/json" \
  -d @- <<'EOF'
{
  "query": "query GetDocument($id: ID!, $includeContent: Boolean!, $includeMetadata: Boolean!) { document(id: $id) { id title content @include(if: $includeContent) metadata @include(if: $includeMetadata) createdAt } }",
  "variables": {
    "id": "doc_123",
    "includeContent": true,
    "includeMetadata": false
  }
}
EOF
```

## Search Suggestions

### Get Query Suggestions

Get autocomplete suggestions for search queries.

```graphql
query GetSuggestions {
  suggest(query: "mach", limit: 5) {
    text
    score
    count
  }
}
```

#### cURL Example

```bash
curl -X POST https://api.example.com/graphql \
  -H "Authorization: Bearer sk_live_abc123def456ghi789" \
  -H "Content-Type: application/json" \
  -d '{
    "query": "query GetSuggestions { suggest(query: \"mach\", limit: 5) { text score count } }"
  }'
```

#### Response

```json
{
  "data": {
    "suggest": [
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

### Similar Documents

Find documents similar to a given document.

```graphql
query GetSimilarDocuments {
  similar(documentId: "doc_123", limit: 5) {
    id
    title
    score
    metadata
  }
}
```

#### cURL Example

```bash
curl -X POST https://api.example.com/graphql \
  -H "Authorization: Bearer sk_live_abc123def456ghi789" \
  -H "Content-Type: application/json" \
  -d '{
    "query": "query GetSimilarDocuments { similar(documentId: \"doc_123\", limit: 5) { id title score metadata } }"
  }'
```

## Collection Queries

### Get Collection

Retrieve a collection with its documents.

```graphql
query GetCollection {
  collection(id: "col_abc123") {
    id
    name
    description
    documentCount
    documents(limit: 10) {
      id
      title
      createdAt
    }
    settings {
      public
      autoIndex
    }
    createdAt
  }
}
```

#### cURL Example

```bash
curl -X POST https://api.example.com/graphql \
  -H "Authorization: Bearer sk_live_abc123def456ghi789" \
  -H "Content-Type: application/json" \
  -d '{
    "query": "query GetCollection { collection(id: \"col_abc123\") { id name description documentCount documents(limit: 10) { id title createdAt } settings { public autoIndex } createdAt } }"
  }'
```

### List Collections

Get all collections.

```graphql
query ListCollections {
  collections(limit: 20, offset: 0) {
    id
    name
    description
    documentCount
    createdAt
  }
}
```

## Analytics Queries

### Search Metrics

Retrieve search performance metrics.

```graphql
query GetSearchMetrics {
  searchMetrics(dateRange: {
    start: "2025-10-01T00:00:00Z"
    end: "2025-10-22T23:59:59Z"
    granularity: DAY
  }) {
    totalSearches
    uniqueQueries
    averageResults
    averageResponseTime
    zeroResultSearches
    zeroResultRate
  }
}
```

#### cURL Example

```bash
curl -X POST https://api.example.com/graphql \
  -H "Authorization: Bearer sk_live_abc123def456ghi789" \
  -H "Content-Type: application/json" \
  -d @- <<'EOF'
{
  "query": "query GetSearchMetrics { searchMetrics(dateRange: { start: \"2025-10-01T00:00:00Z\", end: \"2025-10-22T23:59:59Z\", granularity: DAY }) { totalSearches uniqueQueries averageResults averageResponseTime zeroResultSearches zeroResultRate } }"
}
EOF
```

#### Response

```json
{
  "data": {
    "searchMetrics": {
      "totalSearches": 15678,
      "uniqueQueries": 3456,
      "averageResults": 12.5,
      "averageResponseTime": 45,
      "zeroResultSearches": 234,
      "zeroResultRate": 0.015
    }
  }
}
```

### Document Metrics

Get analytics for a specific document.

```graphql
query GetDocumentMetrics {
  documentMetrics(
    id: "doc_123"
    dateRange: {
      start: "2025-10-01T00:00:00Z"
      end: "2025-10-22T23:59:59Z"
    }
  ) {
    id
    title
    views
    clicks
    clickThroughRate
    averageTimeOnPage
    bounceRate
  }
}
```

#### cURL Example

```bash
curl -X POST https://api.example.com/graphql \
  -H "Authorization: Bearer sk_live_abc123def456ghi789" \
  -H "Content-Type: application/json" \
  -d @- <<'EOF'
{
  "query": "query GetDocumentMetrics { documentMetrics(id: \"doc_123\", dateRange: { start: \"2025-10-01T00:00:00Z\", end: \"2025-10-22T23:59:59Z\" }) { id title views clicks clickThroughRate averageTimeOnPage bounceRate } }"
}
EOF
```

## User & API Queries

### Current User

Get information about the authenticated user.

```graphql
query GetCurrentUser {
  currentUser {
    id
    email
    name
    createdAt
  }
}
```

### List API Keys

Get all API keys for the current user.

```graphql
query ListAPIKeys {
  apiKeys {
    id
    name
    keyPrefix
    scopes
    lastUsedAt
    createdAt
    expiresAt
  }
}
```

## Webhook Queries

### Get Webhook

Retrieve webhook configuration and statistics.

```graphql
query GetWebhook {
  webhook(id: "webhook_123") {
    id
    url
    events
    description
    active
    statistics {
      totalDeliveries
      successfulDeliveries
      failedDeliveries
      successRate
      lastDelivery
    }
    createdAt
  }
}
```

### List Webhooks

Get all configured webhooks.

```graphql
query ListWebhooks {
  webhooks {
    id
    url
    events
    active
    statistics {
      successRate
      lastDelivery
    }
    createdAt
  }
}
```

## Advanced Query Patterns

### Using Fragments

Reuse common field selections.

```graphql
fragment DocumentFields on Document {
  id
  title
  content
  metadata
  createdAt
  updatedAt
}

query GetMultipleDocuments {
  doc1: document(id: "doc_123") {
    ...DocumentFields
  }
  doc2: document(id: "doc_456") {
    ...DocumentFields
  }
}
```

### Aliases

Query the same field multiple times with different arguments.

```graphql
query MultipleSearches {
  techArticles: search(input: {
    query: "machine learning"
    filters: { category: "Technology" }
    limit: 5
  }) {
    documents {
      id
      title
    }
    total
  }

  scienceArticles: search(input: {
    query: "machine learning"
    filters: { category: "Science" }
    limit: 5
  }) {
    documents {
      id
      title
    }
    total
  }
}
```

#### cURL Example

```bash
curl -X POST https://api.example.com/graphql \
  -H "Authorization: Bearer sk_live_abc123def456ghi789" \
  -H "Content-Type: application/json" \
  -d @- <<'EOF'
{
  "query": "query MultipleSearches { techArticles: search(input: { query: \"machine learning\", filters: { category: \"Technology\" }, limit: 5 }) { documents { id title } total } scienceArticles: search(input: { query: \"machine learning\", filters: { category: \"Science\" }, limit: 5 }) { documents { id title } total } }"
}
EOF
```

### Nested Queries

Query related data in a single request.

```graphql
query NestedQuery {
  collection(id: "col_abc123") {
    id
    name
    documents(limit: 5) {
      id
      title
      metadata
    }
  }
}
```

### Complex Analytics Query

Combine multiple analytics data points.

```graphql
query CompleteAnalytics($start: DateTime!, $end: DateTime!) {
  searchMetrics(dateRange: { start: $start, end: $end, granularity: DAY }) {
    totalSearches
    uniqueQueries
    averageResponseTime
    zeroResultRate
  }

  topDocument: documentMetrics(
    id: "doc_123"
    dateRange: { start: $start, end: $end }
  ) {
    views
    clicks
    clickThroughRate
  }
}
```

## Best Practices

1. **Request Only Needed Fields**: GraphQL allows you to request exactly what you need
2. **Use Variables**: Parameterize queries for better caching and security
3. **Leverage Fragments**: Reuse common field selections to keep queries DRY
4. **Use Aliases**: Query the same field multiple times with different arguments
5. **Batch Related Queries**: Combine multiple queries in a single request
6. **Monitor Query Complexity**: Be aware of deeply nested queries
7. **Handle Pagination**: Use limit and offset for large result sets
8. **Cache Responses**: Cache frequently accessed queries
9. **Handle Errors Gracefully**: Check both `data` and `errors` in responses
10. **Use Introspection**: Explore the schema to discover available fields
