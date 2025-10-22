# GraphQL API Mutations

## Overview

This document provides comprehensive examples of GraphQL mutations for creating, updating, and deleting documents, collections, and other resources in your search index.

## Document Mutations

### Create Document

Create a new document in the index.

```graphql
mutation CreateDocument {
  createDocument(input: {
    id: "doc_123"
    title: "Introduction to Machine Learning"
    content: "Machine learning is a subset of artificial intelligence that focuses on developing systems that can learn from and make decisions based on data."
    metadata: {
      author: "Jane Doe"
      category: "Technology"
      tags: ["AI", "ML", "Data Science"]
      published: true
      views: 1250
    }
  }) {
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
  -d @- <<'EOF'
{
  "query": "mutation CreateDocument { createDocument(input: { id: \"doc_123\", title: \"Introduction to Machine Learning\", content: \"Machine learning is a subset of artificial intelligence that focuses on developing systems that can learn from and make decisions based on data.\", metadata: { author: \"Jane Doe\", category: \"Technology\", tags: [\"AI\", \"ML\", \"Data Science\"], published: true, views: 1250 } }) { id title content metadata createdAt updatedAt } }"
}
EOF
```

#### Response

```json
{
  "data": {
    "createDocument": {
      "id": "doc_123",
      "title": "Introduction to Machine Learning",
      "content": "Machine learning is a subset of artificial intelligence...",
      "metadata": {
        "author": "Jane Doe",
        "category": "Technology",
        "tags": ["AI", "ML", "Data Science"],
        "published": true,
        "views": 1250
      },
      "createdAt": "2025-10-22T10:30:00Z",
      "updatedAt": "2025-10-22T10:30:00Z"
    }
  }
}
```

### Create Document with Variables

Use variables for cleaner, more maintainable mutations.

```graphql
mutation CreateDocument($input: DocumentInput!) {
  createDocument(input: $input) {
    id
    title
    content
    metadata
    createdAt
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
  "query": "mutation CreateDocument($input: DocumentInput!) { createDocument(input: $input) { id title content metadata createdAt } }",
  "variables": {
    "input": {
      "title": "Deep Learning Fundamentals",
      "content": "Deep learning is a subset of machine learning that uses neural networks with multiple layers...",
      "metadata": {
        "author": "John Smith",
        "category": "Technology",
        "tags": ["Deep Learning", "Neural Networks", "AI"],
        "published": true
      }
    }
  }
}
EOF
```

### Update Document

Update an existing document (full replacement).

```graphql
mutation UpdateDocument {
  updateDocument(
    id: "doc_123"
    input: {
      title: "Introduction to Machine Learning - Updated"
      content: "Machine learning is a subset of artificial intelligence that focuses on developing systems that can learn from and make decisions based on data. Updated with new information."
      metadata: {
        author: "Jane Doe"
        category: "Technology"
        tags: ["AI", "ML", "Data Science", "Deep Learning"]
        published: true
        views: 2500
      }
    }
  ) {
    id
    title
    content
    metadata
    updatedAt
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
  "query": "mutation UpdateDocument { updateDocument(id: \"doc_123\", input: { title: \"Introduction to Machine Learning - Updated\", content: \"Machine learning is a subset of artificial intelligence that focuses on developing systems that can learn from and make decisions based on data. Updated with new information.\", metadata: { author: \"Jane Doe\", category: \"Technology\", tags: [\"AI\", \"ML\", \"Data Science\", \"Deep Learning\"], published: true, views: 2500 } }) { id title content metadata updatedAt } }"
}
EOF
```

#### Response

```json
{
  "data": {
    "updateDocument": {
      "id": "doc_123",
      "title": "Introduction to Machine Learning - Updated",
      "content": "Machine learning is a subset of artificial intelligence...",
      "metadata": {
        "author": "Jane Doe",
        "category": "Technology",
        "tags": ["AI", "ML", "Data Science", "Deep Learning"],
        "published": true,
        "views": 2500
      },
      "updatedAt": "2025-10-22T11:45:00Z"
    }
  }
}
```

### Partial Update Document

Update specific fields without replacing the entire document.

```graphql
mutation PartialUpdateDocument {
  updateDocument(
    id: "doc_123"
    input: {
      metadata: {
        views: 3000
        tags: ["AI", "ML", "Data Science", "Deep Learning", "Neural Networks"]
      }
    }
  ) {
    id
    metadata
    updatedAt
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
  "query": "mutation PartialUpdateDocument($id: ID!, $input: DocumentUpdateInput!) { updateDocument(id: $id, input: $input) { id metadata updatedAt } }",
  "variables": {
    "id": "doc_123",
    "input": {
      "metadata": {
        "views": 3000,
        "tags": ["AI", "ML", "Data Science", "Deep Learning", "Neural Networks"]
      }
    }
  }
}
EOF
```

### Delete Document

Remove a document from the index.

```graphql
mutation DeleteDocument {
  deleteDocument(id: "doc_123")
}
```

#### cURL Example

```bash
curl -X POST https://api.example.com/graphql \
  -H "Authorization: Bearer sk_live_abc123def456ghi789" \
  -H "Content-Type: application/json" \
  -d '{
    "query": "mutation DeleteDocument { deleteDocument(id: \"doc_123\") }"
  }'
```

#### Response

```json
{
  "data": {
    "deleteDocument": true
  }
}
```

### Bulk Create Documents

Create multiple documents in a single mutation.

```graphql
mutation BulkCreateDocuments {
  bulkCreateDocuments(inputs: [
    {
      id: "doc_001"
      title: "Document One"
      content: "Content for document one..."
      metadata: {
        author: "Alice"
        category: "Tech"
      }
    }
    {
      id: "doc_002"
      title: "Document Two"
      content: "Content for document two..."
      metadata: {
        author: "Bob"
        category: "Science"
      }
    }
    {
      id: "doc_003"
      title: "Document Three"
      content: "Content for document three..."
      metadata: {
        author: "Carol"
        category: "Tech"
      }
    }
  ]) {
    id
    title
    createdAt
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
  "query": "mutation BulkCreateDocuments($inputs: [DocumentInput!]!) { bulkCreateDocuments(inputs: $inputs) { id title createdAt } }",
  "variables": {
    "inputs": [
      {
        "id": "doc_001",
        "title": "Document One",
        "content": "Content for document one...",
        "metadata": {
          "author": "Alice",
          "category": "Tech"
        }
      },
      {
        "id": "doc_002",
        "title": "Document Two",
        "content": "Content for document two...",
        "metadata": {
          "author": "Bob",
          "category": "Science"
        }
      },
      {
        "id": "doc_003",
        "title": "Document Three",
        "content": "Content for document three...",
        "metadata": {
          "author": "Carol",
          "category": "Tech"
        }
      }
    ]
  }
}
EOF
```

#### Response

```json
{
  "data": {
    "bulkCreateDocuments": [
      {
        "id": "doc_001",
        "title": "Document One",
        "createdAt": "2025-10-22T10:30:00Z"
      },
      {
        "id": "doc_002",
        "title": "Document Two",
        "createdAt": "2025-10-22T10:30:01Z"
      },
      {
        "id": "doc_003",
        "title": "Document Three",
        "createdAt": "2025-10-22T10:30:02Z"
      }
    ]
  }
}
```

## Collection Mutations

### Create Collection

Create a new collection for organizing documents.

```graphql
mutation CreateCollection {
  createCollection(input: {
    name: "Tech Articles"
    description: "Collection of technology articles"
    settings: {
      public: false
      autoIndex: true
    }
  }) {
    id
    name
    description
    documentCount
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
  -d @- <<'EOF'
{
  "query": "mutation CreateCollection { createCollection(input: { name: \"Tech Articles\", description: \"Collection of technology articles\", settings: { public: false, autoIndex: true } }) { id name description documentCount settings { public autoIndex } createdAt } }"
}
EOF
```

#### Response

```json
{
  "data": {
    "createCollection": {
      "id": "col_abc123",
      "name": "Tech Articles",
      "description": "Collection of technology articles",
      "documentCount": 0,
      "settings": {
        "public": false,
        "autoIndex": true
      },
      "createdAt": "2025-10-22T10:30:00Z"
    }
  }
}
```

### Create Collection with Variables

```graphql
mutation CreateCollection($input: CollectionInput!) {
  createCollection(input: $input) {
    id
    name
    description
    documentCount
    createdAt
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
  "query": "mutation CreateCollection($input: CollectionInput!) { createCollection(input: $input) { id name description documentCount createdAt } }",
  "variables": {
    "input": {
      "name": "Science Papers",
      "description": "Collection of scientific research papers",
      "settings": {
        "public": true,
        "autoIndex": true
      }
    }
  }
}
EOF
```

### Update Collection

Modify an existing collection.

```graphql
mutation UpdateCollection {
  updateCollection(
    id: "col_abc123"
    input: {
      name: "Tech Articles - Updated"
      description: "Updated collection of technology articles"
      settings: {
        public: true
        autoIndex: true
      }
    }
  ) {
    id
    name
    description
    settings {
      public
      autoIndex
    }
    updatedAt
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
  "query": "mutation UpdateCollection($id: ID!, $input: CollectionInput!) { updateCollection(id: $id, input: $input) { id name description settings { public autoIndex } updatedAt } }",
  "variables": {
    "id": "col_abc123",
    "input": {
      "name": "Tech Articles - Updated",
      "description": "Updated collection of technology articles",
      "settings": {
        "public": true,
        "autoIndex": true
      }
    }
  }
}
EOF
```

### Delete Collection

Remove a collection.

```graphql
mutation DeleteCollection {
  deleteCollection(id: "col_abc123")
}
```

#### cURL Example

```bash
curl -X POST https://api.example.com/graphql \
  -H "Authorization: Bearer sk_live_abc123def456ghi789" \
  -H "Content-Type: application/json" \
  -d '{
    "query": "mutation DeleteCollection { deleteCollection(id: \"col_abc123\") }"
  }'
```

### Add Documents to Collection

Add multiple documents to a collection.

```graphql
mutation AddDocumentsToCollection {
  addDocumentsToCollection(
    collectionId: "col_abc123"
    documentIds: ["doc_001", "doc_002", "doc_003"]
  ) {
    id
    name
    documentCount
    documents(limit: 10) {
      id
      title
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
  "query": "mutation AddDocumentsToCollection { addDocumentsToCollection(collectionId: \"col_abc123\", documentIds: [\"doc_001\", \"doc_002\", \"doc_003\"]) { id name documentCount documents(limit: 10) { id title } } }"
}
EOF
```

#### Response

```json
{
  "data": {
    "addDocumentsToCollection": {
      "id": "col_abc123",
      "name": "Tech Articles",
      "documentCount": 3,
      "documents": [
        {
          "id": "doc_001",
          "title": "Document One"
        },
        {
          "id": "doc_002",
          "title": "Document Two"
        },
        {
          "id": "doc_003",
          "title": "Document Three"
        }
      ]
    }
  }
}
```

### Remove Documents from Collection

Remove documents from a collection.

```graphql
mutation RemoveDocumentsFromCollection {
  removeDocumentsFromCollection(
    collectionId: "col_abc123"
    documentIds: ["doc_001"]
  ) {
    id
    name
    documentCount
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
  "query": "mutation RemoveDocumentsFromCollection($collectionId: ID!, $documentIds: [ID!]!) { removeDocumentsFromCollection(collectionId: $collectionId, documentIds: $documentIds) { id name documentCount } }",
  "variables": {
    "collectionId": "col_abc123",
    "documentIds": ["doc_001"]
  }
}
EOF
```

## Webhook Mutations

### Create Webhook

Register a new webhook endpoint.

```graphql
mutation CreateWebhook {
  createWebhook(
    url: "https://example.com/webhooks/events"
    events: [DOCUMENT_CREATED, DOCUMENT_UPDATED, DOCUMENT_DELETED]
  ) {
    id
    url
    events
    active
    secret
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
  "query": "mutation CreateWebhook { createWebhook(url: \"https://example.com/webhooks/events\", events: [DOCUMENT_CREATED, DOCUMENT_UPDATED, DOCUMENT_DELETED]) { id url events active secret createdAt } }"
}
EOF
```

#### Response

```json
{
  "data": {
    "createWebhook": {
      "id": "webhook_123",
      "url": "https://example.com/webhooks/events",
      "events": ["DOCUMENT_CREATED", "DOCUMENT_UPDATED", "DOCUMENT_DELETED"],
      "active": true,
      "secret": "whsec_abc123def456ghi789",
      "createdAt": "2025-10-22T10:30:00Z"
    }
  }
}
```

### Update Webhook

Modify an existing webhook.

```graphql
mutation UpdateWebhook {
  updateWebhook(
    id: "webhook_123"
    url: "https://example.com/webhooks/events-v2"
    events: [DOCUMENT_CREATED, DOCUMENT_UPDATED, DOCUMENT_DELETED, SEARCH_ZERO_RESULTS]
  ) {
    id
    url
    events
    updatedAt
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
  "query": "mutation UpdateWebhook($id: ID!, $url: String, $events: [WebhookEventType!]) { updateWebhook(id: $id, url: $url, events: $events) { id url events updatedAt } }",
  "variables": {
    "id": "webhook_123",
    "url": "https://example.com/webhooks/events-v2",
    "events": ["DOCUMENT_CREATED", "DOCUMENT_UPDATED", "DOCUMENT_DELETED", "SEARCH_ZERO_RESULTS"]
  }
}
EOF
```

### Delete Webhook

Remove a webhook.

```graphql
mutation DeleteWebhook {
  deleteWebhook(id: "webhook_123")
}
```

#### cURL Example

```bash
curl -X POST https://api.example.com/graphql \
  -H "Authorization: Bearer sk_live_abc123def456ghi789" \
  -H "Content-Type: application/json" \
  -d '{
    "query": "mutation DeleteWebhook { deleteWebhook(id: \"webhook_123\") }"
  }'
```

## Complex Mutations

### Create Document and Add to Collection

Perform multiple operations in a single mutation.

```graphql
mutation CreateDocumentAndAddToCollection($docInput: DocumentInput!, $collectionId: ID!) {
  document: createDocument(input: $docInput) {
    id
    title
    createdAt
  }

  collection: addDocumentsToCollection(
    collectionId: $collectionId
    documentIds: [$docInput.id]
  ) {
    id
    name
    documentCount
  }
}
```

Note: This requires the document ID to be predetermined. A better approach would be to create the document first, then add it to the collection in a second mutation.

### Sequential Mutations

Create multiple related resources.

```graphql
mutation CreateCollectionAndDocuments {
  collection: createCollection(input: {
    name: "New Collection"
    description: "Freshly created collection"
  }) {
    id
    name
  }

  doc1: createDocument(input: {
    title: "First Document"
    content: "Content here..."
  }) {
    id
    title
  }

  doc2: createDocument(input: {
    title: "Second Document"
    content: "More content..."
  }) {
    id
    title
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
  "query": "mutation CreateCollectionAndDocuments { collection: createCollection(input: { name: \"New Collection\", description: \"Freshly created collection\" }) { id name } doc1: createDocument(input: { title: \"First Document\", content: \"Content here...\" }) { id title } doc2: createDocument(input: { title: \"Second Document\", content: \"More content...\" }) { id title } }"
}
EOF
```

## Error Handling

### Handling Mutation Errors

GraphQL mutations can return errors in the `errors` array.

```graphql
mutation CreateDocument {
  createDocument(input: {
    title: ""
    content: "Content"
  }) {
    id
    title
  }
}
```

#### Error Response

```json
{
  "data": null,
  "errors": [
    {
      "message": "Title cannot be empty",
      "locations": [{"line": 2, "column": 3}],
      "path": ["createDocument"],
      "extensions": {
        "code": "VALIDATION_ERROR",
        "field": "title"
      }
    }
  ]
}
```

### Partial Success with Multiple Mutations

When executing multiple mutations, some may succeed while others fail.

```graphql
mutation MultipleOperations {
  doc1: createDocument(input: {
    title: "Valid Document"
    content: "Content here..."
  }) {
    id
    title
  }

  doc2: createDocument(input: {
    title: ""
    content: "Invalid"
  }) {
    id
    title
  }
}
```

#### Response

```json
{
  "data": {
    "doc1": {
      "id": "doc_456",
      "title": "Valid Document"
    },
    "doc2": null
  },
  "errors": [
    {
      "message": "Title cannot be empty",
      "path": ["doc2"],
      "extensions": {
        "code": "VALIDATION_ERROR"
      }
    }
  ]
}
```

## Advanced Patterns

### Optimistic Updates

Return the created/updated object with all fields for immediate UI updates.

```graphql
mutation UpdateDocumentOptimistic($id: ID!, $input: DocumentUpdateInput!) {
  updateDocument(id: $id, input: $input) {
    id
    title
    content
    metadata
    updatedAt
    # Include all fields needed by the UI
  }
}
```

### Conditional Mutations

Use fragments and variables to conditionally include fields.

```graphql
mutation UpdateDocument($id: ID!, $input: DocumentUpdateInput!, $includeMetadata: Boolean!) {
  updateDocument(id: $id, input: $input) {
    id
    title
    updatedAt
    metadata @include(if: $includeMetadata)
  }
}
```

### Nested Mutations with Fragments

Use fragments to keep mutations clean.

```graphql
fragment DocumentDetails on Document {
  id
  title
  content
  metadata
  createdAt
  updatedAt
}

mutation CreateDocument($input: DocumentInput!) {
  createDocument(input: $input) {
    ...DocumentDetails
  }
}
```

## Best Practices

1. **Use Variables**: Always use variables for dynamic values instead of inline strings
2. **Request Needed Fields**: Only request fields you'll use in the response
3. **Handle Errors**: Always check for errors in the response
4. **Use Fragments**: Reuse common field selections with fragments
5. **Validate Input**: Validate data client-side before sending mutations
6. **Idempotency**: Design mutations to be idempotent when possible
7. **Batch Operations**: Use bulk mutations for multiple items when available
8. **Optimistic Updates**: Request full objects to update UI immediately
9. **Error Recovery**: Implement proper error handling and retry logic
10. **Monitor Performance**: Track mutation execution time and optimize as needed

## Common Mutation Patterns

### Create and Return Related Data

```graphql
mutation CreateDocumentWithCollection($input: DocumentInput!, $collectionId: ID!) {
  document: createDocument(input: $input) {
    id
    title
  }

  collection: collection(id: $collectionId) {
    id
    documentCount
  }
}
```

### Update with Timestamp

Always include `updatedAt` in update mutation responses to track changes.

```graphql
mutation UpdateDocument($id: ID!, $input: DocumentUpdateInput!) {
  updateDocument(id: $id, input: $input) {
    id
    title
    updatedAt
  }
}
```

### Delete with Confirmation

Return a boolean or the deleted object's ID for confirmation.

```graphql
mutation DeleteDocument($id: ID!) {
  deleteDocument(id: $id)
}
```

## Testing Mutations

### Using cURL for Testing

```bash
# Test create mutation
curl -X POST https://api.example.com/graphql \
  -H "Authorization: Bearer sk_live_abc123def456ghi789" \
  -H "Content-Type: application/json" \
  -d @test-mutation.json

# Test with inline query
curl -X POST https://api.example.com/graphql \
  -H "Authorization: Bearer sk_live_abc123def456ghi789" \
  -H "Content-Type: application/json" \
  -d '{"query": "mutation { createDocument(input: {title: \"Test\", content: \"Test content\"}) { id title } }"}'
```

### Using GraphQL Playground

Access the interactive playground at:
```
https://api.example.com/graphql/playground
```

The playground provides:
- Syntax highlighting and auto-completion
- Variable editor
- Query history
- Real-time validation
- Documentation explorer

### Example Test File (test-mutation.json)

```json
{
  "query": "mutation CreateDocument($input: DocumentInput!) { createDocument(input: $input) { id title createdAt } }",
  "variables": {
    "input": {
      "title": "Test Document",
      "content": "This is a test document",
      "metadata": {
        "category": "Test",
        "tags": ["test"]
      }
    }
  }
}
```

## Rate Limiting

Mutations are subject to the same rate limits as queries. Monitor rate limit headers in responses:

```
X-RateLimit-Limit: 1000
X-RateLimit-Remaining: 945
X-RateLimit-Reset: 1635083600
```

For bulk operations, consider:
- Breaking large batches into smaller chunks
- Implementing exponential backoff
- Using async processing for large datasets
- Monitoring rate limit headers
