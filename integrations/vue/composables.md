# Vue Composables

Reusable composition functions for Vue 3 applications. These composables provide reactive search functionality, filters, analytics, and more.

## Table of Contents

- [Installation](#installation)
- [useSearch Composable](#usesearch-composable)
- [useFilters Composable](#usefilters-composable)
- [useAnalytics Composable](#useanalytics-composable)
- [usePagination Composable](#usepagination-composable)
- [useDebounce Composable](#usedebounce-composable)
- [useInfiniteScroll Composable](#useinfinitescroll-composable)
- [Custom Composables](#custom-composables)

## Installation

```bash
npm install @your-package/vue-search
# or
yarn add @your-package/vue-search
```

## useSearch Composable

The primary composable for implementing search functionality with reactive state management.

### Basic Usage

```javascript
import { useSearch } from '@your-package/vue-search/composables'

export default {
  setup() {
    const { query, results, isLoading, error, search, reset } = useSearch()

    return {
      query,
      results,
      isLoading,
      error,
      search,
      reset
    }
  }
}
```

### With Options

```javascript
import { ref } from 'vue'
import { useSearch } from '@your-package/vue-search/composables'

export default {
  setup() {
    const {
      query,
      results,
      isLoading,
      error,
      totalResults,
      search,
      reset,
      abort
    } = useSearch({
      // API endpoint
      endpoint: '/api/search',

      // Initial query
      initialQuery: '',

      // Auto search on mount
      immediate: false,

      // Debounce delay in ms
      debounce: 300,

      // Minimum query length
      minLength: 2,

      // Transform function for results
      transform: (data) => {
        return {
          results: data.hits,
          total: data.count
        }
      },

      // Success callback
      onSuccess: (data) => {
        console.log('Search successful:', data)
      },

      // Error callback
      onError: (error) => {
        console.error('Search failed:', error)
      },

      // Custom fetch function
      fetchFn: async (query, options) => {
        const response = await fetch(`/api/search?q=${query}`)
        return response.json()
      }
    })

    return {
      query,
      results,
      isLoading,
      error,
      totalResults,
      search,
      reset,
      abort
    }
  }
}
```

### Advanced Example

```vue
<template>
  <div class="search-container">
    <input
      v-model="searchQuery"
      type="text"
      placeholder="Search..."
      @input="handleInput"
    />

    <div v-if="isSearching" class="loading">
      Searching...
    </div>

    <div v-if="searchError" class="error">
      {{ searchError.message }}
    </div>

    <div v-if="searchResults.length > 0" class="results">
      <div v-for="result in searchResults" :key="result.id" class="result">
        <h3>{{ result.title }}</h3>
        <p>{{ result.description }}</p>
      </div>

      <div class="results-footer">
        Showing {{ searchResults.length }} of {{ totalResults }} results
      </div>
    </div>

    <div v-else-if="searchQuery && !isSearching" class="empty">
      No results found
    </div>

    <div class="actions">
      <button @click="clearSearch" :disabled="!searchQuery">
        Clear
      </button>
      <button @click="abortSearch" :disabled="!isSearching">
        Cancel
      </button>
      <button @click="exportResults" :disabled="searchResults.length === 0">
        Export
      </button>
    </div>
  </div>
</template>

<script setup>
import { ref, watch } from 'vue'
import { useSearch } from '@your-package/vue-search/composables'

const {
  query: searchQuery,
  results: searchResults,
  isLoading: isSearching,
  error: searchError,
  totalResults,
  search,
  reset: clearSearch,
  abort: abortSearch
} = useSearch({
  endpoint: '/api/search',
  debounce: 500,
  minLength: 3,
  onSuccess: (data) => {
    console.log(`Found ${data.total} results`)
  },
  onError: (error) => {
    console.error('Search error:', error)
  }
})

// Watch query changes
watch(searchQuery, (newQuery) => {
  if (newQuery.length >= 3) {
    search(newQuery)
  }
})

const handleInput = (event) => {
  searchQuery.value = event.target.value
}

const exportResults = () => {
  const csv = searchResults.value
    .map(r => `"${r.title}","${r.url}"`)
    .join('\n')

  const blob = new Blob([csv], { type: 'text/csv' })
  const url = URL.createObjectURL(blob)
  const a = document.createElement('a')
  a.href = url
  a.download = 'search-results.csv'
  a.click()
}
</script>
```

### API Reference

#### Returned State

| Property | Type | Description |
|----------|------|-------------|
| `query` | `Ref<string>` | Current search query |
| `results` | `Ref<Array>` | Search results array |
| `isLoading` | `Ref<boolean>` | Loading state |
| `error` | `Ref<Error | null>` | Error object if any |
| `totalResults` | `Ref<number>` | Total number of results |

#### Returned Methods

| Method | Signature | Description |
|--------|-----------|-------------|
| `search` | `(query: string, options?: object) => Promise<void>` | Perform search |
| `reset` | `() => void` | Reset all state |
| `abort` | `() => void` | Abort current search |

## useFilters Composable

Manage search filters with reactive state.

### Basic Usage

```javascript
import { useFilters } from '@your-package/vue-search/composables'

export default {
  setup() {
    const {
      filters,
      activeFilters,
      setFilter,
      removeFilter,
      clearFilters,
      hasFilters
    } = useFilters()

    return {
      filters,
      activeFilters,
      setFilter,
      removeFilter,
      clearFilters,
      hasFilters
    }
  }
}
```

### With Initial Filters

```vue
<template>
  <div class="filters">
    <div class="filter-group">
      <label>Category</label>
      <select @change="updateCategory">
        <option value="">All</option>
        <option
          v-for="cat in categories"
          :key="cat"
          :value="cat"
          :selected="filters.category === cat"
        >
          {{ cat }}
        </option>
      </select>
    </div>

    <div class="filter-group">
      <label>Tags</label>
      <div class="tag-list">
        <label v-for="tag in availableTags" :key="tag">
          <input
            type="checkbox"
            :checked="filters.tags.includes(tag)"
            @change="toggleTag(tag)"
          />
          {{ tag }}
        </label>
      </div>
    </div>

    <div class="filter-group">
      <label>Sort By</label>
      <select v-model="filters.sortBy">
        <option value="relevance">Relevance</option>
        <option value="date">Date</option>
        <option value="title">Title</option>
      </select>
    </div>

    <div class="filter-group">
      <label>Date Range</label>
      <input type="date" v-model="filters.dateFrom" />
      <input type="date" v-model="filters.dateTo" />
    </div>

    <div class="active-filters">
      <h4>Active Filters ({{ activeFilterCount }})</h4>
      <button
        v-for="filter in activeFilters"
        :key="filter.key"
        @click="removeFilter(filter.key)"
        class="filter-tag"
      >
        {{ filter.label }}: {{ filter.value }}
        <span class="remove">×</span>
      </button>
    </div>

    <div class="filter-actions">
      <button @click="applyFilters" class="btn-primary">
        Apply Filters
      </button>
      <button @click="clearAllFilters" :disabled="!hasFilters">
        Clear All
      </button>
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'
import { useFilters } from '@your-package/vue-search/composables'

const emit = defineEmits(['update'])

const {
  filters,
  activeFilters,
  setFilter,
  removeFilter,
  clearFilters,
  hasFilters,
  toQueryString
} = useFilters({
  // Initial filters
  initialFilters: {
    category: '',
    tags: [],
    sortBy: 'relevance',
    dateFrom: null,
    dateTo: null
  },

  // Persist to URL query params
  persist: true,

  // Callback on filter change
  onChange: (filters) => {
    console.log('Filters changed:', filters)
    emit('update', filters)
  }
})

const categories = ref([
  'Documentation',
  'API Reference',
  'Tutorials',
  'Blog Posts'
])

const availableTags = ref([
  'vue',
  'javascript',
  'typescript',
  'frontend'
])

const activeFilterCount = computed(() => activeFilters.value.length)

const updateCategory = (event) => {
  setFilter('category', event.target.value)
}

const toggleTag = (tag) => {
  const currentTags = filters.value.tags || []
  if (currentTags.includes(tag)) {
    setFilter('tags', currentTags.filter(t => t !== tag))
  } else {
    setFilter('tags', [...currentTags, tag])
  }
}

const applyFilters = () => {
  emit('update', filters.value)
}

const clearAllFilters = () => {
  clearFilters()
  emit('update', filters.value)
}
</script>
```

### API Reference

#### Returned State

| Property | Type | Description |
|----------|------|-------------|
| `filters` | `Ref<object>` | Current filter values |
| `activeFilters` | `ComputedRef<Array>` | Array of active filters |
| `hasFilters` | `ComputedRef<boolean>` | Whether any filters are active |

#### Returned Methods

| Method | Signature | Description |
|--------|-----------|-------------|
| `setFilter` | `(key: string, value: any) => void` | Set a filter value |
| `removeFilter` | `(key: string) => void` | Remove a filter |
| `clearFilters` | `() => void` | Clear all filters |
| `toQueryString` | `() => string` | Convert to URL query string |

## useAnalytics Composable

Track search analytics and user behavior.

### Basic Usage

```javascript
import { useAnalytics } from '@your-package/vue-search/composables'

export default {
  setup() {
    const {
      trackSearch,
      trackClick,
      trackConversion,
      getAnalytics
    } = useAnalytics()

    return {
      trackSearch,
      trackClick,
      trackConversion,
      getAnalytics
    }
  }
}
```

### Complete Example

```vue
<template>
  <div class="search-with-analytics">
    <SearchBox
      v-model="query"
      @search="handleSearch"
    />

    <SearchResults
      :results="results"
      @select="handleResultClick"
    />

    <div v-if="showAnalytics" class="analytics-panel">
      <h3>Search Analytics</h3>

      <div class="stat">
        <label>Total Searches</label>
        <span>{{ analytics.totalSearches }}</span>
      </div>

      <div class="stat">
        <label>Total Clicks</label>
        <span>{{ analytics.totalClicks }}</span>
      </div>

      <div class="stat">
        <label>Click-through Rate</label>
        <span>{{ analytics.clickThroughRate }}%</span>
      </div>

      <div class="stat">
        <label>Avg. Results per Search</label>
        <span>{{ analytics.avgResults }}</span>
      </div>

      <div class="popular-queries">
        <h4>Popular Queries</h4>
        <ul>
          <li v-for="q in analytics.topQueries" :key="q.query">
            {{ q.query }} ({{ q.count }})
          </li>
        </ul>
      </div>

      <button @click="exportAnalytics">
        Export Analytics
      </button>
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'
import { useSearch } from '@your-package/vue-search/composables'
import { useAnalytics } from '@your-package/vue-search/composables'

const query = ref('')
const results = ref([])
const showAnalytics = ref(false)

const {
  trackSearch,
  trackClick,
  trackConversion,
  trackNoResults,
  getAnalytics,
  exportData
} = useAnalytics({
  // API endpoint for analytics
  endpoint: '/api/analytics',

  // Enable local storage
  storage: true,

  // Send analytics in batches
  batchSize: 10,

  // Flush interval (ms)
  flushInterval: 30000,

  // Track additional data
  enhanceEvent: (event) => ({
    ...event,
    sessionId: getSessionId(),
    userId: getUserId(),
    timestamp: Date.now()
  })
})

const analytics = computed(() => getAnalytics())

const handleSearch = async (searchQuery) => {
  const startTime = Date.now()

  // Track search start
  trackSearch({
    query: searchQuery,
    timestamp: startTime
  })

  try {
    const response = await fetch(`/api/search?q=${searchQuery}`)
    const data = await response.json()

    results.value = data.results

    // Track search completion
    trackSearch({
      query: searchQuery,
      resultsCount: data.results.length,
      duration: Date.now() - startTime,
      hasResults: data.results.length > 0
    })

    // Track no results
    if (data.results.length === 0) {
      trackNoResults({
        query: searchQuery
      })
    }
  } catch (error) {
    console.error('Search failed:', error)
  }
}

const handleResultClick = (result) => {
  // Track click
  trackClick({
    query: query.value,
    resultId: result.id,
    resultTitle: result.title,
    resultUrl: result.url,
    position: results.value.indexOf(result) + 1
  })

  // Navigate to result
  window.location.href = result.url
}

const exportAnalytics = () => {
  const data = exportData()
  const blob = new Blob([JSON.stringify(data, null, 2)], {
    type: 'application/json'
  })
  const url = URL.createObjectURL(blob)
  const a = document.createElement('a')
  a.href = url
  a.download = 'analytics.json'
  a.click()
}

const getSessionId = () => {
  return sessionStorage.getItem('sessionId') || 'anonymous'
}

const getUserId = () => {
  return localStorage.getItem('userId') || 'anonymous'
}
</script>
```

### Tracking Conversions

```javascript
const { trackConversion } = useAnalytics()

// Track when user completes desired action
const handlePurchase = (product) => {
  trackConversion({
    type: 'purchase',
    query: lastSearchQuery.value,
    resultId: product.id,
    value: product.price,
    metadata: {
      category: product.category,
      tags: product.tags
    }
  })
}

// Track form submissions
const handleSignup = () => {
  trackConversion({
    type: 'signup',
    query: lastSearchQuery.value,
    metadata: {
      source: 'search'
    }
  })
}
```

### API Reference

#### Returned Methods

| Method | Signature | Description |
|--------|-----------|-------------|
| `trackSearch` | `(data: object) => void` | Track search event |
| `trackClick` | `(data: object) => void` | Track result click |
| `trackConversion` | `(data: object) => void` | Track conversion |
| `trackNoResults` | `(data: object) => void` | Track no results |
| `getAnalytics` | `() => object` | Get analytics summary |
| `exportData` | `() => Array` | Export raw analytics data |
| `clearData` | `() => void` | Clear analytics data |

## usePagination Composable

Handle pagination for search results.

### Basic Usage

```vue
<template>
  <div>
    <div class="results">
      <div v-for="result in paginatedResults" :key="result.id">
        {{ result.title }}
      </div>
    </div>

    <div class="pagination">
      <button @click="previousPage" :disabled="!hasPrevious">
        Previous
      </button>

      <span>Page {{ currentPage }} of {{ totalPages }}</span>

      <button @click="nextPage" :disabled="!hasNext">
        Next
      </button>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import { usePagination } from '@your-package/vue-search/composables'

const results = ref([/* your results */])

const {
  currentPage,
  totalPages,
  paginatedResults,
  hasPrevious,
  hasNext,
  nextPage,
  previousPage,
  goToPage,
  setPerPage
} = usePagination(results, {
  perPage: 20,
  initialPage: 1
})
</script>
```

### Advanced Pagination

```vue
<template>
  <div class="advanced-pagination">
    <div class="pagination-info">
      Showing {{ startIndex + 1 }}-{{ endIndex }} of {{ total }} results
    </div>

    <div class="pagination-controls">
      <button
        @click="goToPage(1)"
        :disabled="currentPage === 1"
      >
        First
      </button>

      <button
        @click="previousPage"
        :disabled="!hasPrevious"
      >
        Previous
      </button>

      <button
        v-for="page in visiblePages"
        :key="page"
        @click="goToPage(page)"
        :class="{ active: page === currentPage }"
      >
        {{ page }}
      </button>

      <button
        @click="nextPage"
        :disabled="!hasNext"
      >
        Next
      </button>

      <button
        @click="goToPage(totalPages)"
        :disabled="currentPage === totalPages"
      >
        Last
      </button>
    </div>

    <div class="per-page-selector">
      <label>Results per page:</label>
      <select @change="handlePerPageChange">
        <option value="10">10</option>
        <option value="20" selected>20</option>
        <option value="50">50</option>
        <option value="100">100</option>
      </select>
    </div>
  </div>
</template>

<script setup>
import { computed } from 'vue'
import { usePagination } from '@your-package/vue-search/composables'

const props = defineProps({
  results: Array,
  total: Number
})

const {
  currentPage,
  totalPages,
  startIndex,
  endIndex,
  hasPrevious,
  hasNext,
  nextPage,
  previousPage,
  goToPage,
  setPerPage
} = usePagination(props.results, {
  perPage: 20
})

const visiblePages = computed(() => {
  const pages = []
  const maxVisible = 7
  const halfVisible = Math.floor(maxVisible / 2)

  let start = Math.max(1, currentPage.value - halfVisible)
  let end = Math.min(totalPages.value, start + maxVisible - 1)

  if (end - start < maxVisible - 1) {
    start = Math.max(1, end - maxVisible + 1)
  }

  for (let i = start; i <= end; i++) {
    pages.push(i)
  }

  return pages
})

const handlePerPageChange = (event) => {
  setPerPage(Number(event.target.value))
  goToPage(1)
}
</script>
```

## useDebounce Composable

Debounce reactive values.

### Basic Usage

```vue
<template>
  <div>
    <input v-model="searchQuery" placeholder="Search..." />
    <p>Debounced: {{ debouncedQuery }}</p>
  </div>
</template>

<script setup>
import { ref, watch } from 'vue'
import { useDebounce } from '@your-package/vue-search/composables'

const searchQuery = ref('')
const debouncedQuery = useDebounce(searchQuery, 500)

// Watch debounced value
watch(debouncedQuery, (newValue) => {
  console.log('Performing search for:', newValue)
  // Perform search
})
</script>
```

## useInfiniteScroll Composable

Implement infinite scroll for search results.

### Basic Usage

```vue
<template>
  <div>
    <div
      ref="scrollContainer"
      class="results-container"
    >
      <div v-for="result in results" :key="result.id">
        {{ result.title }}
      </div>

      <div v-if="isLoading" class="loading">
        Loading more...
      </div>

      <div v-if="hasMore" ref="sentinel" class="sentinel"></div>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import { useInfiniteScroll } from '@your-package/vue-search/composables'

const results = ref([])
const scrollContainer = ref(null)
const sentinel = ref(null)

const {
  isLoading,
  hasMore,
  loadMore
} = useInfiniteScroll({
  target: sentinel,
  fetchFn: async (page) => {
    const response = await fetch(`/api/search?page=${page}`)
    const data = await response.json()

    results.value.push(...data.results)

    return {
      hasMore: data.hasMore
    }
  },
  threshold: 0.5
})
</script>
```

## Custom Composables

### Creating Custom Search Composables

```javascript
// composables/useCustomSearch.js
import { ref, computed } from 'vue'
import { useSearch } from '@your-package/vue-search/composables'
import { useFilters } from '@your-package/vue-search/composables'
import { useAnalytics } from '@your-package/vue-search/composables'

export function useCustomSearch(options = {}) {
  // Use base composables
  const search = useSearch({
    endpoint: options.endpoint || '/api/search',
    debounce: options.debounce || 300
  })

  const filters = useFilters({
    initialFilters: options.initialFilters || {}
  })

  const analytics = useAnalytics({
    endpoint: options.analyticsEndpoint
  })

  // Custom state
  const history = ref([])
  const suggestions = ref([])

  // Custom methods
  const performSearch = async (query) => {
    // Track search
    analytics.trackSearch({ query })

    // Add to history
    if (!history.value.includes(query)) {
      history.value.unshift(query)
      if (history.value.length > 10) {
        history.value.pop()
      }
    }

    // Perform search with filters
    await search.search(query, {
      filters: filters.filters.value
    })
  }

  const getSuggestions = async (query) => {
    if (query.length < 2) {
      suggestions.value = []
      return
    }

    try {
      const response = await fetch(`/api/suggestions?q=${query}`)
      suggestions.value = await response.json()
    } catch (error) {
      console.error('Failed to get suggestions:', error)
    }
  }

  const clearHistory = () => {
    history.value = []
  }

  // Computed
  const hasHistory = computed(() => history.value.length > 0)

  return {
    // From useSearch
    ...search,

    // From useFilters
    filters: filters.filters,
    setFilter: filters.setFilter,
    clearFilters: filters.clearFilters,

    // Custom
    history,
    suggestions,
    hasHistory,
    performSearch,
    getSuggestions,
    clearHistory
  }
}
```

### Using Custom Composable

```vue
<template>
  <div class="custom-search">
    <div class="search-input">
      <input
        v-model="query"
        @input="handleInput"
        @focus="showSuggestions = true"
        placeholder="Search..."
      />

      <div v-if="showSuggestions && suggestions.length > 0" class="suggestions">
        <div
          v-for="suggestion in suggestions"
          :key="suggestion"
          @click="selectSuggestion(suggestion)"
        >
          {{ suggestion }}
        </div>
      </div>
    </div>

    <div v-if="hasHistory" class="history">
      <h4>Recent Searches</h4>
      <button
        v-for="item in history"
        :key="item"
        @click="selectSuggestion(item)"
      >
        {{ item }}
      </button>
      <button @click="clearHistory">Clear History</button>
    </div>

    <div class="results">
      <div v-for="result in results" :key="result.id">
        {{ result.title }}
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, watch } from 'vue'
import { useCustomSearch } from './composables/useCustomSearch'

const showSuggestions = ref(false)

const {
  query,
  results,
  isLoading,
  history,
  suggestions,
  hasHistory,
  performSearch,
  getSuggestions,
  clearHistory
} = useCustomSearch({
  endpoint: '/api/search',
  debounce: 300
})

watch(query, (newQuery) => {
  if (newQuery.length >= 2) {
    getSuggestions(newQuery)
  }
})

const handleInput = () => {
  if (query.value.length >= 3) {
    performSearch(query.value)
  }
}

const selectSuggestion = (suggestion) => {
  query.value = suggestion
  showSuggestions.value = false
  performSearch(suggestion)
}
</script>
```

## See Also

- [Vue Components](./components.md)
- [Nuxt.js Integration](../nuxt/nuxt.md)
- [API Reference](/api/reference.md)
