# Styling Guide

Comprehensive guide to styling search components with various CSS approaches.

## Table of Contents

- [CSS Modules](#css-modules)
- [Styled Components](#styled-components)
- [Tailwind CSS](#tailwind-css)
- [Custom Themes](#custom-themes)
- [Dark Mode Support](#dark-mode-support)
- [Responsive Design](#responsive-design)
- [Animation Examples](#animation-examples)

---

## CSS Modules

CSS Modules provide scoped styling with minimal setup.

### Basic Setup

```css
/* SearchBox.module.css */
.searchBox {
  position: relative;
  width: 100%;
  max-width: 600px;
}

.input {
  width: 100%;
  padding: 12px 48px 12px 16px;
  font-size: 16px;
  border: 2px solid #e0e0e0;
  border-radius: 8px;
  transition: all 0.2s ease;
}

.input:focus {
  outline: none;
  border-color: #2196f3;
  box-shadow: 0 0 0 3px rgba(33, 150, 243, 0.1);
}

.input::placeholder {
  color: #9e9e9e;
}

.clearButton {
  position: absolute;
  right: 12px;
  top: 50%;
  transform: translateY(-50%);
  background: none;
  border: none;
  cursor: pointer;
  padding: 4px;
  color: #757575;
  transition: color 0.2s ease;
}

.clearButton:hover {
  color: #212121;
}

.loading {
  position: absolute;
  right: 12px;
  top: 50%;
  transform: translateY(-50%);
}
```

```jsx
// SearchBox.jsx
import styles from './SearchBox.module.css';
import { SearchBox } from '@search/react';

function StyledSearchBox() {
  return (
    <div className={styles.searchBox}>
      <SearchBox
        className={styles.input}
        clearButtonClassName={styles.clearButton}
        loadingClassName={styles.loading}
      />
    </div>
  );
}
```

### SearchResults Styling

```css
/* SearchResults.module.css */
.container {
  margin-top: 24px;
}

.result {
  padding: 20px;
  margin-bottom: 16px;
  background: #ffffff;
  border: 1px solid #e0e0e0;
  border-radius: 8px;
  transition: all 0.2s ease;
  cursor: pointer;
}

.result:hover {
  border-color: #2196f3;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.08);
  transform: translateY(-2px);
}

.title {
  font-size: 18px;
  font-weight: 600;
  color: #212121;
  margin: 0 0 8px 0;
}

.description {
  font-size: 14px;
  color: #616161;
  line-height: 1.5;
  margin: 0 0 12px 0;
}

.highlight {
  background-color: #ffeb3b;
  padding: 2px 4px;
  font-weight: 500;
}

.metadata {
  display: flex;
  gap: 12px;
  font-size: 12px;
  color: #9e9e9e;
}

.loading {
  display: flex;
  justify-content: center;
  align-items: center;
  padding: 48px;
}

.empty {
  text-align: center;
  padding: 48px;
  color: #9e9e9e;
}
```

```jsx
import styles from './SearchResults.module.css';
import { SearchResults } from '@search/react';

function StyledResults() {
  const renderResult = (result) => (
    <div className={styles.result}>
      <h3 className={styles.title}>{result.title}</h3>
      <p className={styles.description}>{result.description}</p>
      <div className={styles.metadata}>
        <span>{result.metadata.category}</span>
        <span>{result.metadata.date}</span>
      </div>
    </div>
  );

  return (
    <div className={styles.container}>
      <SearchResults
        renderResult={renderResult}
        highlightClassName={styles.highlight}
        loadingClassName={styles.loading}
        emptyClassName={styles.empty}
      />
    </div>
  );
}
```

### SearchFilters Styling

```css
/* SearchFilters.module.css */
.filters {
  padding: 20px;
  background: #f5f5f5;
  border-radius: 8px;
}

.facet {
  margin-bottom: 24px;
}

.facetHeader {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 12px;
  cursor: pointer;
}

.facetTitle {
  font-size: 14px;
  font-weight: 600;
  color: #212121;
  margin: 0;
}

.facetToggle {
  background: none;
  border: none;
  cursor: pointer;
  padding: 4px;
  color: #757575;
}

.facetOptions {
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.option {
  display: flex;
  align-items: center;
  gap: 8px;
}

.checkbox {
  width: 18px;
  height: 18px;
  cursor: pointer;
}

.optionLabel {
  font-size: 14px;
  color: #424242;
  cursor: pointer;
  flex: 1;
}

.optionCount {
  font-size: 12px;
  color: #9e9e9e;
}

.rangeFilter {
  padding: 8px 0;
}

.rangeInputs {
  display: flex;
  gap: 12px;
  margin-top: 8px;
}

.rangeInput {
  flex: 1;
  padding: 8px;
  border: 1px solid #e0e0e0;
  border-radius: 4px;
  font-size: 14px;
}
```

---

## Styled Components

Styled Components provide a CSS-in-JS solution with full theming support.

### Setup

```bash
npm install styled-components
```

### SearchBox Component

```jsx
import styled from 'styled-components';
import { SearchBox } from '@search/react';

const SearchBoxContainer = styled.div`
  position: relative;
  width: 100%;
  max-width: 600px;
  margin: 0 auto;
`;

const StyledInput = styled.input`
  width: 100%;
  padding: ${props => props.theme.spacing.md} 48px
    ${props => props.theme.spacing.md} ${props => props.theme.spacing.md};
  font-size: ${props => props.theme.fontSize.md};
  border: 2px solid ${props => props.theme.colors.border};
  border-radius: ${props => props.theme.borderRadius.md};
  background: ${props => props.theme.colors.background};
  color: ${props => props.theme.colors.text};
  transition: all 0.2s ease;

  &:focus {
    outline: none;
    border-color: ${props => props.theme.colors.primary};
    box-shadow: 0 0 0 3px ${props => props.theme.colors.primaryLight};
  }

  &::placeholder {
    color: ${props => props.theme.colors.textSecondary};
  }

  &:disabled {
    background: ${props => props.theme.colors.disabled};
    cursor: not-allowed;
  }
`;

const ClearButton = styled.button`
  position: absolute;
  right: 12px;
  top: 50%;
  transform: translateY(-50%);
  background: none;
  border: none;
  cursor: pointer;
  padding: 4px;
  color: ${props => props.theme.colors.textSecondary};
  transition: color 0.2s ease;

  &:hover {
    color: ${props => props.theme.colors.text};
  }
`;

const LoadingSpinner = styled.div`
  position: absolute;
  right: 12px;
  top: 50%;
  transform: translateY(-50%);
  width: 20px;
  height: 20px;
  border: 2px solid ${props => props.theme.colors.border};
  border-top-color: ${props => props.theme.colors.primary};
  border-radius: 50%;
  animation: spin 0.6s linear infinite;

  @keyframes spin {
    to { transform: translateY(-50%) rotate(360deg); }
  }
`;

function StyledSearchBox({ value, onChange, loading, ...props }) {
  return (
    <SearchBoxContainer>
      <SearchBox
        value={value}
        onChange={onChange}
        as={StyledInput}
        {...props}
      />
      {loading && <LoadingSpinner />}
    </SearchBoxContainer>
  );
}
```

### SearchResults Component

```jsx
import styled from 'styled-components';

const ResultsContainer = styled.div`
  margin-top: ${props => props.theme.spacing.lg};
`;

const ResultCard = styled.div`
  padding: ${props => props.theme.spacing.lg};
  margin-bottom: ${props => props.theme.spacing.md};
  background: ${props => props.theme.colors.background};
  border: 1px solid ${props => props.theme.colors.border};
  border-radius: ${props => props.theme.borderRadius.md};
  transition: all 0.2s ease;
  cursor: pointer;

  &:hover {
    border-color: ${props => props.theme.colors.primary};
    box-shadow: ${props => props.theme.shadows.md};
    transform: translateY(-2px);
  }
`;

const ResultTitle = styled.h3`
  font-size: ${props => props.theme.fontSize.lg};
  font-weight: 600;
  color: ${props => props.theme.colors.text};
  margin: 0 0 ${props => props.theme.spacing.sm} 0;
`;

const ResultDescription = styled.p`
  font-size: ${props => props.theme.fontSize.sm};
  color: ${props => props.theme.colors.textSecondary};
  line-height: 1.6;
  margin: 0 0 ${props => props.theme.spacing.md} 0;
`;

const Highlight = styled.mark`
  background-color: ${props => props.theme.colors.highlight};
  padding: 2px 4px;
  font-weight: 500;
  border-radius: 2px;
`;

const ResultMeta = styled.div`
  display: flex;
  gap: ${props => props.theme.spacing.md};
  font-size: ${props => props.theme.fontSize.xs};
  color: ${props => props.theme.colors.textSecondary};
`;

const EmptyState = styled.div`
  text-align: center;
  padding: ${props => props.theme.spacing.xl};
  color: ${props => props.theme.colors.textSecondary};
`;

function StyledResults({ results, onResultClick }) {
  if (results.length === 0) {
    return (
      <EmptyState>
        <h3>No results found</h3>
        <p>Try adjusting your search terms</p>
      </EmptyState>
    );
  }

  return (
    <ResultsContainer>
      {results.map((result) => (
        <ResultCard
          key={result.id}
          onClick={() => onResultClick(result)}
        >
          <ResultTitle>{result.title}</ResultTitle>
          <ResultDescription>{result.description}</ResultDescription>
          <ResultMeta>
            <span>{result.metadata.category}</span>
            <span>{result.metadata.date}</span>
          </ResultMeta>
        </ResultCard>
      ))}
    </ResultsContainer>
  );
}
```

### Theme Provider

```jsx
import { ThemeProvider } from 'styled-components';

const theme = {
  colors: {
    primary: '#2196f3',
    primaryLight: 'rgba(33, 150, 243, 0.1)',
    background: '#ffffff',
    text: '#212121',
    textSecondary: '#757575',
    border: '#e0e0e0',
    highlight: '#ffeb3b',
    disabled: '#f5f5f5',
    error: '#f44336',
    success: '#4caf50',
  },
  fontSize: {
    xs: '12px',
    sm: '14px',
    md: '16px',
    lg: '18px',
    xl: '24px',
  },
  spacing: {
    xs: '4px',
    sm: '8px',
    md: '16px',
    lg: '24px',
    xl: '32px',
  },
  borderRadius: {
    sm: '4px',
    md: '8px',
    lg: '12px',
  },
  shadows: {
    sm: '0 2px 4px rgba(0, 0, 0, 0.1)',
    md: '0 4px 12px rgba(0, 0, 0, 0.15)',
    lg: '0 8px 24px rgba(0, 0, 0, 0.2)',
  },
};

function App() {
  return (
    <ThemeProvider theme={theme}>
      <SearchInterface />
    </ThemeProvider>
  );
}
```

---

## Tailwind CSS

Tailwind CSS provides utility-first styling for rapid development.

### Setup

```bash
npm install -D tailwindcss postcss autoprefixer
npx tailwindcss init -p
```

```js
// tailwind.config.js
module.exports = {
  content: [
    './src/**/*.{js,jsx,ts,tsx}',
  ],
  theme: {
    extend: {
      colors: {
        primary: '#2196f3',
      },
    },
  },
  plugins: [],
};
```

### SearchBox Component

```jsx
import { SearchBox } from '@search/react';

function TailwindSearchBox() {
  const [query, setQuery] = React.useState('');

  return (
    <div className="relative w-full max-w-2xl mx-auto">
      <SearchBox
        value={query}
        onChange={setQuery}
        className="w-full px-4 py-3 pr-12 text-base border-2 border-gray-300 rounded-lg
                   focus:outline-none focus:border-blue-500 focus:ring-4 focus:ring-blue-100
                   placeholder-gray-400 transition-all duration-200
                   disabled:bg-gray-100 disabled:cursor-not-allowed"
        placeholder="Search..."
      />
    </div>
  );
}
```

### SearchResults Component

```jsx
function TailwindResults({ results, onResultClick }) {
  return (
    <div className="mt-6 space-y-4">
      {results.length === 0 ? (
        <div className="text-center py-12 text-gray-500">
          <h3 className="text-lg font-semibold mb-2">No results found</h3>
          <p className="text-sm">Try adjusting your search terms</p>
        </div>
      ) : (
        results.map((result) => (
          <div
            key={result.id}
            onClick={() => onResultClick(result)}
            className="p-6 bg-white border border-gray-200 rounded-lg
                       hover:border-blue-500 hover:shadow-lg hover:-translate-y-1
                       transition-all duration-200 cursor-pointer"
          >
            <h3 className="text-lg font-semibold text-gray-900 mb-2">
              {result.title}
            </h3>
            <p className="text-sm text-gray-600 leading-relaxed mb-3">
              {result.description}
            </p>
            <div className="flex gap-3 text-xs text-gray-500">
              <span>{result.metadata.category}</span>
              <span>{result.metadata.date}</span>
            </div>
          </div>
        ))
      )}
    </div>
  );
}
```

### SearchFilters Component

```jsx
function TailwindFilters({ facets, filters, onChange }) {
  return (
    <div className="p-5 bg-gray-50 rounded-lg">
      <h2 className="text-base font-semibold text-gray-900 mb-4">Filters</h2>

      {facets.map((facet) => (
        <div key={facet.id} className="mb-6 last:mb-0">
          <h3 className="text-sm font-medium text-gray-900 mb-3">
            {facet.label}
          </h3>

          <div className="space-y-2">
            {facet.options.map((option) => (
              <label
                key={option.value}
                className="flex items-center gap-2 cursor-pointer group"
              >
                <input
                  type="checkbox"
                  checked={filters[facet.id]?.includes(option.value)}
                  onChange={() => {
                    // Handle filter change
                  }}
                  className="w-4 h-4 text-blue-600 border-gray-300 rounded
                             focus:ring-2 focus:ring-blue-500 cursor-pointer"
                />
                <span className="text-sm text-gray-700 flex-1 group-hover:text-gray-900">
                  {option.label}
                </span>
                <span className="text-xs text-gray-500">
                  {option.count}
                </span>
              </label>
            ))}
          </div>
        </div>
      ))}
    </div>
  );
}
```

### Complete Interface

```jsx
function TailwindSearchInterface() {
  const [query, setQuery] = React.useState('');
  const [filters, setFilters] = React.useState({});
  const { results, facets, loading } = useSearch({ query, filters });

  return (
    <div className="min-h-screen bg-gray-100">
      <header className="bg-white border-b border-gray-200">
        <div className="max-w-7xl mx-auto px-4 py-6">
          <h1 className="text-2xl font-bold text-gray-900 mb-4">
            Product Search
          </h1>
          <TailwindSearchBox value={query} onChange={setQuery} />
        </div>
      </header>

      <div className="max-w-7xl mx-auto px-4 py-8">
        <div className="grid grid-cols-1 lg:grid-cols-4 gap-8">
          {/* Filters Sidebar */}
          <aside className="lg:col-span-1">
            <TailwindFilters
              facets={facets}
              filters={filters}
              onChange={setFilters}
            />
          </aside>

          {/* Results */}
          <main className="lg:col-span-3">
            {loading ? (
              <div className="flex items-center justify-center py-12">
                <div className="animate-spin rounded-full h-12 w-12 border-b-2 border-blue-600" />
              </div>
            ) : (
              <TailwindResults results={results} />
            )}
          </main>
        </div>
      </div>
    </div>
  );
}
```

---

## Custom Themes

Create reusable theme systems for consistent styling.

### Theme Definition

```js
// themes.js
export const lightTheme = {
  name: 'light',
  colors: {
    primary: '#2196f3',
    secondary: '#00bcd4',
    background: '#ffffff',
    surface: '#f5f5f5',
    text: '#212121',
    textSecondary: '#757575',
    border: '#e0e0e0',
    highlight: '#ffeb3b',
    error: '#f44336',
    success: '#4caf50',
  },
  typography: {
    fontFamily: '-apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif',
    fontSize: {
      xs: '12px',
      sm: '14px',
      base: '16px',
      lg: '18px',
      xl: '24px',
      xxl: '32px',
    },
    fontWeight: {
      normal: 400,
      medium: 500,
      semibold: 600,
      bold: 700,
    },
  },
  spacing: {
    xs: 4,
    sm: 8,
    md: 16,
    lg: 24,
    xl: 32,
    xxl: 48,
  },
  borderRadius: {
    sm: 4,
    md: 8,
    lg: 12,
    full: 9999,
  },
  shadows: {
    sm: '0 1px 3px rgba(0, 0, 0, 0.12)',
    md: '0 4px 6px rgba(0, 0, 0, 0.1)',
    lg: '0 10px 15px rgba(0, 0, 0, 0.1)',
    xl: '0 20px 25px rgba(0, 0, 0, 0.15)',
  },
  transitions: {
    fast: '150ms ease',
    base: '200ms ease',
    slow: '300ms ease',
  },
};

export const darkTheme = {
  ...lightTheme,
  name: 'dark',
  colors: {
    primary: '#64b5f6',
    secondary: '#4dd0e1',
    background: '#121212',
    surface: '#1e1e1e',
    text: '#ffffff',
    textSecondary: '#b0b0b0',
    border: '#2c2c2c',
    highlight: '#ffd54f',
    error: '#ef5350',
    success: '#66bb6a',
  },
};
```

### Theme Context

```jsx
import React from 'react';

const ThemeContext = React.createContext();

export function ThemeProvider({ children, initialTheme = 'light' }) {
  const [themeName, setThemeName] = React.useState(initialTheme);

  const theme = themeName === 'dark' ? darkTheme : lightTheme;

  const toggleTheme = () => {
    setThemeName((prev) => prev === 'light' ? 'dark' : 'light');
  };

  return (
    <ThemeContext.Provider value={{ theme, toggleTheme, themeName }}>
      {children}
    </ThemeContext.Provider>
  );
}

export function useTheme() {
  const context = React.useContext(ThemeContext);
  if (!context) {
    throw new Error('useTheme must be used within ThemeProvider');
  }
  return context;
}
```

### Using Themes

```jsx
import { useTheme } from './ThemeProvider';

function ThemedSearchBox() {
  const { theme } = useTheme();

  return (
    <div
      style={{
        padding: theme.spacing.md,
        background: theme.colors.background,
        borderRadius: theme.borderRadius.md,
      }}
    >
      <SearchBox
        style={{
          border: `2px solid ${theme.colors.border}`,
          color: theme.colors.text,
          fontSize: theme.typography.fontSize.base,
        }}
      />
    </div>
  );
}
```

---

## Dark Mode Support

Implement dark mode with system preference detection.

### CSS Variables Approach

```css
/* styles/theme.css */
:root {
  --color-primary: #2196f3;
  --color-background: #ffffff;
  --color-surface: #f5f5f5;
  --color-text: #212121;
  --color-text-secondary: #757575;
  --color-border: #e0e0e0;
}

[data-theme='dark'] {
  --color-primary: #64b5f6;
  --color-background: #121212;
  --color-surface: #1e1e1e;
  --color-text: #ffffff;
  --color-text-secondary: #b0b0b0;
  --color-border: #2c2c2c;
}

.search-box {
  background: var(--color-background);
  border: 2px solid var(--color-border);
  color: var(--color-text);
}

.search-box:focus {
  border-color: var(--color-primary);
}
```

### React Implementation

```jsx
function useDarkMode() {
  const [isDark, setIsDark] = React.useState(() => {
    // Check localStorage
    const saved = localStorage.getItem('theme');
    if (saved) return saved === 'dark';

    // Check system preference
    return window.matchMedia('(prefers-color-scheme: dark)').matches;
  });

  React.useEffect(() => {
    const root = document.documentElement;
    root.setAttribute('data-theme', isDark ? 'dark' : 'light');
    localStorage.setItem('theme', isDark ? 'dark' : 'light');
  }, [isDark]);

  // Listen for system preference changes
  React.useEffect(() => {
    const mediaQuery = window.matchMedia('(prefers-color-scheme: dark)');
    const handleChange = (e) => {
      if (!localStorage.getItem('theme')) {
        setIsDark(e.matches);
      }
    };

    mediaQuery.addEventListener('change', handleChange);
    return () => mediaQuery.removeEventListener('change', handleChange);
  }, []);

  return [isDark, setIsDark];
}

function DarkModeToggle() {
  const [isDark, setIsDark] = useDarkMode();

  return (
    <button
      onClick={() => setIsDark(!isDark)}
      className="theme-toggle"
      aria-label={isDark ? 'Switch to light mode' : 'Switch to dark mode'}
    >
      {isDark ? '☀️' : '🌙'}
    </button>
  );
}
```

### Complete Dark Mode Example

```jsx
function DarkModeSearch() {
  const [isDark] = useDarkMode();

  return (
    <div className={isDark ? 'theme-dark' : 'theme-light'}>
      <header className="search-header">
        <h1>Search</h1>
        <DarkModeToggle />
      </header>

      <SearchBox
        className="search-input"
        placeholder="Search..."
      />

      <SearchResults
        className="search-results"
      />
    </div>
  );
}
```

---

## Responsive Design

Create responsive search interfaces for all screen sizes.

### Mobile-First CSS

```css
/* Mobile first (default) */
.search-container {
  padding: 16px;
}

.search-layout {
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.filters {
  width: 100%;
}

.results {
  width: 100%;
}

/* Tablet */
@media (min-width: 768px) {
  .search-container {
    padding: 24px;
  }

  .search-layout {
    gap: 24px;
  }

  .filters {
    position: sticky;
    top: 24px;
    height: fit-content;
  }
}

/* Desktop */
@media (min-width: 1024px) {
  .search-container {
    max-width: 1200px;
    margin: 0 auto;
    padding: 32px;
  }

  .search-layout {
    flex-direction: row;
    gap: 32px;
  }

  .filters {
    width: 280px;
    flex-shrink: 0;
  }

  .results {
    flex: 1;
  }
}
```

### Responsive React Component

```jsx
function ResponsiveSearch() {
  const [isMobile, setIsMobile] = React.useState(
    window.innerWidth < 768
  );
  const [showFilters, setShowFilters] = React.useState(false);

  React.useEffect(() => {
    const handleResize = () => {
      setIsMobile(window.innerWidth < 768);
    };

    window.addEventListener('resize', handleResize);
    return () => window.removeEventListener('resize', handleResize);
  }, []);

  return (
    <div className="search-container">
      <SearchBox />

      {isMobile && (
        <button onClick={() => setShowFilters(!showFilters)}>
          {showFilters ? 'Hide Filters' : 'Show Filters'}
        </button>
      )}

      <div className="search-layout">
        {(!isMobile || showFilters) && (
          <aside className="filters">
            <SearchFilters />
          </aside>
        )}

        <main className="results">
          <SearchResults />
        </main>
      </div>
    </div>
  );
}
```

---

## Animation Examples

### Fade In Results

```css
@keyframes fadeIn {
  from {
    opacity: 0;
    transform: translateY(10px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.result {
  animation: fadeIn 0.3s ease forwards;
}

.result:nth-child(1) { animation-delay: 0.05s; }
.result:nth-child(2) { animation-delay: 0.1s; }
.result:nth-child(3) { animation-delay: 0.15s; }
```

### Loading Skeleton

```jsx
import styled, { keyframes } from 'styled-components';

const shimmer = keyframes`
  0% { background-position: -1000px 0; }
  100% { background-position: 1000px 0; }
`;

const Skeleton = styled.div`
  background: linear-gradient(
    90deg,
    #f0f0f0 25%,
    #e0e0e0 50%,
    #f0f0f0 75%
  );
  background-size: 1000px 100%;
  animation: ${shimmer} 2s infinite;
  border-radius: 4px;
`;

function LoadingSkeleton() {
  return (
    <div>
      {[...Array(5)].map((_, i) => (
        <div key={i} style={{ marginBottom: 16 }}>
          <Skeleton style={{ height: 24, width: '60%', marginBottom: 8 }} />
          <Skeleton style={{ height: 16, width: '100%', marginBottom: 4 }} />
          <Skeleton style={{ height: 16, width: '80%' }} />
        </div>
      ))}
    </div>
  );
}
```

---

## Next Steps

- Learn about [Components](./components.md) for UI implementation
- See [Hooks](./hooks.md) for state management
- Check [SSR Integration](./ssr.md) for server-side rendering
