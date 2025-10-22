# Python SDK - API Reference

Complete API reference for the AACSearch Python SDK, including all classes, methods, parameters, and return types.

## Table of Contents

- [Client Classes](#client-classes)
- [Search API](#search-api)
- [Indexing API](#indexing-api)
- [Collections API](#collections-api)
- [Documents API](#documents-api)
- [Analytics API](#analytics-api)
- [Type Definitions](#type-definitions)
- [Exceptions](#exceptions)

---

## Client Classes

### AACSearchClient

Synchronous client for interacting with the AACSearch API.

#### Constructor

```python
AACSearchClient(
    api_key: str,
    environment: str = "production",
    base_url: Optional[str] = None,
    timeout: int = 30,
    max_retries: int = 3,
    retry_delay: float = 1.0
)
```

**Parameters:**

- `api_key` (str, required): Your AACSearch API key
- `environment` (str, optional): Environment name ('production', 'development', 'staging'). Default: 'production'
- `base_url` (str, optional): Custom API endpoint URL. Default: 'https://api.aacsearch.com'
- `timeout` (int, optional): Request timeout in seconds. Default: 30
- `max_retries` (int, optional): Maximum number of retry attempts. Default: 3
- `retry_delay` (float, optional): Delay between retries in seconds. Default: 1.0

**Example:**

```python
from aacsearch import AACSearchClient

client = AACSearchClient(
    api_key="your_api_key_here",
    environment="production",
    timeout=30,
    max_retries=3
)
```

---

### AsyncAACSearchClient

Asynchronous client for high-performance concurrent operations.

#### Constructor

```python
AsyncAACSearchClient(
    api_key: str,
    environment: str = "production",
    base_url: Optional[str] = None,
    timeout: int = 30,
    max_retries: int = 3,
    retry_delay: float = 1.0,
    max_connections: int = 100,
    max_keepalive_connections: int = 20
)
```

**Parameters:**

All parameters from `AACSearchClient`, plus:

- `max_connections` (int, optional): Maximum concurrent connections. Default: 100
- `max_keepalive_connections` (int, optional): Maximum keep-alive connections. Default: 20

**Example:**

```python
from aacsearch import AsyncAACSearchClient
import asyncio

async def main():
    async with AsyncAACSearchClient(api_key="your_api_key") as client:
        results = await client.search(
            collection="products",
            query="laptop"
        )
        print(results)

asyncio.run(main())
```

**Methods:**

```python
async def close() -> None:
    """Close the client connection and cleanup resources."""
```

---

## Search API

### search

Perform a search query on a collection.

#### Signature

```python
def search(
    collection: str,
    query: str,
    filters: Optional[Dict[str, Any]] = None,
    sort: Optional[List[Dict[str, str]]] = None,
    facets: Optional[List[str]] = None,
    limit: int = 10,
    offset: int = 0,
    highlight: Optional[Dict[str, Any]] = None,
    timeout: Optional[int] = None
) -> SearchResult
```

**Parameters:**

- `collection` (str, required): Name of the collection to search
- `query` (str, required): Search query string
- `filters` (dict, optional): Filter conditions to apply
- `sort` (list, optional): Sort criteria
- `facets` (list, optional): Fields to generate facets for
- `limit` (int, optional): Maximum number of results to return. Default: 10
- `offset` (int, optional): Number of results to skip. Default: 0
- `highlight` (dict, optional): Highlighting configuration
- `timeout` (int, optional): Request timeout override in seconds

**Returns:** `SearchResult` object

**Example:**

```python
# Basic search
results = client.search(
    collection="products",
    query="wireless headphones"
)

# Advanced search with filters and sorting
results = client.search(
    collection="products",
    query="laptop",
    filters={
        "price": {"$gte": 500, "$lte": 2000},
        "category": {"$eq": "Electronics"},
        "in_stock": {"$eq": True}
    },
    sort=[
        {"field": "rating", "order": "desc"},
        {"field": "price", "order": "asc"}
    ],
    facets=["brand", "category", "price_range"],
    limit=20,
    offset=0
)

print(f"Found {results.total} results")
for hit in results.hits:
    print(f"- {hit['title']}: ${hit['price']}")
```

---

### multi_search

Execute multiple searches in a single request.

#### Signature

```python
def multi_search(
    searches: List[Dict[str, Any]],
    timeout: Optional[int] = None
) -> List[SearchResult]
```

**Parameters:**

- `searches` (list, required): List of search requests
- `timeout` (int, optional): Request timeout override

**Returns:** List of `SearchResult` objects

**Example:**

```python
searches = [
    {
        "collection": "products",
        "query": "laptop",
        "limit": 5
    },
    {
        "collection": "products",
        "query": "headphones",
        "filters": {"price": {"$lte": 200}},
        "limit": 10
    }
]

results = client.multi_search(searches)

for i, result in enumerate(results):
    print(f"Search {i+1}: {result.total} results")
```

---

### autocomplete

Get search suggestions for query autocompletion.

#### Signature

```python
def autocomplete(
    collection: str,
    query: str,
    field: str = "title",
    limit: int = 5,
    timeout: Optional[int] = None
) -> AutocompleteResult
```

**Parameters:**

- `collection` (str, required): Collection name
- `query` (str, required): Partial query string
- `field` (str, optional): Field to search for suggestions. Default: 'title'
- `limit` (int, optional): Maximum suggestions. Default: 5
- `timeout` (int, optional): Request timeout override

**Returns:** `AutocompleteResult` object

**Example:**

```python
suggestions = client.autocomplete(
    collection="products",
    query="head",
    field="title",
    limit=5
)

print("Suggestions:")
for suggestion in suggestions.suggestions:
    print(f"- {suggestion.text} ({suggestion.count} results)")
```

---

## Indexing API

### index_document

Index a single document to a collection.

#### Signature

```python
def index_document(
    collection: str,
    document: Dict[str, Any],
    timeout: Optional[int] = None
) -> IndexResult
```

**Parameters:**

- `collection` (str, required): Collection name
- `document` (dict, required): Document to index (must include 'id' field)
- `timeout` (int, optional): Request timeout override

**Returns:** `IndexResult` object

**Example:**

```python
document = {
    "id": "prod_001",
    "title": "Wireless Headphones",
    "description": "Premium noise-canceling headphones",
    "price": 199.99,
    "category": "Electronics",
    "brand": "AudioTech",
    "in_stock": True,
    "rating": 4.5,
    "tags": ["wireless", "bluetooth", "noise-canceling"]
}

result = client.index_document(
    collection="products",
    document=document
)

print(f"Indexed document: {result.id}")
```

---

### index

Index multiple documents in batch.

#### Signature

```python
def index(
    collection: str,
    documents: List[Dict[str, Any]],
    batch_size: int = 100,
    timeout: Optional[int] = None
) -> BatchIndexResult
```

**Parameters:**

- `collection` (str, required): Collection name
- `documents` (list, required): List of documents to index
- `batch_size` (int, optional): Documents per batch. Default: 100
- `timeout` (int, optional): Request timeout override

**Returns:** `BatchIndexResult` object

**Example:**

```python
documents = [
    {"id": "prod_001", "title": "Product 1", "price": 99.99},
    {"id": "prod_002", "title": "Product 2", "price": 149.99},
    {"id": "prod_003", "title": "Product 3", "price": 199.99}
]

result = client.index(
    collection="products",
    documents=documents,
    batch_size=100
)

print(f"Indexed: {len(result.indexed)}")
print(f"Failed: {len(result.failed)}")

for failure in result.failed:
    print(f"Failed to index {failure.id}: {failure.error}")
```

---

### update_document

Update an existing document (partial update).

#### Signature

```python
def update_document(
    collection: str,
    document_id: str,
    updates: Dict[str, Any],
    timeout: Optional[int] = None
) -> UpdateResult
```

**Parameters:**

- `collection` (str, required): Collection name
- `document_id` (str, required): ID of document to update
- `updates` (dict, required): Fields to update
- `timeout` (int, optional): Request timeout override

**Returns:** `UpdateResult` object

**Example:**

```python
# Update specific fields
result = client.update_document(
    collection="products",
    document_id="prod_001",
    updates={
        "price": 179.99,
        "in_stock": False,
        "last_updated": "2025-10-22T10:30:00Z"
    }
)

print(f"Updated document: {result.id}")
```

---

### replace_document

Replace an entire document.

#### Signature

```python
def replace_document(
    collection: str,
    document_id: str,
    document: Dict[str, Any],
    timeout: Optional[int] = None
) -> UpdateResult
```

**Parameters:**

- `collection` (str, required): Collection name
- `document_id` (str, required): ID of document to replace
- `document` (dict, required): Complete new document
- `timeout` (int, optional): Request timeout override

**Returns:** `UpdateResult` object

**Example:**

```python
new_document = {
    "id": "prod_001",
    "title": "Updated Wireless Headphones",
    "price": 179.99,
    "category": "Electronics"
}

result = client.replace_document(
    collection="products",
    document_id="prod_001",
    document=new_document
)
```

---

## Collections API

### create_collection

Create a new collection with specified schema.

#### Signature

```python
def create_collection(
    name: str,
    schema: Dict[str, Any],
    settings: Optional[Dict[str, Any]] = None,
    timeout: Optional[int] = None
) -> Collection
```

**Parameters:**

- `name` (str, required): Collection name
- `schema` (dict, required): Collection schema definition
- `settings` (dict, optional): Collection settings
- `timeout` (int, optional): Request timeout override

**Returns:** `Collection` object

**Example:**

```python
schema = {
    "fields": [
        {
            "name": "title",
            "type": "string",
            "searchable": True,
            "required": True
        },
        {
            "name": "description",
            "type": "string",
            "searchable": True
        },
        {
            "name": "price",
            "type": "number",
            "filterable": True,
            "sortable": True
        },
        {
            "name": "category",
            "type": "string",
            "facetable": True,
            "filterable": True
        },
        {
            "name": "tags",
            "type": "array",
            "items": "string",
            "searchable": True
        }
    ]
}

settings = {
    "search_algorithm": "hybrid",  # 'keyword', 'semantic', or 'hybrid'
    "ranking_profile": "default"
}

collection = client.create_collection(
    name="products",
    schema=schema,
    settings=settings
)

print(f"Created collection: {collection.name}")
```

---

### get_collection

Get collection details.

#### Signature

```python
def get_collection(
    name: str,
    timeout: Optional[int] = None
) -> Collection
```

**Parameters:**

- `name` (str, required): Collection name
- `timeout` (int, optional): Request timeout override

**Returns:** `Collection` object

**Example:**

```python
collection = client.get_collection("products")

print(f"Collection: {collection.name}")
print(f"Document count: {collection.document_count}")
print(f"Created: {collection.created_at}")
```

---

### list_collections

List all collections.

#### Signature

```python
def list_collections(
    limit: int = 100,
    offset: int = 0,
    timeout: Optional[int] = None
) -> List[Collection]
```

**Parameters:**

- `limit` (int, optional): Maximum collections to return. Default: 100
- `offset` (int, optional): Number to skip. Default: 0
- `timeout` (int, optional): Request timeout override

**Returns:** List of `Collection` objects

**Example:**

```python
collections = client.list_collections(limit=10)

print(f"Found {len(collections)} collections:")
for collection in collections:
    print(f"- {collection.name}: {collection.document_count} documents")
```

---

### update_collection

Update collection settings or schema.

#### Signature

```python
def update_collection(
    name: str,
    schema: Optional[Dict[str, Any]] = None,
    settings: Optional[Dict[str, Any]] = None,
    timeout: Optional[int] = None
) -> Collection
```

**Parameters:**

- `name` (str, required): Collection name
- `schema` (dict, optional): Updated schema
- `settings` (dict, optional): Updated settings
- `timeout` (int, optional): Request timeout override

**Returns:** `Collection` object

**Example:**

```python
# Update settings
collection = client.update_collection(
    name="products",
    settings={
        "search_algorithm": "hybrid",
        "max_results": 100
    }
)
```

---

### delete_collection

Delete a collection and all its documents.

#### Signature

```python
def delete_collection(
    name: str,
    timeout: Optional[int] = None
) -> bool
```

**Parameters:**

- `name` (str, required): Collection name
- `timeout` (int, optional): Request timeout override

**Returns:** `bool` - True if successful

**Example:**

```python
success = client.delete_collection("old_products")
if success:
    print("Collection deleted successfully")
```

---

## Documents API

### get_document

Retrieve a specific document by ID.

#### Signature

```python
def get_document(
    collection: str,
    document_id: str,
    timeout: Optional[int] = None
) -> Dict[str, Any]
```

**Parameters:**

- `collection` (str, required): Collection name
- `document_id` (str, required): Document ID
- `timeout` (int, optional): Request timeout override

**Returns:** Document dictionary

**Example:**

```python
document = client.get_document(
    collection="products",
    document_id="prod_001"
)

print(f"Title: {document['title']}")
print(f"Price: ${document['price']}")
```

---

### delete_document

Delete a single document.

#### Signature

```python
def delete_document(
    collection: str,
    document_id: str,
    timeout: Optional[int] = None
) -> bool
```

**Parameters:**

- `collection` (str, required): Collection name
- `document_id` (str, required): Document ID to delete
- `timeout` (int, optional): Request timeout override

**Returns:** `bool` - True if successful

**Example:**

```python
success = client.delete_document(
    collection="products",
    document_id="prod_001"
)

if success:
    print("Document deleted")
```

---

### delete_documents

Delete multiple documents by ID.

#### Signature

```python
def delete_documents(
    collection: str,
    document_ids: List[str],
    timeout: Optional[int] = None
) -> BatchDeleteResult
```

**Parameters:**

- `collection` (str, required): Collection name
- `document_ids` (list, required): List of document IDs to delete
- `timeout` (int, optional): Request timeout override

**Returns:** `BatchDeleteResult` object

**Example:**

```python
result = client.delete_documents(
    collection="products",
    document_ids=["prod_001", "prod_002", "prod_003"]
)

print(f"Deleted: {result.deleted_count}")
print(f"Failed: {result.failed_count}")
```

---

### delete_by_query

Delete documents matching a query.

#### Signature

```python
def delete_by_query(
    collection: str,
    filters: Dict[str, Any],
    timeout: Optional[int] = None
) -> BatchDeleteResult
```

**Parameters:**

- `collection` (str, required): Collection name
- `filters` (dict, required): Filter conditions
- `timeout` (int, optional): Request timeout override

**Returns:** `BatchDeleteResult` object

**Example:**

```python
# Delete all out-of-stock products
result = client.delete_by_query(
    collection="products",
    filters={
        "in_stock": {"$eq": False}
    }
)

print(f"Deleted {result.deleted_count} documents")
```

---

## Analytics API

### get_analytics

Get search analytics for a collection.

#### Signature

```python
def get_analytics(
    collection: str,
    start_date: Optional[str] = None,
    end_date: Optional[str] = None,
    metrics: Optional[List[str]] = None,
    timeout: Optional[int] = None
) -> Analytics
```

**Parameters:**

- `collection` (str, required): Collection name
- `start_date` (str, optional): Start date (ISO format)
- `end_date` (str, optional): End date (ISO format)
- `metrics` (list, optional): Specific metrics to retrieve
- `timeout` (int, optional): Request timeout override

**Returns:** `Analytics` object

**Example:**

```python
analytics = client.get_analytics(
    collection="products",
    start_date="2025-10-01",
    end_date="2025-10-22",
    metrics=["searches", "clicks", "conversions"]
)

print(f"Total searches: {analytics.total_searches}")
print(f"Click-through rate: {analytics.ctr:.2%}")
print(f"Top queries:")
for query in analytics.top_queries[:10]:
    print(f"  {query.text}: {query.count}")
```

---

## Type Definitions

### SearchResult

Result of a search operation.

```python
class SearchResult:
    total: int                          # Total matching documents
    hits: List[Dict[str, Any]]         # Search results
    facets: Dict[str, List[Facet]]     # Facet results
    search_time_ms: int                 # Search execution time
    offset: int                         # Current offset
    limit: int                          # Results limit
```

**Example:**

```python
results: SearchResult = client.search(collection="products", query="laptop")

print(f"Total: {results.total}")
print(f"Time: {results.search_time_ms}ms")

for hit in results.hits:
    print(f"- {hit['title']}: {hit.get('_score', 0):.2f}")
```

---

### IndexResult

Result of indexing a single document.

```python
class IndexResult:
    id: str                    # Document ID
    status: str                # 'created' or 'updated'
    timestamp: str             # ISO timestamp
```

---

### BatchIndexResult

Result of batch indexing operation.

```python
class BatchIndexResult:
    indexed: List[IndexResult]     # Successfully indexed documents
    failed: List[FailedIndex]      # Failed documents
    total: int                     # Total documents processed
    success_count: int             # Successfully indexed count
    failure_count: int             # Failed count
```

**Example:**

```python
result: BatchIndexResult = client.index(collection="products", documents=docs)

print(f"Success: {result.success_count}/{result.total}")

for failure in result.failed:
    print(f"Failed: {failure.id} - {failure.error}")
```

---

### UpdateResult

Result of document update operation.

```python
class UpdateResult:
    id: str                    # Document ID
    status: str                # 'updated'
    timestamp: str             # ISO timestamp
```

---

### Collection

Collection metadata and configuration.

```python
class Collection:
    name: str                          # Collection name
    schema: Dict[str, Any]             # Schema definition
    settings: Dict[str, Any]           # Collection settings
    document_count: int                # Number of documents
    size_bytes: int                    # Storage size in bytes
    created_at: str                    # ISO timestamp
    updated_at: str                    # ISO timestamp
```

---

### Facet

Facet value and count.

```python
class Facet:
    value: str                 # Facet value
    count: int                 # Number of documents
```

---

### Filter Operators

Available filter operators:

```python
# Equality
{"field": {"$eq": value}}         # Equal to
{"field": {"$ne": value}}         # Not equal to

# Comparison
{"field": {"$gt": value}}         # Greater than
{"field": {"$gte": value}}        # Greater than or equal
{"field": {"$lt": value}}         # Less than
{"field": {"$lte": value}}        # Less than or equal

# Array operations
{"field": {"$in": [val1, val2]}}  # In array
{"field": {"$nin": [val1, val2]}} # Not in array

# String operations
{"field": {"$contains": "text"}}  # Contains substring
{"field": {"$starts_with": "pre"}}# Starts with
{"field": {"$ends_with": "suf"}}  # Ends with

# Logical operators
{"$and": [filter1, filter2]}      # AND condition
{"$or": [filter1, filter2]}       # OR condition
{"$not": filter}                  # NOT condition

# Existence
{"field": {"$exists": true}}      # Field exists
{"field": {"$exists": false}}     # Field doesn't exist
```

**Example:**

```python
# Complex filter
filters = {
    "$and": [
        {"price": {"$gte": 100, "$lte": 500}},
        {"category": {"$in": ["Electronics", "Computers"]}},
        {"$or": [
            {"brand": {"$eq": "BrandA"}},
            {"rating": {"$gte": 4.5}}
        ]},
        {"in_stock": {"$eq": True}}
    ]
}

results = client.search(
    collection="products",
    query="laptop",
    filters=filters
)
```

---

## Exceptions

### Base Exception

All SDK exceptions inherit from `AACSearchError`.

```python
from aacsearch.exceptions import AACSearchError

try:
    results = client.search(collection="products", query="laptop")
except AACSearchError as e:
    print(f"Error: {e}")
```

---

### AuthenticationError

Raised when authentication fails.

```python
from aacsearch.exceptions import AuthenticationError

try:
    results = client.search(collection="products", query="laptop")
except AuthenticationError as e:
    print(f"Authentication failed: {e}")
    # Handle: Invalid API key or expired token
```

**Attributes:**

- `message` (str): Error message
- `status_code` (int): HTTP status code (401)

---

### RateLimitError

Raised when rate limit is exceeded.

```python
from aacsearch.exceptions import RateLimitError
import time

try:
    results = client.search(collection="products", query="laptop")
except RateLimitError as e:
    print(f"Rate limited. Retry after {e.retry_after} seconds")
    time.sleep(e.retry_after)
    # Retry request
```

**Attributes:**

- `message` (str): Error message
- `status_code` (int): HTTP status code (429)
- `retry_after` (int): Seconds to wait before retrying

---

### ValidationError

Raised when request parameters are invalid.

```python
from aacsearch.exceptions import ValidationError

try:
    results = client.search(collection="products", query="laptop", limit=-1)
except ValidationError as e:
    print(f"Validation error: {e}")
    print(f"Details: {e.details}")
    # Handle: Show user-friendly error
```

**Attributes:**

- `message` (str): Error message
- `status_code` (int): HTTP status code (400)
- `details` (dict): Validation error details

---

### NotFoundError

Raised when a resource is not found.

```python
from aacsearch.exceptions import NotFoundError

try:
    document = client.get_document(
        collection="products",
        document_id="nonexistent"
    )
except NotFoundError as e:
    print(f"Not found: {e}")
    # Handle: Resource doesn't exist
```

**Attributes:**

- `message` (str): Error message
- `status_code` (int): HTTP status code (404)

---

### NetworkError

Raised when network connectivity issues occur.

```python
from aacsearch.exceptions import NetworkError

try:
    results = client.search(collection="products", query="laptop")
except NetworkError as e:
    print(f"Network error: {e}")
    # Handle: Connection timeout or network issue
```

**Attributes:**

- `message` (str): Error message
- `original_exception` (Exception): Original exception

---

### TimeoutError

Raised when a request times out.

```python
from aacsearch.exceptions import TimeoutError

try:
    results = client.search(
        collection="products",
        query="laptop",
        timeout=5
    )
except TimeoutError as e:
    print(f"Request timed out: {e}")
    # Handle: Retry or show timeout message
```

**Attributes:**

- `message` (str): Error message
- `timeout_seconds` (int): Timeout duration

---

### ServerError

Raised when server returns 5xx error.

```python
from aacsearch.exceptions import ServerError

try:
    results = client.search(collection="products", query="laptop")
except ServerError as e:
    print(f"Server error: {e}")
    print(f"Status: {e.status_code}")
    # Handle: Retry or report issue
```

**Attributes:**

- `message` (str): Error message
- `status_code` (int): HTTP status code (500-599)

---

## Complete Type Examples

### Type-Safe Search with Type Hints

```python
from typing import List, Dict, Any, Optional
from aacsearch import AACSearchClient, SearchResult

def search_products(
    client: AACSearchClient,
    query: str,
    max_price: Optional[float] = None,
    category: Optional[str] = None,
    limit: int = 10
) -> SearchResult:
    """
    Type-safe product search function.

    Args:
        client: AACSearch client instance
        query: Search query string
        max_price: Maximum price filter
        category: Category filter
        limit: Maximum results

    Returns:
        SearchResult object with matching products
    """
    filters: Dict[str, Any] = {}

    if max_price is not None:
        filters["price"] = {"$lte": max_price}

    if category:
        filters["category"] = {"$eq": category}

    results: SearchResult = client.search(
        collection="products",
        query=query,
        filters=filters if filters else None,
        limit=limit
    )

    return results

# Usage
client = AACSearchClient(api_key="your_api_key")
results = search_products(
    client=client,
    query="laptop",
    max_price=1500.00,
    category="Electronics",
    limit=20
)
```

---

## Next Steps

- **[Installation Guide](./installation.md)** - Install the SDK
- **[Quick Start](./quickstart.md)** - Get started quickly
- **[Async Usage](./async-usage.md)** - Learn async patterns
- **[Advanced Features](../../advanced/)** - Explore advanced capabilities

---

**Previous**: [Async Usage](./async-usage.md) | **Next**: [Advanced Features](../../advanced/)
