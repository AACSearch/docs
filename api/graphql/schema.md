# GraphQL API Schema

## Overview

The GraphQL API provides a flexible, type-safe interface for querying and manipulating your search index. It offers a single endpoint with a comprehensive schema that supports introspection, enabling powerful tooling and IDE integration.

## Endpoint

```
POST https://api.example.com/graphql
```

## Authentication

Include your API key in the Authorization header:

```bash
curl -X POST https://api.example.com/graphql \
  -H "Authorization: Bearer sk_live_abc123def456ghi789" \
  -H "Content-Type: application/json" \
  -d '{
    "query": "{ __typename }"
  }'
```

## Schema Overview

### Root Types

```graphql
schema {
  query: Query
  mutation: Mutation
  subscription: Subscription
}
```

## Object Types

### Document

Represents a searchable document in the index.

```graphql
type Document {
  id: ID!
  title: String!
  content: String!
  metadata: JSON
  score: Float
  highlights: [Highlight!]
  createdAt: DateTime!
  updatedAt: DateTime!
}
```

#### Field Descriptions

| Field | Type | Description |
|-------|------|-------------|
| `id` | ID! | Unique document identifier |
| `title` | String! | Document title |
| `content` | String! | Document content |
| `metadata` | JSON | Flexible metadata object |
| `score` | Float | Relevance score (only in search results) |
| `highlights` | [Highlight!] | Highlighted text fragments |
| `createdAt` | DateTime! | Creation timestamp |
| `updatedAt` | DateTime! | Last update timestamp |

### Highlight

Represents highlighted text fragments in search results.

```graphql
type Highlight {
  field: String!
  fragments: [String!]!
}
```

### SearchResult

Paginated search results with metadata.

```graphql
type SearchResult {
  documents: [Document!]!
  total: Int!
  page: Int!
  limit: Int!
  took: Int!
  facets: [Facet!]
}
```

#### Field Descriptions

| Field | Type | Description |
|-------|------|-------------|
| `documents` | [Document!]! | Array of matching documents |
| `total` | Int! | Total number of matches |
| `page` | Int! | Current page number |
| `limit` | Int! | Results per page |
| `took` | Int! | Query execution time in milliseconds |
| `facets` | [Facet!] | Faceted search results |

### Facet

Aggregated facet values.

```graphql
type Facet {
  field: String!
  buckets: [FacetBucket!]!
}

type FacetBucket {
  key: String!
  count: Int!
}
```

### Collection

Represents a collection of documents.

```graphql
type Collection {
  id: ID!
  name: String!
  description: String
  documentCount: Int!
  documents(limit: Int, offset: Int): [Document!]!
  settings: CollectionSettings
  createdAt: DateTime!
  updatedAt: DateTime!
}

type CollectionSettings {
  public: Boolean!
  autoIndex: Boolean!
}
```

### Analytics

Analytics data structures.

```graphql
type SearchMetrics {
  totalSearches: Int!
  uniqueQueries: Int!
  averageResults: Float!
  averageResponseTime: Int!
  zeroResultSearches: Int!
  zeroResultRate: Float!
}

type DocumentMetrics {
  id: ID!
  title: String!
  views: Int!
  clicks: Int!
  clickThroughRate: Float!
  averageTimeOnPage: Int!
  bounceRate: Float!
}

type TimeSeriesData {
  date: Date!
  value: Float!
}
```

### User

Represents a user or API consumer.

```graphql
type User {
  id: ID!
  email: String!
  name: String
  createdAt: DateTime!
}
```

### APIKey

Represents an API key.

```graphql
type APIKey {
  id: ID!
  name: String!
  keyPrefix: String!
  scopes: [String!]!
  lastUsedAt: DateTime
  createdAt: DateTime!
  expiresAt: DateTime
}
```

### Webhook

Represents a webhook configuration.

```graphql
type Webhook {
  id: ID!
  url: String!
  events: [String!]!
  description: String
  active: Boolean!
  secret: String!
  statistics: WebhookStatistics
  createdAt: DateTime!
  updatedAt: DateTime!
}

type WebhookStatistics {
  totalDeliveries: Int!
  successfulDeliveries: Int!
  failedDeliveries: Int!
  successRate: Float!
  lastDelivery: DateTime
}
```

## Input Types

### SearchInput

Input for search queries.

```graphql
input SearchInput {
  query: String!
  limit: Int
  offset: Int
  page: Int
  sort: SortField
  order: SortOrder
  fields: [String!]
  filters: JSON
  highlight: HighlightInput
  facets: [FacetInput!]
  boost: JSON
  fuzzy: Boolean
}

enum SortField {
  RELEVANCE
  CREATED_AT
  UPDATED_AT
  TITLE
}

enum SortOrder {
  ASC
  DESC
}

input HighlightInput {
  enabled: Boolean!
  fields: [String!]!
  preTag: String
  postTag: String
  fragmentSize: Int
  numberOfFragments: Int
}

input FacetInput {
  field: String!
  size: Int
}
```

### DocumentInput

Input for creating/updating documents.

```graphql
input DocumentInput {
  id: ID
  title: String!
  content: String!
  metadata: JSON
}

input DocumentUpdateInput {
  title: String
  content: String
  metadata: JSON
}
```

### CollectionInput

Input for creating/updating collections.

```graphql
input CollectionInput {
  name: String!
  description: String
  settings: CollectionSettingsInput
}

input CollectionSettingsInput {
  public: Boolean
  autoIndex: Boolean
}
```

### FilterInput

Flexible filtering input.

```graphql
input FilterInput {
  field: String!
  operator: FilterOperator!
  value: JSON!
}

enum FilterOperator {
  EQ
  NE
  GT
  GTE
  LT
  LTE
  IN
  NIN
  CONTAINS
  STARTS_WITH
  EXISTS
}
```

### DateRangeInput

Date range specification.

```graphql
input DateRangeInput {
  start: DateTime!
  end: DateTime!
  granularity: Granularity
}

enum Granularity {
  MINUTE
  HOUR
  DAY
  WEEK
  MONTH
  QUARTER
  YEAR
}
```

## Scalar Types

### DateTime

ISO 8601 date-time string.

```graphql
scalar DateTime
```

Example: `"2025-10-22T10:30:00Z"`

### Date

ISO 8601 date string.

```graphql
scalar Date
```

Example: `"2025-10-22"`

### JSON

Arbitrary JSON value.

```graphql
scalar JSON
```

Example: `{"key": "value", "nested": {"data": 123}}`

## Enums

### WebhookEventType

```graphql
enum WebhookEventType {
  DOCUMENT_CREATED
  DOCUMENT_UPDATED
  DOCUMENT_DELETED
  SEARCH_PERFORMED
  SEARCH_ZERO_RESULTS
  COLLECTION_CREATED
  COLLECTION_UPDATED
  COLLECTION_DELETED
  INDEX_REINDEXED
  API_RATE_LIMIT
  REPORT_GENERATED
}
```

## Interfaces

### Node

Standard Relay-style node interface.

```graphql
interface Node {
  id: ID!
}
```

### Timestamped

Interface for objects with timestamps.

```graphql
interface Timestamped {
  createdAt: DateTime!
  updatedAt: DateTime!
}
```

## Unions

### SearchSuggestion

```graphql
union SearchSuggestion = QuerySuggestion | DocumentSuggestion

type QuerySuggestion {
  text: String!
  score: Float!
  count: Int!
}

type DocumentSuggestion {
  document: Document!
  reason: String!
}
```

## Directives

### @deprecated

Mark fields as deprecated.

```graphql
type OldDocument {
  id: ID!
  name: String! @deprecated(reason: "Use 'title' instead")
  title: String!
}
```

### @include / @skip

Conditional field inclusion.

```graphql
query GetDocument($withMetadata: Boolean!) {
  document(id: "doc_123") {
    id
    title
    metadata @include(if: $withMetadata)
  }
}
```

### @defer / @stream

Progressive data delivery (experimental).

```graphql
query GetDocuments {
  documents(limit: 100) @stream {
    id
    title
  }
}
```

## Pagination

### Offset-Based Pagination

```graphql
type Query {
  documents(limit: Int, offset: Int): [Document!]!
}
```

### Cursor-Based Pagination (Relay)

```graphql
type DocumentConnection {
  edges: [DocumentEdge!]!
  pageInfo: PageInfo!
  totalCount: Int!
}

type DocumentEdge {
  node: Document!
  cursor: String!
}

type PageInfo {
  hasNextPage: Boolean!
  hasPreviousPage: Boolean!
  startCursor: String
  endCursor: String
}

type Query {
  documentsConnection(
    first: Int
    after: String
    last: Int
    before: String
  ): DocumentConnection!
}
```

## Error Handling

### Error Type

```graphql
type Error {
  message: String!
  code: String!
  field: String
  details: JSON
}
```

### Response with Errors

GraphQL responses include an `errors` array for any issues:

```json
{
  "data": null,
  "errors": [
    {
      "message": "Document not found",
      "locations": [{"line": 2, "column": 3}],
      "path": ["document"],
      "extensions": {
        "code": "NOT_FOUND",
        "documentId": "doc_123"
      }
    }
  ]
}
```

## Introspection

### Query Schema

Retrieve the complete schema:

```bash
curl -X POST https://api.example.com/graphql \
  -H "Authorization: Bearer sk_live_abc123def456ghi789" \
  -H "Content-Type: application/json" \
  -d '{
    "query": "{ __schema { types { name } } }"
  }'
```

### Query Type Information

Get details about a specific type:

```bash
curl -X POST https://api.example.com/graphql \
  -H "Authorization: Bearer sk_live_abc123def456ghi789" \
  -H "Content-Type: application/json" \
  -d '{
    "query": "{ __type(name: \"Document\") { name fields { name type { name } } } }"
  }'
```

#### Response

```json
{
  "data": {
    "__type": {
      "name": "Document",
      "fields": [
        {"name": "id", "type": {"name": "ID"}},
        {"name": "title", "type": {"name": "String"}},
        {"name": "content", "type": {"name": "String"}},
        {"name": "metadata", "type": {"name": "JSON"}},
        {"name": "createdAt", "type": {"name": "DateTime"}},
        {"name": "updatedAt", "type": {"name": "DateTime"}}
      ]
    }
  }
}
```

### Full Introspection Query

```graphql
query IntrospectionQuery {
  __schema {
    queryType { name }
    mutationType { name }
    subscriptionType { name }
    types {
      ...FullType
    }
    directives {
      name
      description
      locations
      args {
        ...InputValue
      }
    }
  }
}

fragment FullType on __Type {
  kind
  name
  description
  fields(includeDeprecated: true) {
    name
    description
    args {
      ...InputValue
    }
    type {
      ...TypeRef
    }
    isDeprecated
    deprecationReason
  }
  inputFields {
    ...InputValue
  }
  interfaces {
    ...TypeRef
  }
  enumValues(includeDeprecated: true) {
    name
    description
    isDeprecated
    deprecationReason
  }
  possibleTypes {
    ...TypeRef
  }
}

fragment InputValue on __InputValue {
  name
  description
  type { ...TypeRef }
  defaultValue
}

fragment TypeRef on __Type {
  kind
  name
  ofType {
    kind
    name
    ofType {
      kind
      name
      ofType {
        kind
        name
        ofType {
          kind
          name
          ofType {
            kind
            name
            ofType {
              kind
              name
              ofType {
                kind
                name
              }
            }
          }
        }
      }
    }
  }
}
```

## GraphQL Playground

Access the interactive GraphQL Playground:

```
https://api.example.com/graphql/playground
```

The playground provides:
- Interactive query editor with syntax highlighting
- Auto-completion based on schema
- Real-time query validation
- Documentation explorer
- Query history

## Example: Using GraphQL with cURL

### Simple Query

```bash
curl -X POST https://api.example.com/graphql \
  -H "Authorization: Bearer sk_live_abc123def456ghi789" \
  -H "Content-Type: application/json" \
  -d '{
    "query": "query { documents(limit: 5) { id title createdAt } }"
  }'
```

### Query with Variables

```bash
curl -X POST https://api.example.com/graphql \
  -H "Authorization: Bearer sk_live_abc123def456ghi789" \
  -H "Content-Type: application/json" \
  -d '{
    "query": "query GetDocument($id: ID!) { document(id: $id) { id title content } }",
    "variables": {
      "id": "doc_123"
    }
  }'
```

### Mutation

```bash
curl -X POST https://api.example.com/graphql \
  -H "Authorization: Bearer sk_live_abc123def456ghi789" \
  -H "Content-Type: application/json" \
  -d '{
    "query": "mutation CreateDocument($input: DocumentInput!) { createDocument(input: $input) { id title } }",
    "variables": {
      "input": {
        "title": "New Document",
        "content": "Content here...",
        "metadata": {"category": "Tech"}
      }
    }
  }'
```

## Schema SDL (Full Schema Definition)

```graphql
# Root Types
schema {
  query: Query
  mutation: Mutation
  subscription: Subscription
}

# Query Type
type Query {
  # Documents
  document(id: ID!): Document
  documents(limit: Int, offset: Int, filters: JSON): [Document!]!
  documentsConnection(first: Int, after: String, last: Int, before: String): DocumentConnection!

  # Search
  search(input: SearchInput!): SearchResult!
  suggest(query: String!, limit: Int): [QuerySuggestion!]!
  similar(documentId: ID!, limit: Int): [Document!]!

  # Collections
  collection(id: ID!): Collection
  collections(limit: Int, offset: Int): [Collection!]!

  # Analytics
  searchMetrics(dateRange: DateRangeInput!): SearchMetrics!
  documentMetrics(id: ID!, dateRange: DateRangeInput!): DocumentMetrics!

  # User & API
  currentUser: User!
  apiKeys: [APIKey!]!

  # Webhooks
  webhook(id: ID!): Webhook
  webhooks: [Webhook!]!
}

# Mutation Type
type Mutation {
  # Documents
  createDocument(input: DocumentInput!): Document!
  updateDocument(id: ID!, input: DocumentUpdateInput!): Document!
  deleteDocument(id: ID!): Boolean!
  bulkCreateDocuments(inputs: [DocumentInput!]!): [Document!]!

  # Collections
  createCollection(input: CollectionInput!): Collection!
  updateCollection(id: ID!, input: CollectionInput!): Collection!
  deleteCollection(id: ID!): Boolean!
  addDocumentsToCollection(collectionId: ID!, documentIds: [ID!]!): Collection!
  removeDocumentsFromCollection(collectionId: ID!, documentIds: [ID!]!): Collection!

  # Webhooks
  createWebhook(url: String!, events: [WebhookEventType!]!): Webhook!
  updateWebhook(id: ID!, url: String, events: [WebhookEventType!]): Webhook!
  deleteWebhook(id: ID!): Boolean!
}

# Subscription Type
type Subscription {
  documentCreated: Document!
  documentUpdated(id: ID): Document!
  documentDeleted: ID!
  searchPerformed: SearchEvent!
}

type SearchEvent {
  query: String!
  resultsCount: Int!
  timestamp: DateTime!
}
```

## Best Practices

1. **Use Fragments**: Reuse common field selections with fragments
2. **Request Only Needed Fields**: GraphQL allows precise data fetching
3. **Use Variables**: Parameterize queries for better caching and security
4. **Leverage Introspection**: Use schema introspection for tooling and documentation
5. **Handle Errors**: Check both `data` and `errors` in responses
6. **Use Aliases**: Query the same field multiple times with different arguments
7. **Batch Requests**: Combine multiple queries in a single request
8. **Use Persisted Queries**: For production, use persisted queries for security
9. **Monitor Query Complexity**: Be aware of nested queries that may be expensive
10. **Enable Compression**: Use gzip compression for large responses
