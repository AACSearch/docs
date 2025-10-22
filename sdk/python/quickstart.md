# Python SDK - Quick Start Guide

Get up and running with the AACSearch Python SDK in minutes. This guide covers basic initialization, searching, indexing, and error handling.

## Table of Contents

- [Prerequisites](#prerequisites)
- [Basic Initialization](#basic-initialization)
- [Your First Search](#your-first-search)
- [Indexing Documents](#indexing-documents)
- [Error Handling](#error-handling)
- [Complete Examples](#complete-examples)
- [Next Steps](#next-steps)

---

## Prerequisites

Before you begin, make sure you have:

1. **Python 3.8+** installed
2. **AACSearch SDK** installed (`pip install aacsearch`)
3. **API Key** from your [AACSearch Dashboard](https://aacsearch.com/dashboard)

If you haven't installed the SDK yet, see the [Installation Guide](./installation.md).

---

## Basic Initialization

### Simple Initialization

The most basic way to initialize the client:

```python
from aacsearch import AACSearchClient

# Initialize with API key
client = AACSearchClient(api_key="your_api_key_here")
```

### Using Environment Variables

Recommended for production applications:

```python
import os
from aacsearch import AACSearchClient

# Set environment variable (or use .env file)
# export AACSEARCH_API_KEY="your_api_key_here"

client = AACSearchClient(
    api_key=os.getenv("AACSEARCH_API_KEY")
)
```

### With .env File

Create a `.env` file in your project root:

```env
AACSEARCH_API_KEY=your_api_key_here
AACSEARCH_ENVIRONMENT=production
```

Then load it in your code:

```python
from dotenv import load_dotenv
from aacsearch import AACSearchClient
import os

# Load environment variables from .env file
load_dotenv()

client = AACSearchClient(
    api_key=os.getenv("AACSEARCH_API_KEY"),
    environment=os.getenv("AACSEARCH_ENVIRONMENT", "production")
)
```

### Configuration Options

Initialize with custom configuration:

```python
from aacsearch import AACSearchClient

client = AACSearchClient(
    api_key="your_api_key_here",
    environment="production",  # 'production', 'development', or 'staging'
    timeout=30,  # Request timeout in seconds
    max_retries=3,  # Number of retry attempts
    base_url="https://api.aacsearch.com"  # Custom API endpoint (optional)
)
```

---

## Your First Search

### Basic Search

Perform a simple text search:

```python
from aacsearch import AACSearchClient

client = AACSearchClient(api_key="your_api_key_here")

# Simple search
results = client.search(
    collection="products",
    query="wireless headphones"
)

print(f"Found {results.total} results")
for hit in results.hits:
    print(f"- {hit['title']}: ${hit['price']}")
```

### Search with Filters

Add filters to narrow down results:

```python
# Search with price filter
results = client.search(
    collection="products",
    query="headphones",
    filters={
        "price": {"$lte": 200},  # Less than or equal to $200
        "category": {"$eq": "Electronics"}  # Equals 'Electronics'
    },
    limit=10
)

for hit in results.hits:
    print(f"{hit['title']} - ${hit['price']}")
```

### Search with Sorting

Sort results by specific fields:

```python
# Search and sort by price (ascending)
results = client.search(
    collection="products",
    query="laptop",
    sort=[
        {"field": "price", "order": "asc"}
    ],
    limit=20
)

# Multiple sort criteria
results = client.search(
    collection="products",
    query="laptop",
    sort=[
        {"field": "rating", "order": "desc"},  # First by rating (high to low)
        {"field": "price", "order": "asc"}     # Then by price (low to high)
    ]
)
```

### Faceted Search

Get aggregated counts for specific fields:

```python
results = client.search(
    collection="products",
    query="laptop",
    facets=["category", "brand", "price_range"]
)

# Access facet results
print("Categories:")
for facet in results.facets.get("category", []):
    print(f"  {facet['value']}: {facet['count']}")

print("\nBrands:")
for facet in results.facets.get("brand", []):
    print(f"  {facet['value']}: {facet['count']}")
```

---

## Indexing Documents

### Index a Single Document

Add one document to your collection:

```python
# Index a single document
document = {
    "id": "prod_001",
    "title": "Wireless Bluetooth Headphones",
    "description": "High-quality noise-canceling headphones with 30-hour battery life",
    "price": 199.99,
    "category": "Electronics",
    "brand": "AudioTech",
    "in_stock": True,
    "rating": 4.5,
    "tags": ["wireless", "bluetooth", "noise-canceling"]
}

response = client.index_document(
    collection="products",
    document=document
)

print(f"Document indexed: {response.id}")
```

### Index Multiple Documents

Batch indexing for better performance:

```python
# Index multiple documents at once
documents = [
    {
        "id": "prod_001",
        "title": "Wireless Headphones",
        "price": 199.99,
        "category": "Electronics"
    },
    {
        "id": "prod_002",
        "title": "Running Shoes",
        "price": 89.99,
        "category": "Sports"
    },
    {
        "id": "prod_003",
        "title": "Coffee Maker",
        "price": 79.99,
        "category": "Home & Kitchen"
    }
]

response = client.index(
    collection="products",
    documents=documents
)

print(f"Indexed {len(response.indexed)} documents")
print(f"Failed: {len(response.failed)}")
```

### Update a Document

Update an existing document:

```python
# Partial update (only update specified fields)
client.update_document(
    collection="products",
    document_id="prod_001",
    updates={
        "price": 179.99,  # Updated price
        "in_stock": False
    }
)

# Full document replacement
client.replace_document(
    collection="products",
    document_id="prod_001",
    document={
        "id": "prod_001",
        "title": "Wireless Bluetooth Headphones - Updated",
        "price": 179.99,
        "category": "Electronics"
    }
)
```

### Delete Documents

Remove documents from your collection:

```python
# Delete a single document
client.delete_document(
    collection="products",
    document_id="prod_001"
)

# Delete multiple documents
client.delete_documents(
    collection="products",
    document_ids=["prod_001", "prod_002", "prod_003"]
)

# Delete by query (all out-of-stock products)
client.delete_by_query(
    collection="products",
    filters={
        "in_stock": {"$eq": False}
    }
)
```

---

## Error Handling

### Basic Error Handling

Always wrap API calls in try-except blocks:

```python
from aacsearch import AACSearchClient
from aacsearch.exceptions import AACSearchError

client = AACSearchClient(api_key="your_api_key_here")

try:
    results = client.search(
        collection="products",
        query="laptop"
    )
    print(f"Found {results.total} results")
except AACSearchError as e:
    print(f"Search failed: {e}")
```

### Specific Exception Types

Handle different types of errors appropriately:

```python
from aacsearch import AACSearchClient
from aacsearch.exceptions import (
    AACSearchError,
    AuthenticationError,
    RateLimitError,
    ValidationError,
    NetworkError,
    NotFoundError
)

client = AACSearchClient(api_key="your_api_key_here")

try:
    results = client.search(
        collection="products",
        query="laptop"
    )
except AuthenticationError as e:
    print(f"Authentication failed: {e}")
    # Handle invalid API key - redirect to login
except RateLimitError as e:
    print(f"Rate limit exceeded. Retry after {e.retry_after} seconds")
    # Implement backoff strategy
except ValidationError as e:
    print(f"Invalid request parameters: {e.details}")
    # Show user-friendly error message
except NotFoundError as e:
    print(f"Collection not found: {e}")
    # Create collection or show error
except NetworkError as e:
    print(f"Network error: {e}")
    # Retry request or show offline message
except AACSearchError as e:
    print(f"AACSearch error: {e}")
    # Generic error handling
```

### Retry Logic

Implement automatic retry for transient errors:

```python
import time
from aacsearch import AACSearchClient
from aacsearch.exceptions import RateLimitError, NetworkError

def search_with_retry(client, collection, query, max_retries=3):
    """Search with automatic retry on rate limit or network errors."""
    for attempt in range(max_retries):
        try:
            return client.search(collection=collection, query=query)
        except RateLimitError as e:
            if attempt < max_retries - 1:
                wait_time = e.retry_after or (2 ** attempt)
                print(f"Rate limited. Retrying in {wait_time} seconds...")
                time.sleep(wait_time)
            else:
                raise
        except NetworkError as e:
            if attempt < max_retries - 1:
                wait_time = 2 ** attempt  # Exponential backoff
                print(f"Network error. Retrying in {wait_time} seconds...")
                time.sleep(wait_time)
            else:
                raise

# Usage
client = AACSearchClient(api_key="your_api_key_here")
results = search_with_retry(client, "products", "laptop")
```

---

## Complete Examples

### Example 1: E-commerce Product Search

```python
from aacsearch import AACSearchClient
from aacsearch.exceptions import AACSearchError
import os

# Initialize client
client = AACSearchClient(api_key=os.getenv("AACSEARCH_API_KEY"))

def search_products(query, category=None, max_price=None):
    """Search for products with optional category and price filters."""
    try:
        # Build filters
        filters = {}
        if category:
            filters["category"] = {"$eq": category}
        if max_price:
            filters["price"] = {"$lte": max_price}

        # Perform search
        results = client.search(
            collection="products",
            query=query,
            filters=filters if filters else None,
            sort=[{"field": "rating", "order": "desc"}],
            limit=20,
            facets=["category", "brand"]
        )

        # Display results
        print(f"\nFound {results.total} products for '{query}'")
        print("\nTop Results:")
        for i, hit in enumerate(results.hits[:5], 1):
            print(f"{i}. {hit['title']}")
            print(f"   Price: ${hit['price']}")
            print(f"   Rating: {hit['rating']} stars")
            print(f"   Category: {hit['category']}")

        # Display facets
        if results.facets:
            print("\nCategories:")
            for facet in results.facets.get("category", [])[:5]:
                print(f"  {facet['value']}: {facet['count']}")

        return results

    except AACSearchError as e:
        print(f"Error searching products: {e}")
        return None

# Usage
search_products("laptop", category="Electronics", max_price=1500)
```

### Example 2: Document Indexing Pipeline

```python
from aacsearch import AACSearchClient
from aacsearch.exceptions import AACSearchError
import json
import os

client = AACSearchClient(api_key=os.getenv("AACSEARCH_API_KEY"))

def index_products_from_file(file_path, collection="products"):
    """Index products from a JSON file."""
    try:
        # Load products from file
        with open(file_path, 'r') as f:
            products = json.load(f)

        print(f"Loading {len(products)} products from {file_path}")

        # Index in batches of 100 for better performance
        batch_size = 100
        total_indexed = 0
        total_failed = 0

        for i in range(0, len(products), batch_size):
            batch = products[i:i + batch_size]

            response = client.index(
                collection=collection,
                documents=batch
            )

            total_indexed += len(response.indexed)
            total_failed += len(response.failed)

            print(f"Batch {i//batch_size + 1}: "
                  f"Indexed {len(response.indexed)}, "
                  f"Failed {len(response.failed)}")

            # Log failures
            for failure in response.failed:
                print(f"  Failed to index {failure['id']}: {failure['error']}")

        print(f"\nTotal: Indexed {total_indexed}, Failed {total_failed}")
        return total_indexed, total_failed

    except FileNotFoundError:
        print(f"File not found: {file_path}")
        return 0, 0
    except json.JSONDecodeError:
        print(f"Invalid JSON in file: {file_path}")
        return 0, 0
    except AACSearchError as e:
        print(f"Error indexing products: {e}")
        return 0, 0

# Usage
index_products_from_file("products.json")
```

### Example 3: Search Analytics Dashboard

```python
from aacsearch import AACSearchClient
from collections import Counter
import os

client = AACSearchClient(api_key=os.getenv("AACSEARCH_API_KEY"))

def analyze_search_results(query, collection="products"):
    """Analyze search results and generate insights."""
    try:
        results = client.search(
            collection=collection,
            query=query,
            limit=100,
            facets=["category", "brand", "price_range"]
        )

        print(f"\n{'='*50}")
        print(f"Search Analysis for: '{query}'")
        print(f"{'='*50}")

        # Basic stats
        print(f"\nTotal Results: {results.total}")
        print(f"Results Returned: {len(results.hits)}")
        print(f"Search Time: {results.search_time_ms}ms")

        # Price analysis
        if results.hits:
            prices = [hit['price'] for hit in results.hits if 'price' in hit]
            if prices:
                print(f"\nPrice Analysis:")
                print(f"  Min: ${min(prices):.2f}")
                print(f"  Max: ${max(prices):.2f}")
                print(f"  Avg: ${sum(prices)/len(prices):.2f}")

        # Category distribution
        if results.facets and "category" in results.facets:
            print(f"\nCategory Distribution:")
            for facet in results.facets["category"][:5]:
                percentage = (facet['count'] / results.total) * 100
                print(f"  {facet['value']}: {facet['count']} ({percentage:.1f}%)")

        # Brand analysis
        if results.facets and "brand" in results.facets:
            print(f"\nTop Brands:")
            for facet in results.facets["brand"][:5]:
                print(f"  {facet['value']}: {facet['count']} products")

        # Rating analysis
        ratings = [hit.get('rating', 0) for hit in results.hits if 'rating' in hit]
        if ratings:
            avg_rating = sum(ratings) / len(ratings)
            print(f"\nAverage Rating: {avg_rating:.2f} stars")

        return results

    except AACSearchError as e:
        print(f"Error analyzing search results: {e}")
        return None

# Usage
analyze_search_results("wireless headphones")
```

---

## Next Steps

Now that you understand the basics, explore more advanced topics:

1. **[Async Usage](./async-usage.md)** - Learn async/await patterns for better performance
2. **[API Reference](./api-reference.md)** - Complete API documentation
3. **[Advanced Filtering](../../advanced/filtering.md)** - Complex filter queries
4. **[Faceted Search](../../advanced/faceting.md)** - Advanced faceting techniques

### Quick Links

- [Collections Management](./api-reference.md#collections)
- [Search API](./api-reference.md#search)
- [Indexing API](./api-reference.md#indexing)
- [Error Handling](./api-reference.md#error-handling)

---

## Example Projects

Check out complete example projects on GitHub:

- [Basic Search App](https://github.com/AACSearch/examples/python-basic)
- [E-commerce Search](https://github.com/AACSearch/examples/python-ecommerce)
- [Django Integration](https://github.com/AACSearch/examples/python-django)
- [Flask API](https://github.com/AACSearch/examples/python-flask)

---

**Previous**: [Installation Guide](./installation.md) | **Next**: [Async Usage](./async-usage.md)
