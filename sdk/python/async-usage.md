# Python SDK - Async/Await Usage

Comprehensive guide to using the AACSearch Python SDK with async/await for high-performance, concurrent operations.

## Table of Contents

- [Introduction](#introduction)
- [AsyncAACSearchClient](#asyncaacsearchclient)
- [Basic Async Operations](#basic-async-operations)
- [Concurrent Requests](#concurrent-requests)
- [Performance Optimization](#performance-optimization)
- [Best Practices](#best-practices)
- [Complete Examples](#complete-examples)

---

## Introduction

The AACSearch Python SDK provides full async/await support through the `AsyncAACSearchClient`. Using async operations can significantly improve performance when making multiple API calls or integrating with async frameworks like FastAPI, aiohttp, or Starlette.

### Benefits of Async

- **Better Performance**: Handle multiple requests concurrently
- **Reduced Latency**: Don't block while waiting for API responses
- **Framework Integration**: Seamless integration with async frameworks
- **Resource Efficiency**: Better utilization of system resources

### When to Use Async

Use async when:
- Making multiple API calls in parallel
- Building async web applications (FastAPI, aiohttp)
- Processing large batches of documents
- Implementing real-time features
- Optimizing API throughput

Use sync when:
- Writing simple scripts
- Sequential operations are sufficient
- Working with sync-only frameworks

---

## AsyncAACSearchClient

### Initialization

Initialize the async client similarly to the sync client:

```python
from aacsearch import AsyncAACSearchClient
import asyncio
import os

async def main():
    # Basic initialization
    client = AsyncAACSearchClient(
        api_key=os.getenv("AACSEARCH_API_KEY")
    )

    # With configuration options
    client = AsyncAACSearchClient(
        api_key=os.getenv("AACSEARCH_API_KEY"),
        environment="production",
        timeout=30,
        max_retries=3
    )

# Run the async function
asyncio.run(main())
```

### Context Manager

Use async context manager for automatic cleanup:

```python
import asyncio
from aacsearch import AsyncAACSearchClient

async def main():
    async with AsyncAACSearchClient(api_key="your_api_key") as client:
        results = await client.search(
            collection="products",
            query="laptop"
        )
        print(f"Found {results.total} results")

asyncio.run(main())
```

### Manual Cleanup

If not using context manager, close the client manually:

```python
async def main():
    client = AsyncAACSearchClient(api_key="your_api_key")

    try:
        results = await client.search(collection="products", query="laptop")
        print(results)
    finally:
        await client.close()

asyncio.run(main())
```

---

## Basic Async Operations

### Async Search

Perform asynchronous searches:

```python
import asyncio
from aacsearch import AsyncAACSearchClient

async def search_products(query: str):
    """Async search function."""
    async with AsyncAACSearchClient(api_key="your_api_key") as client:
        results = await client.search(
            collection="products",
            query=query,
            limit=20
        )
        return results

async def main():
    results = await search_products("wireless headphones")
    print(f"Found {results.total} results")
    for hit in results.hits:
        print(f"- {hit['title']}: ${hit['price']}")

asyncio.run(main())
```

### Async Indexing

Index documents asynchronously:

```python
import asyncio
from aacsearch import AsyncAACSearchClient

async def index_document_async():
    """Index a single document asynchronously."""
    async with AsyncAACSearchClient(api_key="your_api_key") as client:
        document = {
            "id": "prod_001",
            "title": "Wireless Headphones",
            "price": 199.99,
            "category": "Electronics"
        }

        response = await client.index_document(
            collection="products",
            document=document
        )
        print(f"Indexed document: {response.id}")

asyncio.run(index_document_async())
```

### Async Batch Indexing

Index multiple documents efficiently:

```python
import asyncio
from aacsearch import AsyncAACSearchClient

async def batch_index():
    """Index multiple documents in a batch."""
    async with AsyncAACSearchClient(api_key="your_api_key") as client:
        documents = [
            {"id": f"prod_{i}", "title": f"Product {i}", "price": i * 10}
            for i in range(1, 101)
        ]

        response = await client.index(
            collection="products",
            documents=documents
        )

        print(f"Indexed: {len(response.indexed)}")
        print(f"Failed: {len(response.failed)}")

asyncio.run(batch_index())
```

---

## Concurrent Requests

### Multiple Searches in Parallel

Execute multiple searches concurrently using `asyncio.gather`:

```python
import asyncio
from aacsearch import AsyncAACSearchClient

async def main():
    async with AsyncAACSearchClient(api_key="your_api_key") as client:
        # Define multiple search queries
        queries = [
            "laptop",
            "headphones",
            "keyboard",
            "mouse",
            "monitor"
        ]

        # Execute all searches concurrently
        results = await asyncio.gather(
            *[
                client.search(collection="products", query=q)
                for q in queries
            ]
        )

        # Process results
        for query, result in zip(queries, results):
            print(f"\n{query}: {result.total} results")
            if result.hits:
                print(f"  Top result: {result.hits[0]['title']}")

asyncio.run(main())
```

### Concurrent Indexing

Index documents across multiple collections simultaneously:

```python
import asyncio
from aacsearch import AsyncAACSearchClient

async def index_to_multiple_collections():
    """Index documents to multiple collections concurrently."""
    async with AsyncAACSearchClient(api_key="your_api_key") as client:
        # Prepare documents for different collections
        products = [
            {"id": "p1", "title": "Product 1", "price": 99.99}
        ]
        articles = [
            {"id": "a1", "title": "Article 1", "content": "Content here"}
        ]
        users = [
            {"id": "u1", "name": "John Doe", "email": "john@example.com"}
        ]

        # Index all collections concurrently
        results = await asyncio.gather(
            client.index(collection="products", documents=products),
            client.index(collection="articles", documents=articles),
            client.index(collection="users", documents=users)
        )

        for i, result in enumerate(results, 1):
            print(f"Collection {i}: Indexed {len(result.indexed)} documents")

asyncio.run(index_to_multiple_collections())
```

### Concurrent Search and Index

Combine different operations concurrently:

```python
import asyncio
from aacsearch import AsyncAACSearchClient

async def search_and_index():
    """Perform search and index operations concurrently."""
    async with AsyncAACSearchClient(api_key="your_api_key") as client:
        # Prepare tasks
        search_task = client.search(
            collection="products",
            query="laptop"
        )

        index_task = client.index_document(
            collection="products",
            document={"id": "new_001", "title": "New Product"}
        )

        update_task = client.update_document(
            collection="products",
            document_id="prod_001",
            updates={"price": 99.99}
        )

        # Execute all tasks concurrently
        search_result, index_result, update_result = await asyncio.gather(
            search_task,
            index_task,
            update_task
        )

        print(f"Search: {search_result.total} results")
        print(f"Indexed: {index_result.id}")
        print(f"Updated: {update_result.id}")

asyncio.run(search_and_index())
```

---

## Performance Optimization

### Semaphore for Rate Limiting

Control concurrent request limits:

```python
import asyncio
from aacsearch import AsyncAACSearchClient

async def search_with_semaphore(client, semaphore, query):
    """Search with semaphore to limit concurrency."""
    async with semaphore:
        return await client.search(collection="products", query=query)

async def main():
    # Limit to 10 concurrent requests
    semaphore = asyncio.Semaphore(10)

    async with AsyncAACSearchClient(api_key="your_api_key") as client:
        queries = [f"query_{i}" for i in range(100)]

        # Execute with rate limiting
        results = await asyncio.gather(
            *[
                search_with_semaphore(client, semaphore, q)
                for q in queries
            ]
        )

        print(f"Completed {len(results)} searches")

asyncio.run(main())
```

### Batch Processing with Chunks

Process large datasets in chunks:

```python
import asyncio
from typing import List, Dict
from aacsearch import AsyncAACSearchClient

async def index_in_chunks(
    client: AsyncAACSearchClient,
    documents: List[Dict],
    chunk_size: int = 100
):
    """Index documents in chunks for better performance."""
    chunks = [
        documents[i:i + chunk_size]
        for i in range(0, len(documents), chunk_size)
    ]

    results = await asyncio.gather(
        *[
            client.index(collection="products", documents=chunk)
            for chunk in chunks
        ]
    )

    total_indexed = sum(len(r.indexed) for r in results)
    total_failed = sum(len(r.failed) for r in results)

    return total_indexed, total_failed

async def main():
    # Generate 1000 documents
    documents = [
        {"id": f"doc_{i}", "title": f"Document {i}", "value": i}
        for i in range(1000)
    ]

    async with AsyncAACSearchClient(api_key="your_api_key") as client:
        indexed, failed = await index_in_chunks(client, documents)
        print(f"Indexed: {indexed}, Failed: {failed}")

asyncio.run(main())
```

### Connection Pooling

Optimize connection reuse:

```python
import asyncio
from aacsearch import AsyncAACSearchClient

async def main():
    # AsyncAACSearchClient automatically manages connection pooling
    # Configure limits for better performance
    client = AsyncAACSearchClient(
        api_key="your_api_key",
        max_connections=100,  # Maximum concurrent connections
        max_keepalive_connections=20  # Keep-alive connections
    )

    try:
        # Perform multiple operations
        # Connections are automatically pooled and reused
        results = await asyncio.gather(
            *[
                client.search(collection="products", query=f"query_{i}")
                for i in range(50)
            ]
        )
        print(f"Completed {len(results)} searches")
    finally:
        await client.close()

asyncio.run(main())
```

### Timeout and Retry Configuration

Configure timeouts and retries for reliability:

```python
import asyncio
from aacsearch import AsyncAACSearchClient
from aacsearch.exceptions import TimeoutError, NetworkError

async def search_with_timeout():
    """Search with custom timeout and retry settings."""
    client = AsyncAACSearchClient(
        api_key="your_api_key",
        timeout=10,  # 10 second timeout
        max_retries=5,
        retry_delay=1  # 1 second between retries
    )

    try:
        results = await client.search(
            collection="products",
            query="laptop",
            timeout=5  # Override timeout for this request
        )
        return results
    except TimeoutError:
        print("Request timed out")
    except NetworkError as e:
        print(f"Network error: {e}")
    finally:
        await client.close()

asyncio.run(search_with_timeout())
```

---

## Best Practices

### 1. Always Use Context Managers

```python
# Good
async with AsyncAACSearchClient(api_key="key") as client:
    results = await client.search(collection="products", query="laptop")

# Avoid
client = AsyncAACSearchClient(api_key="key")
results = await client.search(collection="products", query="laptop")
# Forgot to close!
```

### 2. Handle Errors Gracefully

```python
import asyncio
from aacsearch import AsyncAACSearchClient
from aacsearch.exceptions import AACSearchError

async def safe_search(client, query):
    """Search with error handling."""
    try:
        return await client.search(collection="products", query=query)
    except AACSearchError as e:
        print(f"Error searching for '{query}': {e}")
        return None

async def main():
    async with AsyncAACSearchClient(api_key="your_api_key") as client:
        queries = ["laptop", "invalid_query", "headphones"]

        results = await asyncio.gather(
            *[safe_search(client, q) for q in queries],
            return_exceptions=True
        )

        # Filter out None results
        valid_results = [r for r in results if r is not None]
        print(f"Got {len(valid_results)} valid results")

asyncio.run(main())
```

### 3. Use Semaphores for Rate Limiting

```python
import asyncio
from aacsearch import AsyncAACSearchClient

async def main():
    semaphore = asyncio.Semaphore(5)  # Limit to 5 concurrent requests

    async def rate_limited_search(client, query):
        async with semaphore:
            return await client.search(collection="products", query=query)

    async with AsyncAACSearchClient(api_key="your_api_key") as client:
        queries = [f"query_{i}" for i in range(20)]
        results = await asyncio.gather(
            *[rate_limited_search(client, q) for q in queries]
        )

asyncio.run(main())
```

### 4. Process Results as They Complete

```python
import asyncio
from aacsearch import AsyncAACSearchClient

async def main():
    async with AsyncAACSearchClient(api_key="your_api_key") as client:
        queries = ["laptop", "headphones", "keyboard"]

        # Create tasks
        tasks = [
            asyncio.create_task(
                client.search(collection="products", query=q)
            )
            for q in queries
        ]

        # Process results as they complete
        for coro in asyncio.as_completed(tasks):
            result = await coro
            print(f"Got {result.total} results")

asyncio.run(main())
```

### 5. Proper Error Handling in Concurrent Operations

```python
import asyncio
from aacsearch import AsyncAACSearchClient
from aacsearch.exceptions import AACSearchError

async def search_safe(client, query):
    """Search with exception handling."""
    try:
        return await client.search(collection="products", query=query)
    except AACSearchError as e:
        print(f"Search failed for '{query}': {e}")
        return None

async def main():
    async with AsyncAACSearchClient(api_key="your_api_key") as client:
        queries = ["laptop", "headphones", "keyboard"]

        # Don't let one failure stop others
        results = await asyncio.gather(
            *[search_safe(client, q) for q in queries],
            return_exceptions=False
        )

        # Filter successful results
        successful = [r for r in results if r is not None]
        print(f"Successful searches: {len(successful)}/{len(queries)}")

asyncio.run(main())
```

---

## Complete Examples

### Example 1: Parallel Search with FastAPI

```python
from fastapi import FastAPI, HTTPException
from aacsearch import AsyncAACSearchClient
from aacsearch.exceptions import AACSearchError
from typing import List, Optional
from pydantic import BaseModel
import os

app = FastAPI()

# Initialize client as a global (will be reused across requests)
client = AsyncAACSearchClient(api_key=os.getenv("AACSEARCH_API_KEY"))

class SearchRequest(BaseModel):
    queries: List[str]
    collection: str = "products"
    limit: int = 10

class SearchResponse(BaseModel):
    query: str
    total: int
    results: List[dict]

@app.post("/search/parallel", response_model=List[SearchResponse])
async def parallel_search(request: SearchRequest):
    """Execute multiple searches in parallel."""
    try:
        # Execute all searches concurrently
        results = await asyncio.gather(
            *[
                client.search(
                    collection=request.collection,
                    query=q,
                    limit=request.limit
                )
                for q in request.queries
            ]
        )

        # Format response
        return [
            SearchResponse(
                query=query,
                total=result.total,
                results=result.hits
            )
            for query, result in zip(request.queries, results)
        ]

    except AACSearchError as e:
        raise HTTPException(status_code=500, detail=str(e))

@app.on_event("shutdown")
async def shutdown_event():
    """Clean up on shutdown."""
    await client.close()

# Run with: uvicorn app:app --reload
```

### Example 2: Async Bulk Indexing Pipeline

```python
import asyncio
import json
from typing import List, Dict
from aacsearch import AsyncAACSearchClient
from aacsearch.exceptions import AACSearchError

async def load_documents_from_file(file_path: str) -> List[Dict]:
    """Load documents from JSON file asynchronously."""
    loop = asyncio.get_event_loop()
    return await loop.run_in_executor(
        None,
        lambda: json.load(open(file_path))
    )

async def index_batch(
    client: AsyncAACSearchClient,
    collection: str,
    batch: List[Dict],
    batch_num: int
):
    """Index a single batch of documents."""
    try:
        result = await client.index(
            collection=collection,
            documents=batch
        )
        print(f"Batch {batch_num}: "
              f"Indexed {len(result.indexed)}, "
              f"Failed {len(result.failed)}")
        return result
    except AACSearchError as e:
        print(f"Batch {batch_num} failed: {e}")
        return None

async def bulk_index_pipeline(
    file_path: str,
    collection: str,
    batch_size: int = 100,
    max_concurrent: int = 5
):
    """
    Complete pipeline for bulk indexing with concurrency control.
    """
    # Load documents
    print(f"Loading documents from {file_path}...")
    documents = await load_documents_from_file(file_path)
    print(f"Loaded {len(documents)} documents")

    # Split into batches
    batches = [
        documents[i:i + batch_size]
        for i in range(0, len(documents), batch_size)
    ]
    print(f"Split into {len(batches)} batches")

    # Create semaphore for concurrency control
    semaphore = asyncio.Semaphore(max_concurrent)

    async def rate_limited_index(batch, batch_num):
        async with semaphore:
            return await index_batch(client, collection, batch, batch_num)

    # Index all batches
    async with AsyncAACSearchClient(
        api_key=os.getenv("AACSEARCH_API_KEY")
    ) as client:
        results = await asyncio.gather(
            *[
                rate_limited_index(batch, i)
                for i, batch in enumerate(batches, 1)
            ]
        )

    # Calculate statistics
    total_indexed = sum(
        len(r.indexed) for r in results if r is not None
    )
    total_failed = sum(
        len(r.failed) for r in results if r is not None
    )

    print(f"\nPipeline Complete:")
    print(f"  Total Indexed: {total_indexed}")
    print(f"  Total Failed: {total_failed}")
    print(f"  Success Rate: {total_indexed/(total_indexed+total_failed)*100:.2f}%")

# Usage
asyncio.run(bulk_index_pipeline(
    file_path="products.json",
    collection="products",
    batch_size=100,
    max_concurrent=5
))
```

### Example 3: Real-time Search Aggregator

```python
import asyncio
from typing import List, Dict
from aacsearch import AsyncAACSearchClient
from aacsearch.exceptions import AACSearchError
import time

class SearchAggregator:
    """Aggregate search results from multiple collections in real-time."""

    def __init__(self, api_key: str):
        self.client = AsyncAACSearchClient(api_key=api_key)

    async def search_collection(
        self,
        collection: str,
        query: str,
        limit: int = 10
    ) -> Dict:
        """Search a single collection."""
        try:
            start_time = time.time()
            result = await self.client.search(
                collection=collection,
                query=query,
                limit=limit
            )
            elapsed = time.time() - start_time

            return {
                "collection": collection,
                "total": result.total,
                "hits": result.hits,
                "time_ms": int(elapsed * 1000),
                "error": None
            }
        except AACSearchError as e:
            return {
                "collection": collection,
                "total": 0,
                "hits": [],
                "time_ms": 0,
                "error": str(e)
            }

    async def aggregate_search(
        self,
        collections: List[str],
        query: str,
        limit_per_collection: int = 10
    ) -> Dict:
        """Search across multiple collections and aggregate results."""
        start_time = time.time()

        # Search all collections concurrently
        results = await asyncio.gather(
            *[
                self.search_collection(col, query, limit_per_collection)
                for col in collections
            ]
        )

        # Aggregate results
        total_results = sum(r["total"] for r in results)
        all_hits = []
        for r in results:
            for hit in r["hits"]:
                hit["_collection"] = r["collection"]
            all_hits.extend(r["hits"])

        # Sort all hits by relevance score if available
        if all_hits and "_score" in all_hits[0]:
            all_hits.sort(key=lambda x: x.get("_score", 0), reverse=True)

        elapsed = time.time() - start_time

        return {
            "query": query,
            "total_results": total_results,
            "collections_searched": len(collections),
            "hits": all_hits[:limit_per_collection * len(collections)],
            "collection_stats": results,
            "total_time_ms": int(elapsed * 1000)
        }

    async def close(self):
        """Close the client connection."""
        await self.client.close()

async def main():
    aggregator = SearchAggregator(api_key="your_api_key")

    try:
        # Search across multiple collections
        results = await aggregator.aggregate_search(
            collections=["products", "articles", "users"],
            query="wireless",
            limit_per_collection=5
        )

        print(f"\nQuery: {results['query']}")
        print(f"Total Results: {results['total_results']}")
        print(f"Time: {results['total_time_ms']}ms")

        print("\nCollection Stats:")
        for stat in results['collection_stats']:
            status = "✓" if not stat['error'] else "✗"
            print(f"  {status} {stat['collection']}: "
                  f"{stat['total']} results in {stat['time_ms']}ms")

        print(f"\nTop {len(results['hits'])} Results:")
        for i, hit in enumerate(results['hits'], 1):
            print(f"  {i}. [{hit['_collection']}] {hit.get('title', 'N/A')}")

    finally:
        await aggregator.close()

asyncio.run(main())
```

---

## Next Steps

Now that you understand async usage:

1. **[API Reference](./api-reference.md)** - Complete async API documentation
2. **[Performance Tuning](../../advanced/performance.md)** - Optimize for production
3. **[Error Handling](../../advanced/error-handling.md)** - Advanced error strategies
4. **[FastAPI Integration](../../integrations/fastapi.md)** - Build async APIs

---

**Previous**: [Quick Start](./quickstart.md) | **Next**: [API Reference](./api-reference.md)
