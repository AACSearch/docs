# Nuxt.js Integration

Complete guide for integrating search functionality into Nuxt 3 applications with server-side rendering, auto-imports, and deployment strategies.

## Table of Contents

- [Installation](#installation)
- [Nuxt 3 Module Setup](#nuxt-3-module-setup)
- [Server-Side Rendering](#server-side-rendering)
- [Auto-Imports](#auto-imports)
- [Composables in Nuxt](#composables-in-nuxt)
- [API Routes](#api-routes)
- [Deployment](#deployment)
- [Examples](#examples)

## Installation

Install the Nuxt module for seamless integration:

```bash
npm install @your-package/nuxt-search
# or
yarn add @your-package/nuxt-search
# or
pnpm add @your-package/nuxt-search
```

## Nuxt 3 Module Setup

### Basic Configuration

Add the module to your `nuxt.config.ts`:

```typescript
// nuxt.config.ts
export default defineNuxtConfig({
  modules: [
    '@your-package/nuxt-search'
  ],

  search: {
    // API endpoint
    endpoint: '/api/search',

    // Enable server-side rendering
    ssr: true,

    // Auto-import components
    autoImport: true,

    // Default debounce delay
    debounce: 300,

    // Analytics configuration
    analytics: {
      enabled: true,
      endpoint: '/api/analytics'
    }
  }
})
```

### Advanced Configuration

```typescript
// nuxt.config.ts
export default defineNuxtConfig({
  modules: [
    '@your-package/nuxt-search'
  ],

  search: {
    // API configuration
    endpoint: process.env.SEARCH_API_URL || '/api/search',
    apiKey: process.env.SEARCH_API_KEY,

    // SSR settings
    ssr: {
      enabled: true,
      // Hydrate search results
      hydrate: true,
      // Cache search results on server
      cache: {
        enabled: true,
        ttl: 300 // 5 minutes
      }
    },

    // Auto-import configuration
    autoImport: {
      components: true,
      composables: true,
      utils: true
    },

    // Search behavior
    behavior: {
      debounce: 300,
      minLength: 2,
      maxResults: 50,
      highlightMatches: true
    },

    // Analytics
    analytics: {
      enabled: true,
      endpoint: '/api/analytics',
      trackSearches: true,
      trackClicks: true,
      trackConversions: true
    },

    // Filters
    filters: {
      persistToUrl: true,
      syncWithRouter: true
    },

    // UI configuration
    ui: {
      theme: 'light',
      customStyles: false
    }
  },

  // Runtime config for client-side access
  runtimeConfig: {
    // Server-side only
    searchApiKey: process.env.SEARCH_API_KEY,

    // Public (exposed to client)
    public: {
      searchEndpoint: process.env.SEARCH_API_URL || '/api/search'
    }
  }
})
```

## Server-Side Rendering

### Basic SSR Search Page

```vue
<!-- pages/search.vue -->
<template>
  <div class="search-page">
    <h1>Search</h1>

    <SearchBox
      v-model="query"
      placeholder="Search documentation..."
      @search="handleSearch"
    />

    <SearchFilters
      v-model="filters"
      :categories="categories"
      @update="handleFilterUpdate"
    />

    <SearchResults
      :results="results"
      :loading="pending"
      :error="error"
      @select="handleResultSelect"
    >
      <template #result="{ result }">
        <NuxtLink :to="result.url" class="result-item">
          <h3>{{ result.title }}</h3>
          <p>{{ result.description }}</p>
        </NuxtLink>
      </template>
    </SearchResults>

    <SearchPagination
      v-model:page="page"
      :total="totalResults"
      :per-page="perPage"
    />
  </div>
</template>

<script setup>
definePageMeta({
  title: 'Search',
  description: 'Search through our documentation'
})

const route = useRoute()
const router = useRouter()

// Reactive state from URL query params
const query = ref(route.query.q || '')
const page = ref(Number(route.query.page) || 1)
const filters = ref({
  category: route.query.category || null,
  tags: route.query.tags?.split(',') || []
})

const perPage = 20

// Use Nuxt's useFetch for SSR
const { data, pending, error, refresh } = await useFetch('/api/search', {
  query: computed(() => ({
    q: query.value,
    page: page.value,
    perPage: perPage,
    category: filters.value.category,
    tags: filters.value.tags.join(',')
  })),
  // Only fetch on server if query exists
  server: !!query.value,
  // Lazy load on client
  lazy: !query.value,
  // Watch for changes
  watch: [query, page, filters]
})

const results = computed(() => data.value?.results || [])
const totalResults = computed(() => data.value?.total || 0)
const categories = computed(() => data.value?.categories || [])

// Sync with URL
watch([query, page, filters], () => {
  router.push({
    query: {
      q: query.value || undefined,
      page: page.value > 1 ? page.value : undefined,
      category: filters.value.category || undefined,
      tags: filters.value.tags.length ? filters.value.tags.join(',') : undefined
    }
  })
})

const handleSearch = () => {
  page.value = 1
  refresh()
}

const handleFilterUpdate = () => {
  page.value = 1
  refresh()
}

const handleResultSelect = (result) => {
  // Track analytics
  if (process.client) {
    trackClick({
      query: query.value,
      resultId: result.id,
      position: results.value.indexOf(result) + 1
    })
  }

  // Navigate
  router.push(result.url)
}

// SEO meta tags
useHead({
  title: computed(() =>
    query.value
      ? `Search results for "${query.value}"`
      : 'Search'
  ),
  meta: [
    {
      name: 'description',
      content: computed(() =>
        query.value
          ? `Search results for "${query.value}" - Found ${totalResults.value} results`
          : 'Search through our documentation'
      )
    },
    {
      name: 'robots',
      content: 'noindex' // Prevent indexing of search results
    }
  ]
})
</script>
```

### Server-Side Search with useAsyncData

```vue
<template>
  <div class="search-page">
    <SearchBox v-model="searchQuery" @search="performSearch" />

    <div v-if="pending">Loading...</div>
    <div v-else-if="error">Error: {{ error.message }}</div>
    <div v-else>
      <SearchResults :results="searchData.results" />
    </div>
  </div>
</template>

<script setup>
const searchQuery = ref('')
const searchParams = computed(() => ({
  q: searchQuery.value,
  limit: 20
}))

// useAsyncData for more control over fetching
const { data: searchData, pending, error, refresh } = await useAsyncData(
  'search-results',
  () => $fetch('/api/search', {
    params: searchParams.value
  }),
  {
    // Only fetch on server if query exists
    server: !!searchQuery.value,
    // Transform data
    transform: (data) => ({
      results: data.hits,
      total: data.count
    }),
    // Watch dependencies
    watch: [searchQuery]
  }
)

const performSearch = () => {
  refresh()
}
</script>
```

### Hybrid Rendering

```typescript
// nuxt.config.ts
export default defineNuxtConfig({
  routeRules: {
    // Static generation for search page
    '/search': { prerender: true },

    // SWR for dynamic search results
    '/api/search': { swr: 3600 },

    // ISR for popular searches
    '/search/popular': { isr: 600 }
  }
})
```

## Auto-Imports

The Nuxt module automatically imports components, composables, and utilities.

### Auto-Imported Components

```vue
<template>
  <div>
    <!-- No import needed! -->
    <SearchBox v-model="query" />
    <SearchResults :results="results" />
    <SearchFilters v-model="filters" />
    <SearchPagination v-model:page="page" :total="total" />
  </div>
</template>

<script setup>
// All components are auto-imported
const query = ref('')
const results = ref([])
const filters = ref({})
const page = ref(1)
const total = ref(0)
</script>
```

### Auto-Imported Composables

```vue
<template>
  <div>
    <input v-model="query" @input="handleInput" />
    <div v-for="result in results" :key="result.id">
      {{ result.title }}
    </div>
  </div>
</template>

<script setup>
// Composables are auto-imported
const {
  query,
  results,
  isLoading,
  search
} = useSearch()

const handleInput = () => {
  if (query.value.length >= 2) {
    search(query.value)
  }
}
</script>
```

### Custom Auto-Imports

```typescript
// nuxt.config.ts
export default defineNuxtConfig({
  search: {
    autoImport: {
      // Import specific components
      components: [
        'SearchBox',
        'SearchResults',
        'SearchFilters'
      ],

      // Import specific composables
      composables: [
        'useSearch',
        'useFilters',
        'useAnalytics'
      ]
    }
  },

  // Or disable auto-imports
  imports: {
    autoImport: false
  }
})
```

## Composables in Nuxt

### Using Search Composables

```vue
<template>
  <div class="search-container">
    <SearchBox
      v-model="query"
      :loading="isSearching"
      @search="performSearch"
    />

    <SearchResults
      :results="searchResults"
      :error="searchError"
      @select="navigateToResult"
    />
  </div>
</template>

<script setup>
// Use composable with Nuxt-specific features
const {
  query,
  results: searchResults,
  isLoading: isSearching,
  error: searchError,
  search
} = useSearch({
  // Use Nuxt runtime config
  endpoint: useRuntimeConfig().public.searchEndpoint,

  // Use Nuxt's $fetch
  fetchFn: async (query, options) => {
    return await $fetch('/api/search', {
      query: { q: query, ...options }
    })
  },

  // Integrate with Nuxt router
  onSuccess: (data) => {
    // Update URL with search query
    const router = useRouter()
    router.push({
      query: { q: query.value }
    })
  }
})

const performSearch = async (searchQuery) => {
  await search(searchQuery)
}

const navigateToResult = (result) => {
  navigateTo(result.url)
}
</script>
```

### Server-Side Composables

```typescript
// server/utils/search.ts
export const useServerSearch = () => {
  const config = useRuntimeConfig()

  const search = async (query: string, options = {}) => {
    try {
      const response = await $fetch(config.searchEndpoint, {
        params: {
          q: query,
          apiKey: config.searchApiKey,
          ...options
        }
      })

      return response
    } catch (error) {
      console.error('Server search error:', error)
      throw error
    }
  }

  return {
    search
  }
}
```

```typescript
// server/api/search.ts
export default defineEventHandler(async (event) => {
  const query = getQuery(event)
  const { search } = useServerSearch()

  try {
    const results = await search(query.q as string, {
      page: query.page,
      limit: query.limit
    })

    return results
  } catch (error) {
    throw createError({
      statusCode: 500,
      message: 'Search failed'
    })
  }
})
```

## API Routes

### Basic Search API Route

```typescript
// server/api/search.get.ts
export default defineEventHandler(async (event) => {
  const query = getQuery(event)

  // Validate query
  if (!query.q || typeof query.q !== 'string') {
    throw createError({
      statusCode: 400,
      message: 'Query parameter is required'
    })
  }

  // Perform search
  try {
    const results = await performSearch(query.q, {
      page: Number(query.page) || 1,
      limit: Number(query.limit) || 20,
      filters: query.filters
    })

    return {
      results: results.hits,
      total: results.count,
      page: results.page
    }
  } catch (error) {
    throw createError({
      statusCode: 500,
      message: 'Search failed'
    })
  }
})
```

### Advanced API with Caching

```typescript
// server/api/search.ts
import { createError, defineEventHandler, getQuery } from 'h3'

// Cache storage
const cache = new Map()
const CACHE_TTL = 5 * 60 * 1000 // 5 minutes

export default defineEventHandler(async (event) => {
  const query = getQuery(event)
  const config = useRuntimeConfig()

  // Build cache key
  const cacheKey = JSON.stringify(query)

  // Check cache
  if (cache.has(cacheKey)) {
    const cached = cache.get(cacheKey)
    if (Date.now() - cached.timestamp < CACHE_TTL) {
      // Add cache header
      setHeader(event, 'X-Cache', 'HIT')
      return cached.data
    }
    cache.delete(cacheKey)
  }

  setHeader(event, 'X-Cache', 'MISS')

  try {
    // Perform search
    const response = await $fetch(config.searchEndpoint, {
      params: {
        q: query.q,
        apiKey: config.searchApiKey,
        page: query.page || 1,
        limit: query.limit || 20,
        category: query.category,
        tags: query.tags
      },
      // Add timeout
      timeout: 10000
    })

    // Transform response
    const data = {
      results: response.hits.map((hit: any) => ({
        id: hit.id,
        title: hit.title,
        description: hit.description,
        url: hit.url,
        category: hit.category,
        tags: hit.tags,
        score: hit.score
      })),
      total: response.count,
      page: Number(query.page) || 1,
      categories: response.facets?.category || []
    }

    // Cache result
    cache.set(cacheKey, {
      data,
      timestamp: Date.now()
    })

    return data
  } catch (error: any) {
    console.error('Search API error:', error)

    throw createError({
      statusCode: error.statusCode || 500,
      message: error.message || 'Search request failed'
    })
  }
})
```

### Analytics API Route

```typescript
// server/api/analytics.post.ts
export default defineEventHandler(async (event) => {
  const body = await readBody(event)
  const config = useRuntimeConfig()

  // Validate analytics data
  if (!body.event || !body.data) {
    throw createError({
      statusCode: 400,
      message: 'Invalid analytics data'
    })
  }

  try {
    // Send to analytics service
    await $fetch(config.analyticsEndpoint, {
      method: 'POST',
      headers: {
        'Authorization': `Bearer ${config.analyticsKey}`,
        'Content-Type': 'application/json'
      },
      body: {
        event: body.event,
        data: {
          ...body.data,
          timestamp: Date.now(),
          userAgent: getHeader(event, 'user-agent'),
          ip: getHeader(event, 'x-forwarded-for') || event.node.req.socket.remoteAddress
        }
      }
    })

    return { success: true }
  } catch (error) {
    console.error('Analytics error:', error)
    // Don't throw error for analytics
    return { success: false }
  }
})
```

## Deployment

### Vercel Deployment

```typescript
// nuxt.config.ts
export default defineNuxtConfig({
  nitro: {
    preset: 'vercel',

    // Environment variables
    runtimeConfig: {
      searchApiKey: process.env.SEARCH_API_KEY
    },

    // Route rules for Vercel
    routeRules: {
      '/api/search': {
        cache: {
          maxAge: 60 * 5 // 5 minutes
        }
      }
    }
  }
})
```

```json
// vercel.json
{
  "buildCommand": "npm run build",
  "devCommand": "npm run dev",
  "installCommand": "npm install",
  "framework": "nuxtjs",
  "env": {
    "SEARCH_API_URL": "@search-api-url",
    "SEARCH_API_KEY": "@search-api-key"
  }
}
```

### Netlify Deployment

```typescript
// nuxt.config.ts
export default defineNuxtConfig({
  nitro: {
    preset: 'netlify',

    // Netlify-specific configuration
    netlify: {
      // Enable Netlify Edge Functions
      edge: true
    }
  }
})
```

```toml
# netlify.toml
[build]
  command = "npm run build"
  publish = ".output/public"

[build.environment]
  NODE_VERSION = "18"

[[redirects]]
  from = "/api/*"
  to = "/.netlify/functions/:splat"
  status = 200

[context.production.environment]
  SEARCH_API_URL = "https://api.example.com/search"
```

### Docker Deployment

```dockerfile
# Dockerfile
FROM node:18-alpine AS builder

WORKDIR /app

# Install dependencies
COPY package*.json ./
RUN npm ci

# Copy source
COPY . .

# Build application
RUN npm run build

# Production image
FROM node:18-alpine

WORKDIR /app

# Copy built application
COPY --from=builder /app/.output /app/.output

# Expose port
EXPOSE 3000

# Set environment
ENV NUXT_HOST=0.0.0.0
ENV NUXT_PORT=3000

# Start application
CMD ["node", ".output/server/index.mjs"]
```

```yaml
# docker-compose.yml
version: '3.8'

services:
  nuxt-app:
    build: .
    ports:
      - "3000:3000"
    environment:
      - NODE_ENV=production
      - SEARCH_API_URL=${SEARCH_API_URL}
      - SEARCH_API_KEY=${SEARCH_API_KEY}
    restart: unless-stopped
```

### Environment Variables

```bash
# .env.example
# API Configuration
SEARCH_API_URL=https://api.example.com/search
SEARCH_API_KEY=your_api_key_here

# Analytics
ANALYTICS_ENDPOINT=https://analytics.example.com
ANALYTICS_KEY=your_analytics_key

# Cache
CACHE_TTL=300

# Node Environment
NODE_ENV=production
```

## Examples

### Full Search Application

```vue
<!-- app.vue -->
<template>
  <div id="app">
    <NuxtLayout>
      <NuxtPage />
    </NuxtLayout>
  </div>
</template>

<script setup>
useHead({
  titleTemplate: (title) => title ? `${title} - My App` : 'My App',
  meta: [
    { name: 'viewport', content: 'width=device-width, initial-scale=1' }
  ],
  link: [
    { rel: 'icon', type: 'image/x-icon', href: '/favicon.ico' }
  ]
})
</script>
```

```vue
<!-- layouts/default.vue -->
<template>
  <div class="layout">
    <header class="header">
      <NuxtLink to="/" class="logo">
        <h1>My App</h1>
      </NuxtLink>

      <nav class="nav">
        <NuxtLink to="/search">Search</NuxtLink>
        <NuxtLink to="/docs">Docs</NuxtLink>
      </nav>

      <div class="search-box">
        <SearchBox
          v-model="globalSearch"
          placeholder="Quick search..."
          @search="handleQuickSearch"
        />
      </div>
    </header>

    <main class="main">
      <slot />
    </main>

    <footer class="footer">
      <p>&copy; 2024 My App</p>
    </footer>
  </div>
</template>

<script setup>
const router = useRouter()
const globalSearch = ref('')

const handleQuickSearch = (query) => {
  router.push({
    path: '/search',
    query: { q: query }
  })
}
</script>
```

```vue
<!-- pages/index.vue -->
<template>
  <div class="home">
    <h1>Welcome</h1>

    <div class="search-hero">
      <SearchBox
        v-model="query"
        placeholder="Search documentation..."
        size="large"
        @search="handleSearch"
      />
    </div>

    <div class="popular-searches">
      <h2>Popular Searches</h2>
      <div class="tags">
        <button
          v-for="tag in popularSearches"
          :key="tag"
          @click="searchTag(tag)"
        >
          {{ tag }}
        </button>
      </div>
    </div>
  </div>
</template>

<script setup>
const router = useRouter()
const query = ref('')

const popularSearches = ref([
  'Getting Started',
  'API Reference',
  'Vue Components',
  'TypeScript'
])

const handleSearch = (searchQuery) => {
  router.push({
    path: '/search',
    query: { q: searchQuery }
  })
}

const searchTag = (tag) => {
  router.push({
    path: '/search',
    query: { q: tag }
  })
}

definePageMeta({
  layout: 'default'
})

useHead({
  title: 'Home',
  meta: [
    { name: 'description', content: 'Search through our documentation' }
  ]
})
</script>
```

## See Also

- [Vue Components](../vue/components.md)
- [Vue Composables](../vue/composables.md)
- [API Reference](/api/reference.md)
- [Nuxt Documentation](https://nuxt.com)
