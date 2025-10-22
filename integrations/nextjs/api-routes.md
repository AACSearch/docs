# Next.js API Routes Integration

Complete guide to building robust search API endpoints in Next.js, including search handlers, webhooks, middleware, and authentication patterns.

## Table of Contents

- [Overview](#overview)
- [Basic API Routes](#basic-api-routes)
- [Search Endpoints](#search-endpoints)
- [Webhook Handlers](#webhook-handlers)
- [Middleware Patterns](#middleware-patterns)
- [Authentication](#authentication)
- [Error Handling](#error-handling)
- [Rate Limiting](#rate-limiting)
- [Complete Examples](#complete-examples)

---

## Overview

Next.js API routes provide a simple way to build API endpoints within your Next.js application. This guide covers both App Router (route handlers) and Pages Router (API routes) approaches.

### Key Features

- Server-side search API endpoints
- Webhook integrations
- Custom middleware for auth, logging, etc.
- Built-in request/response handling
- Edge runtime support

---

## Basic API Routes

### App Router: Route Handlers

Create `app/api/hello/route.ts`:

```typescript
// app/api/hello/route.ts
import { NextRequest, NextResponse } from 'next/server';

export async function GET(request: NextRequest) {
  return NextResponse.json({ message: 'Hello from API' });
}

export async function POST(request: NextRequest) {
  const body = await request.json();
  return NextResponse.json({ received: body });
}
```

### Pages Router: API Routes

Create `pages/api/hello.ts`:

```typescript
// pages/api/hello.ts
import type { NextApiRequest, NextApiResponse } from 'next';

export default function handler(req: NextApiRequest, res: NextApiResponse) {
  if (req.method === 'GET') {
    res.status(200).json({ message: 'Hello from API' });
  } else if (req.method === 'POST') {
    res.status(200).json({ received: req.body });
  } else {
    res.setHeader('Allow', ['GET', 'POST']);
    res.status(405).end(`Method ${req.method} Not Allowed`);
  }
}
```

---

## Search Endpoints

### Basic Search API (App Router)

Create `app/api/search/route.ts`:

```typescript
// app/api/search/route.ts
import { NextRequest, NextResponse } from 'next/server';
import { AACSearchClient } from '@aacsearch/sdk';

const searchClient = new AACSearchClient({
  apiKey: process.env.AACSEARCH_API_KEY!
});

export async function GET(request: NextRequest) {
  try {
    const searchParams = request.nextUrl.searchParams;
    const query = searchParams.get('q') || '';
    const limit = parseInt(searchParams.get('limit') || '20');
    const offset = parseInt(searchParams.get('offset') || '0');

    if (!query) {
      return NextResponse.json(
        { error: 'Query parameter is required' },
        { status: 400 }
      );
    }

    const results = await searchClient.search('products', {
      query,
      limit,
      offset
    });

    return NextResponse.json(results);
  } catch (error) {
    console.error('Search error:', error);
    return NextResponse.json(
      { error: 'Search failed' },
      { status: 500 }
    );
  }
}

export async function POST(request: NextRequest) {
  try {
    const body = await request.json();
    const {
      query,
      filters = {},
      sort,
      facets = [],
      limit = 20,
      offset = 0
    } = body;

    const results = await searchClient.search('products', {
      query: query || '*',
      filters,
      sort,
      facets,
      limit,
      offset,
      highlight: {
        fields: ['title', 'description'],
        preTag: '<mark>',
        postTag: '</mark>'
      }
    });

    return NextResponse.json(results);
  } catch (error) {
    console.error('Search error:', error);
    return NextResponse.json(
      { error: 'Search failed' },
      { status: 500 }
    );
  }
}

// Enable Edge Runtime for faster response times
export const runtime = 'edge';
```

### Basic Search API (Pages Router)

Create `pages/api/search.ts`:

```typescript
// pages/api/search.ts
import type { NextApiRequest, NextApiResponse } from 'next';
import { AACSearchClient } from '@aacsearch/sdk';

const searchClient = new AACSearchClient({
  apiKey: process.env.AACSEARCH_API_KEY!
});

export default async function handler(
  req: NextApiRequest,
  res: NextApiResponse
) {
  if (req.method === 'GET') {
    try {
      const { q, limit = '20', offset = '0' } = req.query;

      if (!q || typeof q !== 'string') {
        return res.status(400).json({ error: 'Query parameter is required' });
      }

      const results = await searchClient.search('products', {
        query: q,
        limit: parseInt(limit as string),
        offset: parseInt(offset as string)
      });

      return res.status(200).json(results);
    } catch (error) {
      console.error('Search error:', error);
      return res.status(500).json({ error: 'Search failed' });
    }
  } else if (req.method === 'POST') {
    try {
      const {
        query,
        filters = {},
        sort,
        facets = [],
        limit = 20,
        offset = 0
      } = req.body;

      const results = await searchClient.search('products', {
        query: query || '*',
        filters,
        sort,
        facets,
        limit,
        offset
      });

      return res.status(200).json(results);
    } catch (error) {
      console.error('Search error:', error);
      return res.status(500).json({ error: 'Search failed' });
    }
  } else {
    res.setHeader('Allow', ['GET', 'POST']);
    return res.status(405).end(`Method ${req.method} Not Allowed`);
  }
}
```

### Advanced Search with Validation

Create `app/api/search/advanced/route.ts`:

```typescript
// app/api/search/advanced/route.ts
import { NextRequest, NextResponse } from 'next/server';
import { AACSearchClient } from '@aacsearch/sdk';
import { z } from 'zod';

const searchClient = new AACSearchClient({
  apiKey: process.env.AACSEARCH_API_KEY!
});

// Validation schema
const searchSchema = z.object({
  query: z.string().min(1).max(200),
  filters: z.record(z.any()).optional(),
  sort: z.object({
    field: z.string(),
    order: z.enum(['asc', 'desc'])
  }).optional(),
  facets: z.array(z.string()).optional(),
  limit: z.number().min(1).max(100).default(20),
  offset: z.number().min(0).default(0),
  highlight: z.boolean().default(true)
});

export async function POST(request: NextRequest) {
  try {
    const body = await request.json();

    // Validate request
    const validatedData = searchSchema.parse(body);

    // Build search options
    const searchOptions: any = {
      query: validatedData.query,
      limit: validatedData.limit,
      offset: validatedData.offset
    };

    if (validatedData.filters) {
      searchOptions.filters = validatedData.filters;
    }

    if (validatedData.sort) {
      searchOptions.sort = validatedData.sort;
    }

    if (validatedData.facets && validatedData.facets.length > 0) {
      searchOptions.facets = validatedData.facets;
    }

    if (validatedData.highlight) {
      searchOptions.highlight = {
        fields: ['title', 'description'],
        preTag: '<mark>',
        postTag: '</mark>'
      };
    }

    // Perform search
    const results = await searchClient.search('products', searchOptions);

    // Add metadata
    const response = {
      ...results,
      metadata: {
        query: validatedData.query,
        took: results.took || 0,
        timestamp: new Date().toISOString()
      }
    };

    return NextResponse.json(response);
  } catch (error) {
    if (error instanceof z.ZodError) {
      return NextResponse.json(
        { error: 'Validation error', details: error.errors },
        { status: 400 }
      );
    }

    console.error('Search error:', error);
    return NextResponse.json(
      { error: 'Search failed' },
      { status: 500 }
    );
  }
}

export const runtime = 'edge';
```

### Autocomplete/Suggestions API

Create `app/api/search/suggest/route.ts`:

```typescript
// app/api/search/suggest/route.ts
import { NextRequest, NextResponse } from 'next/server';
import { AACSearchClient } from '@aacsearch/sdk';

const searchClient = new AACSearchClient({
  apiKey: process.env.AACSEARCH_API_KEY!,
  cache: {
    enabled: true,
    ttl: 300000 // Cache suggestions for 5 minutes
  }
});

export async function GET(request: NextRequest) {
  try {
    const searchParams = request.nextUrl.searchParams;
    const query = searchParams.get('q') || '';
    const limit = parseInt(searchParams.get('limit') || '5');

    if (query.length < 2) {
      return NextResponse.json({ suggestions: [] });
    }

    const results = await searchClient.suggest('products', {
      query,
      limit,
      fields: ['title', 'brand', 'category']
    });

    // Format suggestions
    const suggestions = results.suggestions.map(s => ({
      text: s.text,
      score: s.score,
      category: s.category
    }));

    return NextResponse.json({ suggestions });
  } catch (error) {
    console.error('Suggest error:', error);
    return NextResponse.json(
      { error: 'Suggestions failed' },
      { status: 500 }
    );
  }
}

export const runtime = 'edge';
```

### Facets API

Create `app/api/search/facets/route.ts`:

```typescript
// app/api/search/facets/route.ts
import { NextRequest, NextResponse } from 'next/server';
import { AACSearchClient } from '@aacsearch/sdk';

const searchClient = new AACSearchClient({
  apiKey: process.env.AACSEARCH_API_KEY!
});

export async function GET(request: NextRequest) {
  try {
    const searchParams = request.nextUrl.searchParams;
    const query = searchParams.get('q') || '*';
    const facetFields = searchParams.get('fields')?.split(',') || [
      'category',
      'brand',
      'price',
      'rating'
    ];

    const results = await searchClient.search('products', {
      query,
      limit: 0, // We only need facets
      facets: facetFields
    });

    return NextResponse.json({
      facets: results.facets,
      total: results.total
    });
  } catch (error) {
    console.error('Facets error:', error);
    return NextResponse.json(
      { error: 'Facets failed' },
      { status: 500 }
    );
  }
}

export const runtime = 'edge';
```

---

## Webhook Handlers

### Product Update Webhook

Create `app/api/webhooks/products/route.ts`:

```typescript
// app/api/webhooks/products/route.ts
import { NextRequest, NextResponse } from 'next/server';
import { AACSearchClient } from '@aacsearch/sdk';
import crypto from 'crypto';

const searchClient = new AACSearchClient({
  apiKey: process.env.AACSEARCH_API_KEY!
});

// Verify webhook signature
function verifySignature(payload: string, signature: string): boolean {
  const secret = process.env.WEBHOOK_SECRET!;
  const expectedSignature = crypto
    .createHmac('sha256', secret)
    .update(payload)
    .digest('hex');

  return crypto.timingSafeEqual(
    Buffer.from(signature),
    Buffer.from(expectedSignature)
  );
}

export async function POST(request: NextRequest) {
  try {
    const payload = await request.text();
    const signature = request.headers.get('x-webhook-signature');

    if (!signature || !verifySignature(payload, signature)) {
      return NextResponse.json(
        { error: 'Invalid signature' },
        { status: 401 }
      );
    }

    const data = JSON.parse(payload);
    const { event, product } = data;

    switch (event) {
      case 'product.created':
      case 'product.updated':
        await searchClient.indexDocument('products', product);
        break;

      case 'product.deleted':
        await searchClient.deleteDocument('products', product.id);
        break;

      default:
        return NextResponse.json(
          { error: 'Unknown event type' },
          { status: 400 }
        );
    }

    return NextResponse.json({ success: true });
  } catch (error) {
    console.error('Webhook error:', error);
    return NextResponse.json(
      { error: 'Webhook processing failed' },
      { status: 500 }
    );
  }
}
```

### Bulk Indexing Webhook

Create `app/api/webhooks/bulk-index/route.ts`:

```typescript
// app/api/webhooks/bulk-index/route.ts
import { NextRequest, NextResponse } from 'next/server';
import { AACSearchClient } from '@aacsearch/sdk';

const searchClient = new AACSearchClient({
  apiKey: process.env.AACSEARCH_API_KEY!
});

export async function POST(request: NextRequest) {
  try {
    const { products } = await request.json();

    if (!Array.isArray(products) || products.length === 0) {
      return NextResponse.json(
        { error: 'Products array is required' },
        { status: 400 }
      );
    }

    // Process in batches of 100
    const batchSize = 100;
    const results = {
      total: products.length,
      indexed: 0,
      failed: 0,
      errors: [] as any[]
    };

    for (let i = 0; i < products.length; i += batchSize) {
      const batch = products.slice(i, i + batchSize);

      try {
        const batchResult = await searchClient.index('products', batch);
        results.indexed += batchResult.indexed;
        results.failed += batchResult.failed;

        if (batchResult.errors) {
          results.errors.push(...batchResult.errors);
        }
      } catch (error) {
        console.error(`Batch ${i / batchSize} failed:`, error);
        results.failed += batch.length;
        results.errors.push({
          batch: i / batchSize,
          error: error.message
        });
      }
    }

    return NextResponse.json(results);
  } catch (error) {
    console.error('Bulk index error:', error);
    return NextResponse.json(
      { error: 'Bulk indexing failed' },
      { status: 500 }
    );
  }
}
```

---

## Middleware Patterns

### Custom Middleware

Create `lib/middleware/api.ts`:

```typescript
// lib/middleware/api.ts
import { NextRequest, NextResponse } from 'next/server';

export type ApiHandler = (
  request: NextRequest,
  context?: any
) => Promise<NextResponse>;

export type Middleware = (
  handler: ApiHandler
) => ApiHandler;

// Logging middleware
export const withLogging: Middleware = (handler) => {
  return async (request, context) => {
    const start = Date.now();
    const { method, url } = request;

    console.log(`[API] ${method} ${url}`);

    try {
      const response = await handler(request, context);
      const duration = Date.now() - start;

      console.log(`[API] ${method} ${url} - ${response.status} (${duration}ms)`);

      return response;
    } catch (error) {
      const duration = Date.now() - start;
      console.error(`[API] ${method} ${url} - Error (${duration}ms)`, error);
      throw error;
    }
  };
};

// CORS middleware
export const withCORS: Middleware = (handler) => {
  return async (request, context) => {
    const response = await handler(request, context);

    response.headers.set('Access-Control-Allow-Origin', '*');
    response.headers.set('Access-Control-Allow-Methods', 'GET, POST, PUT, DELETE, OPTIONS');
    response.headers.set('Access-Control-Allow-Headers', 'Content-Type, Authorization');

    return response;
  };
};

// Error handling middleware
export const withErrorHandling: Middleware = (handler) => {
  return async (request, context) => {
    try {
      return await handler(request, context);
    } catch (error) {
      console.error('API Error:', error);

      const status = error.status || 500;
      const message = error.message || 'Internal server error';

      return NextResponse.json(
        { error: message },
        { status }
      );
    }
  };
};

// Compose multiple middleware
export function composeMiddleware(...middleware: Middleware[]): Middleware {
  return (handler) => {
    return middleware.reduceRight((acc, mw) => mw(acc), handler);
  };
}
```

### Using Middleware

Create `app/api/search/with-middleware/route.ts`:

```typescript
// app/api/search/with-middleware/route.ts
import { NextRequest, NextResponse } from 'next/server';
import { AACSearchClient } from '@aacsearch/sdk';
import {
  composeMiddleware,
  withLogging,
  withCORS,
  withErrorHandling
} from '@/lib/middleware/api';

const searchClient = new AACSearchClient({
  apiKey: process.env.AACSEARCH_API_KEY!
});

async function searchHandler(request: NextRequest) {
  const searchParams = request.nextUrl.searchParams;
  const query = searchParams.get('q') || '';

  const results = await searchClient.search('products', { query });

  return NextResponse.json(results);
}

// Apply middleware
const middleware = composeMiddleware(
  withErrorHandling,
  withLogging,
  withCORS
);

export const GET = middleware(searchHandler);
```

---

## Authentication

### API Key Authentication

Create `lib/auth/api-key.ts`:

```typescript
// lib/auth/api-key.ts
import { NextRequest, NextResponse } from 'next/server';

export function requireApiKey(handler: Function) {
  return async (request: NextRequest, context?: any) => {
    const apiKey = request.headers.get('x-api-key');

    if (!apiKey) {
      return NextResponse.json(
        { error: 'API key is required' },
        { status: 401 }
      );
    }

    // Validate API key (you can check against database)
    const validKeys = process.env.VALID_API_KEYS?.split(',') || [];

    if (!validKeys.includes(apiKey)) {
      return NextResponse.json(
        { error: 'Invalid API key' },
        { status: 401 }
      );
    }

    return handler(request, context);
  };
}
```

### JWT Authentication

Create `lib/auth/jwt.ts`:

```typescript
// lib/auth/jwt.ts
import { NextRequest, NextResponse } from 'next/server';
import { verify } from 'jsonwebtoken';

export function requireAuth(handler: Function) {
  return async (request: NextRequest, context?: any) => {
    const authHeader = request.headers.get('authorization');

    if (!authHeader || !authHeader.startsWith('Bearer ')) {
      return NextResponse.json(
        { error: 'Authentication required' },
        { status: 401 }
      );
    }

    const token = authHeader.substring(7);

    try {
      const decoded = verify(token, process.env.JWT_SECRET!);

      // Add user info to context
      const enrichedContext = {
        ...context,
        user: decoded
      };

      return handler(request, enrichedContext);
    } catch (error) {
      return NextResponse.json(
        { error: 'Invalid token' },
        { status: 401 }
      );
    }
  };
}
```

### Protected Search API

Create `app/api/search/protected/route.ts`:

```typescript
// app/api/search/protected/route.ts
import { NextRequest, NextResponse } from 'next/server';
import { AACSearchClient } from '@aacsearch/sdk';
import { requireAuth } from '@/lib/auth/jwt';

const searchClient = new AACSearchClient({
  apiKey: process.env.AACSEARCH_API_KEY!
});

async function protectedSearchHandler(
  request: NextRequest,
  context: { user: any }
) {
  const searchParams = request.nextUrl.searchParams;
  const query = searchParams.get('q') || '';

  // User-specific search (filter by user permissions, etc.)
  const results = await searchClient.search('products', {
    query,
    filters: {
      // Add user-specific filters
      visibility: { $in: context.user.roles }
    }
  });

  return NextResponse.json(results);
}

export const GET = requireAuth(protectedSearchHandler);
```

---

## Error Handling

### Custom Error Classes

Create `lib/errors/api-errors.ts`:

```typescript
// lib/errors/api-errors.ts
export class ApiError extends Error {
  constructor(
    public statusCode: number,
    message: string,
    public details?: any
  ) {
    super(message);
    this.name = 'ApiError';
  }
}

export class ValidationError extends ApiError {
  constructor(message: string, details?: any) {
    super(400, message, details);
    this.name = 'ValidationError';
  }
}

export class AuthenticationError extends ApiError {
  constructor(message: string = 'Authentication required') {
    super(401, message);
    this.name = 'AuthenticationError';
  }
}

export class NotFoundError extends ApiError {
  constructor(message: string = 'Resource not found') {
    super(404, message);
    this.name = 'NotFoundError';
  }
}

export class RateLimitError extends ApiError {
  constructor(message: string = 'Rate limit exceeded') {
    super(429, message);
    this.name = 'RateLimitError';
  }
}
```

### Error Handler Middleware

Create `lib/middleware/error-handler.ts`:

```typescript
// lib/middleware/error-handler.ts
import { NextResponse } from 'next/server';
import { ApiError } from '@/lib/errors/api-errors';

export function handleApiError(error: Error) {
  console.error('API Error:', error);

  if (error instanceof ApiError) {
    return NextResponse.json(
      {
        error: error.message,
        details: error.details
      },
      { status: error.statusCode }
    );
  }

  // Unknown errors
  return NextResponse.json(
    {
      error: process.env.NODE_ENV === 'production'
        ? 'Internal server error'
        : error.message
    },
    { status: 500 }
  );
}
```

### Usage

```typescript
// app/api/search/with-errors/route.ts
import { NextRequest, NextResponse } from 'next/server';
import { AACSearchClient } from '@aacsearch/sdk';
import { ValidationError, NotFoundError } from '@/lib/errors/api-errors';
import { handleApiError } from '@/lib/middleware/error-handler';

const searchClient = new AACSearchClient({
  apiKey: process.env.AACSEARCH_API_KEY!
});

export async function GET(request: NextRequest) {
  try {
    const searchParams = request.nextUrl.searchParams;
    const query = searchParams.get('q');

    if (!query) {
      throw new ValidationError('Query parameter is required');
    }

    if (query.length < 2) {
      throw new ValidationError('Query must be at least 2 characters');
    }

    const results = await searchClient.search('products', { query });

    if (results.total === 0) {
      throw new NotFoundError('No products found');
    }

    return NextResponse.json(results);
  } catch (error) {
    return handleApiError(error);
  }
}
```

---

## Rate Limiting

### Simple Rate Limiter

Create `lib/rate-limit.ts`:

```typescript
// lib/rate-limit.ts
import { NextRequest, NextResponse } from 'next/server';
import { RateLimitError } from './errors/api-errors';

interface RateLimitConfig {
  windowMs: number;
  maxRequests: number;
}

// In-memory store (use Redis in production)
const requestCounts = new Map<string, { count: number; resetTime: number }>();

export function rateLimit(config: RateLimitConfig) {
  return (handler: Function) => {
    return async (request: NextRequest, context?: any) => {
      // Get client identifier (IP or API key)
      const identifier =
        request.headers.get('x-api-key') ||
        request.headers.get('x-forwarded-for') ||
        'anonymous';

      const now = Date.now();
      const record = requestCounts.get(identifier);

      if (!record || now > record.resetTime) {
        // Create new record
        requestCounts.set(identifier, {
          count: 1,
          resetTime: now + config.windowMs
        });
      } else {
        // Increment count
        record.count++;

        if (record.count > config.maxRequests) {
          const resetIn = Math.ceil((record.resetTime - now) / 1000);

          return NextResponse.json(
            {
              error: 'Rate limit exceeded',
              retryAfter: resetIn
            },
            {
              status: 429,
              headers: {
                'X-RateLimit-Limit': config.maxRequests.toString(),
                'X-RateLimit-Remaining': '0',
                'X-RateLimit-Reset': record.resetTime.toString(),
                'Retry-After': resetIn.toString()
              }
            }
          );
        }
      }

      const response = await handler(request, context);

      // Add rate limit headers
      const record2 = requestCounts.get(identifier)!;
      response.headers.set('X-RateLimit-Limit', config.maxRequests.toString());
      response.headers.set(
        'X-RateLimit-Remaining',
        (config.maxRequests - record2.count).toString()
      );
      response.headers.set('X-RateLimit-Reset', record2.resetTime.toString());

      return response;
    };
  };
}
```

### Usage with Rate Limiting

Create `app/api/search/rate-limited/route.ts`:

```typescript
// app/api/search/rate-limited/route.ts
import { NextRequest, NextResponse } from 'next/server';
import { AACSearchClient } from '@aacsearch/sdk';
import { rateLimit } from '@/lib/rate-limit';

const searchClient = new AACSearchClient({
  apiKey: process.env.AACSEARCH_API_KEY!
});

async function searchHandler(request: NextRequest) {
  const searchParams = request.nextUrl.searchParams;
  const query = searchParams.get('q') || '';

  const results = await searchClient.search('products', { query });

  return NextResponse.json(results);
}

// Apply rate limiting: 100 requests per 15 minutes
const rateLimiter = rateLimit({
  windowMs: 15 * 60 * 1000,
  maxRequests: 100
});

export const GET = rateLimiter(searchHandler);
```

---

## Complete Examples

### Full-Featured Search API

Create `app/api/v1/search/route.ts`:

```typescript
// app/api/v1/search/route.ts - Complete production-ready example
import { NextRequest, NextResponse } from 'next/server';
import { AACSearchClient } from '@aacsearch/sdk';
import { z } from 'zod';
import { requireAuth } from '@/lib/auth/jwt';
import { rateLimit } from '@/lib/rate-limit';
import { handleApiError } from '@/lib/middleware/error-handler';
import { ValidationError } from '@/lib/errors/api-errors';

// Initialize search client
const searchClient = new AACSearchClient({
  apiKey: process.env.AACSEARCH_API_KEY!,
  cache: {
    enabled: true,
    ttl: 300000
  }
});

// Request validation schema
const searchRequestSchema = z.object({
  query: z.string().min(1).max(200),
  filters: z.record(z.any()).optional(),
  sort: z
    .object({
      field: z.string(),
      order: z.enum(['asc', 'desc'])
    })
    .optional(),
  facets: z.array(z.string()).max(10).optional(),
  limit: z.number().min(1).max(100).default(20),
  offset: z.number().min(0).max(10000).default(0),
  highlight: z.boolean().default(true),
  includeMetadata: z.boolean().default(false)
});

async function searchHandler(request: NextRequest, context: { user?: any }) {
  try {
    // Parse and validate request body
    const body = await request.json();
    const validated = searchRequestSchema.parse(body);

    // Build search options
    const searchOptions: any = {
      query: validated.query,
      limit: validated.limit,
      offset: validated.offset
    };

    // Add optional parameters
    if (validated.filters) {
      searchOptions.filters = validated.filters;
    }

    if (validated.sort) {
      searchOptions.sort = validated.sort;
    }

    if (validated.facets && validated.facets.length > 0) {
      searchOptions.facets = validated.facets;
    }

    if (validated.highlight) {
      searchOptions.highlight = {
        fields: ['title', 'description'],
        preTag: '<mark class="highlight">',
        postTag: '</mark>',
        fragmentSize: 150
      };
    }

    // Add user-specific filters if authenticated
    if (context.user) {
      searchOptions.filters = {
        ...searchOptions.filters,
        visibility: { $in: context.user.roles }
      };
    }

    // Perform search
    const startTime = Date.now();
    const results = await searchClient.search('products', searchOptions);
    const searchDuration = Date.now() - startTime;

    // Build response
    const response: any = {
      success: true,
      data: {
        hits: results.hits,
        total: results.total,
        facets: results.facets,
        pagination: {
          limit: validated.limit,
          offset: validated.offset,
          hasMore: results.total > validated.offset + validated.limit
        }
      }
    };

    // Add metadata if requested
    if (validated.includeMetadata) {
      response.metadata = {
        query: validated.query,
        searchDuration,
        timestamp: new Date().toISOString(),
        version: '1.0.0',
        user: context.user?.id
      };
    }

    // Track analytics
    if (context.user) {
      // Fire and forget analytics tracking
      trackSearchEvent({
        userId: context.user.id,
        query: validated.query,
        resultCount: results.total,
        timestamp: new Date()
      }).catch(console.error);
    }

    return NextResponse.json(response);
  } catch (error) {
    if (error instanceof z.ZodError) {
      return NextResponse.json(
        {
          success: false,
          error: 'Validation error',
          details: error.errors
        },
        { status: 400 }
      );
    }

    return handleApiError(error);
  }
}

// Track search analytics (async)
async function trackSearchEvent(event: any) {
  try {
    await searchClient.trackEvent({
      event: 'search',
      properties: event
    });
  } catch (error) {
    console.error('Analytics tracking failed:', error);
  }
}

// Apply middleware
const rateLimiter = rateLimit({
  windowMs: 15 * 60 * 1000, // 15 minutes
  maxRequests: 100
});

// Export with authentication (optional) and rate limiting
export const POST = rateLimiter(
  // Uncomment to require authentication:
  // requireAuth(searchHandler)
  searchHandler
);

// Enable Edge Runtime
export const runtime = 'edge';

// Configure route
export const config = {
  api: {
    bodyParser: true
  }
};
```

### Analytics API

Create `app/api/analytics/track/route.ts`:

```typescript
// app/api/analytics/track/route.ts
import { NextRequest, NextResponse } from 'next/server';
import { AACSearchClient } from '@aacsearch/sdk';
import { z } from 'zod';

const searchClient = new AACSearchClient({
  apiKey: process.env.AACSEARCH_API_KEY!
});

const eventSchema = z.object({
  event: z.enum(['search', 'click', 'conversion', 'add_to_cart']),
  properties: z.object({
    query: z.string().optional(),
    productId: z.string().optional(),
    userId: z.string().optional(),
    sessionId: z.string().optional(),
    timestamp: z.string().datetime().optional()
  })
});

export async function POST(request: NextRequest) {
  try {
    const body = await request.json();
    const validated = eventSchema.parse(body);

    // Add server-side enrichment
    const enrichedEvent = {
      ...validated,
      properties: {
        ...validated.properties,
        timestamp: new Date().toISOString(),
        userAgent: request.headers.get('user-agent'),
        ip: request.headers.get('x-forwarded-for') || request.headers.get('x-real-ip'),
        referer: request.headers.get('referer')
      }
    };

    // Track event
    await searchClient.trackEvent(enrichedEvent);

    return NextResponse.json({ success: true });
  } catch (error) {
    if (error instanceof z.ZodError) {
      return NextResponse.json(
        { error: 'Validation error', details: error.errors },
        { status: 400 }
      );
    }

    console.error('Analytics error:', error);
    return NextResponse.json(
      { error: 'Analytics tracking failed' },
      { status: 500 }
    );
  }
}

export const runtime = 'edge';
```

---

## Next Steps

Now that you've mastered API routes, explore:

1. **[App Router](./app-router.md)** - Server components and streaming
2. **[Pages Router](./pages-router.md)** - Traditional SSR/SSG patterns
3. **[Deployment](./deployment.md)** - Deploy to production

---

**Related Documentation**:
- [Next.js API Routes](https://nextjs.org/docs/api-routes/introduction)
- [Next.js Route Handlers](https://nextjs.org/docs/app/building-your-application/routing/route-handlers)
- [AACSearch SDK Reference](../../sdk/javascript/api-reference.md)

---

**Previous**: [Pages Router](./pages-router.md) | **Next**: [Deployment](./deployment.md)
