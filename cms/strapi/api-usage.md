# Strapi API Usage Guide

Complete guide to integrating AACSearch into your Strapi frontend applications and implementing custom search queries.

## Table of Contents

- [Quick Start](#quick-start)
- [Backend API](#backend-api)
- [Frontend Integration](#frontend-integration)
- [Custom Queries](#custom-queries)
- [Advanced Features](#advanced-features)
- [Examples](#examples)

## Quick Start

### Basic Search Endpoint

The AACSearch plugin automatically creates search endpoints:

```javascript
// GET /api/aacsearch/search
// Query parameters:
//   q - search query
//   limit - max results (default: 10)
//   offset - pagination offset
//   contentType - filter by content type
//   locale - filter by locale

// Example request
fetch('/api/aacsearch/search?q=javascript&limit=20')
  .then(res => res.json())
  .then(data => console.log(data.results));
```

### Response Format

```json
{
  "query": "javascript",
  "results": [
    {
      "id": 1,
      "title": "Introduction to JavaScript",
      "content": "JavaScript is a programming language...",
      "excerpt": "JavaScript is a programming...",
      "contentType": "article",
      "slug": "intro-to-javascript",
      "url": "/articles/intro-to-javascript",
      "publishedAt": "2024-01-15T10:30:00.000Z",
      "score": 0.95,
      "highlight": {
        "title": "Introduction to <mark>JavaScript</mark>",
        "content": "...programming language <mark>JavaScript</mark>..."
      }
    }
  ],
  "total": 42,
  "limit": 20,
  "offset": 0,
  "took": 23
}
```

## Backend API

### Search Service

Access the search service in your controllers:

```javascript
// src/api/article/controllers/article.js
module.exports = {
  async search(ctx) {
    const { q, limit = 10, offset = 0 } = ctx.query;

    try {
      const searchService = strapi.plugin('aacsearch').service('search');

      const results = await searchService.search({
        query: q,
        limit: parseInt(limit),
        offset: parseInt(offset),
        contentType: 'api::article.article',
      });

      ctx.body = results;
    } catch (error) {
      ctx.throw(500, error);
    }
  },
};
```

### Service Methods

```javascript
const searchService = strapi.plugin('aacsearch').service('search');

// Basic search
const results = await searchService.search({
  query: 'javascript',
  limit: 10,
  offset: 0,
});

// Search specific content type
const articles = await searchService.search({
  query: 'react',
  contentType: 'api::article.article',
});

// Search with filters
const filtered = await searchService.search({
  query: 'tutorial',
  filters: {
    category: 'programming',
    publishedAt: { $gt: '2024-01-01' },
  },
});

// Autocomplete suggestions
const suggestions = await searchService.autocomplete({
  query: 'java',
  limit: 5,
});

// Get similar content
const similar = await searchService.findSimilar({
  contentType: 'api::article.article',
  id: 123,
  limit: 5,
});
```

### Custom Routes

Create custom search routes:

```javascript
// src/api/article/routes/custom-search.js
module.exports = {
  routes: [
    {
      method: 'GET',
      path: '/articles/search',
      handler: 'article.customSearch',
      config: {
        auth: false, // Public search
      },
    },
    {
      method: 'POST',
      path: '/articles/advanced-search',
      handler: 'article.advancedSearch',
      config: {
        auth: false,
      },
    },
  ],
};

// src/api/article/controllers/article.js
module.exports = {
  async customSearch(ctx) {
    const { q, category, tags, minDate } = ctx.query;
    const searchService = strapi.plugin('aacsearch').service('search');

    const filters = {};

    if (category) {
      filters['category.slug'] = category;
    }

    if (tags) {
      filters['tags.name'] = { $in: tags.split(',') };
    }

    if (minDate) {
      filters.publishedAt = { $gte: minDate };
    }

    const results = await searchService.search({
      query: q,
      contentType: 'api::article.article',
      filters,
      limit: 20,
    });

    ctx.body = results;
  },

  async advancedSearch(ctx) {
    const { query, filters, sort, facets } = ctx.request.body;
    const searchService = strapi.plugin('aacsearch').service('search');

    const results = await searchService.search({
      query,
      contentType: 'api::article.article',
      filters,
      sort,
      facets,
      highlight: true,
    });

    ctx.body = results;
  },
};
```

## Frontend Integration

### React Example

```javascript
// components/SearchBar.jsx
import { useState, useEffect } from 'react';

export default function SearchBar() {
  const [query, setQuery] = useState('');
  const [results, setResults] = useState([]);
  const [loading, setLoading] = useState(false);

  useEffect(() => {
    if (query.length < 2) {
      setResults([]);
      return;
    }

    const timer = setTimeout(async () => {
      setLoading(true);

      try {
        const response = await fetch(
          `/api/aacsearch/search?q=${encodeURIComponent(query)}&limit=10`
        );
        const data = await response.json();
        setResults(data.results);
      } catch (error) {
        console.error('Search failed:', error);
      } finally {
        setLoading(false);
      }
    }, 300); // Debounce

    return () => clearTimeout(timer);
  }, [query]);

  return (
    <div className="search-container">
      <input
        type="search"
        value={query}
        onChange={(e) => setQuery(e.target.value)}
        placeholder="Search..."
        className="search-input"
      />

      {loading && <div className="search-loading">Searching...</div>}

      {results.length > 0 && (
        <div className="search-results">
          {results.map((result) => (
            <a
              key={result.id}
              href={result.url}
              className="search-result-item"
            >
              <h3>{result.title}</h3>
              <p>{result.excerpt}</p>
              <span className="result-type">{result.contentType}</span>
            </a>
          ))}
        </div>
      )}
    </div>
  );
}
```

### Vue.js Example

```vue
<!-- components/SearchBar.vue -->
<template>
  <div class="search-container">
    <input
      v-model="query"
      type="search"
      placeholder="Search..."
      class="search-input"
      @input="handleSearch"
    />

    <div v-if="loading" class="search-loading">Searching...</div>

    <div v-if="results.length > 0" class="search-results">
      <a
        v-for="result in results"
        :key="result.id"
        :href="result.url"
        class="search-result-item"
      >
        <h3>{{ result.title }}</h3>
        <p>{{ result.excerpt }}</p>
        <span class="result-type">{{ result.contentType }}</span>
      </a>
    </div>
  </div>
</template>

<script>
export default {
  data() {
    return {
      query: '',
      results: [],
      loading: false,
      debounceTimer: null,
    };
  },
  methods: {
    async handleSearch() {
      if (this.query.length < 2) {
        this.results = [];
        return;
      }

      clearTimeout(this.debounceTimer);

      this.debounceTimer = setTimeout(async () => {
        this.loading = true;

        try {
          const response = await fetch(
            `/api/aacsearch/search?q=${encodeURIComponent(this.query)}&limit=10`
          );
          const data = await response.json();
          this.results = data.results;
        } catch (error) {
          console.error('Search failed:', error);
        } finally {
          this.loading = false;
        }
      }, 300);
    },
  },
};
</script>
```

### Next.js Example

```javascript
// pages/search.js
import { useState } from 'react';

export default function SearchPage({ initialResults }) {
  const [query, setQuery] = useState('');
  const [results, setResults] = useState(initialResults);

  const handleSearch = async (e) => {
    e.preventDefault();

    const response = await fetch(
      `/api/search?q=${encodeURIComponent(query)}`
    );
    const data = await response.json();
    setResults(data.results);
  };

  return (
    <div>
      <form onSubmit={handleSearch}>
        <input
          type="search"
          value={query}
          onChange={(e) => setQuery(e.target.value)}
          placeholder="Search..."
        />
        <button type="submit">Search</button>
      </form>

      <div className="results">
        {results.map((result) => (
          <article key={result.id}>
            <h2>
              <a href={result.url}>{result.title}</a>
            </h2>
            <p>{result.excerpt}</p>
          </article>
        ))}
      </div>
    </div>
  );
}

// API route: pages/api/search.js
export default async function handler(req, res) {
  const { q } = req.query;

  const response = await fetch(
    `${process.env.STRAPI_URL}/api/aacsearch/search?q=${encodeURIComponent(q)}`
  );
  const data = await response.json();

  res.status(200).json(data);
}
```

## Custom Queries

### Filtering

```javascript
// Filter by category
const results = await searchService.search({
  query: 'react',
  filters: {
    'category.slug': 'javascript',
  },
});

// Filter by multiple categories
const results = await searchService.search({
  query: 'tutorial',
  filters: {
    'category.slug': { $in: ['javascript', 'python', 'go'] },
  },
});

// Filter by date range
const results = await searchService.search({
  query: 'news',
  filters: {
    publishedAt: {
      $gte: '2024-01-01',
      $lte: '2024-12-31',
    },
  },
});

// Filter by tags (any match)
const results = await searchService.search({
  query: 'programming',
  filters: {
    'tags.name': { $in: ['beginner', 'tutorial'] },
  },
});

// Complex filters
const results = await searchService.search({
  query: 'advanced',
  filters: {
    $and: [
      { 'category.slug': 'programming' },
      { publishedAt: { $gte: '2024-01-01' } },
      {
        $or: [
          { 'tags.name': { $in: ['advanced', 'expert'] } },
          { featured: true },
        ],
      },
    ],
  },
});
```

### Sorting

```javascript
// Sort by date (newest first)
const results = await searchService.search({
  query: 'javascript',
  sort: { publishedAt: 'desc' },
});

// Sort by multiple fields
const results = await searchService.search({
  query: 'tutorial',
  sort: {
    featured: 'desc',
    publishedAt: 'desc',
  },
});

// Sort by relevance (default)
const results = await searchService.search({
  query: 'react',
  sort: { _score: 'desc' },
});

// Sort by custom field
const results = await searchService.search({
  query: 'product',
  sort: { price: 'asc' },
});
```

### Pagination

```javascript
// Page 1 (first 10 results)
const page1 = await searchService.search({
  query: 'javascript',
  limit: 10,
  offset: 0,
});

// Page 2 (next 10 results)
const page2 = await searchService.search({
  query: 'javascript',
  limit: 10,
  offset: 10,
});

// Helper function for pagination
async function searchWithPagination(query, page = 1, perPage = 10) {
  const offset = (page - 1) * perPage;

  const results = await searchService.search({
    query,
    limit: perPage,
    offset,
  });

  return {
    results: results.results,
    pagination: {
      page,
      perPage,
      total: results.total,
      totalPages: Math.ceil(results.total / perPage),
      hasNext: offset + perPage < results.total,
      hasPrev: page > 1,
    },
  };
}
```

### Faceted Search

```javascript
// Get facets (aggregations)
const results = await searchService.search({
  query: 'programming',
  facets: {
    category: {
      field: 'category.name',
      size: 10,
    },
    tags: {
      field: 'tags.name',
      size: 20,
    },
    year: {
      field: 'publishedAt',
      interval: 'year',
    },
  },
});

// Response includes facets
/*
{
  results: [...],
  facets: {
    category: [
      { value: 'JavaScript', count: 42 },
      { value: 'Python', count: 38 },
      { value: 'Go', count: 15 }
    ],
    tags: [
      { value: 'tutorial', count: 67 },
      { value: 'beginner', count: 45 }
    ],
    year: [
      { value: '2024', count: 89 },
      { value: '2023', count: 156 }
    ]
  }
}
*/
```

### Highlighting

```javascript
// Enable result highlighting
const results = await searchService.search({
  query: 'react hooks',
  highlight: {
    fields: ['title', 'content'],
    preTag: '<mark>',
    postTag: '</mark>',
    fragmentSize: 150,
  },
});

// Results include highlighted snippets
/*
{
  id: 1,
  title: "Introduction to React",
  content: "...",
  highlight: {
    title: "Introduction to <mark>React</mark>",
    content: "Learn how to use <mark>React</mark> <mark>hooks</mark> in your..."
  }
}
*/
```

## Advanced Features

### Autocomplete

```javascript
// Get autocomplete suggestions
const suggestions = await searchService.autocomplete({
  query: 'java',
  limit: 5,
  contentType: 'api::article.article',
});

// Response
/*
{
  suggestions: [
    { text: 'javascript', count: 42 },
    { text: 'java tutorial', count: 28 },
    { text: 'java vs javascript', count: 15 }
  ]
}
*/

// Frontend implementation
async function getAutocomplete(query) {
  if (query.length < 2) return [];

  const response = await fetch(
    `/api/aacsearch/autocomplete?q=${encodeURIComponent(query)}`
  );
  const data = await response.json();

  return data.suggestions;
}
```

### Similar Content

```javascript
// Find similar articles
const similar = await searchService.findSimilar({
  contentType: 'api::article.article',
  id: 123,
  limit: 5,
  fields: ['title', 'content', 'tags'],
});

// API endpoint
// src/api/article/controllers/article.js
module.exports = {
  async findSimilar(ctx) {
    const { id } = ctx.params;
    const searchService = strapi.plugin('aacsearch').service('search');

    const similar = await searchService.findSimilar({
      contentType: 'api::article.article',
      id: parseInt(id),
      limit: 5,
    });

    ctx.body = similar;
  },
};
```

### Multi-Search

```javascript
// Search across multiple content types
const results = await searchService.multiSearch([
  {
    index: 'articles',
    query: 'javascript',
    limit: 5,
  },
  {
    index: 'tutorials',
    query: 'javascript',
    limit: 5,
  },
  {
    index: 'videos',
    query: 'javascript',
    limit: 3,
  },
]);

// Response
/*
{
  results: {
    articles: [...],
    tutorials: [...],
    videos: [...]
  },
  total: {
    articles: 42,
    tutorials: 28,
    videos: 15
  }
}
*/
```

### Geospatial Search

```javascript
// Search with location filter
const results = await searchService.search({
  query: 'coffee shop',
  filters: {
    location: {
      $near: {
        lat: 40.7128,
        lon: -74.0060,
        distance: '5km',
      },
    },
  },
  sort: {
    _distance: 'asc', // Sort by distance
  },
});
```

## Examples

### Complete Search Page

```javascript
// pages/search.js
import { useState, useEffect } from 'react';

export default function SearchPage() {
  const [query, setQuery] = useState('');
  const [results, setResults] = useState([]);
  const [facets, setFacets] = useState({});
  const [filters, setFilters] = useState({});
  const [loading, setLoading] = useState(false);
  const [page, setPage] = useState(1);

  useEffect(() => {
    performSearch();
  }, [query, filters, page]);

  async function performSearch() {
    if (!query) return;

    setLoading(true);

    try {
      const params = new URLSearchParams({
        q: query,
        page,
        limit: 20,
        ...filters,
      });

      const response = await fetch(`/api/search?${params}`);
      const data = await response.json();

      setResults(data.results);
      setFacets(data.facets);
    } catch (error) {
      console.error('Search failed:', error);
    } finally {
      setLoading(false);
    }
  }

  function handleFilterChange(facet, value) {
    setFilters({
      ...filters,
      [facet]: value,
    });
    setPage(1); // Reset to first page
  }

  return (
    <div className="search-page">
      {/* Search Bar */}
      <div className="search-bar">
        <input
          type="search"
          value={query}
          onChange={(e) => setQuery(e.target.value)}
          placeholder="Search..."
        />
      </div>

      <div className="search-layout">
        {/* Filters Sidebar */}
        <aside className="filters">
          <h3>Filters</h3>

          {facets.category && (
            <div className="filter-group">
              <h4>Category</h4>
              {facets.category.map((item) => (
                <label key={item.value}>
                  <input
                    type="checkbox"
                    checked={filters.category === item.value}
                    onChange={() =>
                      handleFilterChange('category', item.value)
                    }
                  />
                  {item.value} ({item.count})
                </label>
              ))}
            </div>
          )}
        </aside>

        {/* Results */}
        <main className="results">
          {loading && <div>Loading...</div>}

          {results.map((result) => (
            <article key={result.id} className="result-item">
              <h2>
                <a href={result.url}>{result.title}</a>
              </h2>
              <p
                dangerouslySetInnerHTML={{
                  __html: result.highlight?.content || result.excerpt,
                }}
              />
              <div className="result-meta">
                <span>{result.contentType}</span>
                <span>{new Date(result.publishedAt).toLocaleDateString()}</span>
              </div>
            </article>
          ))}

          {/* Pagination */}
          <div className="pagination">
            <button
              disabled={page === 1}
              onClick={() => setPage(page - 1)}
            >
              Previous
            </button>
            <span>Page {page}</span>
            <button onClick={() => setPage(page + 1)}>Next</button>
          </div>
        </main>
      </div>
    </div>
  );
}
```

### GraphQL Integration

```graphql
# schema.graphql
type Query {
  search(
    query: String!
    limit: Int
    offset: Int
    contentType: String
    filters: JSON
  ): SearchResults
}

type SearchResults {
  results: [SearchResult!]!
  total: Int!
  took: Int!
}

type SearchResult {
  id: ID!
  title: String!
  content: String
  excerpt: String
  contentType: String!
  url: String!
  score: Float!
}
```

```javascript
// src/plugins/graphql/resolvers.js
module.exports = {
  Query: {
    search: async (_, { query, limit, offset, contentType, filters }, context) => {
      const searchService = strapi.plugin('aacsearch').service('search');

      return await searchService.search({
        query,
        limit: limit || 10,
        offset: offset || 0,
        contentType,
        filters,
      });
    },
  },
};
```

## Best Practices

1. **Debounce User Input**
   - Prevent excessive API calls
   - Wait 300-500ms after typing stops

2. **Cache Results**
   - Cache search results client-side
   - Use SWR or React Query for data fetching

3. **Handle Errors Gracefully**
   - Show user-friendly error messages
   - Implement fallback search

4. **Optimize Performance**
   - Limit result size
   - Use pagination
   - Request only needed fields

5. **Track Analytics**
   - Log search queries
   - Track result clicks
   - Monitor popular searches

## Next Steps

- [Webhook Configuration](./webhooks.md) for real-time sync
- [Content Types Setup](./content-types.md) for indexing configuration
- [Frontend Examples](https://github.com/aacsearch/examples/strapi)

## Resources

- [Strapi API Documentation](https://docs.strapi.io/developer-docs/latest/developer-resources/database-apis-reference/rest-api.html)
- [AACSearch API Reference](../../api/rest/search.md)
- [Example Projects](https://github.com/aacsearch/examples)
