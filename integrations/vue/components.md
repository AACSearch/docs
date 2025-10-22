# Vue Components

Vue components for integrating search functionality into your Vue.js applications. This guide covers both Composition API and Options API approaches.

## Table of Contents

- [Installation](#installation)
- [Search Component (Composition API)](#search-component-composition-api)
- [Search Component (Options API)](#search-component-options-api)
- [Component Props and Events](#component-props-and-events)
- [Slots and Scoped Slots](#slots-and-scoped-slots)
- [Complete Examples](#complete-examples)

## Installation

```bash
npm install @your-package/vue-search
# or
yarn add @your-package/vue-search
```

## Search Component (Composition API)

The recommended approach for Vue 3 applications using the Composition API.

### Basic Usage

```vue
<template>
  <div class="search-container">
    <SearchBox
      v-model="query"
      :loading="isLoading"
      @search="handleSearch"
    />

    <SearchResults
      :results="results"
      :total="totalResults"
      @select="handleResultClick"
    />
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'
import { SearchBox, SearchResults } from '@your-package/vue-search'

const query = ref('')
const results = ref([])
const isLoading = ref(false)
const totalResults = computed(() => results.value.length)

const handleSearch = async (searchQuery) => {
  isLoading.value = true
  try {
    const response = await fetch(`/api/search?q=${searchQuery}`)
    results.value = await response.json()
  } catch (error) {
    console.error('Search failed:', error)
  } finally {
    isLoading.value = false
  }
}

const handleResultClick = (result) => {
  console.log('Selected:', result)
  // Navigate or perform action
}
</script>
```

### Advanced Composition API Component

```vue
<template>
  <div class="advanced-search">
    <SearchBox
      v-model="searchState.query"
      :placeholder="placeholder"
      :debounce="300"
      :auto-focus="true"
      :loading="searchState.loading"
      @search="performSearch"
      @clear="clearSearch"
      @focus="handleFocus"
      @blur="handleBlur"
    >
      <template #prepend>
        <SearchIcon />
      </template>
      <template #append>
        <button v-if="searchState.query" @click="clearSearch">
          <CloseIcon />
        </button>
      </template>
    </SearchBox>

    <SearchFilters
      v-model="filters"
      :categories="availableCategories"
      :date-range="dateRange"
      @update="handleFilterUpdate"
    />

    <SearchResults
      :results="searchState.results"
      :loading="searchState.loading"
      :error="searchState.error"
      :total="searchState.total"
      :page="pagination.page"
      :per-page="pagination.perPage"
      @select="handleSelect"
      @load-more="loadMore"
    >
      <template #result="{ result }">
        <div class="custom-result">
          <h3>{{ result.title }}</h3>
          <p>{{ result.description }}</p>
          <span class="category">{{ result.category }}</span>
        </div>
      </template>

      <template #empty>
        <div class="no-results">
          <p>No results found for "{{ searchState.query }}"</p>
          <button @click="clearSearch">Clear Search</button>
        </div>
      </template>

      <template #loading>
        <div class="loading-skeleton">
          <div v-for="i in 5" :key="i" class="skeleton-item" />
        </div>
      </template>
    </SearchResults>

    <SearchPagination
      v-model:page="pagination.page"
      :total="searchState.total"
      :per-page="pagination.perPage"
      @change="handlePageChange"
    />
  </div>
</template>

<script setup>
import { ref, reactive, watch, computed } from 'vue'
import {
  SearchBox,
  SearchResults,
  SearchFilters,
  SearchPagination,
  SearchIcon,
  CloseIcon
} from '@your-package/vue-search'
import { useSearch } from '@your-package/vue-search/composables'

const props = defineProps({
  placeholder: {
    type: String,
    default: 'Search...'
  },
  initialQuery: {
    type: String,
    default: ''
  }
})

const emit = defineEmits(['search', 'select', 'error'])

// Use the search composable
const { search, searchState, reset } = useSearch({
  onSuccess: (results) => {
    emit('search', results)
  },
  onError: (error) => {
    emit('error', error)
  }
})

const filters = ref({
  category: null,
  tags: [],
  sortBy: 'relevance'
})

const pagination = reactive({
  page: 1,
  perPage: 20
})

const availableCategories = ref([
  'Documentation',
  'API Reference',
  'Tutorials',
  'Blog Posts'
])

const dateRange = ref({
  start: null,
  end: null
})

// Watchers
watch(() => props.initialQuery, (newQuery) => {
  if (newQuery) {
    searchState.query = newQuery
    performSearch(newQuery)
  }
}, { immediate: true })

// Methods
const performSearch = async (query) => {
  await search({
    query,
    filters: filters.value,
    page: pagination.page,
    perPage: pagination.perPage
  })
}

const handleFilterUpdate = () => {
  pagination.page = 1
  performSearch(searchState.query)
}

const handlePageChange = (page) => {
  pagination.page = page
  performSearch(searchState.query)
}

const loadMore = async () => {
  pagination.page++
  await performSearch(searchState.query)
}

const clearSearch = () => {
  reset()
  filters.value = {
    category: null,
    tags: [],
    sortBy: 'relevance'
  }
  pagination.page = 1
}

const handleSelect = (result) => {
  emit('select', result)
}

const handleFocus = () => {
  // Handle focus event
}

const handleBlur = () => {
  // Handle blur event
}
</script>

<style scoped>
.advanced-search {
  max-width: 800px;
  margin: 0 auto;
  padding: 2rem;
}

.custom-result {
  padding: 1rem;
  border: 1px solid #e5e7eb;
  border-radius: 0.5rem;
  margin-bottom: 1rem;
}

.custom-result h3 {
  margin: 0 0 0.5rem 0;
  color: #1f2937;
}

.custom-result p {
  margin: 0 0 0.5rem 0;
  color: #6b7280;
}

.category {
  display: inline-block;
  padding: 0.25rem 0.75rem;
  background: #eff6ff;
  color: #2563eb;
  border-radius: 0.25rem;
  font-size: 0.875rem;
}

.no-results {
  text-align: center;
  padding: 3rem;
}

.loading-skeleton .skeleton-item {
  height: 100px;
  background: linear-gradient(90deg, #f3f4f6 25%, #e5e7eb 50%, #f3f4f6 75%);
  background-size: 200% 100%;
  animation: loading 1.5s ease-in-out infinite;
  border-radius: 0.5rem;
  margin-bottom: 1rem;
}

@keyframes loading {
  0% {
    background-position: 200% 0;
  }
  100% {
    background-position: -200% 0;
  }
}
</style>
```

## Search Component (Options API)

For Vue 2 or Vue 3 applications using the Options API.

### Basic Usage

```vue
<template>
  <div class="search-container">
    <SearchBox
      :value="query"
      :loading="isLoading"
      @input="updateQuery"
      @search="handleSearch"
    />

    <SearchResults
      :results="results"
      :total="totalResults"
      @select="handleResultClick"
    />
  </div>
</template>

<script>
import { SearchBox, SearchResults } from '@your-package/vue-search'

export default {
  name: 'SearchPage',

  components: {
    SearchBox,
    SearchResults
  },

  data() {
    return {
      query: '',
      results: [],
      isLoading: false
    }
  },

  computed: {
    totalResults() {
      return this.results.length
    }
  },

  methods: {
    updateQuery(value) {
      this.query = value
    },

    async handleSearch(searchQuery) {
      this.isLoading = true
      try {
        const response = await fetch(`/api/search?q=${searchQuery}`)
        this.results = await response.json()
      } catch (error) {
        console.error('Search failed:', error)
      } finally {
        this.isLoading = false
      }
    },

    handleResultClick(result) {
      console.log('Selected:', result)
      // Navigate or perform action
    }
  }
}
</script>
```

### Advanced Options API Component

```vue
<template>
  <div class="advanced-search">
    <SearchBox
      :value="searchQuery"
      :placeholder="placeholder"
      :debounce="300"
      :auto-focus="true"
      :loading="loading"
      @input="updateQuery"
      @search="performSearch"
      @clear="clearSearch"
    >
      <template #prepend>
        <SearchIcon />
      </template>
      <template #append>
        <button v-if="searchQuery" @click="clearSearch">
          <CloseIcon />
        </button>
      </template>
    </SearchBox>

    <SearchFilters
      :value="filters"
      :categories="categories"
      @input="updateFilters"
    />

    <SearchResults
      :results="results"
      :loading="loading"
      :error="error"
      :total="totalResults"
      @select="handleSelect"
    >
      <template #result="{ result }">
        <div class="custom-result">
          <h3>{{ result.title }}</h3>
          <p>{{ result.description }}</p>
        </div>
      </template>
    </SearchResults>

    <SearchPagination
      :page="currentPage"
      :total="totalResults"
      :per-page="perPage"
      @change="handlePageChange"
    />
  </div>
</template>

<script>
import {
  SearchBox,
  SearchResults,
  SearchFilters,
  SearchPagination,
  SearchIcon,
  CloseIcon
} from '@your-package/vue-search'

export default {
  name: 'AdvancedSearch',

  components: {
    SearchBox,
    SearchResults,
    SearchFilters,
    SearchPagination,
    SearchIcon,
    CloseIcon
  },

  props: {
    placeholder: {
      type: String,
      default: 'Search...'
    },
    initialQuery: {
      type: String,
      default: ''
    }
  },

  data() {
    return {
      searchQuery: this.initialQuery,
      results: [],
      loading: false,
      error: null,
      totalResults: 0,
      currentPage: 1,
      perPage: 20,
      filters: {
        category: null,
        tags: [],
        sortBy: 'relevance'
      },
      categories: [
        'Documentation',
        'API Reference',
        'Tutorials',
        'Blog Posts'
      ]
    }
  },

  watch: {
    initialQuery: {
      immediate: true,
      handler(newQuery) {
        if (newQuery) {
          this.searchQuery = newQuery
          this.performSearch(newQuery)
        }
      }
    }
  },

  methods: {
    updateQuery(value) {
      this.searchQuery = value
    },

    updateFilters(newFilters) {
      this.filters = newFilters
      this.currentPage = 1
      this.performSearch(this.searchQuery)
    },

    async performSearch(query) {
      if (!query) return

      this.loading = true
      this.error = null

      try {
        const params = new URLSearchParams({
          q: query,
          page: this.currentPage,
          perPage: this.perPage,
          ...this.filters
        })

        const response = await fetch(`/api/search?${params}`)
        const data = await response.json()

        this.results = data.results
        this.totalResults = data.total

        this.$emit('search', data)
      } catch (err) {
        this.error = err.message
        this.$emit('error', err)
      } finally {
        this.loading = false
      }
    },

    handlePageChange(page) {
      this.currentPage = page
      this.performSearch(this.searchQuery)
      this.scrollToTop()
    },

    clearSearch() {
      this.searchQuery = ''
      this.results = []
      this.error = null
      this.currentPage = 1
      this.filters = {
        category: null,
        tags: [],
        sortBy: 'relevance'
      }
    },

    handleSelect(result) {
      this.$emit('select', result)
    },

    scrollToTop() {
      window.scrollTo({ top: 0, behavior: 'smooth' })
    }
  }
}
</script>
```

## Component Props and Events

### SearchBox Props

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `modelValue` / `value` | String | `''` | The search query (v-model) |
| `placeholder` | String | `'Search...'` | Input placeholder text |
| `loading` | Boolean | `false` | Show loading indicator |
| `debounce` | Number | `0` | Debounce delay in milliseconds |
| `autoFocus` | Boolean | `false` | Auto-focus input on mount |
| `clearable` | Boolean | `true` | Show clear button |
| `disabled` | Boolean | `false` | Disable the input |
| `maxLength` | Number | `null` | Maximum input length |
| `minLength` | Number | `0` | Minimum length before search |

### SearchBox Events

| Event | Payload | Description |
|-------|---------|-------------|
| `update:modelValue` / `input` | `string` | Emitted when input value changes |
| `search` | `string` | Emitted when search is triggered |
| `clear` | - | Emitted when clear button clicked |
| `focus` | `Event` | Emitted on input focus |
| `blur` | `Event` | Emitted on input blur |
| `keydown` | `Event` | Emitted on key down |
| `keyup` | `Event` | Emitted on key up |

### SearchResults Props

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `results` | Array | `[]` | Array of search results |
| `loading` | Boolean | `false` | Show loading state |
| `error` | String/Error | `null` | Error message or object |
| `total` | Number | `0` | Total number of results |
| `emptyMessage` | String | `'No results found'` | Message when no results |
| `highlightQuery` | Boolean | `true` | Highlight query in results |

### SearchResults Events

| Event | Payload | Description |
|-------|---------|-------------|
| `select` | `object` | Emitted when result clicked |
| `load-more` | - | Emitted for infinite scroll |

### SearchFilters Props

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `modelValue` / `value` | Object | `{}` | Filter values |
| `categories` | Array | `[]` | Available categories |
| `tags` | Array | `[]` | Available tags |
| `dateRange` | Object | `null` | Date range filter |
| `sortOptions` | Array | `[]` | Sort options |

### SearchPagination Props

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `page` | Number | `1` | Current page |
| `total` | Number | `0` | Total items |
| `perPage` | Number | `20` | Items per page |
| `maxPages` | Number | `7` | Max visible page buttons |

## Slots and Scoped Slots

### SearchBox Slots

```vue
<SearchBox v-model="query">
  <!-- Prepend content (e.g., icon) -->
  <template #prepend>
    <SearchIcon />
  </template>

  <!-- Append content (e.g., clear button) -->
  <template #append>
    <ClearButton />
  </template>

  <!-- Custom loading indicator -->
  <template #loading>
    <CustomSpinner />
  </template>
</SearchBox>
```

### SearchResults Slots

```vue
<SearchResults :results="results">
  <!-- Custom result item -->
  <template #result="{ result, index, highlight }">
    <div class="result-item">
      <h3 v-html="highlight(result.title)"></h3>
      <p v-html="highlight(result.description)"></p>
      <small>Result #{{ index + 1 }}</small>
    </div>
  </template>

  <!-- Empty state -->
  <template #empty>
    <div class="no-results">
      <img src="/no-results.svg" alt="No results" />
      <p>Try different keywords</p>
    </div>
  </template>

  <!-- Loading state -->
  <template #loading>
    <SkeletonLoader :count="5" />
  </template>

  <!-- Error state -->
  <template #error="{ error }">
    <div class="error-message">
      <p>{{ error.message }}</p>
      <button @click="retry">Retry</button>
    </div>
  </template>

  <!-- Header above results -->
  <template #header="{ total }">
    <div class="results-header">
      Found {{ total }} results
    </div>
  </template>

  <!-- Footer below results -->
  <template #footer>
    <div class="results-footer">
      <button @click="loadMore">Load More</button>
    </div>
  </template>
</SearchResults>
```

### SearchFilters Slots

```vue
<SearchFilters v-model="filters">
  <!-- Custom filter controls -->
  <template #filters="{ filters, update }">
    <div class="custom-filters">
      <select v-model="filters.category" @change="update">
        <option value="">All Categories</option>
        <option v-for="cat in categories" :key="cat" :value="cat">
          {{ cat }}
        </option>
      </select>
    </div>
  </template>

  <!-- Additional filter section -->
  <template #additional>
    <div class="date-filter">
      <input type="date" v-model="dateRange.start" />
      <input type="date" v-model="dateRange.end" />
    </div>
  </template>
</SearchFilters>
```

## Complete Examples

### Full-Featured Search Page

```vue
<template>
  <div class="search-page">
    <header class="search-header">
      <h1>Search Documentation</h1>
      <SearchBox
        v-model="query"
        placeholder="Search for anything..."
        :debounce="300"
        :loading="isSearching"
        @search="performSearch"
      >
        <template #prepend>
          <SearchIcon class="search-icon" />
        </template>
      </SearchBox>
    </header>

    <div class="search-content">
      <aside class="search-sidebar">
        <SearchFilters
          v-model="filters"
          :categories="categories"
          :tags="availableTags"
          @update="handleFilterChange"
        >
          <template #additional>
            <div class="sort-options">
              <label>Sort by:</label>
              <select v-model="filters.sortBy">
                <option value="relevance">Relevance</option>
                <option value="date">Date</option>
                <option value="title">Title</option>
              </select>
            </div>
          </template>
        </SearchFilters>
      </aside>

      <main class="search-main">
        <div v-if="query" class="search-info">
          <p>
            Showing {{ resultsStart }}-{{ resultsEnd }} of {{ totalResults }} results
            for "<strong>{{ query }}</strong>"
          </p>
          <div class="search-actions">
            <button @click="exportResults" :disabled="!hasResults">
              Export Results
            </button>
            <button @click="clearAll">
              Clear All
            </button>
          </div>
        </div>

        <SearchResults
          :results="results"
          :loading="isSearching"
          :error="searchError"
          :total="totalResults"
          :highlight-query="true"
          @select="handleResultSelect"
        >
          <template #result="{ result, highlight }">
            <article class="search-result">
              <div class="result-header">
                <h2 v-html="highlight(result.title)"></h2>
                <span class="result-category">{{ result.category }}</span>
              </div>

              <p class="result-description" v-html="highlight(result.description)"></p>

              <div class="result-metadata">
                <span class="result-date">{{ formatDate(result.date) }}</span>
                <span class="result-author">by {{ result.author }}</span>
                <div class="result-tags">
                  <span
                    v-for="tag in result.tags"
                    :key="tag"
                    class="tag"
                  >
                    {{ tag }}
                  </span>
                </div>
              </div>

              <div class="result-actions">
                <a :href="result.url" class="btn-primary">View</a>
                <button @click="saveResult(result)" class="btn-secondary">
                  Save
                </button>
                <button @click="shareResult(result)" class="btn-secondary">
                  Share
                </button>
              </div>
            </article>
          </template>

          <template #empty>
            <div class="empty-state">
              <img src="/empty-search.svg" alt="No results" />
              <h3>No results found</h3>
              <p>Try adjusting your search or filters</p>
              <button @click="clearSearch" class="btn-primary">
                Clear Search
              </button>
            </div>
          </template>

          <template #loading>
            <div class="loading-results">
              <div v-for="i in 5" :key="i" class="skeleton-result">
                <div class="skeleton-title"></div>
                <div class="skeleton-description"></div>
                <div class="skeleton-metadata"></div>
              </div>
            </div>
          </template>

          <template #error="{ error }">
            <div class="error-state">
              <h3>Search Error</h3>
              <p>{{ error.message }}</p>
              <button @click="retrySearch" class="btn-primary">
                Retry
              </button>
            </div>
          </template>
        </SearchResults>

        <SearchPagination
          v-if="totalPages > 1"
          v-model:page="currentPage"
          :total="totalResults"
          :per-page="perPage"
          :max-pages="7"
          @change="handlePageChange"
        />
      </main>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, watch } from 'vue'
import { useRouter, useRoute } from 'vue-router'
import {
  SearchBox,
  SearchResults,
  SearchFilters,
  SearchPagination,
  SearchIcon
} from '@your-package/vue-search'
import { useSearch } from '@your-package/vue-search/composables'

const router = useRouter()
const route = useRoute()

// Search state
const query = ref(route.query.q || '')
const results = ref([])
const isSearching = ref(false)
const searchError = ref(null)
const totalResults = ref(0)
const currentPage = ref(Number(route.query.page) || 1)
const perPage = ref(20)

// Filters
const filters = ref({
  category: route.query.category || null,
  tags: route.query.tags?.split(',') || [],
  sortBy: route.query.sort || 'relevance',
  dateRange: {
    start: route.query.from || null,
    end: route.query.to || null
  }
})

const categories = ref([
  'Documentation',
  'API Reference',
  'Tutorials',
  'Guides',
  'Blog Posts'
])

const availableTags = ref([
  'vue',
  'javascript',
  'typescript',
  'frontend',
  'backend',
  'fullstack'
])

// Computed
const totalPages = computed(() =>
  Math.ceil(totalResults.value / perPage.value)
)

const resultsStart = computed(() =>
  (currentPage.value - 1) * perPage.value + 1
)

const resultsEnd = computed(() =>
  Math.min(currentPage.value * perPage.value, totalResults.value)
)

const hasResults = computed(() => results.value.length > 0)

// Methods
const performSearch = async () => {
  if (!query.value) return

  isSearching.value = true
  searchError.value = null

  try {
    const params = new URLSearchParams({
      q: query.value,
      page: currentPage.value,
      perPage: perPage.value,
      category: filters.value.category || '',
      tags: filters.value.tags.join(','),
      sort: filters.value.sortBy
    })

    if (filters.value.dateRange.start) {
      params.append('from', filters.value.dateRange.start)
    }
    if (filters.value.dateRange.end) {
      params.append('to', filters.value.dateRange.end)
    }

    // Update URL
    router.push({ query: Object.fromEntries(params) })

    const response = await fetch(`/api/search?${params}`)
    const data = await response.json()

    results.value = data.results
    totalResults.value = data.total
  } catch (error) {
    searchError.value = error
    console.error('Search failed:', error)
  } finally {
    isSearching.value = false
  }
}

const handleFilterChange = () => {
  currentPage.value = 1
  performSearch()
}

const handlePageChange = (page) => {
  currentPage.value = page
  performSearch()
  window.scrollTo({ top: 0, behavior: 'smooth' })
}

const handleResultSelect = (result) => {
  router.push(result.url)
}

const clearSearch = () => {
  query.value = ''
  results.value = []
  searchError.value = null
  currentPage.value = 1
}

const clearAll = () => {
  clearSearch()
  filters.value = {
    category: null,
    tags: [],
    sortBy: 'relevance',
    dateRange: { start: null, end: null }
  }
}

const retrySearch = () => {
  performSearch()
}

const formatDate = (date) => {
  return new Date(date).toLocaleDateString('en-US', {
    year: 'numeric',
    month: 'short',
    day: 'numeric'
  })
}

const exportResults = () => {
  const csv = results.value.map(r =>
    `"${r.title}","${r.url}","${r.category}"`
  ).join('\n')

  const blob = new Blob([csv], { type: 'text/csv' })
  const url = URL.createObjectURL(blob)
  const a = document.createElement('a')
  a.href = url
  a.download = 'search-results.csv'
  a.click()
}

const saveResult = (result) => {
  console.log('Saving result:', result)
  // Implement save functionality
}

const shareResult = (result) => {
  if (navigator.share) {
    navigator.share({
      title: result.title,
      url: result.url
    })
  }
}

// Watch for route changes
watch(() => route.query, (newQuery) => {
  if (newQuery.q !== query.value) {
    query.value = newQuery.q || ''
    currentPage.value = Number(newQuery.page) || 1
    if (query.value) {
      performSearch()
    }
  }
})
</script>

<style scoped>
.search-page {
  min-height: 100vh;
  background: #f9fafb;
}

.search-header {
  background: white;
  padding: 2rem;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.1);
}

.search-header h1 {
  margin: 0 0 1rem 0;
  color: #111827;
}

.search-content {
  display: grid;
  grid-template-columns: 250px 1fr;
  gap: 2rem;
  max-width: 1400px;
  margin: 2rem auto;
  padding: 0 2rem;
}

.search-sidebar {
  position: sticky;
  top: 2rem;
  height: fit-content;
}

.search-main {
  min-height: 400px;
}

.search-info {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 1.5rem;
  padding: 1rem;
  background: white;
  border-radius: 0.5rem;
}

.search-actions {
  display: flex;
  gap: 0.5rem;
}

.search-result {
  background: white;
  padding: 1.5rem;
  border-radius: 0.5rem;
  margin-bottom: 1rem;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.1);
  transition: box-shadow 0.2s;
}

.search-result:hover {
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
}

.result-header {
  display: flex;
  justify-content: space-between;
  align-items: start;
  margin-bottom: 0.5rem;
}

.result-header h2 {
  margin: 0;
  font-size: 1.25rem;
  color: #2563eb;
}

.result-category {
  padding: 0.25rem 0.75rem;
  background: #eff6ff;
  color: #2563eb;
  border-radius: 0.25rem;
  font-size: 0.875rem;
}

.result-description {
  color: #6b7280;
  margin: 0.5rem 0;
}

.result-metadata {
  display: flex;
  gap: 1rem;
  align-items: center;
  margin: 1rem 0;
  font-size: 0.875rem;
  color: #9ca3af;
}

.result-tags {
  display: flex;
  gap: 0.5rem;
}

.tag {
  padding: 0.125rem 0.5rem;
  background: #f3f4f6;
  border-radius: 0.25rem;
  font-size: 0.75rem;
}

.result-actions {
  display: flex;
  gap: 0.5rem;
  margin-top: 1rem;
}

.btn-primary {
  padding: 0.5rem 1rem;
  background: #2563eb;
  color: white;
  border: none;
  border-radius: 0.375rem;
  cursor: pointer;
  text-decoration: none;
  display: inline-block;
}

.btn-secondary {
  padding: 0.5rem 1rem;
  background: white;
  color: #2563eb;
  border: 1px solid #2563eb;
  border-radius: 0.375rem;
  cursor: pointer;
}

.empty-state,
.error-state {
  text-align: center;
  padding: 4rem 2rem;
  background: white;
  border-radius: 0.5rem;
}

.empty-state img {
  width: 200px;
  height: 200px;
  margin-bottom: 1rem;
}

/* Loading skeleton styles */
.loading-results .skeleton-result {
  background: white;
  padding: 1.5rem;
  border-radius: 0.5rem;
  margin-bottom: 1rem;
}

.skeleton-title,
.skeleton-description,
.skeleton-metadata {
  background: linear-gradient(90deg, #f3f4f6 25%, #e5e7eb 50%, #f3f4f6 75%);
  background-size: 200% 100%;
  animation: loading 1.5s ease-in-out infinite;
  border-radius: 0.25rem;
}

.skeleton-title {
  height: 24px;
  width: 70%;
  margin-bottom: 0.5rem;
}

.skeleton-description {
  height: 60px;
  width: 100%;
  margin-bottom: 0.5rem;
}

.skeleton-metadata {
  height: 20px;
  width: 40%;
}

@keyframes loading {
  0% { background-position: 200% 0; }
  100% { background-position: -200% 0; }
}
</style>
```

## See Also

- [Vue Composables](./composables.md)
- [Nuxt.js Integration](../nuxt/nuxt.md)
- [API Reference](/api/reference.md)
