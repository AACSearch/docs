# REST API Indexing

## Overview

The Indexing API allows you to create, update, and delete documents in your search index. It supports both single document operations and bulk operations for efficient data management.

## Document Operations

### Create Document

Create a new document in the index.

```bash
curl -X POST https://api.example.com/api/v1/documents \
  -H "Authorization: Bearer sk_live_abc123def456ghi789" \
  -H "Content-Type: application/json" \
  -d '{
    "id": "doc_123",
    "title": "Introduction to Machine Learning",
    "content": "Machine learning is a subset of artificial intelligence that focuses on developing systems that can learn from and make decisions based on data.",
    "metadata": {
      "author": "Jane Doe",
      "category": "Technology",
      "tags": ["AI", "ML", "Data Science"],
      "published": true,
      "views": 1250
    }
  }'
```

#### Response

```json
{
  "status": "success",
  "data": {
    "document": {
      "id": "doc_123",
      "title": "Introduction to Machine Learning",
      "created_at": "2025-10-22T10:30:00Z",
      "updated_at": "2025-10-22T10:30:00Z",
      "indexed": true
    }
  },
  "message": "Document created successfully"
}
```

### Auto-Generated ID

```bash
curl -X POST https://api.example.com/api/v1/documents \
  -H "Authorization: Bearer sk_live_abc123def456ghi789" \
  -H "Content-Type: application/json" \
  -d '{
    "title": "Deep Learning Fundamentals",
    "content": "Deep learning is a subset of machine learning...",
    "metadata": {
      "author": "John Smith",
      "category": "Technology"
    }
  }'
```

#### Response

```json
{
  "status": "success",
  "data": {
    "document": {
      "id": "doc_auto_1a2b3c4d5e",
      "title": "Deep Learning Fundamentals",
      "created_at": "2025-10-22T10:35:00Z",
      "updated_at": "2025-10-22T10:35:00Z",
      "indexed": true
    }
  },
  "message": "Document created successfully"
}
```

### Get Document

Retrieve a specific document by ID.

```bash
curl -X GET https://api.example.com/api/v1/documents/doc_123 \
  -H "Authorization: Bearer sk_live_abc123def456ghi789"
```

#### Response

```json
{
  "status": "success",
  "data": {
    "document": {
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
      "created_at": "2025-10-22T10:30:00Z",
      "updated_at": "2025-10-22T10:30:00Z"
    }
  }
}
```

### Update Document

Update an existing document (full replacement).

```bash
curl -X PUT https://api.example.com/api/v1/documents/doc_123 \
  -H "Authorization: Bearer sk_live_abc123def456ghi789" \
  -H "Content-Type: application/json" \
  -d '{
    "title": "Introduction to Machine Learning - Updated",
    "content": "Machine learning is a subset of artificial intelligence that focuses on developing systems that can learn from and make decisions based on data. Updated with new information.",
    "metadata": {
      "author": "Jane Doe",
      "category": "Technology",
      "tags": ["AI", "ML", "Data Science", "Deep Learning"],
      "published": true,
      "views": 2500
    }
  }'
```

#### Response

```json
{
  "status": "success",
  "data": {
    "document": {
      "id": "doc_123",
      "title": "Introduction to Machine Learning - Updated",
      "updated_at": "2025-10-22T11:45:00Z",
      "indexed": true
    }
  },
  "message": "Document updated successfully"
}
```

### Partial Update Document

Update specific fields without replacing the entire document.

```bash
curl -X PATCH https://api.example.com/api/v1/documents/doc_123 \
  -H "Authorization: Bearer sk_live_abc123def456ghi789" \
  -H "Content-Type: application/json" \
  -d '{
    "metadata": {
      "views": 3000,
      "tags": ["AI", "ML", "Data Science", "Deep Learning", "Neural Networks"]
    }
  }'
```

#### Response

```json
{
  "status": "success",
  "data": {
    "document": {
      "id": "doc_123",
      "updated_at": "2025-10-22T12:00:00Z",
      "indexed": true
    }
  },
  "message": "Document updated successfully"
}
```

### Delete Document

Remove a document from the index.

```bash
curl -X DELETE https://api.example.com/api/v1/documents/doc_123 \
  -H "Authorization: Bearer sk_live_abc123def456ghi789"
```

#### Response

```json
{
  "status": "success",
  "message": "Document deleted successfully",
  "data": {
    "id": "doc_123",
    "deleted_at": "2025-10-22T12:15:00Z"
  }
}
```

### List Documents

Retrieve a list of all documents.

```bash
curl -X GET https://api.example.com/api/v1/documents?limit=20&offset=0 \
  -H "Authorization: Bearer sk_live_abc123def456ghi789"
```

#### Response

```json
{
  "status": "success",
  "data": {
    "documents": [
      {
        "id": "doc_123",
        "title": "Introduction to Machine Learning",
        "created_at": "2025-10-22T10:30:00Z",
        "updated_at": "2025-10-22T10:30:00Z"
      },
      {
        "id": "doc_456",
        "title": "Deep Learning Fundamentals",
        "created_at": "2025-10-22T10:35:00Z",
        "updated_at": "2025-10-22T10:35:00Z"
      }
    ],
    "total": 156,
    "limit": 20,
    "offset": 0
  }
}
```

## Bulk Operations

### Bulk Create/Update Documents

Create or update multiple documents in a single request.

```bash
curl -X POST https://api.example.com/api/v1/documents/bulk \
  -H "Authorization: Bearer sk_live_abc123def456ghi789" \
  -H "Content-Type: application/json" \
  -d '{
    "documents": [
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
    ],
    "options": {
      "upsert": true,
      "validate": true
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
        "id": "doc_001",
        "status": "created",
        "indexed": true
      },
      {
        "id": "doc_002",
        "status": "created",
        "indexed": true
      },
      {
        "id": "doc_003",
        "status": "created",
        "indexed": true
      }
    ],
    "summary": {
      "total": 3,
      "created": 3,
      "updated": 0,
      "failed": 0
    }
  },
  "message": "Bulk operation completed successfully"
}
```

### Bulk Update with Partial Failures

```bash
curl -X POST https://api.example.com/api/v1/documents/bulk \
  -H "Authorization: Bearer sk_live_abc123def456ghi789" \
  -H "Content-Type: application/json" \
  -d '{
    "documents": [
      {
        "id": "doc_001",
        "title": "Updated Document One"
      },
      {
        "id": "doc_invalid",
        "title": ""
      },
      {
        "id": "doc_003",
        "title": "Updated Document Three"
      }
    ]
  }'
```

#### Response (Partial Success)

```json
{
  "status": "partial_success",
  "data": {
    "results": [
      {
        "id": "doc_001",
        "status": "updated",
        "indexed": true
      },
      {
        "id": "doc_invalid",
        "status": "failed",
        "error": {
          "code": "validation_error",
          "message": "Title cannot be empty"
        }
      },
      {
        "id": "doc_003",
        "status": "updated",
        "indexed": true
      }
    ],
    "summary": {
      "total": 3,
      "created": 0,
      "updated": 2,
      "failed": 1
    }
  },
  "message": "Bulk operation completed with some failures"
}
```

### Bulk Delete Documents

Delete multiple documents in a single request.

```bash
curl -X DELETE https://api.example.com/api/v1/documents/bulk \
  -H "Authorization: Bearer sk_live_abc123def456ghi789" \
  -H "Content-Type: application/json" \
  -d '{
    "ids": ["doc_001", "doc_002", "doc_003"]
  }'
```

#### Response

```json
{
  "status": "success",
  "data": {
    "results": [
      {
        "id": "doc_001",
        "status": "deleted"
      },
      {
        "id": "doc_002",
        "status": "deleted"
      },
      {
        "id": "doc_003",
        "status": "deleted"
      }
    ],
    "summary": {
      "total": 3,
      "deleted": 3,
      "failed": 0
    }
  },
  "message": "Bulk delete completed successfully"
}
```

### Bulk Delete by Query

Delete all documents matching specific criteria.

```bash
curl -X POST https://api.example.com/api/v1/documents/delete-by-query \
  -H "Authorization: Bearer sk_live_abc123def456ghi789" \
  -H "Content-Type: application/json" \
  -d '{
    "filters": {
      "category": "Archived",
      "created_at": {
        "lt": "2025-01-01T00:00:00Z"
      }
    },
    "dry_run": false
  }'
```

#### Response

```json
{
  "status": "success",
  "data": {
    "deleted_count": 45,
    "execution_time_ms": 234
  },
  "message": "45 documents deleted successfully"
}
```

## Batch Import

### Import from JSON

Import documents from a JSON file or payload.

```bash
curl -X POST https://api.example.com/api/v1/documents/import \
  -H "Authorization: Bearer sk_live_abc123def456ghi789" \
  -H "Content-Type: application/json" \
  -d '{
    "format": "json",
    "documents": [
      {
        "id": "doc_100",
        "title": "Article 100",
        "content": "Content here...",
        "metadata": {"category": "Tech"}
      },
      {
        "id": "doc_101",
        "title": "Article 101",
        "content": "More content...",
        "metadata": {"category": "Science"}
      }
    ],
    "options": {
      "skip_validation": false,
      "batch_size": 100,
      "upsert": true
    }
  }'
```

#### Response

```json
{
  "status": "success",
  "data": {
    "import_id": "import_abc123",
    "summary": {
      "total": 2,
      "imported": 2,
      "skipped": 0,
      "failed": 0
    },
    "duration_ms": 145
  },
  "message": "Import completed successfully"
}
```

### Import from CSV

```bash
curl -X POST https://api.example.com/api/v1/documents/import \
  -H "Authorization: Bearer sk_live_abc123def456ghi789" \
  -H "Content-Type: multipart/form-data" \
  -F "file=@documents.csv" \
  -F "options={\"format\":\"csv\",\"delimiter\":\",\",\"has_header\":true,\"mapping\":{\"id\":\"doc_id\",\"title\":\"doc_title\",\"content\":\"doc_content\"}}"
```

#### Response

```json
{
  "status": "success",
  "data": {
    "import_id": "import_def456",
    "summary": {
      "total": 1000,
      "imported": 998,
      "skipped": 0,
      "failed": 2
    },
    "errors": [
      {
        "row": 45,
        "error": "Missing required field: title"
      },
      {
        "row": 234,
        "error": "Invalid data format"
      }
    ],
    "duration_ms": 3456
  },
  "message": "Import completed with some failures"
}
```

## Collections

### Create Collection

Organize documents into collections.

```bash
curl -X POST https://api.example.com/api/v1/collections \
  -H "Authorization: Bearer sk_live_abc123def456ghi789" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Tech Articles",
    "description": "Collection of technology articles",
    "settings": {
      "public": false,
      "auto_index": true
    }
  }'
```

#### Response

```json
{
  "status": "success",
  "data": {
    "collection": {
      "id": "col_abc123",
      "name": "Tech Articles",
      "description": "Collection of technology articles",
      "document_count": 0,
      "created_at": "2025-10-22T10:30:00Z"
    }
  },
  "message": "Collection created successfully"
}
```

### Add Documents to Collection

```bash
curl -X POST https://api.example.com/api/v1/collections/col_abc123/documents \
  -H "Authorization: Bearer sk_live_abc123def456ghi789" \
  -H "Content-Type: application/json" \
  -d '{
    "document_ids": ["doc_001", "doc_002", "doc_003"]
  }'
```

#### Response

```json
{
  "status": "success",
  "data": {
    "added": 3,
    "collection_id": "col_abc123",
    "document_count": 3
  },
  "message": "Documents added to collection"
}
```

### Remove Documents from Collection

```bash
curl -X DELETE https://api.example.com/api/v1/collections/col_abc123/documents \
  -H "Authorization: Bearer sk_live_abc123def456ghi789" \
  -H "Content-Type: application/json" \
  -d '{
    "document_ids": ["doc_001"]
  }'
```

#### Response

```json
{
  "status": "success",
  "data": {
    "removed": 1,
    "collection_id": "col_abc123",
    "document_count": 2
  },
  "message": "Documents removed from collection"
}
```

## Index Management

### Reindex Documents

Rebuild the search index.

```bash
curl -X POST https://api.example.com/api/v1/index/reindex \
  -H "Authorization: Bearer sk_live_abc123def456ghi789" \
  -H "Content-Type: application/json" \
  -d '{
    "filters": {
      "category": "Technology"
    },
    "async": true
  }'
```

#### Response

```json
{
  "status": "success",
  "data": {
    "job_id": "reindex_job_123",
    "status": "queued",
    "estimated_documents": 156
  },
  "message": "Reindex job started"
}
```

### Get Reindex Status

```bash
curl -X GET https://api.example.com/api/v1/index/reindex/reindex_job_123 \
  -H "Authorization: Bearer sk_live_abc123def456ghi789"
```

#### Response

```json
{
  "status": "success",
  "data": {
    "job_id": "reindex_job_123",
    "status": "in_progress",
    "progress": {
      "processed": 78,
      "total": 156,
      "percentage": 50
    },
    "started_at": "2025-10-22T10:30:00Z",
    "estimated_completion": "2025-10-22T10:35:00Z"
  }
}
```

### Clear Index

Remove all documents from the index.

```bash
curl -X DELETE https://api.example.com/api/v1/index \
  -H "Authorization: Bearer sk_live_abc123def456ghi789" \
  -H "Content-Type: application/json" \
  -d '{
    "confirm": true
  }'
```

#### Response

```json
{
  "status": "success",
  "data": {
    "documents_deleted": 156
  },
  "message": "Index cleared successfully"
}
```

### Get Index Stats

```bash
curl -X GET https://api.example.com/api/v1/index/stats \
  -H "Authorization: Bearer sk_live_abc123def456ghi789"
```

#### Response

```json
{
  "status": "success",
  "data": {
    "stats": {
      "total_documents": 156,
      "total_size_bytes": 15728640,
      "index_size_bytes": 5242880,
      "last_updated": "2025-10-22T12:00:00Z",
      "health": "green",
      "shards": {
        "total": 5,
        "active": 5,
        "relocating": 0,
        "initializing": 0,
        "unassigned": 0
      }
    }
  }
}
```

## Document Validation

### Validate Document

Check if a document is valid before indexing.

```bash
curl -X POST https://api.example.com/api/v1/documents/validate \
  -H "Authorization: Bearer sk_live_abc123def456ghi789" \
  -H "Content-Type: application/json" \
  -d '{
    "title": "Test Document",
    "content": "Content here...",
    "metadata": {
      "category": "Technology"
    }
  }'
```

#### Response (Valid)

```json
{
  "status": "success",
  "data": {
    "valid": true,
    "errors": []
  },
  "message": "Document is valid"
}
```

#### Response (Invalid)

```json
{
  "status": "error",
  "data": {
    "valid": false,
    "errors": [
      {
        "field": "title",
        "code": "required",
        "message": "Title is required"
      },
      {
        "field": "content",
        "code": "min_length",
        "message": "Content must be at least 10 characters"
      }
    ]
  }
}
```

## Error Responses

### Document Not Found

```json
{
  "status": "error",
  "error": {
    "code": "not_found",
    "message": "Document with ID 'doc_123' not found"
  }
}
```

### Validation Error

```json
{
  "status": "error",
  "error": {
    "code": "validation_error",
    "message": "Invalid document structure",
    "details": [
      {
        "field": "title",
        "message": "Title is required"
      }
    ]
  }
}
```

### Duplicate Document

```json
{
  "status": "error",
  "error": {
    "code": "duplicate_document",
    "message": "Document with ID 'doc_123' already exists",
    "suggestion": "Use PUT to update existing documents"
  }
}
```

## Best Practices

1. **Use Bulk Operations**: For multiple documents, use bulk endpoints to reduce API calls
2. **Implement Retry Logic**: Handle temporary failures with exponential backoff
3. **Validate Before Indexing**: Use the validate endpoint to check documents before indexing
4. **Use Unique IDs**: Always provide meaningful, unique IDs for documents
5. **Batch Large Imports**: Break large imports into smaller batches (100-1000 documents)
6. **Monitor Index Health**: Regularly check index stats to ensure optimal performance
7. **Use Async Operations**: For large operations, use async mode and poll for status
8. **Clean Up Old Data**: Regularly delete outdated documents to maintain index efficiency
9. **Use Collections**: Organize related documents into collections for easier management
10. **Test with Dry Run**: Use dry_run option for delete operations to preview changes
