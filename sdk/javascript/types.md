# JavaScript/TypeScript SDK - Type Definitions

Complete TypeScript type definitions and interfaces for the AACSearch SDK.

## Table of Contents

- [Core Types](#core-types)
  - [ClientConfig](#clientconfig)
  - [CacheConfig](#cacheconfig)
  - [LoggerConfig](#loggerconfig)
- [Search Types](#search-types)
  - [SearchOptions](#searchoptions)
  - [SearchResult](#searchresult)
  - [SearchMode](#searchmode)
- [Suggestion Types](#suggestion-types)
  - [SuggestOptions](#suggestoptions)
  - [SuggestResult](#suggestresult)
  - [AutocompleteOptions](#autocompleteoptions)
  - [AutocompleteResult](#autocompleteresult)
- [Document Types](#document-types)
  - [IndexDocument](#indexdocument)
  - [IndexOptions](#indexoptions)
  - [IndexResult](#indexresult)
  - [UpdateOptions](#updateoptions)
  - [UpdateResult](#updateresult)
- [Filter Types](#filter-types)
  - [FilterOptions](#filteroptions)
  - [FilterOperators](#filteroperators)
  - [FilterType](#filtertype)
- [Sort Types](#sort-types)
  - [SortOptions](#sortoptions)
  - [SortOrder](#sortorder)
- [Facet Types](#facet-types)
  - [FacetResult](#facetresult)
  - [FacetValue](#facetvalue)
- [Collection Types](#collection-types)
  - [Collection](#collection)
  - [CollectionSchema](#collectionschema)
  - [FieldDefinition](#fielddefinition)
  - [CollectionSettings](#collectionsettings)
- [Analytics Types](#analytics-types)
  - [AnalyticsEvent](#analyticsevent)
  - [AnalyticsOptions](#analyticsoptions)
  - [AnalyticsData](#analyticsdata)
- [Authentication Types](#authentication-types)
  - [CreateTokenOptions](#createtokenoptions)
  - [TokenResult](#tokenresult)
- [Utility Types](#utility-types)
  - [GroupResult](#groupresult)
  - [HighlightResult](#highlightresult)
  - [HealthStatus](#healthstatus)

---

## Core Types

### ClientConfig

Configuration options for initializing the AACSearchClient.

```typescript
interface ClientConfig {
  /**
   * Your AACSearch API key (required)
   */
  apiKey: string;

  /**
   * Environment to use
   * @default 'production'
   */
  environment?: 'production' | 'development' | 'staging';

  /**
   * Base URL for the API
   * @default 'https://api.aacsearch.com'
   */
  baseUrl?: string;

  /**
   * Request timeout in milliseconds
   * @default 30000
   */
  timeout?: number;

  /**
   * Number of retries on failure
   * @default 3
   */
  retries?: number;

  /**
   * Delay between retries in milliseconds
   * @default 1000
   */
  retryDelay?: number;

  /**
   * Cache configuration
   */
  cache?: CacheConfig;

  /**
   * Logger configuration
   */
  logger?: LoggerConfig;

  /**
   * Custom headers to include in all requests
   */
  headers?: Record<string, string>;
}
```

#### Example

```typescript
const config: ClientConfig = {
  apiKey: process.env.AACSEARCH_API_KEY!,
  environment: 'production',
  timeout: 30000,
  retries: 3,
  cache: {
    enabled: true,
    ttl: 300000
  },
  logger: {
    level: 'info',
    enabled: true
  }
};

const client = new AACSearchClient(config);
```

---

### CacheConfig

Configuration for response caching.

```typescript
interface CacheConfig {
  /**
   * Enable caching
   * @default false
   */
  enabled?: boolean;

  /**
   * Cache time-to-live in milliseconds
   * @default 300000 (5 minutes)
   */
  ttl?: number;

  /**
   * Maximum number of cached entries
   * @default 100
   */
  maxSize?: number;

  /**
   * URL patterns to exclude from caching
   */
  exclude?: string[];
}
```

#### Example

```typescript
const cacheConfig: CacheConfig = {
  enabled: true,
  ttl: 600000, // 10 minutes
  maxSize: 200,
  exclude: ['/analytics/*', '/admin/*']
};
```

---

### LoggerConfig

Configuration for logging.

```typescript
interface LoggerConfig {
  /**
   * Logging level
   * @default 'info'
   */
  level?: 'debug' | 'info' | 'warn' | 'error';

  /**
   * Enable logging
   * @default true
   */
  enabled?: boolean;

  /**
   * Custom logger implementation
   */
  customLogger?: Logger;
}

interface Logger {
  debug(message: string, meta?: any): void;
  info(message: string, meta?: any): void;
  warn(message: string, meta?: any): void;
  error(message: string, meta?: any): void;
}
```

#### Example

```typescript
const loggerConfig: LoggerConfig = {
  level: 'debug',
  enabled: true,
  customLogger: {
    debug: (msg, meta) => console.debug(msg, meta),
    info: (msg, meta) => console.info(msg, meta),
    warn: (msg, meta) => console.warn(msg, meta),
    error: (msg, meta) => console.error(msg, meta)
  }
};
```

---

## Search Types

### SearchOptions

Options for search requests.

```typescript
interface SearchOptions {
  /**
   * Search query string
   */
  query: string;

  /**
   * Maximum number of results to return
   * @default 10
   */
  limit?: number;

  /**
   * Number of results to skip (for pagination)
   * @default 0
   */
  offset?: number;

  /**
   * Filters to apply to the search
   */
  filters?: FilterOptions;

  /**
   * Sorting options
   */
  sort?: SortOptions | SortOptions[];

  /**
   * Fields to facet on
   */
  facets?: string[];

  /**
   * Fields to search in
   */
  searchFields?: string[];

  /**
   * Fields to return in results
   */
  returnFields?: string[];

  /**
   * Fields to highlight
   */
  highlightFields?: string[];

  /**
   * Search mode
   * @default 'fuzzy'
   */
  searchMode?: SearchMode;

  /**
   * Enable typo tolerance
   * @default true
   */
  typoTolerance?: boolean;

  /**
   * Enable synonym matching
   * @default true
   */
  synonyms?: boolean;

  /**
   * Field to group results by
   */
  groupBy?: string;

  /**
   * Maximum results per group
   * @default 3
   */
  groupLimit?: number;

  /**
   * Minimum score threshold
   */
  minScore?: number;
}
```

#### Example

```typescript
const options: SearchOptions = {
  query: 'laptop',
  limit: 20,
  offset: 0,
  filters: {
    category: { $eq: 'Electronics' },
    price: { $gte: 500, $lte: 2000 }
  },
  sort: [
    { field: '_score', order: 'desc' },
    { field: 'price', order: 'asc' }
  ],
  facets: ['brand', 'category', 'price_range'],
  searchFields: ['title', 'description', 'tags'],
  returnFields: ['id', 'title', 'price', 'image'],
  highlightFields: ['title', 'description'],
  searchMode: 'fuzzy',
  typoTolerance: true,
  synonyms: true
};
```

---

### SearchResult

Result of a search operation.

```typescript
interface SearchResult<T = any> {
  /**
   * Array of matching documents
   */
  hits: T[];

  /**
   * Total number of matching documents
   */
  total: number;

  /**
   * Number of results skipped
   */
  offset: number;

  /**
   * Maximum number of results returned
   */
  limit: number;

  /**
   * Original search query
   */
  query: string;

  /**
   * Processing time in milliseconds
   */
  processingTime: number;

  /**
   * Facet results (if facets were requested)
   */
  facets?: FacetResult[];

  /**
   * Grouped results (if groupBy was used)
   */
  groups?: GroupResult<T>[];

  /**
   * Search metadata
   */
  metadata?: {
    typosDetected?: boolean;
    synonymsUsed?: boolean;
    correctedQuery?: string;
  };
}
```

#### Example

```typescript
interface Product {
  id: string;
  title: string;
  price: number;
  category: string;
}

const results: SearchResult<Product> = await client.search<Product>('products', {
  query: 'laptop'
});

console.log(`Found ${results.total} products in ${results.processingTime}ms`);

results.hits.forEach((product: Product) => {
  console.log(`${product.title}: $${product.price}`);
});

// Access facets
results.facets?.forEach(facet => {
  console.log(`${facet.field}:`);
  facet.values.forEach(value => {
    console.log(`  ${value.value}: ${value.count}`);
  });
});
```

---

### SearchMode

Enum for search modes.

```typescript
enum SearchMode {
  /**
   * Exact matching only
   */
  Strict = 'strict',

  /**
   * Allow fuzzy matching for typos
   */
  Fuzzy = 'fuzzy',

  /**
   * Semantic/vector search
   */
  Semantic = 'semantic'
}

// Can also be used as a string literal type
type SearchModeType = 'strict' | 'fuzzy' | 'semantic';
```

#### Example

```typescript
import { SearchMode } from '@aacsearch/sdk';

const results = await client.search('products', {
  query: 'laptop',
  searchMode: SearchMode.Semantic
});

// Or using string literal
const results2 = await client.search('products', {
  query: 'laptop',
  searchMode: 'fuzzy' as const
});
```

---

## Suggestion Types

### SuggestOptions

Options for search suggestions.

```typescript
interface SuggestOptions {
  /**
   * Partial query to get suggestions for
   */
  query: string;

  /**
   * Maximum number of suggestions
   * @default 5
   */
  limit?: number;

  /**
   * Fields to generate suggestions from
   */
  fields?: string[];

  /**
   * Filters to apply
   */
  filters?: FilterOptions;
}
```

#### Example

```typescript
const options: SuggestOptions = {
  query: 'lapt',
  limit: 10,
  fields: ['title', 'brand'],
  filters: {
    category: { $eq: 'Electronics' }
  }
};

const suggestions = await client.suggest('products', options);
```

---

### SuggestResult

Result of a suggestion request.

```typescript
interface SuggestResult {
  /**
   * Array of suggested query strings
   */
  suggestions: string[];

  /**
   * Original query
   */
  query: string;

  /**
   * Processing time in milliseconds
   */
  processingTime: number;
}
```

#### Example

```typescript
const result: SuggestResult = await client.suggest('products', {
  query: 'lapt'
});

console.log(`Suggestions for "${result.query}":`);
result.suggestions.forEach(suggestion => {
  console.log(`- ${suggestion}`);
});
```

---

### AutocompleteOptions

Options for autocomplete requests.

```typescript
interface AutocompleteOptions {
  /**
   * Partial query to autocomplete
   */
  query: string;

  /**
   * Maximum number of suggestions
   * @default 5
   */
  limit?: number;

  /**
   * Fields to search in
   */
  searchFields?: string[];

  /**
   * Fields to return in documents
   */
  returnFields?: string[];

  /**
   * Filters to apply
   */
  filters?: FilterOptions;

  /**
   * Fields to highlight
   */
  highlightFields?: string[];
}
```

---

### AutocompleteResult

Result of an autocomplete request.

```typescript
interface AutocompleteResult<T = any> {
  /**
   * Array of autocomplete suggestions
   */
  suggestions: AutocompleteSuggestion<T>[];

  /**
   * Original query
   */
  query: string;

  /**
   * Processing time in milliseconds
   */
  processingTime: number;
}

interface AutocompleteSuggestion<T = any> {
  /**
   * Suggested text
   */
  text: string;

  /**
   * Full document
   */
  document: T;

  /**
   * Relevance score
   */
  score: number;

  /**
   * Highlighted fields
   */
  highlight?: Record<string, string>;
}
```

#### Example

```typescript
interface ProductAutocomplete {
  id: string;
  title: string;
  price: number;
  image: string;
}

const result: AutocompleteResult<ProductAutocomplete> =
  await client.autocomplete<ProductAutocomplete>('products', {
    query: 'lapt',
    limit: 5,
    returnFields: ['id', 'title', 'price', 'image'],
    highlightFields: ['title']
  });

result.suggestions.forEach(suggestion => {
  console.log(suggestion.text);
  console.log(`  ${suggestion.document.title}: $${suggestion.document.price}`);
  console.log(`  Highlighted: ${suggestion.highlight?.title}`);
});
```

---

## Document Types

### IndexDocument

Base interface for documents to be indexed.

```typescript
interface IndexDocument {
  /**
   * Unique document identifier
   * If not provided, one will be auto-generated
   */
  id?: string;

  /**
   * Additional fields
   */
  [key: string]: any;
}
```

#### Example

```typescript
interface Product extends IndexDocument {
  id?: string;
  title: string;
  description: string;
  price: number;
  category: string;
  brand: string;
  inStock: boolean;
  tags: string[];
  rating?: number;
}

const product: Product = {
  title: 'Laptop Computer',
  description: 'High-performance laptop',
  price: 999.99,
  category: 'Electronics',
  brand: 'Dell',
  inStock: true,
  tags: ['laptop', 'computer', 'electronics'],
  rating: 4.5
};

await client.indexDocument<Product>('products', product);
```

---

### IndexOptions

Options for bulk indexing operations.

```typescript
interface IndexOptions {
  /**
   * Number of documents to index per batch
   * @default 100
   */
  batchSize?: number;

  /**
   * Strategy for handling existing documents
   * - 'merge': Merge with existing document
   * - 'replace': Replace entire document
   * - 'skip': Skip if document exists
   * @default 'merge'
   */
  updateStrategy?: 'merge' | 'replace' | 'skip';

  /**
   * Validate documents before indexing
   * @default true
   */
  validate?: boolean;

  /**
   * Process asynchronously
   * @default false
   */
  async?: boolean;
}
```

#### Example

```typescript
const options: IndexOptions = {
  batchSize: 500,
  updateStrategy: 'merge',
  validate: true,
  async: false
};

const result = await client.index('products', documents, options);
```

---

### IndexResult

Result of a bulk indexing operation.

```typescript
interface IndexResult {
  /**
   * Number of documents successfully indexed
   */
  indexed: number;

  /**
   * Number of documents updated
   */
  updated: number;

  /**
   * Number of documents that failed
   */
  failed: number;

  /**
   * Array of errors for failed documents
   */
  errors?: IndexError[];

  /**
   * Processing time in milliseconds
   */
  processingTime: number;

  /**
   * Job ID for async operations
   */
  jobId?: string;
}

interface IndexError {
  /**
   * Document ID that failed
   */
  id: string;

  /**
   * Error message
   */
  message: string;

  /**
   * Error code
   */
  code: string;
}
```

---

### UpdateOptions

Options for updating documents.

```typescript
interface UpdateOptions {
  /**
   * Perform partial update (merge with existing)
   * @default true
   */
  partial?: boolean;

  /**
   * Create document if it doesn't exist
   * @default false
   */
  upsert?: boolean;

  /**
   * Expected document version (for optimistic concurrency)
   */
  version?: number;
}
```

#### Example

```typescript
const options: UpdateOptions = {
  partial: true,
  upsert: false,
  version: 3
};

await client.updateDocument('products', '123', {
  price: 899.99,
  inStock: true
}, options);
```

---

### UpdateResult

Result of an update operation.

```typescript
interface UpdateResult {
  /**
   * Updated document ID
   */
  id: string;

  /**
   * Whether update was successful
   */
  updated: boolean;

  /**
   * New document version
   */
  version: number;

  /**
   * Whether document was created (upsert)
   */
  created?: boolean;
}
```

---

## Filter Types

### FilterOptions

Options for filtering search results.

```typescript
interface FilterOptions {
  /**
   * Dynamic filter expressions
   * Each key is a field name, value is a filter expression
   */
  [field: string]: FilterExpression | any;
}

type FilterExpression =
  | PrimitiveValue
  | ComparisonFilter
  | LogicalFilter
  | ArrayFilter
  | GeoFilter;

type PrimitiveValue = string | number | boolean | null;
```

---

### FilterOperators

Available filter operators.

```typescript
/**
 * Comparison operators
 */
interface ComparisonFilter {
  /** Equal to */
  $eq?: any;

  /** Not equal to */
  $ne?: any;

  /** Greater than */
  $gt?: number | string;

  /** Greater than or equal to */
  $gte?: number | string;

  /** Less than */
  $lt?: number | string;

  /** Less than or equal to */
  $lte?: number | string;

  /** In array */
  $in?: any[];

  /** Not in array */
  $nin?: any[];

  /** Exists/not null */
  $exists?: boolean;

  /** Regex match */
  $regex?: string;

  /** Text contains */
  $contains?: string;

  /** Starts with */
  $startsWith?: string;

  /** Ends with */
  $endsWith?: string;
}

/**
 * Logical operators
 */
interface LogicalFilter {
  /** Logical AND */
  $and?: FilterOptions[];

  /** Logical OR */
  $or?: FilterOptions[];

  /** Logical NOT */
  $not?: FilterOptions;
}

/**
 * Array operators
 */
interface ArrayFilter {
  /** Array contains all values */
  $all?: any[];

  /** Array size equals */
  $size?: number;
}

/**
 * Geo operators
 */
interface GeoFilter {
  /** Within radius (km) */
  $geoWithin?: {
    center: [number, number]; // [lng, lat]
    radius: number;
  };

  /** Near location */
  $near?: {
    point: [number, number]; // [lng, lat]
    maxDistance?: number;
  };
}
```

#### Examples

**Basic Filters**

```typescript
const filters: FilterOptions = {
  category: { $eq: 'Electronics' },
  price: { $gte: 100, $lte: 500 },
  inStock: { $eq: true }
};
```

**Advanced Filters**

```typescript
const filters: FilterOptions = {
  $and: [
    { category: { $in: ['Electronics', 'Computers'] } },
    { price: { $lte: 1000 } },
    {
      $or: [
        { brand: { $eq: 'Dell' } },
        { brand: { $eq: 'HP' } }
      ]
    }
  ],
  rating: { $gte: 4.0 },
  tags: { $all: ['wireless', 'bluetooth'] }
};
```

**String Filters**

```typescript
const filters: FilterOptions = {
  title: { $contains: 'laptop' },
  sku: { $startsWith: 'PROD' },
  description: { $regex: '^High.*performance$' }
};
```

**Geo Filters**

```typescript
const filters: FilterOptions = {
  location: {
    $geoWithin: {
      center: [-122.4194, 37.7749], // San Francisco
      radius: 10 // 10km radius
    }
  }
};
```

---

### FilterType

Enum for filter types.

```typescript
enum FilterType {
  Equals = '$eq',
  NotEquals = '$ne',
  GreaterThan = '$gt',
  GreaterThanOrEqual = '$gte',
  LessThan = '$lt',
  LessThanOrEqual = '$lte',
  In = '$in',
  NotIn = '$nin',
  Exists = '$exists',
  Regex = '$regex',
  Contains = '$contains',
  StartsWith = '$startsWith',
  EndsWith = '$endsWith'
}
```

---

## Sort Types

### SortOptions

Options for sorting search results.

```typescript
interface SortOptions {
  /**
   * Field to sort by
   */
  field: string;

  /**
   * Sort order
   * @default 'asc'
   */
  order?: SortOrder;

  /**
   * Missing value handling
   */
  missing?: '_first' | '_last' | any;
}
```

#### Examples

**Single Sort**

```typescript
const sort: SortOptions = {
  field: 'price',
  order: 'asc'
};
```

**Multiple Sorts**

```typescript
const sort: SortOptions[] = [
  { field: '_score', order: 'desc' },
  { field: 'price', order: 'asc' },
  { field: 'rating', order: 'desc' }
];
```

**With Missing Values**

```typescript
const sort: SortOptions = {
  field: 'rating',
  order: 'desc',
  missing: '_last' // Put items without rating at the end
};
```

---

### SortOrder

Enum for sort order.

```typescript
enum SortOrder {
  Ascending = 'asc',
  Descending = 'desc'
}

// Can also be used as string literal
type SortOrderType = 'asc' | 'desc';
```

---

## Facet Types

### FacetResult

Result of faceted search.

```typescript
interface FacetResult {
  /**
   * Field name
   */
  field: string;

  /**
   * Facet values and counts
   */
  values: FacetValue[];

  /**
   * Total unique values (may be more than returned)
   */
  total: number;
}
```

---

### FacetValue

Individual facet value.

```typescript
interface FacetValue {
  /**
   * Facet value
   */
  value: string | number;

  /**
   * Number of documents with this value
   */
  count: number;

  /**
   * Whether this facet is currently selected
   */
  selected?: boolean;
}
```

#### Example

```typescript
const results = await client.search('products', {
  query: 'laptop',
  facets: ['brand', 'category', 'price_range']
});

results.facets?.forEach((facet: FacetResult) => {
  console.log(`\n${facet.field}:`);
  facet.values.forEach((value: FacetValue) => {
    console.log(`  ${value.value}: ${value.count} items`);
  });
});

// Output:
// brand:
//   Dell: 45 items
//   HP: 32 items
//   Lenovo: 28 items
//
// category:
//   Laptops: 105 items
//
// price_range:
//   0-500: 15 items
//   500-1000: 52 items
//   1000+: 38 items
```

---

## Collection Types

### Collection

Represents a search collection.

```typescript
interface Collection {
  /**
   * Collection name
   */
  name: string;

  /**
   * Collection schema
   */
  schema: CollectionSchema;

  /**
   * Number of documents in collection
   */
  documentCount: number;

  /**
   * Creation timestamp
   */
  createdAt: string;

  /**
   * Last update timestamp
   */
  updatedAt: string;

  /**
   * Collection metadata
   */
  metadata?: Record<string, any>;
}
```

---

### CollectionSchema

Schema definition for a collection.

```typescript
interface CollectionSchema {
  /**
   * Field definitions
   */
  fields: FieldDefinition[];

  /**
   * Default fields to search
   */
  defaultSearchFields?: string[];

  /**
   * Default field to sort by
   */
  defaultSortField?: string;

  /**
   * Collection-level settings
   */
  settings?: CollectionSettings;
}
```

---

### FieldDefinition

Definition of a field in a collection.

```typescript
interface FieldDefinition {
  /**
   * Field name
   */
  name: string;

  /**
   * Field data type
   */
  type: FieldType;

  /**
   * Whether field is searchable
   * @default true for string fields
   */
  index?: boolean;

  /**
   * Whether field can be used for faceting
   * @default false
   */
  facet?: boolean;

  /**
   * Whether field can be sorted
   * @default false
   */
  sort?: boolean;

  /**
   * Whether field is optional
   * @default true
   */
  optional?: boolean;

  /**
   * Default value if not provided
   */
  default?: any;
}

type FieldType =
  | 'string'
  | 'number'
  | 'boolean'
  | 'date'
  | 'geo'
  | 'string[]'
  | 'number[]'
  | 'object';
```

#### Example

```typescript
const schema: CollectionSchema = {
  fields: [
    { name: 'id', type: 'string', index: false },
    { name: 'title', type: 'string', index: true },
    { name: 'description', type: 'string', index: true },
    { name: 'price', type: 'number', sort: true },
    { name: 'category', type: 'string', facet: true },
    { name: 'brand', type: 'string', facet: true },
    { name: 'tags', type: 'string[]', facet: true },
    { name: 'rating', type: 'number', sort: true, optional: true },
    { name: 'inStock', type: 'boolean', facet: true },
    { name: 'publishDate', type: 'date', sort: true },
    { name: 'location', type: 'geo', optional: true }
  ],
  defaultSearchFields: ['title', 'description'],
  defaultSortField: 'publishDate',
  settings: {
    typoTolerance: true,
    synonyms: true,
    language: 'en'
  }
};
```

---

### CollectionSettings

Settings for a collection.

```typescript
interface CollectionSettings {
  /**
   * Enable typo tolerance
   * @default true
   */
  typoTolerance?: boolean;

  /**
   * Enable synonym matching
   * @default true
   */
  synonyms?: boolean;

  /**
   * Stopwords to exclude from search
   */
  stopwords?: string[];

  /**
   * Language for text analysis
   * @default 'en'
   */
  language?: string;

  /**
   * Custom synonyms
   */
  customSynonyms?: SynonymSet[];

  /**
   * Ranking rules
   */
  rankingRules?: RankingRule[];
}

interface SynonymSet {
  terms: string[];
}

type RankingRule =
  | 'words'
  | 'typo'
  | 'proximity'
  | 'attribute'
  | 'sort'
  | 'exactness'
  | 'custom';
```

---

## Analytics Types

### AnalyticsEvent

Event to track for analytics.

```typescript
interface AnalyticsEvent {
  /**
   * Event type
   */
  type: AnalyticsEventType;

  /**
   * Collection name
   */
  collection: string;

  /**
   * Search query (for search events)
   */
  query?: string;

  /**
   * Document ID (for click/conversion events)
   */
  documentId?: string;

  /**
   * User ID
   */
  userId?: string;

  /**
   * Session ID
   */
  sessionId?: string;

  /**
   * Additional event metadata
   */
  metadata?: Record<string, any>;

  /**
   * Event timestamp (auto-generated if not provided)
   */
  timestamp?: string;
}

type AnalyticsEventType =
  | 'search'
  | 'click'
  | 'conversion'
  | 'view'
  | 'custom';
```

#### Examples

```typescript
// Search event
const searchEvent: AnalyticsEvent = {
  type: 'search',
  collection: 'products',
  query: 'laptop',
  userId: 'user123',
  sessionId: 'session456'
};

// Click event
const clickEvent: AnalyticsEvent = {
  type: 'click',
  collection: 'products',
  documentId: 'product-123',
  query: 'laptop',
  userId: 'user123',
  sessionId: 'session456',
  metadata: {
    position: 1,
    page: 1
  }
};

// Conversion event
const conversionEvent: AnalyticsEvent = {
  type: 'conversion',
  collection: 'products',
  documentId: 'product-123',
  userId: 'user123',
  sessionId: 'session456',
  metadata: {
    revenue: 999.99,
    quantity: 1,
    orderId: 'order-789'
  }
};
```

---

### AnalyticsOptions

Options for retrieving analytics.

```typescript
interface AnalyticsOptions {
  /**
   * Start date (ISO string)
   */
  startDate: string;

  /**
   * End date (ISO string)
   */
  endDate: string;

  /**
   * Metrics to retrieve
   */
  metrics?: AnalyticsMetric[];

  /**
   * Group results by time period
   */
  groupBy?: 'day' | 'week' | 'month';

  /**
   * Additional filters
   */
  filters?: Record<string, any>;
}

type AnalyticsMetric =
  | 'searches'
  | 'clicks'
  | 'conversions'
  | 'ctr'
  | 'revenue'
  | 'avgPosition'
  | 'uniqueUsers';
```

---

### AnalyticsData

Analytics data result.

```typescript
interface AnalyticsData {
  /**
   * Collection name
   */
  collection: string;

  /**
   * Time period
   */
  period: {
    start: string;
    end: string;
  };

  /**
   * Aggregated metrics
   */
  metrics: Record<string, number>;

  /**
   * Time-series data (if groupBy was specified)
   */
  timeseries?: TimeseriesData[];
}

interface TimeseriesData {
  date: string;
  [metric: string]: string | number;
}
```

---

## Authentication Types

### CreateTokenOptions

Options for creating API tokens.

```typescript
interface CreateTokenOptions {
  /**
   * Token name/description
   */
  name: string;

  /**
   * Expiration time in seconds
   */
  expiresIn?: number;

  /**
   * Permissions granted to token
   */
  permissions?: Permission[];

  /**
   * Collections this token can access
   */
  collections?: string[];

  /**
   * Additional metadata
   */
  metadata?: Record<string, any>;
}

type Permission =
  | 'search'
  | 'suggest'
  | 'autocomplete'
  | 'index'
  | 'update'
  | 'delete'
  | 'collections:read'
  | 'collections:write'
  | 'analytics:read'
  | 'analytics:write'
  | 'admin';
```

---

### TokenResult

Result of token creation.

```typescript
interface TokenResult {
  /**
   * API token
   */
  token: string;

  /**
   * Token ID
   */
  id: string;

  /**
   * Token name
   */
  name: string;

  /**
   * Expiration date (ISO string)
   */
  expiresAt: string;

  /**
   * Granted permissions
   */
  permissions: Permission[];

  /**
   * Accessible collections
   */
  collections?: string[];
}
```

---

## Utility Types

### GroupResult

Grouped search results.

```typescript
interface GroupResult<T = any> {
  /**
   * Group key (value of groupBy field)
   */
  key: string | number;

  /**
   * Total documents in group
   */
  total: number;

  /**
   * Top documents in group
   */
  hits: T[];
}
```

#### Example

```typescript
const results = await client.search('products', {
  query: 'laptop',
  groupBy: 'brand',
  groupLimit: 3
});

results.groups?.forEach((group: GroupResult) => {
  console.log(`${group.key}: ${group.total} products`);
  group.hits.forEach(product => {
    console.log(`  - ${product.title}`);
  });
});
```

---

### HighlightResult

Highlighted search result fields.

```typescript
interface HighlightResult {
  /**
   * Highlighted field values
   * Field name maps to highlighted HTML
   */
  [field: string]: string;
}
```

#### Example

```typescript
const results = await client.search('articles', {
  query: 'machine learning',
  highlightFields: ['title', 'content']
});

results.hits.forEach(hit => {
  const highlight = hit._highlight as HighlightResult;

  console.log('Title:', highlight.title);
  // Output: Title: Introduction to <em>Machine</em> <em>Learning</em>

  console.log('Content:', highlight.content);
  // Output: Content: ...the field of <em>machine</em> <em>learning</em>...
});
```

---

### HealthStatus

API health status.

```typescript
interface HealthStatus {
  /**
   * Overall status
   */
  status: 'healthy' | 'degraded' | 'down';

  /**
   * API version
   */
  version: string;

  /**
   * Uptime in seconds
   */
  uptime: number;

  /**
   * Response time in milliseconds
   */
  responseTime: number;

  /**
   * Component statuses
   */
  components?: ComponentStatus[];
}

interface ComponentStatus {
  name: string;
  status: 'healthy' | 'degraded' | 'down';
  message?: string;
}
```

---

## Type Guards

Utility functions for type checking.

```typescript
/**
 * Check if error is an AACSearch error
 */
function isAACSearchError(error: any): error is AACSearchError {
  return error instanceof AACSearchError;
}

/**
 * Check if error is an authentication error
 */
function isAuthenticationError(error: any): error is AuthenticationError {
  return error instanceof AuthenticationError;
}

/**
 * Check if error is a rate limit error
 */
function isRateLimitError(error: any): error is RateLimitError {
  return error instanceof RateLimitError;
}

/**
 * Check if error is a validation error
 */
function isValidationError(error: any): error is ValidationError {
  return error instanceof ValidationError;
}
```

#### Example

```typescript
try {
  const results = await client.search('products', { query: 'laptop' });
} catch (error) {
  if (isRateLimitError(error)) {
    console.log(`Rate limited. Retry after ${error.retryAfter}s`);
  } else if (isAuthenticationError(error)) {
    console.log('Authentication failed');
  } else if (isValidationError(error)) {
    console.log('Validation errors:', error.details);
  }
}
```

---

## Complete TypeScript Example

Here's a complete example using all major types:

```typescript
import {
  AACSearchClient,
  ClientConfig,
  SearchOptions,
  SearchResult,
  FilterOptions,
  SortOptions,
  CollectionSchema,
  AnalyticsEvent
} from '@aacsearch/sdk';

// Define your domain types
interface Product {
  id: string;
  title: string;
  description: string;
  price: number;
  category: string;
  brand: string;
  rating: number;
  inStock: boolean;
  tags: string[];
}

// Configure client
const config: ClientConfig = {
  apiKey: process.env.AACSEARCH_API_KEY!,
  environment: 'production',
  cache: {
    enabled: true,
    ttl: 300000
  }
};

const client = new AACSearchClient(config);

// Create collection with schema
const schema: CollectionSchema = {
  fields: [
    { name: 'id', type: 'string' },
    { name: 'title', type: 'string', index: true },
    { name: 'description', type: 'string', index: true },
    { name: 'price', type: 'number', sort: true },
    { name: 'category', type: 'string', facet: true },
    { name: 'brand', type: 'string', facet: true },
    { name: 'rating', type: 'number', sort: true },
    { name: 'inStock', type: 'boolean', facet: true },
    { name: 'tags', type: 'string[]', facet: true }
  ],
  defaultSearchFields: ['title', 'description']
};

await client.createCollection('products', schema);

// Type-safe search
const filters: FilterOptions = {
  category: { $eq: 'Electronics' },
  price: { $gte: 500, $lte: 2000 },
  rating: { $gte: 4.0 },
  inStock: { $eq: true }
};

const sort: SortOptions[] = [
  { field: '_score', order: 'desc' },
  { field: 'price', order: 'asc' }
];

const searchOptions: SearchOptions = {
  query: 'laptop',
  limit: 20,
  filters,
  sort,
  facets: ['brand', 'category', 'price_range'],
  highlightFields: ['title', 'description']
};

const results: SearchResult<Product> = await client.search<Product>(
  'products',
  searchOptions
);

// Process results
results.hits.forEach((product: Product) => {
  console.log(`${product.title}: $${product.price}`);
  console.log(`Rating: ${product.rating}/5`);
});

// Track analytics
const clickEvent: AnalyticsEvent = {
  type: 'click',
  collection: 'products',
  documentId: results.hits[0].id,
  query: 'laptop',
  userId: 'user123',
  sessionId: 'session456',
  metadata: {
    position: 0,
    page: 1
  }
};

await client.trackEvent(clickEvent);
```

---

**Previous**: [API Reference](./api-reference.md) | **Next**: [Error Handling](./error-handling.md)
