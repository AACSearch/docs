# React Hooks

Comprehensive guide to React hooks for building search interfaces with optimal performance.

## Table of Contents

- [useSearch Hook](#usesearch-hook)
- [useSearchResults Hook](#usesearchresults-hook)
- [useSearchFilters Hook](#usesearchfilters-hook)
- [useSearchHistory Hook](#usesearchhistory-hook)
- [useSearchAnalytics Hook](#usesearchanalytics-hook)
- [Custom Hooks Examples](#custom-hooks-examples)
- [Performance Optimization](#performance-optimization)

---

## useSearch Hook

The primary hook for managing search state and executing searches.

### Usage

```typescript
function useSearch(options?: SearchOptions): SearchState
```

### Options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `query` | `string` | `""` | Initial search query |
| `filters` | `Record<string, any>` | `{}` | Initial filters |
| `page` | `number` | `1` | Initial page |
| `pageSize` | `number` | `10` | Results per page |
| `debounce` | `number` | `300` | Debounce delay (ms) |
| `autoSearch` | `boolean` | `true` | Auto-search on query change |
| `endpoint` | `string` | `/api/search` | Search API endpoint |
| `method` | `'GET' \| 'POST'` | `'GET'` | HTTP method |
| `headers` | `Record<string, string>` | `{}` | Custom headers |
| `cache` | `boolean` | `true` | Enable result caching |
| `cacheDuration` | `number` | `300000` | Cache duration (ms) |

### Returns

```typescript
interface SearchState {
  // Results
  results: SearchResult[];
  totalResults: number;
  facets: Record<string, Facet>;

  // State
  query: string;
  filters: Record<string, any>;
  page: number;
  pageSize: number;

  // Status
  loading: boolean;
  error: Error | null;

  // Actions
  search: (query: string) => Promise<void>;
  setQuery: (query: string) => void;
  setFilters: (filters: Record<string, any>) => void;
  setPage: (page: number) => void;
  setPageSize: (size: number) => void;
  reset: () => void;
  refetch: () => Promise<void>;
}
```

### Basic Example

```jsx
import { useSearch } from '@search/react/hooks';

function SearchComponent() {
  const {
    query,
    setQuery,
    results,
    loading,
    error,
  } = useSearch();

  return (
    <div>
      <input
        value={query}
        onChange={(e) => setQuery(e.target.value)}
        placeholder="Search..."
      />

      {loading && <div>Loading...</div>}
      {error && <div>Error: {error.message}</div>}

      <div>
        {results.map((result) => (
          <div key={result.id}>{result.title}</div>
        ))}
      </div>
    </div>
  );
}
```

### Advanced Example with All Options

```jsx
import { useSearch } from '@search/react/hooks';

function AdvancedSearch() {
  const {
    query,
    setQuery,
    filters,
    setFilters,
    page,
    setPage,
    pageSize,
    setPageSize,
    results,
    totalResults,
    facets,
    loading,
    error,
    reset,
    refetch,
  } = useSearch({
    query: '',
    filters: { category: 'electronics' },
    page: 1,
    pageSize: 25,
    debounce: 500,
    autoSearch: true,
    endpoint: '/api/v2/search',
    method: 'POST',
    headers: {
      'X-API-Key': process.env.REACT_APP_API_KEY,
    },
    cache: true,
    cacheDuration: 600000, // 10 minutes
  });

  const totalPages = Math.ceil(totalResults / pageSize);

  const handleFilterChange = (newFilters) => {
    setFilters(newFilters);
    setPage(1); // Reset to first page
  };

  return (
    <div className="search-interface">
      {/* Search Input */}
      <SearchBox
        value={query}
        onChange={setQuery}
        loading={loading}
      />

      {/* Filters */}
      <SearchFilters
        facets={Object.values(facets)}
        selectedFilters={filters}
        onChange={handleFilterChange}
      />

      {/* Results */}
      <div>
        <div className="results-header">
          <span>{totalResults} results</span>
          <button onClick={reset}>Clear All</button>
          <button onClick={refetch}>Refresh</button>
        </div>

        <SearchResults
          results={results}
          loading={loading}
          error={error}
        />

        <SearchPagination
          currentPage={page}
          totalPages={totalPages}
          onPageChange={setPage}
          pageSize={pageSize}
          onPageSizeChange={setPageSize}
        />
      </div>
    </div>
  );
}
```

### With Custom Transform

```jsx
import { useSearch } from '@search/react/hooks';

function TransformedSearch() {
  const search = useSearch({
    transform: (response) => ({
      results: response.hits.map((hit) => ({
        id: hit._id,
        title: hit._source.title,
        description: hit._source.description,
        score: hit._score,
      })),
      totalResults: response.total.value,
      facets: response.aggregations,
    }),
  });

  return <SearchResults results={search.results} />;
}
```

---

## useSearchResults Hook

Specialized hook for managing search results display and interactions.

### Usage

```typescript
function useSearchResults(options?: ResultsOptions): ResultsState
```

### Options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `results` | `SearchResult[]` | `[]` | Search results |
| `selectedIds` | `string[]` | `[]` | Selected result IDs |
| `sortBy` | `string` | `'relevance'` | Sort field |
| `sortOrder` | `'asc' \| 'desc'` | `'desc'` | Sort direction |
| `groupBy` | `string` | - | Group results by field |

### Returns

```typescript
interface ResultsState {
  results: SearchResult[];
  displayResults: SearchResult[];
  selectedIds: string[];
  sortBy: string;
  sortOrder: 'asc' | 'desc';

  // Actions
  selectResult: (id: string) => void;
  deselectResult: (id: string) => void;
  selectAll: () => void;
  deselectAll: () => void;
  toggleSelect: (id: string) => void;
  setSortBy: (field: string) => void;
  setSortOrder: (order: 'asc' | 'desc') => void;
  toggleSortOrder: () => void;
}
```

### Example

```jsx
import { useSearchResults } from '@search/react/hooks';

function ResultsManager() {
  const { results } = useSearch();
  const {
    displayResults,
    selectedIds,
    sortBy,
    sortOrder,
    selectResult,
    selectAll,
    deselectAll,
    setSortBy,
    toggleSortOrder,
  } = useSearchResults({
    results,
    sortBy: 'date',
    sortOrder: 'desc',
  });

  return (
    <div>
      {/* Toolbar */}
      <div className="results-toolbar">
        <select
          value={sortBy}
          onChange={(e) => setSortBy(e.target.value)}
        >
          <option value="relevance">Relevance</option>
          <option value="date">Date</option>
          <option value="title">Title</option>
          <option value="price">Price</option>
        </select>

        <button onClick={toggleSortOrder}>
          {sortOrder === 'asc' ? '↑' : '↓'}
        </button>

        {selectedIds.length > 0 && (
          <>
            <span>{selectedIds.length} selected</span>
            <button onClick={deselectAll}>Clear</button>
          </>
        )}

        <button onClick={selectAll}>Select All</button>
      </div>

      {/* Results */}
      {displayResults.map((result) => (
        <div
          key={result.id}
          className={selectedIds.includes(result.id) ? 'selected' : ''}
        >
          <input
            type="checkbox"
            checked={selectedIds.includes(result.id)}
            onChange={() => selectResult(result.id)}
          />
          <h3>{result.title}</h3>
          <p>{result.description}</p>
        </div>
      ))}
    </div>
  );
}
```

---

## useSearchFilters Hook

Hook for managing complex filter state and facet interactions.

### Usage

```typescript
function useSearchFilters(options?: FiltersOptions): FiltersState
```

### Options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `initialFilters` | `Record<string, any>` | `{}` | Initial filter values |
| `facets` | `Facet[]` | `[]` | Available facets |
| `onFilterChange` | `(filters) => void` | - | Change callback |
| `validateFilters` | `boolean` | `true` | Validate filter values |

### Returns

```typescript
interface FiltersState {
  filters: Record<string, any>;
  activeFilters: Filter[];
  filterCount: number;

  // Actions
  setFilter: (key: string, value: any) => void;
  removeFilter: (key: string) => void;
  clearFilters: () => void;
  toggleFilter: (key: string, value: any) => void;
  hasFilter: (key: string, value?: any) => boolean;
  resetToDefaults: () => void;
}
```

### Example

```jsx
import { useSearchFilters } from '@search/react/hooks';

function FilterManager() {
  const {
    filters,
    activeFilters,
    filterCount,
    setFilter,
    removeFilter,
    clearFilters,
    toggleFilter,
    hasFilter,
  } = useSearchFilters({
    initialFilters: {
      category: 'electronics',
    },
    facets: [
      {
        id: 'category',
        label: 'Category',
        type: 'checkbox',
      },
      {
        id: 'price',
        label: 'Price',
        type: 'range',
      },
    ],
  });

  return (
    <div>
      {/* Active Filters */}
      {filterCount > 0 && (
        <div className="active-filters">
          <span>{filterCount} filters active</span>
          {activeFilters.map((filter) => (
            <span key={filter.key} className="filter-tag">
              {filter.label}: {filter.displayValue}
              <button onClick={() => removeFilter(filter.key)}>
                ×
              </button>
            </span>
          ))}
          <button onClick={clearFilters}>Clear All</button>
        </div>
      )}

      {/* Filter Controls */}
      <div className="filter-controls">
        <div>
          <label>
            <input
              type="checkbox"
              checked={hasFilter('category', 'electronics')}
              onChange={() => toggleFilter('category', 'electronics')}
            />
            Electronics
          </label>
          <label>
            <input
              type="checkbox"
              checked={hasFilter('category', 'books')}
              onChange={() => toggleFilter('category', 'books')}
            />
            Books
          </label>
        </div>

        <div>
          <label>Price Range</label>
          <input
            type="range"
            min="0"
            max="1000"
            value={filters.price?.[0] || 0}
            onChange={(e) =>
              setFilter('price', [
                parseInt(e.target.value),
                filters.price?.[1] || 1000,
              ])
            }
          />
        </div>
      </div>
    </div>
  );
}
```

### Advanced Filter Sync

```jsx
import { useSearchFilters } from '@search/react/hooks';
import { useSearchParams } from 'react-router-dom';

function URLSyncedFilters() {
  const [searchParams, setSearchParams] = useSearchParams();

  const {
    filters,
    setFilter,
    clearFilters,
  } = useSearchFilters({
    initialFilters: Object.fromEntries(searchParams),
    onFilterChange: (newFilters) => {
      // Sync to URL
      setSearchParams(newFilters);
      // Track analytics
      trackEvent('filters_changed', { filters: newFilters });
    },
  });

  return <SearchFilters filters={filters} onChange={setFilter} />;
}
```

---

## useSearchHistory Hook

Hook for managing search history and recent queries.

### Usage

```typescript
function useSearchHistory(options?: HistoryOptions): HistoryState
```

### Options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `maxItems` | `number` | `10` | Max history items |
| `storageKey` | `string` | `'search-history'` | LocalStorage key |
| `persist` | `boolean` | `true` | Persist to localStorage |

### Returns

```typescript
interface HistoryState {
  history: HistoryItem[];
  recentSearches: string[];

  // Actions
  addToHistory: (query: string, metadata?: any) => void;
  removeFromHistory: (id: string) => void;
  clearHistory: () => void;
  getHistoryItem: (id: string) => HistoryItem | undefined;
}

interface HistoryItem {
  id: string;
  query: string;
  timestamp: number;
  metadata?: any;
}
```

### Example

```jsx
import { useSearchHistory } from '@search/react/hooks';

function SearchWithHistory() {
  const [query, setQuery] = React.useState('');
  const {
    history,
    recentSearches,
    addToHistory,
    removeFromHistory,
    clearHistory,
  } = useSearchHistory({
    maxItems: 20,
  });

  const handleSearch = (searchQuery) => {
    setQuery(searchQuery);
    addToHistory(searchQuery, {
      timestamp: Date.now(),
      resultsCount: results.length,
    });
  };

  return (
    <div>
      <SearchAutocomplete
        value={query}
        onChange={setQuery}
        onSelect={(suggestion) => handleSearch(suggestion.text)}
      />

      {/* Recent Searches */}
      {query.length === 0 && recentSearches.length > 0 && (
        <div className="recent-searches">
          <div className="header">
            <h3>Recent Searches</h3>
            <button onClick={clearHistory}>Clear</button>
          </div>
          {history.map((item) => (
            <div key={item.id} className="history-item">
              <button onClick={() => handleSearch(item.query)}>
                {item.query}
              </button>
              <button onClick={() => removeFromHistory(item.id)}>
                ×
              </button>
            </div>
          ))}
        </div>
      )}
    </div>
  );
}
```

### With Search Analytics

```jsx
import { useSearchHistory, useSearchAnalytics } from '@search/react/hooks';

function HistoryWithAnalytics() {
  const { history, addToHistory } = useSearchHistory();
  const { trackSearch } = useSearchAnalytics();

  const handleSearch = async (query) => {
    const results = await performSearch(query);

    addToHistory(query, {
      resultsCount: results.length,
      timestamp: Date.now(),
    });

    trackSearch({
      query,
      resultsCount: results.length,
      hasResults: results.length > 0,
    });
  };

  return (
    <SearchBox
      onSubmit={handleSearch}
      recentSearches={history.map((h) => h.query)}
    />
  );
}
```

---

## useSearchAnalytics Hook

Hook for tracking search analytics and user behavior.

### Usage

```typescript
function useSearchAnalytics(options?: AnalyticsOptions): AnalyticsState
```

### Options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `enabled` | `boolean` | `true` | Enable tracking |
| `endpoint` | `string` | `/api/analytics` | Analytics endpoint |
| `batchSize` | `number` | `10` | Events per batch |
| `flushInterval` | `number` | `30000` | Flush interval (ms) |

### Returns

```typescript
interface AnalyticsState {
  // Tracking
  trackSearch: (event: SearchEvent) => void;
  trackClick: (event: ClickEvent) => void;
  trackFilter: (event: FilterEvent) => void;
  trackConversion: (event: ConversionEvent) => void;

  // Session
  sessionId: string;
  startSession: () => void;
  endSession: () => void;

  // Metrics
  getMetrics: () => AnalyticsMetrics;
}
```

### Example

```jsx
import { useSearchAnalytics } from '@search/react/hooks';

function AnalyticsEnabledSearch() {
  const {
    trackSearch,
    trackClick,
    trackFilter,
    trackConversion,
  } = useSearchAnalytics({
    enabled: true,
    endpoint: '/api/v1/analytics',
  });

  const handleSearch = (query) => {
    trackSearch({
      query,
      timestamp: Date.now(),
      filters: currentFilters,
    });
  };

  const handleResultClick = (result, position) => {
    trackClick({
      resultId: result.id,
      position,
      query: currentQuery,
      timestamp: Date.now(),
    });
  };

  const handleFilterChange = (filters) => {
    trackFilter({
      filters,
      query: currentQuery,
      timestamp: Date.now(),
    });
  };

  const handlePurchase = (product) => {
    trackConversion({
      type: 'purchase',
      productId: product.id,
      value: product.price,
      query: currentQuery,
      timestamp: Date.now(),
    });
  };

  return (
    <SearchResults
      onResultClick={handleResultClick}
      onPurchase={handlePurchase}
    />
  );
}
```

### Complete Analytics Integration

```jsx
import {
  useSearch,
  useSearchAnalytics,
  useSearchHistory,
} from '@search/react/hooks';

function FullAnalyticsIntegration() {
  const search = useSearch();
  const history = useSearchHistory();
  const analytics = useSearchAnalytics({
    enabled: process.env.NODE_ENV === 'production',
  });

  // Track searches
  React.useEffect(() => {
    if (search.query) {
      analytics.trackSearch({
        query: search.query,
        filters: search.filters,
        resultsCount: search.totalResults,
        responseTime: search.responseTime,
      });

      history.addToHistory(search.query, {
        resultsCount: search.totalResults,
      });
    }
  }, [search.query]);

  // Track result clicks
  const handleResultClick = (result, index) => {
    analytics.trackClick({
      resultId: result.id,
      position: index + 1,
      query: search.query,
      score: result.score,
    });
  };

  // Track no results
  React.useEffect(() => {
    if (!search.loading && search.totalResults === 0 && search.query) {
      analytics.trackSearch({
        query: search.query,
        noResults: true,
      });
    }
  }, [search.loading, search.totalResults, search.query]);

  return (
    <SearchResults
      results={search.results}
      onResultClick={handleResultClick}
    />
  );
}
```

---

## Custom Hooks Examples

### useDebounce

```jsx
function useDebounce(value, delay = 300) {
  const [debouncedValue, setDebouncedValue] = React.useState(value);

  React.useEffect(() => {
    const handler = setTimeout(() => {
      setDebouncedValue(value);
    }, delay);

    return () => {
      clearTimeout(handler);
    };
  }, [value, delay]);

  return debouncedValue;
}

// Usage
function SearchWithDebounce() {
  const [query, setQuery] = React.useState('');
  const debouncedQuery = useDebounce(query, 500);
  const { results } = useSearch({ query: debouncedQuery });

  return (
    <SearchBox value={query} onChange={setQuery} />
  );
}
```

### useInfiniteSearch

```jsx
function useInfiniteSearch(options = {}) {
  const [page, setPage] = React.useState(1);
  const [allResults, setAllResults] = React.useState([]);

  const { results, loading, totalResults } = useSearch({
    ...options,
    page,
  });

  React.useEffect(() => {
    if (results.length > 0) {
      setAllResults((prev) =>
        page === 1 ? results : [...prev, ...results]
      );
    }
  }, [results, page]);

  const loadMore = React.useCallback(() => {
    setPage((p) => p + 1);
  }, []);

  const reset = React.useCallback(() => {
    setPage(1);
    setAllResults([]);
  }, []);

  const hasMore = allResults.length < totalResults;

  return {
    results: allResults,
    loading,
    hasMore,
    loadMore,
    reset,
  };
}

// Usage
function InfiniteScrollSearch() {
  const { results, loading, hasMore, loadMore } = useInfiniteSearch();
  const { ref, inView } = useInView();

  React.useEffect(() => {
    if (inView && hasMore && !loading) {
      loadMore();
    }
  }, [inView, hasMore, loading]);

  return (
    <>
      {results.map((result) => (
        <ResultCard key={result.id} result={result} />
      ))}
      {hasMore && <div ref={ref}>Loading...</div>}
    </>
  );
}
```

### useSearchState

```jsx
function useSearchState(storageKey = 'search-state') {
  const [state, setState] = React.useState(() => {
    try {
      const saved = localStorage.getItem(storageKey);
      return saved ? JSON.parse(saved) : {};
    } catch {
      return {};
    }
  });

  React.useEffect(() => {
    try {
      localStorage.setItem(storageKey, JSON.stringify(state));
    } catch (error) {
      console.error('Failed to save search state:', error);
    }
  }, [state, storageKey]);

  return [state, setState];
}

// Usage
function PersistentSearch() {
  const [searchState, setSearchState] = useSearchState();

  const search = useSearch({
    query: searchState.query || '',
    filters: searchState.filters || {},
    page: searchState.page || 1,
  });

  React.useEffect(() => {
    setSearchState({
      query: search.query,
      filters: search.filters,
      page: search.page,
    });
  }, [search.query, search.filters, search.page]);

  return <SearchInterface {...search} />;
}
```

### useSearchSuggestions

```jsx
function useSearchSuggestions(query, options = {}) {
  const [suggestions, setSuggestions] = React.useState([]);
  const [loading, setLoading] = React.useState(false);

  const debouncedQuery = useDebounce(query, options.debounce || 200);

  React.useEffect(() => {
    if (debouncedQuery.length < (options.minChars || 2)) {
      setSuggestions([]);
      return;
    }

    const fetchSuggestions = async () => {
      setLoading(true);
      try {
        const response = await fetch(
          `/api/suggestions?q=${encodeURIComponent(debouncedQuery)}`
        );
        const data = await response.json();
        setSuggestions(data.suggestions);
      } catch (error) {
        console.error('Failed to fetch suggestions:', error);
      } finally {
        setLoading(false);
      }
    };

    fetchSuggestions();
  }, [debouncedQuery, options.minChars]);

  return { suggestions, loading };
}

// Usage
function AutocompleteSearch() {
  const [query, setQuery] = React.useState('');
  const { suggestions, loading } = useSearchSuggestions(query);

  return (
    <SearchAutocomplete
      value={query}
      onChange={setQuery}
      suggestions={suggestions}
      loading={loading}
    />
  );
}
```

---

## Performance Optimization

### Memoization

```jsx
import { useSearch } from '@search/react/hooks';

function OptimizedSearch() {
  const search = useSearch();

  // Memoize expensive calculations
  const sortedResults = React.useMemo(() => {
    return [...search.results].sort((a, b) =>
      a.score > b.score ? -1 : 1
    );
  }, [search.results]);

  // Memoize callbacks
  const handleResultClick = React.useCallback(
    (result) => {
      console.log('Clicked:', result.id);
      analytics.trackClick(result);
    },
    [analytics]
  );

  return (
    <SearchResults
      results={sortedResults}
      onResultClick={handleResultClick}
    />
  );
}
```

### Virtual Scrolling

```jsx
import { useSearch } from '@search/react/hooks';
import { FixedSizeList } from 'react-window';

function VirtualizedResults() {
  const { results } = useSearch();

  const Row = React.memo(({ index, style }) => (
    <div style={style}>
      <ResultCard result={results[index]} />
    </div>
  ));

  return (
    <FixedSizeList
      height={600}
      itemCount={results.length}
      itemSize={120}
      width="100%"
    >
      {Row}
    </FixedSizeList>
  );
}
```

### Request Deduplication

```jsx
function useDedupedSearch() {
  const requestCache = React.useRef(new Map());

  const search = async (query, options) => {
    const cacheKey = JSON.stringify({ query, options });

    // Return cached promise if request is in flight
    if (requestCache.current.has(cacheKey)) {
      return requestCache.current.get(cacheKey);
    }

    const promise = performSearch(query, options)
      .finally(() => {
        requestCache.current.delete(cacheKey);
      });

    requestCache.current.set(cacheKey, promise);
    return promise;
  };

  return { search };
}
```

### Lazy Loading

```jsx
import { lazy, Suspense } from 'react';

const SearchResults = lazy(() => import('./SearchResults'));
const SearchFilters = lazy(() => import('./SearchFilters'));

function LazySearch() {
  const search = useSearch();

  return (
    <div>
      <SearchBox {...search} />

      <Suspense fallback={<div>Loading filters...</div>}>
        <SearchFilters {...search} />
      </Suspense>

      <Suspense fallback={<div>Loading results...</div>}>
        <SearchResults {...search} />
      </Suspense>
    </div>
  );
}
```

### Batched Updates

```jsx
import { unstable_batchedUpdates } from 'react-dom';

function useBatchedSearch() {
  const [query, setQuery] = React.useState('');
  const [filters, setFilters] = React.useState({});
  const [page, setPage] = React.useState(1);

  const updateSearch = React.useCallback((updates) => {
    unstable_batchedUpdates(() => {
      if (updates.query !== undefined) setQuery(updates.query);
      if (updates.filters !== undefined) setFilters(updates.filters);
      if (updates.page !== undefined) setPage(updates.page);
    });
  }, []);

  return { query, filters, page, updateSearch };
}
```

### Web Workers

```jsx
function useWebWorkerSearch() {
  const [results, setResults] = React.useState([]);
  const workerRef = React.useRef();

  React.useEffect(() => {
    workerRef.current = new Worker('/search-worker.js');

    workerRef.current.onmessage = (e) => {
      setResults(e.data.results);
    };

    return () => {
      workerRef.current?.terminate();
    };
  }, []);

  const search = React.useCallback((query) => {
    workerRef.current?.postMessage({ type: 'search', query });
  }, []);

  return { results, search };
}
```

---

## Next Steps

- Learn about [Components](./components.md) for UI implementation
- See [Styling Guide](./styling.md) for customization
- Check [SSR Integration](./ssr.md) for server-side rendering
