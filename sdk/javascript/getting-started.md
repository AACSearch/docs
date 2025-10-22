# JavaScript/TypeScript SDK - Getting Started

Complete guide to getting started with the AACSearch JavaScript/TypeScript SDK.

## Table of Contents

- [Installation](#installation)
- [Initialization](#initialization)
- [Basic Usage](#basic-usage)
- [TypeScript Support](#typescript-support)
- [Configuration Options](#configuration-options)
- [Error Handling](#error-handling)
- [Next Steps](#next-steps)

---

## Installation

### npm

```bash
npm install @aacsearch/sdk
```

### yarn

```bash
yarn add @aacsearch/sdk
```

### pnpm

```bash
pnpm add @aacsearch/sdk
```

### CDN (Browser)

```html
<script src="https://unpkg.com/@aacsearch/sdk@latest/dist/aacsearch.min.js"></script>
```

### Requirements

- Node.js 18.0.0 or higher
- TypeScript 4.5+ (for TypeScript projects)

---

## Initialization

### Basic Initialization

```javascript
import { AACSearchClient } from '@aacsearch/sdk';

const client = new AACSearchClient({
  apiKey: 'your_api_key_here'
});
```

### With Environment Variables

```javascript
import { AACSearchClient } from '@aacsearch/sdk';

const client = new AACSearchClient({
  apiKey: process.env.AACSEARCH_API_KEY,
  environment: process.env.NODE_ENV === 'production' ? 'production' : 'development'
});
```

### CommonJS Import

```javascript
const { AACSearchClient } = require('@aacsearch/sdk');

const client = new AACSearchClient({
  apiKey: process.env.AACSEARCH_API_KEY
});
```

---

## Basic Usage

### Performing a Search

```javascript
// Simple search
const results = await client.search('products', {
  query: 'laptop'
});

console.log(`Found ${results.total} results`);
console.log(results.hits);
```

### Indexing Documents

```javascript
// Index a single document
await client.indexDocument('products', {
  id: '123',
  title: 'Laptop Computer',
  description: 'High-performance laptop',
  price: 999.99
});

// Index multiple documents
await client.index('products', [
  { id: '1', title: 'Product 1', price: 29.99 },
  { id: '2', title: 'Product 2', price: 39.99 },
  { id: '3', title: 'Product 3', price: 49.99 }
]);
```

### Updating Documents

```javascript
// Update a single document
await client.updateDocument('products', '123', {
  price: 899.99,
  inStock: true
});

// Partial update
await client.updateDocument('products', '123', {
  price: 899.99
}, { partial: true });
```

### Deleting Documents

```javascript
// Delete a single document
await client.deleteDocument('products', '123');

// Delete multiple documents
await client.deleteDocuments('products', ['123', '124', '125']);

// Delete by query
await client.deleteByQuery('products', {
  filters: {
    inStock: false
  }
});
```

---

## TypeScript Support

The SDK includes full TypeScript support with comprehensive type definitions.

### Type-Safe Searching

```typescript
import { AACSearchClient, SearchResult, SearchOptions } from '@aacsearch/sdk';

interface Product {
  id: string;
  title: string;
  description: string;
  price: number;
  category: string;
  inStock: boolean;
}

const client = new AACSearchClient({
  apiKey: process.env.AACSEARCH_API_KEY!
});

// Type-safe search
const results: SearchResult<Product> = await client.search<Product>('products', {
  query: 'laptop',
  limit: 10
});

// TypeScript knows the shape of the results
results.hits.forEach(hit => {
  console.log(hit.title);     // ✓ TypeScript knows this exists
  console.log(hit.price);     // ✓ TypeScript knows this is a number
  // console.log(hit.invalid); // ✗ TypeScript error: Property doesn't exist
});
```

### Type-Safe Indexing

```typescript
import { IndexDocument } from '@aacsearch/sdk';

interface ProductDocument extends IndexDocument {
  title: string;
  price: number;
  category: string;
}

const document: ProductDocument = {
  id: '123',
  title: 'Laptop',
  price: 999.99,
  category: 'Electronics'
};

await client.indexDocument<ProductDocument>('products', document);
```

### Custom Types

```typescript
import {
  AACSearchClient,
  SearchOptions,
  SearchResult,
  FilterOptions,
  SortOptions
} from '@aacsearch/sdk';

// Define your domain types
interface Product {
  id: string;
  title: string;
  price: number;
  rating: number;
  category: string;
  brand: string;
  tags: string[];
}

// Use throughout your application
async function searchProducts(
  query: string,
  options?: SearchOptions
): Promise<SearchResult<Product>> {
  return await client.search<Product>('products', {
    query,
    ...options
  });
}

// Type-safe filters
const filters: FilterOptions = {
  category: { $eq: 'Electronics' },
  price: { $gte: 100, $lte: 500 },
  rating: { $gte: 4.0 }
};

// Type-safe sorting
const sort: SortOptions = {
  field: 'price',
  order: 'asc'
};

const results = await searchProducts('laptop', { filters, sort });
```

---

## Configuration Options

### Complete Configuration

```javascript
const client = new AACSearchClient({
  // Required
  apiKey: 'your_api_key_here',

  // Optional
  environment: 'production',          // 'production' | 'development' | 'staging'
  baseUrl: 'https://api.aacsearch.com',  // Custom API endpoint
  timeout: 30000,                     // Request timeout in ms (default: 30000)
  retries: 3,                         // Number of retries on failure (default: 3)
  retryDelay: 1000,                   // Delay between retries in ms (default: 1000)

  // Cache configuration
  cache: {
    enabled: true,                    // Enable response caching
    ttl: 300000,                      // Cache TTL in ms (default: 5 minutes)
    maxSize: 100                      // Maximum cache entries (default: 100)
  },

  // Logging
  logger: {
    level: 'info',                    // 'debug' | 'info' | 'warn' | 'error'
    enabled: true
  },

  // Custom headers
  headers: {
    'X-Custom-Header': 'value'
  }
});
```

### Environment-Specific Configuration

```javascript
const isDevelopment = process.env.NODE_ENV === 'development';

const client = new AACSearchClient({
  apiKey: isDevelopment
    ? process.env.AACSEARCH_DEV_KEY
    : process.env.AACSEARCH_PROD_KEY,
  environment: isDevelopment ? 'development' : 'production',
  logger: {
    level: isDevelopment ? 'debug' : 'warn',
    enabled: true
  },
  retries: isDevelopment ? 1 : 3
});
```

### Cache Configuration

```javascript
// Enable caching for faster subsequent requests
const client = new AACSearchClient({
  apiKey: process.env.AACSEARCH_API_KEY,
  cache: {
    enabled: true,
    ttl: 600000,        // 10 minutes
    maxSize: 200,       // Store up to 200 responses
    exclude: [          // Don't cache these endpoints
      '/analytics/*',
      '/admin/*'
    ]
  }
});

// Clear cache manually
await client.clearCache();

// Clear specific cache entry
await client.clearCache('/search/products?q=laptop');
```

---

## Error Handling

### Basic Error Handling

```javascript
try {
  const results = await client.search('products', {
    query: 'laptop'
  });
  console.log(results);
} catch (error) {
  console.error('Search failed:', error.message);
}
```

### Detailed Error Handling

```javascript
import {
  AACSearchError,
  AuthenticationError,
  RateLimitError,
  ValidationError,
  NetworkError
} from '@aacsearch/sdk';

try {
  const results = await client.search('products', { query: 'laptop' });
} catch (error) {
  if (error instanceof AuthenticationError) {
    // Invalid API key or expired token
    console.error('Authentication failed:', error.message);
    // Redirect to login or refresh token
  } else if (error instanceof RateLimitError) {
    // Too many requests
    console.error('Rate limit exceeded:', error.retryAfter);
    // Wait and retry
    await sleep(error.retryAfter * 1000);
  } else if (error instanceof ValidationError) {
    // Invalid request parameters
    console.error('Validation error:', error.details);
    // Show user-friendly error message
  } else if (error instanceof NetworkError) {
    // Network connectivity issues
    console.error('Network error:', error.message);
    // Show offline message
  } else if (error instanceof AACSearchError) {
    // Other AACSearch-specific errors
    console.error('AACSearch error:', error.message);
  } else {
    // Unknown error
    console.error('Unexpected error:', error);
  }
}
```

### Retry Logic

```javascript
async function searchWithRetry(query, maxRetries = 3) {
  for (let attempt = 1; attempt <= maxRetries; attempt++) {
    try {
      return await client.search('products', { query });
    } catch (error) {
      if (error instanceof RateLimitError && attempt < maxRetries) {
        const delay = Math.pow(2, attempt) * 1000; // Exponential backoff
        console.log(`Rate limited, retrying in ${delay}ms...`);
        await sleep(delay);
        continue;
      }
      throw error; // Re-throw if not rate limit or max retries reached
    }
  }
}

function sleep(ms) {
  return new Promise(resolve => setTimeout(resolve, ms));
}
```

### Error Event Listeners

```javascript
// Listen for errors globally
client.on('error', (error) => {
  console.error('Client error:', error);
  // Send to error tracking service (Sentry, etc.)
});

// Listen for specific error types
client.on('rateLimit', (error) => {
  console.warn('Rate limit hit:', error.retryAfter);
  // Update UI to show rate limit message
});

client.on('authError', (error) => {
  console.error('Auth error:', error);
  // Redirect to login
});
```

---

## Next Steps

Now that you've got the basics, explore more advanced features:

1. **[API Reference](./api-reference.md)** - Complete API documentation
2. **[Type Definitions](./types.md)** - All TypeScript types and interfaces
3. **[Error Handling](./error-handling.md)** - Advanced error handling patterns
4. **[Advanced Features](../../advanced/)** - Faceted search, filters, and more

### Quick Links

- [Search API](./api-reference.md#search)
- [Indexing API](./api-reference.md#indexing)
- [Collections API](./api-reference.md#collections)
- [Analytics API](./api-reference.md#analytics)

---

## Example Projects

Check out complete example projects:

- [Basic Search](https://github.com/AACSearch/examples/basic-search)
- [E-commerce Search](https://github.com/AACSearch/examples/ecommerce)
- [TypeScript Example](https://github.com/AACSearch/examples/typescript)

---

**Previous**: [Installation](../../installation.md) | **Next**: [API Reference](./api-reference.md)
