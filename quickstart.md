# Quickstart Guide

Get up and running with AACSearch in just 5 minutes! This guide will walk you through setting up your first search implementation.

## Prerequisites

Before you begin, ensure you have:
- **Node.js 18+** or **Python 3.8+** installed
- An **AACSearch API key** (sign up at [aacsearch.com](https://aacsearch.com))
- Basic knowledge of JavaScript or Python

## Step 1: Create Your Account

1. Visit [aacsearch.com/signup](https://aacsearch.com/signup)
2. Complete the registration form
3. Verify your email address
4. Navigate to your dashboard to get your API key

## Step 2: Install the SDK

Choose your preferred language:

### JavaScript/TypeScript

```bash
npm install @aacsearch/sdk
# or
yarn add @aacsearch/sdk
# or
pnpm add @aacsearch/sdk
```

### Python

```bash
pip install aacsearch
# or
poetry add aacsearch
```

## Step 3: Initialize the Client

### JavaScript/TypeScript

```javascript
import { AACSearchClient } from '@aacsearch/sdk';

const client = new AACSearchClient({
  apiKey: 'your_api_key_here',
  environment: 'production' // or 'development'
});
```

### Python

```python
from aacsearch import AACSearchClient

client = AACSearchClient(
    api_key='your_api_key_here',
    environment='production'  # or 'development'
)
```

## Step 4: Create Your First Collection

Collections are containers for your searchable documents. Think of them like database tables.

### JavaScript/TypeScript

```javascript
const collection = await client.createCollection({
  name: 'products',
  schema: {
    fields: [
      { name: 'title', type: 'string', searchable: true },
      { name: 'description', type: 'string', searchable: true },
      { name: 'price', type: 'number', filterable: true },
      { name: 'category', type: 'string', facetable: true }
    ]
  }
});

console.log('Collection created:', collection.id);
```

### Python

```python
collection = await client.create_collection(
    name='products',
    schema={
        'fields': [
            {'name': 'title', 'type': 'string', 'searchable': True},
            {'name': 'description', 'type': 'string', 'searchable': True},
            {'name': 'price', 'type': 'number', 'filterable': True},
            {'name': 'category', 'type': 'string', 'facetable': True}
        ]
    }
)

print(f'Collection created: {collection.id}')
```

## Step 5: Index Sample Data

Add some documents to your collection:

### JavaScript/TypeScript

```javascript
const documents = [
  {
    id: '1',
    title: 'Wireless Headphones',
    description: 'High-quality noise-canceling headphones',
    price: 199.99,
    category: 'Electronics'
  },
  {
    id: '2',
    title: 'Running Shoes',
    description: 'Comfortable athletic shoes for running',
    price: 89.99,
    category: 'Sports'
  },
  {
    id: '3',
    title: 'Coffee Maker',
    description: 'Programmable coffee maker with timer',
    price: 79.99,
    category: 'Home & Kitchen'
  }
];

await client.index('products', documents);
console.log('Documents indexed successfully!');
```

### Python

```python
documents = [
    {
        'id': '1',
        'title': 'Wireless Headphones',
        'description': 'High-quality noise-canceling headphones',
        'price': 199.99,
        'category': 'Electronics'
    },
    {
        'id': '2',
        'title': 'Running Shoes',
        'description': 'Comfortable athletic shoes for running',
        'price': 89.99,
        'category': 'Sports'
    },
    {
        'id': '3',
        'title': 'Coffee Maker',
        'description': 'Programmable coffee maker with timer',
        'price': 79.99,
        'category': 'Home & Kitchen'
    }
]

await client.index('products', documents)
print('Documents indexed successfully!')
```

## Step 6: Perform Your First Search

Now let's search for products:

### JavaScript/TypeScript

```javascript
const results = await client.search('products', {
  query: 'headphones',
  limit: 10,
  filters: {
    price: { $lte: 250 }
  }
});

console.log(`Found ${results.total} results`);
results.hits.forEach(hit => {
  console.log(`- ${hit.title}: $${hit.price}`);
});
```

### Python

```python
results = await client.search(
    collection='products',
    query='headphones',
    limit=10,
    filters={
        'price': {'$lte': 250}
    }
)

print(f'Found {results.total} results')
for hit in results.hits:
    print(f'- {hit.title}: ${hit.price}')
```

## Step 7: Add to Your Frontend (Optional)

### React Example

```jsx
import React, { useState, useEffect } from 'react';
import { useSearch } from '@aacsearch/react';

function SearchComponent() {
  const { search, results, loading } = useSearch('products');
  const [query, setQuery] = useState('');

  const handleSearch = async (e) => {
    e.preventDefault();
    await search({ query });
  };

  return (
    <div>
      <form onSubmit={handleSearch}>
        <input
          type="text"
          value={query}
          onChange={(e) => setQuery(e.target.value)}
          placeholder="Search products..."
        />
        <button type="submit">Search</button>
      </form>

      {loading && <p>Loading...</p>}

      <div>
        {results?.hits.map(hit => (
          <div key={hit.id}>
            <h3>{hit.title}</h3>
            <p>{hit.description}</p>
            <p>${hit.price}</p>
          </div>
        ))}
      </div>
    </div>
  );
}

export default SearchComponent;
```

## Next Steps

Congratulations! You've successfully implemented basic search with AACSearch. Here's what to explore next:

1. **[Authentication](./authentication.md)** - Learn about advanced authentication methods
2. **[SDK Documentation](./sdk/)** - Explore all SDK features and methods
3. **[Frontend Integrations](./integrations/)** - Integrate with your favorite framework
4. **[Advanced Features](./advanced/)** - Faceted search, filters, sorting, and more

## Common Issues

### API Key Not Working
Make sure your API key is correctly copied and has no extra spaces. Check the [authentication guide](./authentication.md) for troubleshooting.

### Documents Not Appearing in Search
Wait a few seconds after indexing for documents to become searchable. Indexing is usually instant but can take up to 10 seconds for large batches.

### Rate Limiting
Free tier accounts have rate limits. Check your [dashboard](https://aacsearch.com/dashboard) for current usage.

## Get Help

- **Documentation**: Browse our [complete documentation](./README.md)
- **Community**: Join our [Discord community](https://discord.gg/aacsearch)
- **Support**: Email support@aacsearch.com
- **Status**: Check [status.aacsearch.com](https://status.aacsearch.com)

## Estimated Time: 5 Minutes

If you followed this guide, you should now have a working search implementation! The basic setup takes about 5 minutes, but you can spend hours exploring advanced features.

---

**Next**: [Installation Guide](./installation.md) | [Authentication](./authentication.md) | [First Search Implementation](./first-search.md)
