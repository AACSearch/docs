# Server-Side Rendering (SSR)

Complete guide to implementing search with server-side rendering in Next.js and Gatsby.

## Table of Contents

- [Next.js Integration](#nextjs-integration)
- [Gatsby Integration](#gatsby-integration)
- [Performance Optimization](#performance-optimization)
- [SEO Best Practices](#seo-best-practices)
- [Caching Strategies](#caching-strategies)
- [Error Handling](#error-handling)

---

## Next.js Integration

### Setup

```bash
npm install @search/react @search/node
```

### Basic Server-Side Search (Pages Router)

```jsx
// pages/search.jsx
import { SearchBox, SearchResults } from '@search/react';
import { getSearchResults } from '@search/node';

export default function SearchPage({ initialResults, query }) {
  const [results, setResults] = React.useState(initialResults);
  const [searchQuery, setSearchQuery] = React.useState(query);

  return (
    <div>
      <SearchBox
        value={searchQuery}
        onChange={setSearchQuery}
        onSubmit={async (q) => {
          const res = await fetch(`/api/search?q=${encodeURIComponent(q)}`);
          const data = await res.json();
          setResults(data.results);
        }}
      />
      <SearchResults results={results} />
    </div>
  );
}

export async function getServerSideProps({ query }) {
  const { q = '' } = query;

  if (!q) {
    return {
      props: {
        initialResults: [],
        query: '',
      },
    };
  }

  try {
    const results = await getSearchResults({
      query: q,
      limit: 20,
    });

    return {
      props: {
        initialResults: results,
        query: q,
      },
    };
  } catch (error) {
    console.error('Search error:', error);
    return {
      props: {
        initialResults: [],
        query: q,
        error: error.message,
      },
    };
  }
}
```

### API Route

```js
// pages/api/search.js
import { search } from '@search/node';

export default async function handler(req, res) {
  const { q, page = 1, filters = {} } = req.query;

  if (!q) {
    return res.status(400).json({
      error: 'Query parameter is required',
    });
  }

  try {
    const results = await search({
      query: q,
      page: parseInt(page),
      filters: typeof filters === 'string' ? JSON.parse(filters) : filters,
      limit: 20,
    });

    res.setHeader('Cache-Control', 's-maxage=60, stale-while-revalidate');

    return res.status(200).json(results);
  } catch (error) {
    console.error('Search API error:', error);
    return res.status(500).json({
      error: 'Internal server error',
    });
  }
}
```

### App Router (Next.js 13+)

```jsx
// app/search/page.jsx
import { SearchInterface } from '@/components/SearchInterface';
import { getSearchResults } from '@search/node';

export const metadata = {
  title: 'Search',
  description: 'Search our products and content',
};

export default async function SearchPage({ searchParams }) {
  const query = searchParams.q || '';
  const page = parseInt(searchParams.page) || 1;

  const initialResults = query
    ? await getSearchResults({ query, page })
    : [];

  return (
    <div>
      <h1>Search</h1>
      <SearchInterface
        initialQuery={query}
        initialResults={initialResults}
        initialPage={page}
      />
    </div>
  );
}

// Enable ISR with revalidation
export const revalidate = 3600; // Revalidate every hour
```

### Client Component with Server Data

```jsx
// components/SearchInterface.jsx
'use client';

import { useState } from 'react';
import { SearchBox, SearchResults, SearchPagination } from '@search/react';
import { useRouter, useSearchParams } from 'next/navigation';

export function SearchInterface({ initialQuery, initialResults, initialPage }) {
  const router = useRouter();
  const searchParams = useSearchParams();
  const [query, setQuery] = useState(initialQuery);
  const [results, setResults] = useState(initialResults);
  const [page, setPage] = useState(initialPage);
  const [loading, setLoading] = useState(false);

  const performSearch = async (newQuery, newPage = 1) => {
    setLoading(true);

    // Update URL
    const params = new URLSearchParams(searchParams);
    params.set('q', newQuery);
    params.set('page', newPage.toString());
    router.push(`/search?${params.toString()}`);

    try {
      const res = await fetch(
        `/api/search?q=${encodeURIComponent(newQuery)}&page=${newPage}`
      );
      const data = await res.json();
      setResults(data.results);
      setPage(newPage);
    } catch (error) {
      console.error('Search failed:', error);
    } finally {
      setLoading(false);
    }
  };

  return (
    <>
      <SearchBox
        value={query}
        onChange={setQuery}
        onSubmit={performSearch}
        loading={loading}
      />
      <SearchResults results={results} loading={loading} />
      <SearchPagination
        currentPage={page}
        totalPages={Math.ceil(results.total / 20)}
        onPageChange={(p) => performSearch(query, p)}
      />
    </>
  );
}
```

### Streaming Search Results (App Router)

```jsx
// app/search/page.jsx
import { Suspense } from 'react';
import { SearchBox } from '@/components/SearchBox';
import { StreamingResults } from '@/components/StreamingResults';

export default function SearchPage({ searchParams }) {
  const query = searchParams.q || '';

  return (
    <div>
      <SearchBox defaultValue={query} />

      <Suspense fallback={<SearchSkeleton />}>
        <StreamingResults query={query} />
      </Suspense>
    </div>
  );
}

// components/StreamingResults.jsx
import { getSearchResults } from '@search/node';

export async function StreamingResults({ query }) {
  if (!query) {
    return <EmptyState />;
  }

  const results = await getSearchResults({ query });

  return <SearchResults results={results} />;
}
```

### Incremental Static Regeneration

```jsx
// pages/search/[category].jsx
import { SearchResults } from '@search/react';
import { getSearchResults, getCategories } from '@search/node';

export default function CategorySearch({ results, category }) {
  return (
    <div>
      <h1>Search in {category}</h1>
      <SearchResults results={results} />
    </div>
  );
}

export async function getStaticProps({ params }) {
  const { category } = params;

  const results = await getSearchResults({
    filters: { category },
    limit: 20,
  });

  return {
    props: {
      results,
      category,
    },
    revalidate: 3600, // Revalidate every hour
  };
}

export async function getStaticPaths() {
  const categories = await getCategories();

  return {
    paths: categories.map((cat) => ({
      params: { category: cat.slug },
    })),
    fallback: 'blocking',
  };
}
```

### Search with Route Handlers (App Router)

```js
// app/api/search/route.js
import { NextResponse } from 'next/server';
import { search } from '@search/node';

export async function GET(request) {
  const { searchParams } = new URL(request.url);
  const query = searchParams.get('q');
  const page = parseInt(searchParams.get('page')) || 1;
  const limit = parseInt(searchParams.get('limit')) || 20;

  if (!query) {
    return NextResponse.json(
      { error: 'Query parameter required' },
      { status: 400 }
    );
  }

  try {
    const results = await search({
      query,
      page,
      limit,
    });

    return NextResponse.json(results, {
      headers: {
        'Cache-Control': 's-maxage=60, stale-while-revalidate',
      },
    });
  } catch (error) {
    console.error('Search error:', error);
    return NextResponse.json(
      { error: 'Internal server error' },
      { status: 500 }
    );
  }
}

export async function POST(request) {
  const body = await request.json();
  const { query, filters, page = 1, limit = 20 } = body;

  try {
    const results = await search({
      query,
      filters,
      page,
      limit,
    });

    return NextResponse.json(results);
  } catch (error) {
    return NextResponse.json(
      { error: error.message },
      { status: 500 }
    );
  }
}
```

---

## Gatsby Integration

### Setup

```bash
npm install @search/react @search/node
```

### Gatsby Config

```js
// gatsby-config.js
module.exports = {
  plugins: [
    {
      resolve: '@search/gatsby-plugin',
      options: {
        apiKey: process.env.SEARCH_API_KEY,
        indexName: 'products',
      },
    },
  ],
};
```

### Search Page Template

```jsx
// src/pages/search.jsx
import React from 'react';
import { graphql } from 'gatsby';
import { SearchBox, SearchResults } from '@search/react';
import { useSearchIndex } from '@search/gatsby-plugin';

export default function SearchPage({ data }) {
  const [query, setQuery] = React.useState('');
  const [results, setResults] = React.useState([]);
  const searchIndex = useSearchIndex();

  React.useEffect(() => {
    if (query) {
      const searchResults = searchIndex.search(query);
      setResults(searchResults);
    } else {
      setResults([]);
    }
  }, [query, searchIndex]);

  return (
    <div>
      <h1>Search</h1>
      <SearchBox
        value={query}
        onChange={setQuery}
        placeholder="Search products..."
      />
      <SearchResults results={results} />
    </div>
  );
}

export const query = graphql`
  query {
    site {
      siteMetadata {
        title
      }
    }
  }
`;
```

### Client-Side Search with Gatsby

```jsx
// src/components/ClientSearch.jsx
import React from 'react';
import { useStaticQuery, graphql } from 'gatsby';
import { SearchBox, SearchResults } from '@search/react';

export function ClientSearch() {
  const data = useStaticQuery(graphql`
    query {
      allProduct {
        nodes {
          id
          title
          description
          category
        }
      }
    }
  `);

  const [query, setQuery] = React.useState('');
  const [results, setResults] = React.useState([]);

  React.useEffect(() => {
    if (!query) {
      setResults([]);
      return;
    }

    const filtered = data.allProduct.nodes.filter((product) =>
      product.title.toLowerCase().includes(query.toLowerCase()) ||
      product.description.toLowerCase().includes(query.toLowerCase())
    );

    setResults(filtered);
  }, [query, data]);

  return (
    <>
      <SearchBox value={query} onChange={setQuery} />
      <SearchResults results={results} />
    </>
  );
}
```

### Server-Side Search with Gatsby Functions

```js
// src/api/search.js
export default async function handler(req, res) {
  const { q, page = 1, limit = 20 } = req.query;

  if (!q) {
    return res.status(400).json({
      error: 'Query parameter required',
    });
  }

  try {
    const results = await performSearch({
      query: q,
      page: parseInt(page),
      limit: parseInt(limit),
    });

    res.setHeader('Cache-Control', 'public, max-age=60');
    res.status(200).json(results);
  } catch (error) {
    console.error('Search error:', error);
    res.status(500).json({ error: 'Search failed' });
  }
}

async function performSearch({ query, page, limit }) {
  // Implement your search logic
  const offset = (page - 1) * limit;

  const response = await fetch(
    `https://api.example.com/search?q=${encodeURIComponent(query)}&offset=${offset}&limit=${limit}`
  );

  return response.json();
}
```

### Build-Time Index Generation

```js
// gatsby-node.js
const { createSearchIndex } = require('@search/node');

exports.onPostBuild = async ({ graphql }) => {
  const { data } = await graphql(`
    query {
      allProduct {
        nodes {
          id
          title
          description
          category
          tags
        }
      }
    }
  `);

  const index = createSearchIndex({
    documents: data.allProduct.nodes,
    fields: ['title', 'description', 'category', 'tags'],
  });

  await index.save('./public/search-index.json');
};
```

---

## Performance Optimization

### Request Deduplication

```js
// utils/searchCache.js
const cache = new Map();
const pendingRequests = new Map();

export async function cachedSearch(query, options = {}) {
  const cacheKey = JSON.stringify({ query, ...options });

  // Return cached result
  if (cache.has(cacheKey)) {
    const { data, timestamp } = cache.get(cacheKey);
    const age = Date.now() - timestamp;

    if (age < 60000) { // 1 minute cache
      return data;
    }
  }

  // Return pending request
  if (pendingRequests.has(cacheKey)) {
    return pendingRequests.get(cacheKey);
  }

  // Make new request
  const promise = fetch(`/api/search?q=${encodeURIComponent(query)}`)
    .then(res => res.json())
    .then(data => {
      cache.set(cacheKey, {
        data,
        timestamp: Date.now(),
      });
      pendingRequests.delete(cacheKey);
      return data;
    })
    .catch(error => {
      pendingRequests.delete(cacheKey);
      throw error;
    });

  pendingRequests.set(cacheKey, promise);
  return promise;
}
```

### Prefetching Search Results

```jsx
// components/PrefetchedSearch.jsx
import { useRouter } from 'next/router';
import { prefetchQuery } from '@/utils/searchCache';

export function SearchLink({ query, children }) {
  const router = useRouter();

  return (
    <a
      href={`/search?q=${encodeURIComponent(query)}`}
      onClick={(e) => {
        e.preventDefault();
        router.push(`/search?q=${encodeURIComponent(query)}`);
      }}
      onMouseEnter={() => {
        // Prefetch on hover
        prefetchQuery(query);
      }}
    >
      {children}
    </a>
  );
}
```

### Edge Computing with Vercel

```js
// middleware.js
import { NextResponse } from 'next/server';

export async function middleware(request) {
  const { searchParams } = new URL(request.url);
  const query = searchParams.get('q');

  if (!query) {
    return NextResponse.next();
  }

  // Perform search at the edge
  const results = await fetch(
    `${process.env.SEARCH_API_URL}/search?q=${encodeURIComponent(query)}`,
    {
      headers: {
        'Authorization': `Bearer ${process.env.SEARCH_API_KEY}`,
      },
    }
  );

  const data = await results.json();

  // Add search results to response
  const response = NextResponse.next();
  response.headers.set('X-Search-Results', JSON.stringify(data));

  return response;
}

export const config = {
  matcher: '/search',
};
```

### Lazy Hydration

```jsx
// components/LazySearch.jsx
import dynamic from 'next/dynamic';

const SearchResults = dynamic(
  () => import('./SearchResults'),
  {
    loading: () => <SearchSkeleton />,
    ssr: true,
  }
);

const SearchFilters = dynamic(
  () => import('./SearchFilters'),
  {
    loading: () => <FilterSkeleton />,
    ssr: false, // Client-side only
  }
);

export function LazySearch({ initialResults }) {
  return (
    <>
      <SearchBox />
      <SearchResults initialData={initialResults} />
      <SearchFilters />
    </>
  );
}
```

---

## SEO Best Practices

### Meta Tags and Structured Data

```jsx
// pages/search.jsx
import Head from 'next/head';

export default function SearchPage({ results, query }) {
  const structuredData = {
    '@context': 'https://schema.org',
    '@type': 'SearchResultsPage',
    'mainEntity': {
      '@type': 'ItemList',
      'numberOfItems': results.length,
      'itemListElement': results.map((result, index) => ({
        '@type': 'ListItem',
        'position': index + 1,
        'url': result.url,
        'name': result.title,
      })),
    },
  };

  return (
    <>
      <Head>
        <title>{query ? `Search: ${query}` : 'Search'}</title>
        <meta
          name="description"
          content={
            query
              ? `Search results for "${query}" - ${results.length} results found`
              : 'Search our products and content'
          }
        />
        <meta name="robots" content="noindex, follow" />
        <link rel="canonical" href={`https://example.com/search?q=${query}`} />

        <script
          type="application/ld+json"
          dangerouslySetInnerHTML={{
            __html: JSON.stringify(structuredData),
          }}
        />
      </Head>

      <SearchInterface results={results} query={query} />
    </>
  );
}
```

### Sitemap Generation

```js
// pages/api/sitemap.xml.js
export default async function handler(req, res) {
  const popularSearches = await getPopularSearches();

  const sitemap = `<?xml version="1.0" encoding="UTF-8"?>
    <urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
      ${popularSearches
        .map(
          (search) => `
        <url>
          <loc>https://example.com/search?q=${encodeURIComponent(search.query)}</loc>
          <lastmod>${new Date().toISOString()}</lastmod>
          <changefreq>daily</changefreq>
          <priority>0.8</priority>
        </url>
      `
        )
        .join('')}
    </urlset>`;

  res.setHeader('Content-Type', 'text/xml');
  res.write(sitemap);
  res.end();
}
```

### Open Graph Tags

```jsx
import Head from 'next/head';

export default function SearchPage({ query, results }) {
  return (
    <Head>
      <meta property="og:title" content={`Search: ${query}`} />
      <meta
        property="og:description"
        content={`Found ${results.length} results for "${query}"`}
      />
      <meta property="og:type" content="website" />
      <meta property="og:url" content={`https://example.com/search?q=${query}`} />
      <meta property="og:image" content="https://example.com/search-og.png" />

      <meta name="twitter:card" content="summary_large_image" />
      <meta name="twitter:title" content={`Search: ${query}`} />
      <meta
        name="twitter:description"
        content={`Found ${results.length} results`}
      />
    </Head>
  );
}
```

---

## Caching Strategies

### Redis Caching

```js
// lib/cache.js
import Redis from 'ioredis';

const redis = new Redis(process.env.REDIS_URL);

export async function getCachedSearch(query, options = {}) {
  const cacheKey = `search:${query}:${JSON.stringify(options)}`;

  // Try to get from cache
  const cached = await redis.get(cacheKey);
  if (cached) {
    return JSON.parse(cached);
  }

  // Perform search
  const results = await performSearch(query, options);

  // Cache for 5 minutes
  await redis.setex(cacheKey, 300, JSON.stringify(results));

  return results;
}
```

### SWR (Stale-While-Revalidate)

```jsx
import useSWR from 'swr';

const fetcher = (url) => fetch(url).then((r) => r.json());

export function useSearch(query) {
  const { data, error, isLoading, mutate } = useSWR(
    query ? `/api/search?q=${encodeURIComponent(query)}` : null,
    fetcher,
    {
      revalidateOnFocus: false,
      dedupingInterval: 5000,
      revalidateIfStale: true,
      refreshInterval: 0,
    }
  );

  return {
    results: data?.results || [],
    loading: isLoading,
    error,
    refresh: mutate,
  };
}

// Usage
function SearchComponent() {
  const [query, setQuery] = React.useState('');
  const { results, loading, error, refresh } = useSearch(query);

  return (
    <>
      <SearchBox value={query} onChange={setQuery} />
      <button onClick={refresh}>Refresh</button>
      <SearchResults results={results} loading={loading} error={error} />
    </>
  );
}
```

### CDN Caching

```js
// Next.js API route with CDN caching
export default async function handler(req, res) {
  const { q } = req.query;

  const results = await performSearch(q);

  // Cache at CDN level
  res.setHeader(
    'Cache-Control',
    'public, s-maxage=60, stale-while-revalidate=300'
  );

  // Add cache tags for purging
  res.setHeader('Cache-Tag', `search,query-${q}`);

  res.json(results);
}
```

---

## Error Handling

### Error Boundaries

```jsx
// components/SearchErrorBoundary.jsx
import React from 'react';

export class SearchErrorBoundary extends React.Component {
  constructor(props) {
    super(props);
    this.state = { hasError: false, error: null };
  }

  static getDerivedStateFromError(error) {
    return { hasError: true, error };
  }

  componentDidCatch(error, errorInfo) {
    console.error('Search error:', error, errorInfo);

    // Log to error reporting service
    if (typeof window !== 'undefined') {
      window.analytics?.track('search_error', {
        error: error.message,
        stack: error.stack,
      });
    }
  }

  render() {
    if (this.state.hasError) {
      return (
        <div className="error-container">
          <h2>Something went wrong</h2>
          <p>We're having trouble loading search results.</p>
          <button onClick={() => this.setState({ hasError: false })}>
            Try again
          </button>
        </div>
      );
    }

    return this.props.children;
  }
}
```

### Graceful Degradation

```jsx
export default function SearchPage({ initialResults, fallbackMode }) {
  const [results, setResults] = React.useState(initialResults);

  if (fallbackMode) {
    return <StaticSearchFallback />;
  }

  return <SearchInterface results={results} />;
}

export async function getServerSideProps() {
  try {
    const results = await getSearchResults();
    return {
      props: {
        initialResults: results,
        fallbackMode: false,
      },
    };
  } catch (error) {
    console.error('SSR search failed:', error);
    return {
      props: {
        initialResults: [],
        fallbackMode: true,
      },
    };
  }
}
```

### Retry Logic

```js
async function searchWithRetry(query, maxRetries = 3) {
  for (let i = 0; i < maxRetries; i++) {
    try {
      const response = await fetch(`/api/search?q=${query}`);

      if (!response.ok) {
        throw new Error(`Search failed: ${response.status}`);
      }

      return await response.json();
    } catch (error) {
      if (i === maxRetries - 1) {
        throw error;
      }

      // Exponential backoff
      await new Promise((resolve) =>
        setTimeout(resolve, Math.pow(2, i) * 1000)
      );
    }
  }
}
```

---

## Complete SSR Example (Next.js App Router)

```jsx
// app/search/page.jsx
import { Suspense } from 'react';
import { SearchBox } from '@/components/SearchBox';
import { SearchResults } from '@/components/SearchResults';
import { SearchFilters } from '@/components/SearchFilters';
import { getSearchResults, getFacets } from '@/lib/search';

export const metadata = {
  title: 'Search',
  description: 'Search our products',
};

export default async function SearchPage({ searchParams }) {
  const query = searchParams.q || '';
  const page = parseInt(searchParams.page) || 1;
  const filters = searchParams.filters || {};

  return (
    <div className="search-page">
      <h1>Search</h1>

      <SearchBox defaultValue={query} />

      <div className="search-layout">
        <aside>
          <Suspense fallback={<FilterSkeleton />}>
            <Filters query={query} />
          </Suspense>
        </aside>

        <main>
          <Suspense fallback={<ResultsSkeleton />}>
            <Results query={query} page={page} filters={filters} />
          </Suspense>
        </main>
      </div>
    </div>
  );
}

async function Filters({ query }) {
  const facets = await getFacets(query);
  return <SearchFilters facets={facets} />;
}

async function Results({ query, page, filters }) {
  if (!query) {
    return <EmptyState />;
  }

  const results = await getSearchResults({ query, page, filters });
  return <SearchResults results={results} />;
}

// Enable ISR
export const revalidate = 3600;
```

---

## Next Steps

- Learn about [Components](./components.md) for UI implementation
- See [Hooks](./hooks.md) for state management
- Check [Styling Guide](./styling.md) for customization
