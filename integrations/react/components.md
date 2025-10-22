# React Components

Complete guide to using our React components for building search interfaces.

## Table of Contents

- [SearchBox Component](#searchbox-component)
- [SearchResults Component](#searchresults-component)
- [SearchFilters Component](#searchfilters-component)
- [SearchPagination Component](#searchpagination-component)
- [SearchAutocomplete Component](#searchautocomplete-component)
- [Accessibility Features](#accessibility-features)

---

## SearchBox Component

The `SearchBox` component provides a fully-featured search input with debouncing, keyboard navigation, and customizable styling.

### Props

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `value` | `string` | `""` | Controlled input value |
| `onChange` | `(value: string) => void` | Required | Callback when value changes |
| `onSubmit` | `(value: string) => void` | - | Callback when form is submitted |
| `placeholder` | `string` | `"Search..."` | Input placeholder text |
| `debounce` | `number` | `300` | Debounce delay in milliseconds |
| `autoFocus` | `boolean` | `false` | Auto-focus on mount |
| `clearable` | `boolean` | `true` | Show clear button |
| `loading` | `boolean` | `false` | Show loading indicator |
| `disabled` | `boolean` | `false` | Disable input |
| `className` | `string` | - | Custom CSS class |
| `inputProps` | `object` | - | Additional input attributes |
| `icon` | `ReactNode` | - | Custom search icon |
| `onFocus` | `() => void` | - | Focus event handler |
| `onBlur` | `() => void` | - | Blur event handler |

### Basic Usage

```jsx
import { SearchBox } from '@search/react';

function App() {
  const [query, setQuery] = React.useState('');

  return (
    <SearchBox
      value={query}
      onChange={setQuery}
      placeholder="Search products..."
      autoFocus
    />
  );
}
```

### Advanced Usage with Debouncing

```jsx
import { SearchBox } from '@search/react';
import { useSearch } from '@search/react/hooks';

function SearchInterface() {
  const [query, setQuery] = React.useState('');
  const { search, loading } = useSearch();

  const handleSearch = React.useCallback((value) => {
    setQuery(value);
    search(value);
  }, [search]);

  return (
    <SearchBox
      value={query}
      onChange={handleSearch}
      loading={loading}
      debounce={500}
      placeholder="Search documentation..."
      clearable
    />
  );
}
```

### Custom Styling

```jsx
import { SearchBox } from '@search/react';
import { MagnifyingGlass } from './icons';

function StyledSearchBox() {
  const [query, setQuery] = React.useState('');

  return (
    <SearchBox
      value={query}
      onChange={setQuery}
      className="search-box-custom"
      icon={<MagnifyingGlass size={20} />}
      inputProps={{
        'aria-label': 'Search products',
        style: {
          fontSize: '16px',
          padding: '12px 16px',
        }
      }}
    />
  );
}
```

### Accessibility

The SearchBox component includes:
- `role="search"` on the form wrapper
- Proper `aria-label` and `aria-labelledby` support
- `aria-busy` when loading
- Keyboard navigation (Escape to clear, Enter to submit)
- Screen reader announcements for loading and clearing

---

## SearchResults Component

The `SearchResults` component displays search results with customizable rendering, highlighting, and loading states.

### Props

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `results` | `SearchResult[]` | `[]` | Array of search results |
| `loading` | `boolean` | `false` | Show loading state |
| `error` | `Error \| null` | `null` | Error to display |
| `renderResult` | `(result: SearchResult) => ReactNode` | - | Custom result renderer |
| `highlight` | `boolean` | `true` | Enable text highlighting |
| `highlightColor` | `string` | `"#ffeb3b"` | Highlight background color |
| `query` | `string` | - | Search query for highlighting |
| `emptyState` | `ReactNode` | - | Custom empty state component |
| `errorState` | `ReactNode` | - | Custom error state component |
| `loadingState` | `ReactNode` | - | Custom loading state component |
| `className` | `string` | - | Custom CSS class |
| `onResultClick` | `(result: SearchResult) => void` | - | Click handler for results |

### Types

```typescript
interface SearchResult {
  id: string;
  title: string;
  description?: string;
  url?: string;
  metadata?: Record<string, any>;
  score?: number;
  highlights?: {
    field: string;
    snippets: string[];
  }[];
}
```

### Basic Usage

```jsx
import { SearchResults } from '@search/react';

function ResultsList() {
  const { results, loading, error } = useSearch();

  return (
    <SearchResults
      results={results}
      loading={loading}
      error={error}
      query={query}
    />
  );
}
```

### Custom Result Rendering

```jsx
import { SearchResults } from '@search/react';

function CustomResults() {
  const { results, loading } = useSearch();

  const renderResult = (result) => (
    <div className="result-card">
      <img src={result.metadata.thumbnail} alt="" />
      <div className="result-content">
        <h3>{result.title}</h3>
        <p>{result.description}</p>
        <div className="result-meta">
          <span>{result.metadata.category}</span>
          <span>Score: {result.score?.toFixed(2)}</span>
        </div>
      </div>
    </div>
  );

  return (
    <SearchResults
      results={results}
      loading={loading}
      renderResult={renderResult}
      onResultClick={(result) => {
        console.log('Result clicked:', result.id);
      }}
    />
  );
}
```

### With Custom States

```jsx
import { SearchResults } from '@search/react';
import { Loader, EmptyBox, ErrorIcon } from './icons';

function ResultsWithStates() {
  const { results, loading, error, query } = useSearch();

  return (
    <SearchResults
      results={results}
      loading={loading}
      error={error}
      query={query}
      loadingState={
        <div className="loading-state">
          <Loader />
          <p>Searching...</p>
        </div>
      }
      emptyState={
        <div className="empty-state">
          <EmptyBox />
          <h3>No results found</h3>
          <p>Try adjusting your search terms or filters</p>
        </div>
      }
      errorState={
        <div className="error-state">
          <ErrorIcon />
          <h3>Something went wrong</h3>
          <p>{error?.message}</p>
        </div>
      }
    />
  );
}
```

### Highlighting Configuration

```jsx
import { SearchResults } from '@search/react';

function HighlightedResults() {
  const { results, query } = useSearch();

  return (
    <SearchResults
      results={results}
      query={query}
      highlight={true}
      highlightColor="#4CAF50"
      className="results-highlighted"
    />
  );
}
```

---

## SearchFilters Component

The `SearchFilters` component provides faceted search with checkboxes, ranges, and custom filter types.

### Props

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `facets` | `Facet[]` | `[]` | Available facets |
| `selectedFilters` | `Record<string, any>` | `{}` | Currently selected filters |
| `onChange` | `(filters: Record<string, any>) => void` | Required | Filter change handler |
| `loading` | `boolean` | `false` | Show loading state |
| `collapsible` | `boolean` | `true` | Allow collapsing facets |
| `defaultExpanded` | `string[]` | `[]` | Initially expanded facets |
| `showCounts` | `boolean` | `true` | Show result counts |
| `className` | `string` | - | Custom CSS class |

### Types

```typescript
interface Facet {
  id: string;
  label: string;
  type: 'checkbox' | 'range' | 'radio' | 'select';
  options?: FacetOption[];
  min?: number;
  max?: number;
}

interface FacetOption {
  value: string;
  label: string;
  count?: number;
}
```

### Basic Usage

```jsx
import { SearchFilters } from '@search/react';

function FilterSidebar() {
  const [filters, setFilters] = React.useState({});

  const facets = [
    {
      id: 'category',
      label: 'Category',
      type: 'checkbox',
      options: [
        { value: 'electronics', label: 'Electronics', count: 42 },
        { value: 'books', label: 'Books', count: 38 },
        { value: 'clothing', label: 'Clothing', count: 27 },
      ],
    },
    {
      id: 'price',
      label: 'Price Range',
      type: 'range',
      min: 0,
      max: 1000,
    },
  ];

  return (
    <SearchFilters
      facets={facets}
      selectedFilters={filters}
      onChange={setFilters}
      showCounts
    />
  );
}
```

### Advanced Filters with Search

```jsx
import { SearchFilters } from '@search/react';
import { useSearch } from '@search/react/hooks';

function AdvancedFilters() {
  const { filters, setFilters, facets, loading } = useSearch();

  const customFacets = [
    {
      id: 'brand',
      label: 'Brand',
      type: 'checkbox',
      options: facets.brands?.map(b => ({
        value: b.value,
        label: b.label,
        count: b.count,
      })) || [],
    },
    {
      id: 'rating',
      label: 'Rating',
      type: 'range',
      min: 0,
      max: 5,
    },
    {
      id: 'availability',
      label: 'Availability',
      type: 'radio',
      options: [
        { value: 'in-stock', label: 'In Stock', count: 156 },
        { value: 'out-of-stock', label: 'Out of Stock', count: 12 },
        { value: 'pre-order', label: 'Pre-Order', count: 8 },
      ],
    },
  ];

  return (
    <SearchFilters
      facets={customFacets}
      selectedFilters={filters}
      onChange={setFilters}
      loading={loading}
      collapsible
      defaultExpanded={['brand', 'rating']}
    />
  );
}
```

### Custom Filter Rendering

```jsx
import { SearchFilters } from '@search/react';

function CustomFilters() {
  const [filters, setFilters] = React.useState({});

  const handleFilterChange = (newFilters) => {
    setFilters(newFilters);
    // Track analytics
    trackEvent('filter_changed', {
      filters: newFilters,
    });
  };

  return (
    <div className="filter-container">
      <div className="filter-header">
        <h3>Filters</h3>
        {Object.keys(filters).length > 0 && (
          <button onClick={() => setFilters({})}>
            Clear All
          </button>
        )}
      </div>
      <SearchFilters
        facets={facets}
        selectedFilters={filters}
        onChange={handleFilterChange}
        className="custom-filters"
      />
    </div>
  );
}
```

---

## SearchPagination Component

The `SearchPagination` component provides page navigation for search results.

### Props

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `currentPage` | `number` | `1` | Current page number |
| `totalPages` | `number` | Required | Total number of pages |
| `onPageChange` | `(page: number) => void` | Required | Page change handler |
| `pageSize` | `number` | `10` | Results per page |
| `totalResults` | `number` | - | Total number of results |
| `showPageSize` | `boolean` | `true` | Show page size selector |
| `pageSizeOptions` | `number[]` | `[10, 25, 50, 100]` | Page size options |
| `maxPages` | `number` | `7` | Max page buttons to show |
| `className` | `string` | - | Custom CSS class |
| `showFirstLast` | `boolean` | `true` | Show first/last buttons |

### Basic Usage

```jsx
import { SearchPagination } from '@search/react';

function PaginatedResults() {
  const [page, setPage] = React.useState(1);
  const { results, totalResults } = useSearch({ page });

  const totalPages = Math.ceil(totalResults / 10);

  return (
    <>
      <SearchResults results={results} />
      <SearchPagination
        currentPage={page}
        totalPages={totalPages}
        onPageChange={setPage}
        totalResults={totalResults}
      />
    </>
  );
}
```

### With Custom Page Sizes

```jsx
import { SearchPagination } from '@search/react';

function CustomPagination() {
  const [page, setPage] = React.useState(1);
  const [pageSize, setPageSize] = React.useState(25);
  const { results, totalResults } = useSearch({ page, pageSize });

  const totalPages = Math.ceil(totalResults / pageSize);

  const handlePageChange = (newPage) => {
    setPage(newPage);
    window.scrollTo({ top: 0, behavior: 'smooth' });
  };

  const handlePageSizeChange = (newSize) => {
    setPageSize(newSize);
    setPage(1); // Reset to first page
  };

  return (
    <SearchPagination
      currentPage={page}
      totalPages={totalPages}
      onPageChange={handlePageChange}
      pageSize={pageSize}
      onPageSizeChange={handlePageSizeChange}
      pageSizeOptions={[10, 25, 50, 100]}
      totalResults={totalResults}
      maxPages={10}
      showFirstLast
    />
  );
}
```

### Infinite Scroll Alternative

```jsx
import { useInfiniteSearch } from '@search/react/hooks';
import { useInView } from 'react-intersection-observer';

function InfiniteResults() {
  const {
    results,
    loading,
    hasMore,
    loadMore,
  } = useInfiniteSearch();

  const { ref, inView } = useInView();

  React.useEffect(() => {
    if (inView && hasMore && !loading) {
      loadMore();
    }
  }, [inView, hasMore, loading, loadMore]);

  return (
    <>
      <SearchResults results={results} />
      {hasMore && (
        <div ref={ref} className="loading-trigger">
          {loading ? 'Loading more...' : 'Scroll for more'}
        </div>
      )}
    </>
  );
}
```

---

## SearchAutocomplete Component

The `SearchAutocomplete` component provides real-time search suggestions with keyboard navigation.

### Props

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `value` | `string` | `""` | Current input value |
| `onChange` | `(value: string) => void` | Required | Value change handler |
| `onSelect` | `(suggestion: Suggestion) => void` | Required | Suggestion select handler |
| `suggestions` | `Suggestion[]` | `[]` | Available suggestions |
| `loading` | `boolean` | `false` | Show loading state |
| `placeholder` | `string` | `"Search..."` | Input placeholder |
| `maxSuggestions` | `number` | `10` | Max suggestions to show |
| `debounce` | `number` | `200` | Debounce delay |
| `minChars` | `number` | `2` | Min characters to show suggestions |
| `highlightMatch` | `boolean` | `true` | Highlight matching text |
| `showRecent` | `boolean` | `true` | Show recent searches |
| `className` | `string` | - | Custom CSS class |

### Types

```typescript
interface Suggestion {
  id: string;
  text: string;
  category?: string;
  metadata?: Record<string, any>;
}
```

### Basic Usage

```jsx
import { SearchAutocomplete } from '@search/react';

function AutocompleteSearch() {
  const [query, setQuery] = React.useState('');
  const { suggestions, loading } = useSuggestions(query);

  const handleSelect = (suggestion) => {
    setQuery(suggestion.text);
    // Perform search
    performSearch(suggestion.text);
  };

  return (
    <SearchAutocomplete
      value={query}
      onChange={setQuery}
      onSelect={handleSelect}
      suggestions={suggestions}
      loading={loading}
      placeholder="Search products..."
    />
  );
}
```

### With Categories

```jsx
import { SearchAutocomplete } from '@search/react';

function CategorizedAutocomplete() {
  const [query, setQuery] = React.useState('');
  const suggestions = [
    { id: '1', text: 'iPhone 15', category: 'Products' },
    { id: '2', text: 'iPhone cases', category: 'Products' },
    { id: '3', text: 'How to reset iPhone', category: 'Help' },
    { id: '4', text: 'iPhone warranty', category: 'Support' },
  ];

  const renderSuggestion = (suggestion) => (
    <div className="suggestion-item">
      <span className="suggestion-text">{suggestion.text}</span>
      <span className="suggestion-category">{suggestion.category}</span>
    </div>
  );

  return (
    <SearchAutocomplete
      value={query}
      onChange={setQuery}
      onSelect={(s) => console.log('Selected:', s)}
      suggestions={suggestions}
      renderSuggestion={renderSuggestion}
      highlightMatch
    />
  );
}
```

### With Recent Searches

```jsx
import { SearchAutocomplete } from '@search/react';
import { useSearchHistory } from '@search/react/hooks';

function AutocompleteWithHistory() {
  const [query, setQuery] = React.useState('');
  const { history, addToHistory } = useSearchHistory();
  const { suggestions } = useSuggestions(query);

  const allSuggestions = query.length < 2
    ? history.map(h => ({ ...h, category: 'Recent' }))
    : suggestions;

  const handleSelect = (suggestion) => {
    setQuery(suggestion.text);
    addToHistory(suggestion);
    performSearch(suggestion.text);
  };

  return (
    <SearchAutocomplete
      value={query}
      onChange={setQuery}
      onSelect={handleSelect}
      suggestions={allSuggestions}
      minChars={0}
      showRecent
      placeholder="Search..."
    />
  );
}
```

---

## Accessibility Features

All components follow WAI-ARIA best practices for search interfaces.

### Keyboard Navigation

- `Tab` / `Shift+Tab` - Navigate between elements
- `Enter` - Submit search or select suggestion
- `Escape` - Close suggestions or clear search
- `ArrowUp` / `ArrowDown` - Navigate suggestions
- `Home` / `End` - First/last suggestion

### Screen Reader Support

```jsx
import { SearchBox, SearchResults } from '@search/react';

function AccessibleSearch() {
  const [query, setQuery] = React.useState('');
  const { results, loading } = useSearch(query);

  return (
    <div role="search" aria-label="Site search">
      <SearchBox
        value={query}
        onChange={setQuery}
        inputProps={{
          'aria-label': 'Search query',
          'aria-describedby': 'search-instructions',
          'aria-controls': 'search-results',
        }}
      />
      <div id="search-instructions" className="sr-only">
        Type to search. Results will appear below.
      </div>
      <div
        id="search-results"
        role="region"
        aria-live="polite"
        aria-atomic="false"
        aria-label={`${results.length} search results`}
      >
        <SearchResults
          results={results}
          loading={loading}
        />
      </div>
    </div>
  );
}
```

### Focus Management

```jsx
import { SearchBox, SearchAutocomplete } from '@search/react';
import { useFocusTrap } from '@search/react/hooks';

function FocusManaged() {
  const [query, setQuery] = React.useState('');
  const [showResults, setShowResults] = React.useState(false);
  const containerRef = React.useRef(null);

  useFocusTrap(containerRef, showResults);

  return (
    <div ref={containerRef}>
      <SearchAutocomplete
        value={query}
        onChange={(value) => {
          setQuery(value);
          setShowResults(value.length > 0);
        }}
        onSelect={(suggestion) => {
          setQuery(suggestion.text);
          setShowResults(false);
        }}
        autoFocus
      />
    </div>
  );
}
```

### ARIA Live Regions

```jsx
function AriaLiveSearch() {
  const { results, loading, query } = useSearch();

  return (
    <>
      <SearchBox value={query} onChange={setQuery} />

      <div
        role="status"
        aria-live="polite"
        aria-atomic="true"
        className="sr-only"
      >
        {loading && 'Searching...'}
        {!loading && results.length > 0 &&
          `Found ${results.length} results for ${query}`}
        {!loading && results.length === 0 && query &&
          'No results found'}
      </div>

      <SearchResults results={results} />
    </>
  );
}
```

### Complete Accessible Example

```jsx
import {
  SearchBox,
  SearchResults,
  SearchFilters,
  SearchPagination,
} from '@search/react';

function AccessibleSearchInterface() {
  const [query, setQuery] = React.useState('');
  const [filters, setFilters] = React.useState({});
  const [page, setPage] = React.useState(1);

  const { results, loading, totalResults, facets } = useSearch({
    query,
    filters,
    page,
  });

  const totalPages = Math.ceil(totalResults / 10);

  return (
    <div className="search-interface">
      <header>
        <h1 id="search-heading">Product Search</h1>
      </header>

      <div role="search" aria-labelledby="search-heading">
        <SearchBox
          value={query}
          onChange={setQuery}
          inputProps={{
            'aria-label': 'Search products',
            'aria-controls': 'search-results',
            'aria-describedby': 'search-help',
          }}
          autoFocus
        />
        <p id="search-help" className="sr-only">
          Enter keywords to search for products.
          Use filters to narrow your results.
        </p>
      </div>

      <div className="search-body">
        <aside
          role="complementary"
          aria-label="Search filters"
          className="filters"
        >
          <h2>Filter Results</h2>
          <SearchFilters
            facets={facets}
            selectedFilters={filters}
            onChange={setFilters}
          />
        </aside>

        <main className="results">
          <div
            role="status"
            aria-live="polite"
            aria-atomic="true"
          >
            {loading && (
              <div className="sr-only">Loading results...</div>
            )}
            {!loading && (
              <div className="results-summary">
                {totalResults} results found
              </div>
            )}
          </div>

          <div
            id="search-results"
            role="region"
            aria-label="Search results"
          >
            <SearchResults
              results={results}
              loading={loading}
              query={query}
            />
          </div>

          <nav aria-label="Search results pagination">
            <SearchPagination
              currentPage={page}
              totalPages={totalPages}
              onPageChange={setPage}
              totalResults={totalResults}
            />
          </nav>
        </main>
      </div>
    </div>
  );
}
```

---

## Next Steps

- Learn about [React Hooks](./hooks.md) for state management
- See [Styling Guide](./styling.md) for customization options
- Check [SSR Integration](./ssr.md) for server-side rendering
