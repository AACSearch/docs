# Next.js Pages Router Integration

Complete guide to integrating AACSearch with Next.js Pages Router, including server-side rendering, static generation, and API routes.

## Table of Contents

- [Overview](#overview)
- [Prerequisites](#prerequisites)
- [Server-Side Rendering (SSR)](#server-side-rendering-ssr)
- [Static Site Generation (SSG)](#static-site-generation-ssg)
- [Incremental Static Regeneration (ISR)](#incremental-static-regeneration-isr)
- [Client-Side Search](#client-side-search)
- [Hybrid Approaches](#hybrid-approaches)
- [Complete Examples](#complete-examples)

---

## Overview

The Pages Router is Next.js's traditional routing system, offering powerful data fetching methods like `getServerSideProps`, `getStaticProps`, and `getStaticPaths`. This guide shows you how to integrate AACSearch with these patterns.

### Key Features

- Server-side rendering with getServerSideProps
- Static generation with getStaticProps
- Incremental Static Regeneration (ISR)
- Client-side data fetching with SWR/React Query
- API routes for search endpoints

---

## Prerequisites

Before starting, ensure you have:

- Next.js 12+ installed (Pages Router)
- An AACSearch account with API key
- Node.js 18+ installed

### Installation

```bash
npm install @aacsearch/sdk
# or
yarn add @aacsearch/sdk
```

### Environment Setup

Create `.env.local`:

```bash
# .env.local
AACSEARCH_API_KEY=your_api_key_here
NEXT_PUBLIC_AACSEARCH_PUBLIC_KEY=your_public_key_here
```

---

## Server-Side Rendering (SSR)

Use `getServerSideProps` for dynamic search pages that need fresh data on every request.

### Basic SSR Search Page

Create `pages/search.tsx`:

```typescript
// pages/search.tsx
import { GetServerSideProps } from 'next';
import { AACSearchClient } from '@aacsearch/sdk';
import Head from 'next/head';
import Link from 'next/link';

interface Product {
  id: string;
  title: string;
  description: string;
  price: number;
  category: string;
  imageUrl: string;
  rating: number;
}

interface SearchPageProps {
  query: string;
  results: {
    hits: Product[];
    total: number;
    page: number;
    totalPages: number;
  };
}

export default function SearchPage({ query, results }: SearchPageProps) {
  return (
    <>
      <Head>
        <title>{query ? `Search: ${query}` : 'Search'} | My Store</title>
        <meta name="description" content={`Search results for ${query}`} />
      </Head>

      <div className="container mx-auto px-4 py-8">
        <h1 className="text-3xl font-bold mb-6">
          {query ? `Search Results for "${query}"` : 'Search'}
        </h1>

        {results.total > 0 ? (
          <>
            <p className="text-gray-600 mb-6">
              Found {results.total} results
            </p>

            <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
              {results.hits.map((product) => (
                <div
                  key={product.id}
                  className="border rounded-lg p-4 hover:shadow-lg transition"
                >
                  <img
                    src={product.imageUrl}
                    alt={product.title}
                    className="w-full h-48 object-cover rounded mb-4"
                  />
                  <h2 className="text-xl font-semibold mb-2">{product.title}</h2>
                  <p className="text-gray-600 mb-4 line-clamp-2">
                    {product.description}
                  </p>
                  <div className="flex justify-between items-center">
                    <span className="text-2xl font-bold text-blue-600">
                      ${product.price}
                    </span>
                    <span className="text-yellow-500">
                      ★ {product.rating}
                    </span>
                  </div>
                  <Link
                    href={`/products/${product.id}`}
                    className="mt-4 block w-full text-center bg-blue-500 text-white py-2 rounded hover:bg-blue-600"
                  >
                    View Details
                  </Link>
                </div>
              ))}
            </div>

            {/* Pagination */}
            {results.totalPages > 1 && (
              <div className="flex justify-center gap-2 mt-8">
                {results.page > 1 && (
                  <Link
                    href={`/search?q=${query}&page=${results.page - 1}`}
                    className="px-4 py-2 border rounded hover:bg-gray-50"
                  >
                    Previous
                  </Link>
                )}
                <span className="px-4 py-2">
                  Page {results.page} of {results.totalPages}
                </span>
                {results.page < results.totalPages && (
                  <Link
                    href={`/search?q=${query}&page=${results.page + 1}`}
                    className="px-4 py-2 border rounded hover:bg-gray-50"
                  >
                    Next
                  </Link>
                )}
              </div>
            )}
          </>
        ) : (
          <div className="text-center py-12">
            <p className="text-gray-600 text-lg">
              No results found for "{query}"
            </p>
          </div>
        )}
      </div>
    </>
  );
}

export const getServerSideProps: GetServerSideProps = async (context) => {
  const { q = '', page = '1' } = context.query;
  const query = Array.isArray(q) ? q[0] : q;
  const currentPage = parseInt(Array.isArray(page) ? page[0] : page);
  const limit = 12;

  const client = new AACSearchClient({
    apiKey: process.env.AACSEARCH_API_KEY!
  });

  try {
    const searchResults = await client.search<Product>('products', {
      query,
      limit,
      offset: (currentPage - 1) * limit,
      highlight: {
        fields: ['title', 'description'],
        preTag: '<mark>',
        postTag: '</mark>'
      }
    });

    return {
      props: {
        query,
        results: {
          hits: searchResults.hits,
          total: searchResults.total,
          page: currentPage,
          totalPages: Math.ceil(searchResults.total / limit)
        }
      }
    };
  } catch (error) {
    console.error('Search error:', error);
    return {
      props: {
        query,
        results: {
          hits: [],
          total: 0,
          page: currentPage,
          totalPages: 0
        }
      }
    };
  }
};
```

### SSR with Filters

Create `pages/products/index.tsx`:

```typescript
// pages/products/index.tsx
import { GetServerSideProps } from 'next';
import { AACSearchClient } from '@aacsearch/sdk';
import { useState } from 'react';
import { useRouter } from 'next/router';

interface ProductsPageProps {
  products: Product[];
  facets: any;
  total: number;
  currentFilters: {
    category?: string;
    minPrice?: number;
    maxPrice?: number;
    brand?: string[];
  };
}

export default function ProductsPage({
  products,
  facets,
  total,
  currentFilters
}: ProductsPageProps) {
  const router = useRouter();

  const updateFilter = (key: string, value: any) => {
    const query = { ...router.query, [key]: value };
    router.push({ pathname: '/products', query });
  };

  return (
    <div className="container mx-auto px-4 py-8">
      <div className="flex gap-8">
        {/* Filter Sidebar */}
        <aside className="w-64 flex-shrink-0">
          <h2 className="text-xl font-bold mb-4">Filters</h2>

          {/* Category Filter */}
          <div className="mb-6">
            <h3 className="font-semibold mb-2">Category</h3>
            {facets.category?.map((facet: any) => (
              <label key={facet.value} className="flex items-center mb-2">
                <input
                  type="checkbox"
                  checked={currentFilters.category === facet.value}
                  onChange={(e) =>
                    updateFilter('category', e.target.checked ? facet.value : undefined)
                  }
                  className="mr-2"
                />
                {facet.value} ({facet.count})
              </label>
            ))}
          </div>

          {/* Price Range */}
          <div className="mb-6">
            <h3 className="font-semibold mb-2">Price Range</h3>
            <div className="flex gap-2">
              <input
                type="number"
                placeholder="Min"
                value={currentFilters.minPrice || ''}
                onChange={(e) => updateFilter('minPrice', e.target.value)}
                className="w-20 px-2 py-1 border rounded"
              />
              <span>-</span>
              <input
                type="number"
                placeholder="Max"
                value={currentFilters.maxPrice || ''}
                onChange={(e) => updateFilter('maxPrice', e.target.value)}
                className="w-20 px-2 py-1 border rounded"
              />
            </div>
          </div>

          {/* Brand Filter */}
          <div className="mb-6">
            <h3 className="font-semibold mb-2">Brand</h3>
            {facets.brand?.map((facet: any) => (
              <label key={facet.value} className="flex items-center mb-2">
                <input
                  type="checkbox"
                  checked={currentFilters.brand?.includes(facet.value)}
                  onChange={(e) => {
                    const brands = currentFilters.brand || [];
                    const updated = e.target.checked
                      ? [...brands, facet.value]
                      : brands.filter((b) => b !== facet.value);
                    updateFilter('brand', updated.length > 0 ? updated : undefined);
                  }}
                  className="mr-2"
                />
                {facet.value} ({facet.count})
              </label>
            ))}
          </div>
        </aside>

        {/* Product Grid */}
        <main className="flex-1">
          <div className="flex justify-between items-center mb-6">
            <h1 className="text-2xl font-bold">Products</h1>
            <p className="text-gray-600">{total} products</p>
          </div>

          <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
            {products.map((product) => (
              <div key={product.id} className="border rounded-lg p-4">
                <img
                  src={product.imageUrl}
                  alt={product.title}
                  className="w-full h-48 object-cover rounded mb-4"
                />
                <h3 className="font-semibold text-lg mb-2">{product.title}</h3>
                <p className="text-gray-600 mb-4">{product.description}</p>
                <p className="text-xl font-bold text-blue-600">${product.price}</p>
              </div>
            ))}
          </div>
        </main>
      </div>
    </div>
  );
}

export const getServerSideProps: GetServerSideProps = async (context) => {
  const { category, minPrice, maxPrice, brand } = context.query;

  // Build filters
  const filters: any = {};
  if (category) filters.category = { $eq: category };
  if (minPrice || maxPrice) {
    filters.price = {};
    if (minPrice) filters.price.$gte = parseFloat(minPrice as string);
    if (maxPrice) filters.price.$lte = parseFloat(maxPrice as string);
  }
  if (brand) {
    const brands = Array.isArray(brand) ? brand : [brand];
    filters.brand = { $in: brands };
  }

  const client = new AACSearchClient({
    apiKey: process.env.AACSEARCH_API_KEY!
  });

  const results = await client.search('products', {
    query: '*',
    filters,
    limit: 24,
    facets: ['category', 'brand', 'price']
  });

  return {
    props: {
      products: results.hits,
      facets: results.facets,
      total: results.total,
      currentFilters: {
        category: category || null,
        minPrice: minPrice ? parseFloat(minPrice as string) : null,
        maxPrice: maxPrice ? parseFloat(maxPrice as string) : null,
        brand: brand ? (Array.isArray(brand) ? brand : [brand]) : []
      }
    }
  };
};
```

---

## Static Site Generation (SSG)

Use `getStaticProps` and `getStaticPaths` for pages that can be pre-rendered at build time.

### Static Product Pages

Create `pages/products/[id].tsx`:

```typescript
// pages/products/[id].tsx
import { GetStaticProps, GetStaticPaths } from 'next';
import { AACSearchClient } from '@aacsearch/sdk';
import Head from 'next/head';

interface ProductPageProps {
  product: Product;
  relatedProducts: Product[];
}

export default function ProductPage({ product, relatedProducts }: ProductPageProps) {
  return (
    <>
      <Head>
        <title>{product.title} | My Store</title>
        <meta name="description" content={product.description} />
      </Head>

      <div className="container mx-auto px-4 py-8">
        <div className="grid md:grid-cols-2 gap-8">
          {/* Product Image */}
          <div>
            <img
              src={product.imageUrl}
              alt={product.title}
              className="w-full rounded-lg"
            />
          </div>

          {/* Product Info */}
          <div>
            <h1 className="text-3xl font-bold mb-4">{product.title}</h1>
            <p className="text-gray-600 mb-4">{product.description}</p>

            <div className="flex items-center gap-4 mb-6">
              <span className="text-3xl font-bold text-blue-600">
                ${product.price}
              </span>
              <span className="text-yellow-500 text-xl">
                ★ {product.rating}
              </span>
            </div>

            <button className="w-full bg-blue-500 text-white py-3 rounded-lg hover:bg-blue-600 transition">
              Add to Cart
            </button>

            <div className="mt-6 border-t pt-6">
              <h3 className="font-semibold mb-2">Details</h3>
              <p className="text-gray-600">Category: {product.category}</p>
              <p className="text-gray-600">Brand: {product.brand}</p>
            </div>
          </div>
        </div>

        {/* Related Products */}
        {relatedProducts.length > 0 && (
          <div className="mt-12">
            <h2 className="text-2xl font-bold mb-6">Related Products</h2>
            <div className="grid grid-cols-2 md:grid-cols-4 gap-6">
              {relatedProducts.map((related) => (
                <div key={related.id} className="border rounded-lg p-4">
                  <img
                    src={related.imageUrl}
                    alt={related.title}
                    className="w-full h-32 object-cover rounded mb-2"
                  />
                  <h3 className="font-semibold text-sm">{related.title}</h3>
                  <p className="text-blue-600 font-bold">${related.price}</p>
                </div>
              ))}
            </div>
          </div>
        )}
      </div>
    </>
  );
}

export const getStaticPaths: GetStaticPaths = async () => {
  const client = new AACSearchClient({
    apiKey: process.env.AACSEARCH_API_KEY!
  });

  // Get all product IDs for static generation
  const results = await client.search('products', {
    query: '*',
    limit: 1000,
    fields: ['id']
  });

  const paths = results.hits.map((product) => ({
    params: { id: product.id }
  }));

  return {
    paths,
    fallback: 'blocking' // Generate new pages on-demand
  };
};

export const getStaticProps: GetStaticProps = async (context) => {
  const { id } = context.params!;

  const client = new AACSearchClient({
    apiKey: process.env.AACSEARCH_API_KEY!
  });

  try {
    // Get product by ID
    const product = await client.getDocument('products', id as string);

    // Get related products
    const relatedResults = await client.search('products', {
      query: product.title,
      filters: {
        id: { $ne: id },
        category: { $eq: product.category }
      },
      limit: 4
    });

    return {
      props: {
        product,
        relatedProducts: relatedResults.hits
      },
      revalidate: 3600 // Revalidate every hour
    };
  } catch (error) {
    return {
      notFound: true
    };
  }
};
```

### Static Category Pages

Create `pages/categories/[slug].tsx`:

```typescript
// pages/categories/[slug].tsx
import { GetStaticProps, GetStaticPaths } from 'next';
import { AACSearchClient } from '@aacsearch/sdk';

interface CategoryPageProps {
  category: string;
  products: Product[];
  total: number;
}

export default function CategoryPage({ category, products, total }: CategoryPageProps) {
  return (
    <div className="container mx-auto px-4 py-8">
      <h1 className="text-3xl font-bold mb-6 capitalize">{category}</h1>
      <p className="text-gray-600 mb-6">{total} products</p>

      <div className="grid grid-cols-1 md:grid-cols-3 lg:grid-cols-4 gap-6">
        {products.map((product) => (
          <div key={product.id} className="border rounded-lg p-4">
            <img
              src={product.imageUrl}
              alt={product.title}
              className="w-full h-48 object-cover rounded mb-4"
            />
            <h3 className="font-semibold mb-2">{product.title}</h3>
            <p className="text-blue-600 font-bold">${product.price}</p>
          </div>
        ))}
      </div>
    </div>
  );
}

export const getStaticPaths: GetStaticPaths = async () => {
  const client = new AACSearchClient({
    apiKey: process.env.AACSEARCH_API_KEY!
  });

  // Get all categories
  const results = await client.search('products', {
    query: '*',
    limit: 0,
    facets: ['category']
  });

  const paths = results.facets.category.map((facet: any) => ({
    params: { slug: facet.value.toLowerCase().replace(/\s+/g, '-') }
  }));

  return {
    paths,
    fallback: 'blocking'
  };
};

export const getStaticProps: GetStaticProps = async (context) => {
  const { slug } = context.params!;
  const category = (slug as string).replace(/-/g, ' ');

  const client = new AACSearchClient({
    apiKey: process.env.AACSEARCH_API_KEY!
  });

  const results = await client.search('products', {
    query: '*',
    filters: {
      category: { $eq: category }
    },
    limit: 24,
    sort: { field: 'popularity', order: 'desc' }
  });

  return {
    props: {
      category,
      products: results.hits,
      total: results.total
    },
    revalidate: 1800 // Revalidate every 30 minutes
  };
};
```

---

## Incremental Static Regeneration (ISR)

ISR allows you to update static pages after build without rebuilding the entire site.

### ISR Search Results

Create `pages/trending.tsx`:

```typescript
// pages/trending.tsx
import { GetStaticProps } from 'next';
import { AACSearchClient } from '@aacsearch/sdk';

interface TrendingPageProps {
  trendingProducts: Product[];
  lastUpdated: string;
}

export default function TrendingPage({ trendingProducts, lastUpdated }: TrendingPageProps) {
  return (
    <div className="container mx-auto px-4 py-8">
      <h1 className="text-3xl font-bold mb-2">Trending Products</h1>
      <p className="text-gray-500 mb-6">Last updated: {lastUpdated}</p>

      <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
        {trendingProducts.map((product) => (
          <div key={product.id} className="border rounded-lg p-4">
            <div className="relative">
              <img
                src={product.imageUrl}
                alt={product.title}
                className="w-full h-48 object-cover rounded mb-4"
              />
              <span className="absolute top-2 right-2 bg-red-500 text-white px-2 py-1 rounded text-sm">
                Trending
              </span>
            </div>
            <h3 className="font-semibold mb-2">{product.title}</h3>
            <p className="text-gray-600 text-sm mb-2">{product.description}</p>
            <div className="flex justify-between items-center">
              <span className="text-xl font-bold text-blue-600">${product.price}</span>
              <span className="text-yellow-500">★ {product.rating}</span>
            </div>
          </div>
        ))}
      </div>
    </div>
  );
}

export const getStaticProps: GetStaticProps = async () => {
  const client = new AACSearchClient({
    apiKey: process.env.AACSEARCH_API_KEY!
  });

  const results = await client.search('products', {
    query: '*',
    sort: { field: 'views', order: 'desc' },
    limit: 12
  });

  return {
    props: {
      trendingProducts: results.hits,
      lastUpdated: new Date().toISOString()
    },
    revalidate: 600 // Revalidate every 10 minutes
  };
};
```

---

## Client-Side Search

Implement client-side search for interactive experiences using SWR or React Query.

### SWR-based Search

```bash
npm install swr
```

Create `pages/instant-search.tsx`:

```typescript
// pages/instant-search.tsx
import { useState } from 'react';
import useSWR from 'swr';

const fetcher = (url: string) => fetch(url).then((r) => r.json());

export default function InstantSearchPage() {
  const [query, setQuery] = useState('');
  const [debouncedQuery, setDebouncedQuery] = useState('');

  // Debounce the query
  React.useEffect(() => {
    const timer = setTimeout(() => setDebouncedQuery(query), 300);
    return () => clearTimeout(timer);
  }, [query]);

  // Fetch search results
  const { data, error, isLoading } = useSWR(
    debouncedQuery.length > 1
      ? `/api/search?q=${encodeURIComponent(debouncedQuery)}`
      : null,
    fetcher,
    {
      revalidateOnFocus: false,
      dedupingInterval: 2000
    }
  );

  return (
    <div className="container mx-auto px-4 py-8">
      <h1 className="text-3xl font-bold mb-6">Instant Search</h1>

      <input
        type="text"
        value={query}
        onChange={(e) => setQuery(e.target.value)}
        placeholder="Search as you type..."
        className="w-full px-4 py-3 border rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-500"
      />

      {isLoading && (
        <div className="mt-6 text-center text-gray-500">Searching...</div>
      )}

      {error && (
        <div className="mt-6 text-center text-red-500">Error loading results</div>
      )}

      {data && data.hits && (
        <div className="mt-6">
          <p className="text-gray-600 mb-4">{data.total} results</p>
          <div className="grid gap-4">
            {data.hits.map((product: Product) => (
              <div key={product.id} className="border rounded-lg p-4 flex gap-4">
                <img
                  src={product.imageUrl}
                  alt={product.title}
                  className="w-24 h-24 object-cover rounded"
                />
                <div className="flex-1">
                  <h3 className="font-semibold text-lg">{product.title}</h3>
                  <p className="text-gray-600 text-sm">{product.description}</p>
                  <p className="text-blue-600 font-bold mt-2">${product.price}</p>
                </div>
              </div>
            ))}
          </div>
        </div>
      )}
    </div>
  );
}
```

### React Query Implementation

```bash
npm install @tanstack/react-query
```

Create `pages/_app.tsx`:

```typescript
// pages/_app.tsx
import { QueryClient, QueryClientProvider } from '@tanstack/react-query';
import type { AppProps } from 'next/app';
import { useState } from 'react';

export default function App({ Component, pageProps }: AppProps) {
  const [queryClient] = useState(() => new QueryClient({
    defaultOptions: {
      queries: {
        staleTime: 60000, // 1 minute
        cacheTime: 300000 // 5 minutes
      }
    }
  }));

  return (
    <QueryClientProvider client={queryClient}>
      <Component {...pageProps} />
    </QueryClientProvider>
  );
}
```

Create `hooks/useSearch.ts`:

```typescript
// hooks/useSearch.ts
import { useQuery } from '@tanstack/react-query';

interface SearchParams {
  query: string;
  filters?: any;
  sort?: any;
  limit?: number;
}

async function searchProducts(params: SearchParams) {
  const response = await fetch('/api/search', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(params)
  });

  if (!response.ok) {
    throw new Error('Search failed');
  }

  return response.json();
}

export function useSearch(params: SearchParams) {
  return useQuery({
    queryKey: ['search', params],
    queryFn: () => searchProducts(params),
    enabled: params.query.length > 1,
    staleTime: 60000
  });
}
```

Use in component:

```typescript
// pages/search-with-query.tsx
import { useState } from 'react';
import { useSearch } from '@/hooks/useSearch';

export default function SearchWithQueryPage() {
  const [query, setQuery] = useState('');
  const { data, isLoading, error } = useSearch({ query, limit: 20 });

  return (
    <div className="container mx-auto px-4 py-8">
      <input
        type="text"
        value={query}
        onChange={(e) => setQuery(e.target.value)}
        placeholder="Search..."
        className="w-full px-4 py-3 border rounded-lg"
      />

      {isLoading && <div className="mt-6">Loading...</div>}
      {error && <div className="mt-6 text-red-500">Error: {error.message}</div>}

      {data && (
        <div className="mt-6 grid gap-4">
          {data.hits.map((product: any) => (
            <div key={product.id} className="border rounded-lg p-4">
              <h3 className="font-semibold">{product.title}</h3>
              <p className="text-gray-600">{product.description}</p>
              <p className="text-blue-600 font-bold">${product.price}</p>
            </div>
          ))}
        </div>
      )}
    </div>
  );
}
```

---

## Hybrid Approaches

Combine SSR/SSG with client-side features for optimal performance.

### Hybrid Search Page

Create `pages/shop.tsx`:

```typescript
// pages/shop.tsx
import { GetServerSideProps } from 'next';
import { useState } from 'react';
import { AACSearchClient } from '@aacsearch/sdk';
import useSWR from 'swr';

interface ShopPageProps {
  initialResults: any;
  initialQuery: string;
}

const fetcher = (url: string) => fetch(url).then((r) => r.json());

export default function ShopPage({ initialResults, initialQuery }: ShopPageProps) {
  const [query, setQuery] = useState(initialQuery);
  const [clientQuery, setClientQuery] = useState('');

  // Use initial results, then switch to client-side fetching
  const { data } = useSWR(
    clientQuery ? `/api/search?q=${encodeURIComponent(clientQuery)}` : null,
    fetcher,
    {
      fallbackData: initialResults
    }
  );

  const results = data || initialResults;

  const handleSearch = (e: React.FormEvent) => {
    e.preventDefault();
    setClientQuery(query);
  };

  return (
    <div className="container mx-auto px-4 py-8">
      <form onSubmit={handleSearch} className="mb-6">
        <input
          type="text"
          value={query}
          onChange={(e) => setQuery(e.target.value)}
          placeholder="Search products..."
          className="w-full px-4 py-3 border rounded-lg"
        />
      </form>

      <p className="text-gray-600 mb-4">{results.total} results</p>

      <div className="grid grid-cols-1 md:grid-cols-3 gap-6">
        {results.hits.map((product: any) => (
          <div key={product.id} className="border rounded-lg p-4">
            <img
              src={product.imageUrl}
              alt={product.title}
              className="w-full h-48 object-cover rounded mb-4"
            />
            <h3 className="font-semibold mb-2">{product.title}</h3>
            <p className="text-blue-600 font-bold">${product.price}</p>
          </div>
        ))}
      </div>
    </div>
  );
}

export const getServerSideProps: GetServerSideProps = async (context) => {
  const { q = '' } = context.query;
  const query = Array.isArray(q) ? q[0] : q;

  const client = new AACSearchClient({
    apiKey: process.env.AACSEARCH_API_KEY!
  });

  const results = await client.search('products', {
    query: query || '*',
    limit: 24
  });

  return {
    props: {
      initialResults: results,
      initialQuery: query
    }
  };
};
```

---

## Complete Examples

### Full Product Search Page

Create `pages/products/search.tsx`:

```typescript
// pages/products/search.tsx - Complete example
import { GetServerSideProps } from 'next';
import { AACSearchClient } from '@aacsearch/sdk';
import { useState } from 'react';
import { useRouter } from 'next/router';
import Head from 'next/head';

interface CompleteSearchPageProps {
  results: any;
  facets: any;
  query: string;
  filters: any;
  currentPage: number;
  totalPages: number;
}

export default function CompleteSearchPage({
  results,
  facets,
  query,
  filters,
  currentPage,
  totalPages
}: CompleteSearchPageProps) {
  const router = useRouter();
  const [localQuery, setLocalQuery] = useState(query);
  const [sortBy, setSortBy] = useState('relevance');

  const handleSearch = (e: React.FormEvent) => {
    e.preventDefault();
    router.push(`/products/search?q=${encodeURIComponent(localQuery)}`);
  };

  const handleFilterChange = (key: string, value: any) => {
    const newQuery = { ...router.query, [key]: value, page: '1' };
    router.push({ pathname: '/products/search', query: newQuery });
  };

  const handleSortChange = (value: string) => {
    setSortBy(value);
    router.push({
      pathname: '/products/search',
      query: { ...router.query, sort: value }
    });
  };

  return (
    <>
      <Head>
        <title>{query ? `Search: ${query}` : 'Product Search'} | My Store</title>
      </Head>

      <div className="min-h-screen bg-gray-50">
        {/* Search Header */}
        <div className="bg-white shadow-sm">
          <div className="container mx-auto px-4 py-4">
            <form onSubmit={handleSearch} className="flex gap-2">
              <input
                type="text"
                value={localQuery}
                onChange={(e) => setLocalQuery(e.target.value)}
                placeholder="Search products..."
                className="flex-1 px-4 py-2 border rounded-lg"
              />
              <button
                type="submit"
                className="px-6 py-2 bg-blue-500 text-white rounded-lg hover:bg-blue-600"
              >
                Search
              </button>
            </form>
          </div>
        </div>

        <div className="container mx-auto px-4 py-8">
          <div className="flex gap-8">
            {/* Filters Sidebar */}
            <aside className="w-64 flex-shrink-0">
              <div className="bg-white p-6 rounded-lg shadow">
                <h2 className="text-xl font-bold mb-4">Filters</h2>

                {/* Category */}
                <div className="mb-6">
                  <h3 className="font-semibold mb-2">Category</h3>
                  {facets.category?.map((facet: any) => (
                    <label key={facet.value} className="flex items-center mb-2">
                      <input
                        type="checkbox"
                        checked={filters.category === facet.value}
                        onChange={(e) =>
                          handleFilterChange(
                            'category',
                            e.target.checked ? facet.value : undefined
                          )
                        }
                        className="mr-2"
                      />
                      {facet.value} ({facet.count})
                    </label>
                  ))}
                </div>

                {/* Price Range */}
                <div className="mb-6">
                  <h3 className="font-semibold mb-2">Price</h3>
                  <div className="space-y-2">
                    <label className="flex items-center">
                      <input
                        type="radio"
                        name="price"
                        checked={!filters.priceRange}
                        onChange={() => handleFilterChange('priceRange', undefined)}
                        className="mr-2"
                      />
                      Any
                    </label>
                    <label className="flex items-center">
                      <input
                        type="radio"
                        name="price"
                        checked={filters.priceRange === '0-50'}
                        onChange={() => handleFilterChange('priceRange', '0-50')}
                        className="mr-2"
                      />
                      Under $50
                    </label>
                    <label className="flex items-center">
                      <input
                        type="radio"
                        name="price"
                        checked={filters.priceRange === '50-100'}
                        onChange={() => handleFilterChange('priceRange', '50-100')}
                        className="mr-2"
                      />
                      $50 - $100
                    </label>
                    <label className="flex items-center">
                      <input
                        type="radio"
                        name="price"
                        checked={filters.priceRange === '100+'}
                        onChange={() => handleFilterChange('priceRange', '100+')}
                        className="mr-2"
                      />
                      Over $100
                    </label>
                  </div>
                </div>

                {/* Clear Filters */}
                <button
                  onClick={() => router.push('/products/search')}
                  className="w-full py-2 border rounded hover:bg-gray-50"
                >
                  Clear All Filters
                </button>
              </div>
            </aside>

            {/* Main Content */}
            <main className="flex-1">
              {/* Results Header */}
              <div className="flex justify-between items-center mb-6">
                <div>
                  <h1 className="text-2xl font-bold">
                    {query ? `Results for "${query}"` : 'All Products'}
                  </h1>
                  <p className="text-gray-600">{results.total} products found</p>
                </div>

                {/* Sort */}
                <select
                  value={sortBy}
                  onChange={(e) => handleSortChange(e.target.value)}
                  className="px-4 py-2 border rounded-lg"
                >
                  <option value="relevance">Most Relevant</option>
                  <option value="price-asc">Price: Low to High</option>
                  <option value="price-desc">Price: High to Low</option>
                  <option value="rating">Highest Rated</option>
                  <option value="newest">Newest</option>
                </select>
              </div>

              {/* Product Grid */}
              <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
                {results.hits.map((product: any) => (
                  <div
                    key={product.id}
                    className="bg-white rounded-lg shadow hover:shadow-lg transition p-4"
                  >
                    <img
                      src={product.imageUrl}
                      alt={product.title}
                      className="w-full h-48 object-cover rounded mb-4"
                    />
                    <h3 className="font-semibold text-lg mb-2">{product.title}</h3>
                    <p className="text-gray-600 text-sm mb-4 line-clamp-2">
                      {product.description}
                    </p>
                    <div className="flex justify-between items-center">
                      <span className="text-xl font-bold text-blue-600">
                        ${product.price}
                      </span>
                      <span className="text-yellow-500">★ {product.rating}</span>
                    </div>
                  </div>
                ))}
              </div>

              {/* Pagination */}
              {totalPages > 1 && (
                <div className="flex justify-center gap-2 mt-8">
                  {currentPage > 1 && (
                    <button
                      onClick={() =>
                        router.push({
                          pathname: '/products/search',
                          query: { ...router.query, page: currentPage - 1 }
                        })
                      }
                      className="px-4 py-2 border rounded hover:bg-gray-50"
                    >
                      Previous
                    </button>
                  )}
                  <span className="px-4 py-2">
                    Page {currentPage} of {totalPages}
                  </span>
                  {currentPage < totalPages && (
                    <button
                      onClick={() =>
                        router.push({
                          pathname: '/products/search',
                          query: { ...router.query, page: currentPage + 1 }
                        })
                      }
                      className="px-4 py-2 border rounded hover:bg-gray-50"
                    >
                      Next
                    </button>
                  )}
                </div>
              )}
            </main>
          </div>
        </div>
      </div>
    </>
  );
}

export const getServerSideProps: GetServerSideProps = async (context) => {
  const {
    q = '',
    category,
    priceRange,
    sort = 'relevance',
    page = '1'
  } = context.query;

  const query = Array.isArray(q) ? q[0] : q;
  const currentPage = parseInt(Array.isArray(page) ? page[0] : page);
  const limit = 24;

  // Build filters
  const filters: any = {};
  if (category) {
    filters.category = { $eq: category };
  }
  if (priceRange) {
    const range = Array.isArray(priceRange) ? priceRange[0] : priceRange;
    if (range === '0-50') {
      filters.price = { $lte: 50 };
    } else if (range === '50-100') {
      filters.price = { $gte: 50, $lte: 100 };
    } else if (range === '100+') {
      filters.price = { $gte: 100 };
    }
  }

  // Build sort
  const sortMap: Record<string, any> = {
    relevance: { field: 'relevance', order: 'desc' },
    'price-asc': { field: 'price', order: 'asc' },
    'price-desc': { field: 'price', order: 'desc' },
    rating: { field: 'rating', order: 'desc' },
    newest: { field: 'createdAt', order: 'desc' }
  };
  const sortValue = Array.isArray(sort) ? sort[0] : sort;
  const sortConfig = sortMap[sortValue] || sortMap.relevance;

  const client = new AACSearchClient({
    apiKey: process.env.AACSEARCH_API_KEY!
  });

  const results = await client.search('products', {
    query: query || '*',
    filters,
    sort: sortConfig,
    limit,
    offset: (currentPage - 1) * limit,
    facets: ['category', 'brand', 'price'],
    highlight: {
      fields: ['title', 'description'],
      preTag: '<mark>',
      postTag: '</mark>'
    }
  });

  return {
    props: {
      results,
      facets: results.facets,
      query,
      filters: {
        category: category || null,
        priceRange: priceRange || null
      },
      currentPage,
      totalPages: Math.ceil(results.total / limit)
    }
  };
};
```

---

## Next Steps

Now that you've mastered Pages Router integration, explore:

1. **[App Router](./app-router.md)** - Modern App Router approach
2. **[API Routes](./api-routes.md)** - Advanced API patterns
3. **[Deployment](./deployment.md)** - Deploy to production

---

**Related Documentation**:
- [Next.js Pages Router](https://nextjs.org/docs/pages)
- [Data Fetching](https://nextjs.org/docs/pages/building-your-application/data-fetching)
- [AACSearch SDK Reference](../../sdk/javascript/api-reference.md)

---

**Previous**: [App Router](./app-router.md) | **Next**: [API Routes](./api-routes.md)
