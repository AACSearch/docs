# Next.js App Router Integration (Next.js 13+)

Complete guide to integrating AACSearch with Next.js App Router, including server components, client components, streaming, and route handlers.

## Table of Contents

- [Overview](#overview)
- [Prerequisites](#prerequisites)
- [Server Components](#server-components)
- [Client Components](#client-components)
- [Route Handlers](#route-handlers)
- [Streaming and Suspense](#streaming-and-suspense)
- [Advanced Patterns](#advanced-patterns)
- [Complete Examples](#complete-examples)

---

## Overview

The Next.js App Router (Next.js 13+) introduces a new paradigm with server components by default, streaming, and improved data fetching. This guide shows you how to leverage these features with AACSearch.

### Key Benefits

- Server-side search with zero client-side JavaScript
- Streaming search results for instant loading
- Automatic request deduplication
- Built-in caching and revalidation
- Type-safe with TypeScript

---

## Prerequisites

Before starting, ensure you have:

- Next.js 13.4+ installed
- An AACSearch account with API key
- Node.js 18+ installed
- TypeScript (recommended)

### Installation

```bash
npm install @aacsearch/sdk
# or
yarn add @aacsearch/sdk
# or
pnpm add @aacsearch/sdk
```

### Environment Setup

Create `.env.local`:

```bash
# .env.local
AACSEARCH_API_KEY=your_api_key_here
NEXT_PUBLIC_AACSEARCH_PUBLIC_KEY=your_public_key_here
```

Add to `.gitignore`:

```bash
# .gitignore
.env*.local
```

---

## Server Components

Server components allow you to perform searches on the server without sending JavaScript to the client.

### Basic Server Component Search

Create `app/search/page.tsx`:

```typescript
// app/search/page.tsx
import { AACSearchClient } from '@aacsearch/sdk';

// Initialize client (server-side only)
const searchClient = new AACSearchClient({
  apiKey: process.env.AACSEARCH_API_KEY!
});

interface SearchPageProps {
  searchParams: {
    q?: string;
    page?: string;
  };
}

export default async function SearchPage({ searchParams }: SearchPageProps) {
  const query = searchParams.q || '';
  const page = parseInt(searchParams.page || '1');
  const limit = 20;
  const offset = (page - 1) * limit;

  // Perform search on the server
  const results = await searchClient.search('products', {
    query,
    limit,
    offset,
    highlight: {
      fields: ['title', 'description'],
      preTag: '<mark>',
      postTag: '</mark>'
    }
  });

  return (
    <div className="container mx-auto px-4 py-8">
      <h1 className="text-3xl font-bold mb-6">Search Results</h1>

      {query && (
        <p className="text-gray-600 mb-4">
          Found {results.total} results for "{query}"
        </p>
      )}

      <div className="grid gap-6">
        {results.hits.map((product) => (
          <div key={product.id} className="border rounded-lg p-6">
            <h2
              className="text-xl font-semibold mb-2"
              dangerouslySetInnerHTML={{ __html: product._highlight?.title || product.title }}
            />
            <p
              className="text-gray-700 mb-4"
              dangerouslySetInnerHTML={{ __html: product._highlight?.description || product.description }}
            />
            <div className="flex items-center gap-4">
              <span className="text-lg font-bold text-blue-600">
                ${product.price}
              </span>
              <span className="text-sm text-gray-500">
                {product.category}
              </span>
            </div>
          </div>
        ))}
      </div>

      {/* Pagination */}
      <div className="flex justify-center gap-2 mt-8">
        {page > 1 && (
          <a
            href={`/search?q=${query}&page=${page - 1}`}
            className="px-4 py-2 border rounded hover:bg-gray-50"
          >
            Previous
          </a>
        )}
        <span className="px-4 py-2">Page {page}</span>
        {results.total > page * limit && (
          <a
            href={`/search?q=${query}&page=${page + 1}`}
            className="px-4 py-2 border rounded hover:bg-gray-50"
          >
            Next
          </a>
        )}
      </div>
    </div>
  );
}

// Generate metadata for SEO
export async function generateMetadata({ searchParams }: SearchPageProps) {
  const query = searchParams.q || '';

  return {
    title: query ? `Search: ${query}` : 'Search',
    description: `Search results for ${query}`
  };
}
```

### Server Component with Filters

Create `app/products/page.tsx`:

```typescript
// app/products/page.tsx
import { AACSearchClient } from '@aacsearch/sdk';
import { Suspense } from 'react';
import FilterSidebar from './FilterSidebar';
import ProductGrid from './ProductGrid';

const searchClient = new AACSearchClient({
  apiKey: process.env.AACSEARCH_API_KEY!
});

interface ProductsPageProps {
  searchParams: {
    q?: string;
    category?: string;
    minPrice?: string;
    maxPrice?: string;
    brand?: string;
    sort?: string;
  };
}

async function getProducts(params: ProductsPageProps['searchParams']) {
  const filters: any = {};

  // Build filters from search params
  if (params.category) {
    filters.category = { $eq: params.category };
  }

  if (params.minPrice || params.maxPrice) {
    filters.price = {};
    if (params.minPrice) filters.price.$gte = parseFloat(params.minPrice);
    if (params.maxPrice) filters.price.$lte = parseFloat(params.maxPrice);
  }

  if (params.brand) {
    filters.brand = { $eq: params.brand };
  }

  // Determine sort order
  const sortMap: Record<string, any> = {
    'price-asc': { field: 'price', order: 'asc' },
    'price-desc': { field: 'price', order: 'desc' },
    'rating': { field: 'rating', order: 'desc' },
    'newest': { field: 'createdAt', order: 'desc' }
  };
  const sort = sortMap[params.sort || ''] || { field: 'relevance', order: 'desc' };

  return await searchClient.search('products', {
    query: params.q || '*',
    filters,
    sort,
    limit: 24,
    facets: ['category', 'brand', 'price']
  });
}

export default async function ProductsPage({ searchParams }: ProductsPageProps) {
  const results = await getProducts(searchParams);

  return (
    <div className="container mx-auto px-4 py-8">
      <div className="flex gap-8">
        {/* Sidebar with filters */}
        <aside className="w-64 flex-shrink-0">
          <Suspense fallback={<div>Loading filters...</div>}>
            <FilterSidebar facets={results.facets} currentParams={searchParams} />
          </Suspense>
        </aside>

        {/* Main content */}
        <main className="flex-1">
          <div className="flex justify-between items-center mb-6">
            <h1 className="text-2xl font-bold">
              {searchParams.q ? `Results for "${searchParams.q}"` : 'All Products'}
            </h1>
            <span className="text-gray-600">
              {results.total} products found
            </span>
          </div>

          <Suspense fallback={<div>Loading products...</div>}>
            <ProductGrid products={results.hits} />
          </Suspense>
        </main>
      </div>
    </div>
  );
}

// Enable ISR (Incremental Static Regeneration)
export const revalidate = 3600; // Revalidate every hour
```

### Shared Search Client Utility

Create `lib/search-client.ts`:

```typescript
// lib/search-client.ts
import { AACSearchClient } from '@aacsearch/sdk';

// Singleton pattern for server-side client
let client: AACSearchClient | null = null;

export function getSearchClient() {
  if (!client) {
    client = new AACSearchClient({
      apiKey: process.env.AACSEARCH_API_KEY!,
      cache: {
        enabled: true,
        ttl: 300000 // 5 minutes
      }
    });
  }
  return client;
}

// Helper for type-safe searches
export interface Product {
  id: string;
  title: string;
  description: string;
  price: number;
  category: string;
  brand: string;
  rating: number;
  imageUrl: string;
  inStock: boolean;
  tags: string[];
  createdAt: string;
}

export async function searchProducts(options: {
  query?: string;
  filters?: any;
  sort?: any;
  limit?: number;
  offset?: number;
}) {
  const client = getSearchClient();

  return await client.search<Product>('products', {
    query: options.query || '*',
    filters: options.filters || {},
    sort: options.sort || { field: 'relevance', order: 'desc' },
    limit: options.limit || 20,
    offset: options.offset || 0
  });
}
```

---

## Client Components

Client components enable interactivity and real-time search updates.

### Interactive Search Box

Create `components/SearchBox.tsx`:

```typescript
'use client';

import { useState, useEffect, useRef } from 'react';
import { useRouter, useSearchParams } from 'next/navigation';
import { useDebounce } from '@/hooks/useDebounce';

export default function SearchBox() {
  const router = useRouter();
  const searchParams = useSearchParams();
  const [query, setQuery] = useState(searchParams.get('q') || '');
  const [suggestions, setSuggestions] = useState<string[]>([]);
  const [showSuggestions, setShowSuggestions] = useState(false);
  const inputRef = useRef<HTMLInputElement>(null);

  // Debounce query for suggestions
  const debouncedQuery = useDebounce(query, 300);

  // Fetch suggestions
  useEffect(() => {
    if (debouncedQuery.length < 2) {
      setSuggestions([]);
      return;
    }

    fetch(`/api/search/suggest?q=${encodeURIComponent(debouncedQuery)}`)
      .then(res => res.json())
      .then(data => setSuggestions(data.suggestions || []))
      .catch(err => console.error('Suggestions error:', err));
  }, [debouncedQuery]);

  const handleSubmit = (e: React.FormEvent) => {
    e.preventDefault();
    if (query.trim()) {
      router.push(`/search?q=${encodeURIComponent(query.trim())}`);
      setShowSuggestions(false);
    }
  };

  const handleSuggestionClick = (suggestion: string) => {
    setQuery(suggestion);
    router.push(`/search?q=${encodeURIComponent(suggestion)}`);
    setShowSuggestions(false);
  };

  return (
    <div className="relative w-full max-w-2xl">
      <form onSubmit={handleSubmit}>
        <div className="relative">
          <input
            ref={inputRef}
            type="text"
            value={query}
            onChange={(e) => setQuery(e.target.value)}
            onFocus={() => setShowSuggestions(true)}
            onBlur={() => setTimeout(() => setShowSuggestions(false), 200)}
            placeholder="Search products..."
            className="w-full px-4 py-3 pr-12 border border-gray-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-500"
          />
          <button
            type="submit"
            className="absolute right-2 top-1/2 -translate-y-1/2 p-2 text-gray-500 hover:text-gray-700"
          >
            <svg className="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path strokeLinecap="round" strokeLinejoin="round" strokeWidth={2} d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z" />
            </svg>
          </button>
        </div>
      </form>

      {/* Suggestions dropdown */}
      {showSuggestions && suggestions.length > 0 && (
        <div className="absolute z-50 w-full mt-2 bg-white border border-gray-200 rounded-lg shadow-lg">
          {suggestions.map((suggestion, index) => (
            <button
              key={index}
              onClick={() => handleSuggestionClick(suggestion)}
              className="w-full px-4 py-2 text-left hover:bg-gray-50 first:rounded-t-lg last:rounded-b-lg"
            >
              {suggestion}
            </button>
          ))}
        </div>
      )}
    </div>
  );
}
```

### Debounce Hook

Create `hooks/useDebounce.ts`:

```typescript
// hooks/useDebounce.ts
import { useState, useEffect } from 'react';

export function useDebounce<T>(value: T, delay: number): T {
  const [debouncedValue, setDebouncedValue] = useState<T>(value);

  useEffect(() => {
    const handler = setTimeout(() => {
      setDebouncedValue(value);
    }, delay);

    return () => {
      clearTimeout(handler);
    };
  }, [value, delay]);

  return debouncedValue;
}
```

### Real-time Search Component

Create `components/InstantSearch.tsx`:

```typescript
'use client';

import { useState, useEffect } from 'react';
import { useDebounce } from '@/hooks/useDebounce';

interface Product {
  id: string;
  title: string;
  description: string;
  price: number;
  imageUrl: string;
}

export default function InstantSearch() {
  const [query, setQuery] = useState('');
  const [results, setResults] = useState<Product[]>([]);
  const [loading, setLoading] = useState(false);
  const debouncedQuery = useDebounce(query, 300);

  useEffect(() => {
    if (!debouncedQuery.trim()) {
      setResults([]);
      return;
    }

    setLoading(true);

    fetch(`/api/search?q=${encodeURIComponent(debouncedQuery)}`)
      .then(res => res.json())
      .then(data => {
        setResults(data.hits || []);
        setLoading(false);
      })
      .catch(err => {
        console.error('Search error:', err);
        setLoading(false);
      });
  }, [debouncedQuery]);

  return (
    <div className="w-full max-w-4xl mx-auto">
      <input
        type="text"
        value={query}
        onChange={(e) => setQuery(e.target.value)}
        placeholder="Search as you type..."
        className="w-full px-4 py-3 border border-gray-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-500"
      />

      {loading && (
        <div className="mt-4 text-center text-gray-500">
          Searching...
        </div>
      )}

      {!loading && results.length > 0 && (
        <div className="mt-4 grid gap-4">
          {results.map((product) => (
            <div key={product.id} className="border rounded-lg p-4 hover:shadow-md transition">
              <div className="flex gap-4">
                <img
                  src={product.imageUrl}
                  alt={product.title}
                  className="w-24 h-24 object-cover rounded"
                />
                <div className="flex-1">
                  <h3 className="font-semibold text-lg">{product.title}</h3>
                  <p className="text-gray-600 text-sm line-clamp-2">{product.description}</p>
                  <p className="text-blue-600 font-bold mt-2">${product.price}</p>
                </div>
              </div>
            </div>
          ))}
        </div>
      )}

      {!loading && query && results.length === 0 && (
        <div className="mt-4 text-center text-gray-500">
          No results found for "{query}"
        </div>
      )}
    </div>
  );
}
```

---

## Route Handlers

Route handlers (API routes) enable server-side search endpoints in the App Router.

### Basic Search API

Create `app/api/search/route.ts`:

```typescript
// app/api/search/route.ts
import { NextRequest, NextResponse } from 'next/server';
import { getSearchClient } from '@/lib/search-client';

export async function GET(request: NextRequest) {
  try {
    const searchParams = request.nextUrl.searchParams;
    const query = searchParams.get('q') || '';
    const limit = parseInt(searchParams.get('limit') || '20');
    const offset = parseInt(searchParams.get('offset') || '0');

    const client = getSearchClient();
    const results = await client.search('products', {
      query,
      limit,
      offset
    });

    return NextResponse.json(results);
  } catch (error) {
    console.error('Search API error:', error);
    return NextResponse.json(
      { error: 'Search failed' },
      { status: 500 }
    );
  }
}

export async function POST(request: NextRequest) {
  try {
    const body = await request.json();
    const { query, filters, sort, facets, limit = 20, offset = 0 } = body;

    const client = getSearchClient();
    const results = await client.search('products', {
      query: query || '*',
      filters: filters || {},
      sort: sort || { field: 'relevance', order: 'desc' },
      facets: facets || [],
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
    console.error('Search API error:', error);
    return NextResponse.json(
      { error: 'Search failed' },
      { status: 500 }
    );
  }
}

// Enable Edge Runtime for faster response times
export const runtime = 'edge';
```

### Suggestions API

Create `app/api/search/suggest/route.ts`:

```typescript
// app/api/search/suggest/route.ts
import { NextRequest, NextResponse } from 'next/server';
import { getSearchClient } from '@/lib/search-client';

export async function GET(request: NextRequest) {
  try {
    const searchParams = request.nextUrl.searchParams;
    const query = searchParams.get('q') || '';
    const limit = parseInt(searchParams.get('limit') || '5');

    if (query.length < 2) {
      return NextResponse.json({ suggestions: [] });
    }

    const client = getSearchClient();
    const results = await client.suggest('products', {
      query,
      limit,
      fields: ['title', 'brand', 'category']
    });

    return NextResponse.json({
      suggestions: results.suggestions.map(s => s.text)
    });
  } catch (error) {
    console.error('Suggest API error:', error);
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
import { getSearchClient } from '@/lib/search-client';

export async function GET(request: NextRequest) {
  try {
    const searchParams = request.nextUrl.searchParams;
    const query = searchParams.get('q') || '*';

    const client = getSearchClient();
    const results = await client.search('products', {
      query,
      limit: 0, // We only need facets, not results
      facets: ['category', 'brand', 'price', 'rating']
    });

    return NextResponse.json({
      facets: results.facets
    });
  } catch (error) {
    console.error('Facets API error:', error);
    return NextResponse.json(
      { error: 'Facets failed' },
      { status: 500 }
    );
  }
}

export const runtime = 'edge';
```

---

## Streaming and Suspense

Leverage streaming for progressive rendering of search results.

### Streaming Search Results

Create `app/products/streaming/page.tsx`:

```typescript
// app/products/streaming/page.tsx
import { Suspense } from 'react';
import { getSearchClient } from '@/lib/search-client';

async function SearchResults({ query }: { query: string }) {
  // Simulate delay to demonstrate streaming
  const client = getSearchClient();
  const results = await client.search('products', { query, limit: 20 });

  return (
    <div className="grid gap-4">
      {results.hits.map((product) => (
        <div key={product.id} className="border rounded-lg p-4">
          <h3 className="font-semibold">{product.title}</h3>
          <p className="text-gray-600">{product.description}</p>
          <p className="text-blue-600 font-bold">${product.price}</p>
        </div>
      ))}
    </div>
  );
}

function SearchResultsSkeleton() {
  return (
    <div className="grid gap-4">
      {[...Array(5)].map((_, i) => (
        <div key={i} className="border rounded-lg p-4 animate-pulse">
          <div className="h-6 bg-gray-200 rounded w-3/4 mb-2"></div>
          <div className="h-4 bg-gray-200 rounded w-full mb-2"></div>
          <div className="h-4 bg-gray-200 rounded w-1/4"></div>
        </div>
      ))}
    </div>
  );
}

interface StreamingPageProps {
  searchParams: {
    q?: string;
  };
}

export default function StreamingPage({ searchParams }: StreamingPageProps) {
  const query = searchParams.q || '';

  return (
    <div className="container mx-auto px-4 py-8">
      <h1 className="text-3xl font-bold mb-6">Streaming Search</h1>

      <Suspense fallback={<SearchResultsSkeleton />}>
        <SearchResults query={query} />
      </Suspense>
    </div>
  );
}
```

### Parallel Data Fetching

Create `app/dashboard/page.tsx`:

```typescript
// app/dashboard/page.tsx
import { Suspense } from 'react';
import { getSearchClient } from '@/lib/search-client';

async function PopularProducts() {
  const client = getSearchClient();
  const results = await client.search('products', {
    query: '*',
    sort: { field: 'views', order: 'desc' },
    limit: 5
  });

  return (
    <div className="bg-white p-6 rounded-lg shadow">
      <h2 className="text-xl font-bold mb-4">Popular Products</h2>
      <div className="space-y-2">
        {results.hits.map(p => (
          <div key={p.id} className="flex justify-between">
            <span>{p.title}</span>
            <span className="text-blue-600">${p.price}</span>
          </div>
        ))}
      </div>
    </div>
  );
}

async function NewArrivals() {
  const client = getSearchClient();
  const results = await client.search('products', {
    query: '*',
    sort: { field: 'createdAt', order: 'desc' },
    limit: 5
  });

  return (
    <div className="bg-white p-6 rounded-lg shadow">
      <h2 className="text-xl font-bold mb-4">New Arrivals</h2>
      <div className="space-y-2">
        {results.hits.map(p => (
          <div key={p.id} className="flex justify-between">
            <span>{p.title}</span>
            <span className="text-green-600">New</span>
          </div>
        ))}
      </div>
    </div>
  );
}

function LoadingSkeleton() {
  return (
    <div className="bg-white p-6 rounded-lg shadow animate-pulse">
      <div className="h-6 bg-gray-200 rounded w-1/2 mb-4"></div>
      {[...Array(5)].map((_, i) => (
        <div key={i} className="h-4 bg-gray-200 rounded mb-2"></div>
      ))}
    </div>
  );
}

export default function DashboardPage() {
  return (
    <div className="container mx-auto px-4 py-8">
      <h1 className="text-3xl font-bold mb-6">Dashboard</h1>

      <div className="grid md:grid-cols-2 gap-6">
        {/* These components load in parallel with streaming */}
        <Suspense fallback={<LoadingSkeleton />}>
          <PopularProducts />
        </Suspense>

        <Suspense fallback={<LoadingSkeleton />}>
          <NewArrivals />
        </Suspense>
      </div>
    </div>
  );
}
```

---

## Advanced Patterns

### Optimistic UI Updates

Create `components/AddToCart.tsx`:

```typescript
'use client';

import { useOptimistic, useTransition } from 'react';

interface Product {
  id: string;
  title: string;
}

export default function AddToCart({ product }: { product: Product }) {
  const [isPending, startTransition] = useTransition();
  const [optimisticInCart, setOptimisticInCart] = useOptimistic(
    false,
    (state, newState: boolean) => newState
  );

  const handleAddToCart = async () => {
    startTransition(async () => {
      setOptimisticInCart(true);

      // Track click event
      await fetch('/api/analytics/click', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({
          productId: product.id,
          action: 'add_to_cart'
        })
      });

      // Add to cart API call
      await fetch('/api/cart/add', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ productId: product.id })
      });
    });
  };

  return (
    <button
      onClick={handleAddToCart}
      disabled={isPending || optimisticInCart}
      className={`px-4 py-2 rounded ${
        optimisticInCart
          ? 'bg-green-500 text-white'
          : 'bg-blue-500 text-white hover:bg-blue-600'
      }`}
    >
      {optimisticInCart ? 'Added to Cart!' : 'Add to Cart'}
    </button>
  );
}
```

### Server Actions for Search

Create `app/actions/search.ts`:

```typescript
// app/actions/search.ts
'use server';

import { revalidatePath } from 'next/cache';
import { getSearchClient } from '@/lib/search-client';

export async function performSearch(formData: FormData) {
  const query = formData.get('query') as string;

  const client = getSearchClient();
  const results = await client.search('products', {
    query,
    limit: 20
  });

  // Revalidate the search page
  revalidatePath('/search');

  return results;
}

export async function updateSearchPreferences(formData: FormData) {
  // Update user search preferences
  const sortOrder = formData.get('sortOrder') as string;
  const itemsPerPage = formData.get('itemsPerPage') as string;

  // Save to database/session
  // ... implementation

  revalidatePath('/search');
}
```

Use in component:

```typescript
'use client';

import { useFormState, useFormStatus } from 'react-dom';
import { performSearch } from '@/app/actions/search';

function SubmitButton() {
  const { pending } = useFormStatus();

  return (
    <button
      type="submit"
      disabled={pending}
      className="px-4 py-2 bg-blue-500 text-white rounded hover:bg-blue-600"
    >
      {pending ? 'Searching...' : 'Search'}
    </button>
  );
}

export default function ServerActionSearch() {
  const [state, formAction] = useFormState(performSearch, null);

  return (
    <form action={formAction} className="space-y-4">
      <input
        name="query"
        type="text"
        placeholder="Search..."
        className="w-full px-4 py-2 border rounded"
      />
      <SubmitButton />

      {state && (
        <div className="mt-4">
          Found {state.total} results
        </div>
      )}
    </form>
  );
}
```

---

## Complete Examples

### Full E-commerce Search Page

Create `app/shop/page.tsx`:

```typescript
// app/shop/page.tsx - Complete example
import { Suspense } from 'react';
import { getSearchClient, Product } from '@/lib/search-client';
import SearchBox from '@/components/SearchBox';
import FilterPanel from '@/components/FilterPanel';
import ProductCard from '@/components/ProductCard';
import Pagination from '@/components/Pagination';

interface ShopPageProps {
  searchParams: {
    q?: string;
    category?: string;
    minPrice?: string;
    maxPrice?: string;
    brand?: string[];
    rating?: string;
    sort?: string;
    page?: string;
  };
}

async function getShopData(params: ShopPageProps['searchParams']) {
  const client = getSearchClient();
  const page = parseInt(params.page || '1');
  const limit = 24;
  const offset = (page - 1) * limit;

  // Build filters
  const filters: any = {};

  if (params.category) {
    filters.category = { $eq: params.category };
  }

  if (params.minPrice || params.maxPrice) {
    filters.price = {};
    if (params.minPrice) filters.price.$gte = parseFloat(params.minPrice);
    if (params.maxPrice) filters.price.$lte = parseFloat(params.maxPrice);
  }

  if (params.brand && Array.isArray(params.brand)) {
    filters.brand = { $in: params.brand };
  }

  if (params.rating) {
    filters.rating = { $gte: parseFloat(params.rating) };
  }

  // Build sort
  const sortMap: Record<string, any> = {
    'price-asc': { field: 'price', order: 'asc' },
    'price-desc': { field: 'price', order: 'desc' },
    'rating': { field: 'rating', order: 'desc' },
    'newest': { field: 'createdAt', order: 'desc' },
    'popular': { field: 'views', order: 'desc' }
  };
  const sort = sortMap[params.sort || 'relevance'] || { field: 'relevance', order: 'desc' };

  return await client.search<Product>('products', {
    query: params.q || '*',
    filters,
    sort,
    limit,
    offset,
    facets: ['category', 'brand', 'price', 'rating'],
    highlight: {
      fields: ['title', 'description'],
      preTag: '<mark class="bg-yellow-200">',
      postTag: '</mark>'
    }
  });
}

export default async function ShopPage({ searchParams }: ShopPageProps) {
  const results = await getShopData(searchParams);
  const currentPage = parseInt(searchParams.page || '1');

  return (
    <div className="min-h-screen bg-gray-50">
      {/* Header */}
      <header className="bg-white shadow-sm">
        <div className="container mx-auto px-4 py-4">
          <SearchBox />
        </div>
      </header>

      {/* Main Content */}
      <div className="container mx-auto px-4 py-8">
        <div className="flex flex-col lg:flex-row gap-8">
          {/* Filters Sidebar */}
          <aside className="lg:w-64 flex-shrink-0">
            <div className="sticky top-4">
              <Suspense fallback={<div className="animate-pulse">Loading filters...</div>}>
                <FilterPanel
                  facets={results.facets}
                  currentParams={searchParams}
                />
              </Suspense>
            </div>
          </aside>

          {/* Product Grid */}
          <main className="flex-1">
            {/* Results header */}
            <div className="flex flex-col sm:flex-row justify-between items-start sm:items-center mb-6 gap-4">
              <div>
                <h1 className="text-2xl font-bold">
                  {searchParams.q ? `Search: "${searchParams.q}"` : 'All Products'}
                </h1>
                <p className="text-gray-600 mt-1">
                  {results.total} products found
                </p>
              </div>

              {/* Sort dropdown */}
              <select
                value={searchParams.sort || 'relevance'}
                onChange={(e) => {
                  const url = new URLSearchParams(searchParams as any);
                  url.set('sort', e.target.value);
                  window.location.href = `/shop?${url.toString()}`;
                }}
                className="px-4 py-2 border border-gray-300 rounded-lg"
              >
                <option value="relevance">Most Relevant</option>
                <option value="price-asc">Price: Low to High</option>
                <option value="price-desc">Price: High to Low</option>
                <option value="rating">Highest Rated</option>
                <option value="newest">Newest</option>
                <option value="popular">Most Popular</option>
              </select>
            </div>

            {/* Product grid */}
            <Suspense fallback={<div className="animate-pulse">Loading products...</div>}>
              <div className="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4 gap-6">
                {results.hits.map((product) => (
                  <ProductCard key={product.id} product={product} />
                ))}
              </div>
            </Suspense>

            {/* No results */}
            {results.total === 0 && (
              <div className="text-center py-12">
                <p className="text-gray-600 text-lg">No products found</p>
                <p className="text-gray-500 mt-2">Try adjusting your filters</p>
              </div>
            )}

            {/* Pagination */}
            {results.total > 24 && (
              <div className="mt-8">
                <Pagination
                  currentPage={currentPage}
                  totalPages={Math.ceil(results.total / 24)}
                  searchParams={searchParams}
                />
              </div>
            )}
          </main>
        </div>
      </div>
    </div>
  );
}

// Generate static params for popular searches
export async function generateStaticParams() {
  return [
    { searchParams: { q: '' } },
    { searchParams: { category: 'electronics' } },
    { searchParams: { category: 'clothing' } }
  ];
}

// Metadata
export async function generateMetadata({ searchParams }: ShopPageProps) {
  const query = searchParams.q || '';
  const category = searchParams.category || '';

  return {
    title: query
      ? `Search: ${query} | Shop`
      : category
      ? `${category} | Shop`
      : 'Shop All Products',
    description: 'Browse our complete catalog of products'
  };
}

// Enable ISR
export const revalidate = 3600;
```

---

## Next Steps

Now that you've mastered App Router integration, explore:

1. **[Pages Router](./pages-router.md)** - Legacy Pages Router integration
2. **[API Routes](./api-routes.md)** - Advanced API patterns
3. **[Deployment](./deployment.md)** - Deploy to production
4. **[Performance Optimization](#)** - Optimize search performance

---

**Related Documentation**:
- [Next.js Documentation](https://nextjs.org/docs)
- [React Server Components](https://nextjs.org/docs/app/building-your-application/rendering/server-components)
- [AACSearch SDK Reference](../../sdk/javascript/api-reference.md)

---

**Previous**: [Integration Guides](../README.md) | **Next**: [Pages Router](./pages-router.md)
