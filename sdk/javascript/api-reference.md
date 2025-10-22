# JavaScript/TypeScript SDK - API Reference

Complete API reference for the AACSearch JavaScript/TypeScript SDK.

## Table of Contents

- [AACSearchClient](#aacsearchclient)
  - [Constructor](#constructor)
  - [Configuration](#configuration)
- [Search Methods](#search-methods)
  - [search()](#search)
  - [suggest()](#suggest)
  - [autocomplete()](#autocomplete)
- [Indexing Methods](#indexing-methods)
  - [index()](#index)
  - [indexDocument()](#indexdocument)
  - [updateDocument()](#updatedocument)
  - [deleteDocument()](#deletedocument)
  - [deleteDocuments()](#deletedocuments)
  - [deleteByQuery()](#deletebyquery)
- [Collection Methods](#collection-methods)
  - [createCollection()](#createcollection)
  - [listCollections()](#listcollections)
  - [getCollection()](#getcollection)
  - [updateCollection()](#updatecollection)
  - [deleteCollection()](#deletecollection)
- [Analytics Methods](#analytics-methods)
  - [trackEvent()](#trackevent)
  - [getAnalytics()](#getanalytics)
  - [getSearchAnalytics()](#getsearchanalytics)
- [Authentication Methods](#authentication-methods)
  - [createToken()](#createtoken)
  - [verifyToken()](#verifytoken)
  - [refreshToken()](#refreshtoken)
  - [revokeToken()](#revoketoken)
- [Utility Methods](#utility-methods)
  - [clearCache()](#clearcache)
  - [healthCheck()](#healthcheck)
  - [getVersion()](#getversion)

---

## AACSearchClient

The main client class for interacting with the AACSearch API.

### Constructor

Creates a new instance of the AACSearchClient.

#### Signature

```typescript
constructor(config: ClientConfig)
```

#### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| config | `ClientConfig` | Yes | Configuration options for the client |

#### ClientConfig Interface

```typescript
interface ClientConfig {
  apiKey: string;
  environment?: 'production' | 'development' | 'staging';
  baseUrl?: string;
  timeout?: number;
  retries?: number;
  retryDelay?: number;
  cache?: CacheConfig;
  logger?: LoggerConfig;
  headers?: Record<string, string>;
}
```

#### Example

```javascript
import { AACSearchClient } from '@aacsearch/sdk';

const client = new AACSearchClient({
  apiKey: 'your_api_key_here',
  environment: 'production',
  timeout: 30000,
  retries: 3,
  cache: {
    enabled: true,
    ttl: 300000
  }
});
```

#### TypeScript Example

```typescript
import { AACSearchClient, ClientConfig } from '@aacsearch/sdk';

const config: ClientConfig = {
  apiKey: process.env.AACSEARCH_API_KEY!,
  environment: 'production',
  logger: {
    level: 'info',
    enabled: true
  }
};

const client = new AACSearchClient(config);
```

---

## Search Methods

Methods for performing search operations.

### search()

Performs a full-text search across documents in a collection.

#### Signature

```typescript
search<T = any>(
  collection: string,
  options: SearchOptions
): Promise<SearchResult<T>>
```

#### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| collection | `string` | Yes | Name of the collection to search |
| options | `SearchOptions` | Yes | Search configuration options |

#### SearchOptions Interface

```typescript
interface SearchOptions {
  query: string;
  limit?: number;
  offset?: number;
  filters?: FilterOptions;
  sort?: SortOptions | SortOptions[];
  facets?: string[];
  searchFields?: string[];
  returnFields?: string[];
  highlightFields?: string[];
  searchMode?: 'strict' | 'fuzzy' | 'semantic';
  typoTolerance?: boolean;
  synonyms?: boolean;
  groupBy?: string;
  groupLimit?: number;
}
```

#### Return Type

```typescript
interface SearchResult<T> {
  hits: T[];
  total: number;
  offset: number;
  limit: number;
  query: string;
  processingTime: number;
  facets?: FacetResult[];
  groups?: GroupResult<T>[];
}
```

#### Examples

**Basic Search**

```javascript
const results = await client.search('products', {
  query: 'laptop'
});

console.log(`Found ${results.total} results`);
results.hits.forEach(hit => {
  console.log(hit.title);
});
```

**Advanced Search with Filters**

```javascript
const results = await client.search('products', {
  query: 'laptop',
  limit: 20,
  offset: 0,
  filters: {
    category: { $eq: 'Electronics' },
    price: { $gte: 500, $lte: 2000 },
    inStock: { $eq: true }
  },
  sort: [
    { field: 'relevance', order: 'desc' },
    { field: 'price', order: 'asc' }
  ]
});
```

**Faceted Search**

```javascript
const results = await client.search('products', {
  query: 'laptop',
  facets: ['category', 'brand', 'price_range'],
  filters: {
    category: { $eq: 'Electronics' }
  }
});

// Access facet results
results.facets.forEach(facet => {
  console.log(`${facet.field}:`);
  facet.values.forEach(value => {
    console.log(`  ${value.value}: ${value.count}`);
  });
});
```

**Semantic Search**

```javascript
const results = await client.search('documents', {
  query: 'how to improve application performance',
  searchMode: 'semantic',
  limit: 10,
  returnFields: ['title', 'content', 'url']
});
```

**Search with Highlighting**

```javascript
const results = await client.search('articles', {
  query: 'machine learning',
  highlightFields: ['title', 'content'],
  searchFields: ['title', 'content', 'tags']
});

results.hits.forEach(hit => {
  console.log(hit._highlight?.title); // Highlighted title
  console.log(hit._highlight?.content); // Highlighted content
});
```

**Grouped Search Results**

```javascript
const results = await client.search('products', {
  query: 'laptop',
  groupBy: 'brand',
  groupLimit: 3 // Return top 3 products per brand
});

results.groups.forEach(group => {
  console.log(`${group.key}: ${group.total} products`);
  group.hits.forEach(product => {
    console.log(`  - ${product.title}`);
  });
});
```

**TypeScript Example**

```typescript
interface Product {
  id: string;
  title: string;
  description: string;
  price: number;
  category: string;
  brand: string;
  inStock: boolean;
  rating: number;
}

const results = await client.search<Product>('products', {
  query: 'laptop',
  filters: {
    price: { $lte: 1500 },
    rating: { $gte: 4.0 }
  },
  sort: { field: 'rating', order: 'desc' }
});

// TypeScript knows the shape of hits
results.hits.forEach((product: Product) => {
  console.log(`${product.title}: $${product.price}`);
});
```

---

### suggest()

Provides search suggestions based on partial input.

#### Signature

```typescript
suggest(
  collection: string,
  options: SuggestOptions
): Promise<SuggestResult>
```

#### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| collection | `string` | Yes | Name of the collection |
| options | `SuggestOptions` | Yes | Suggestion configuration |

#### SuggestOptions Interface

```typescript
interface SuggestOptions {
  query: string;
  limit?: number;
  fields?: string[];
  filters?: FilterOptions;
}
```

#### Return Type

```typescript
interface SuggestResult {
  suggestions: string[];
  query: string;
  processingTime: number;
}
```

#### Examples

**Basic Suggestions**

```javascript
const suggestions = await client.suggest('products', {
  query: 'lapt',
  limit: 5
});

console.log(suggestions.suggestions);
// ['laptop', 'laptop computer', 'laptop bag', 'laptop stand', 'laptop sleeve']
```

**Field-Specific Suggestions**

```javascript
const suggestions = await client.suggest('products', {
  query: 'del',
  fields: ['brand', 'title'],
  limit: 10
});
```

**Filtered Suggestions**

```javascript
const suggestions = await client.suggest('products', {
  query: 'sam',
  filters: {
    category: { $eq: 'Electronics' }
  },
  limit: 5
});
```

---

### autocomplete()

Provides autocomplete suggestions with document details.

#### Signature

```typescript
autocomplete<T = any>(
  collection: string,
  options: AutocompleteOptions
): Promise<AutocompleteResult<T>>
```

#### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| collection | `string` | Yes | Name of the collection |
| options | `AutocompleteOptions` | Yes | Autocomplete configuration |

#### AutocompleteOptions Interface

```typescript
interface AutocompleteOptions {
  query: string;
  limit?: number;
  searchFields?: string[];
  returnFields?: string[];
  filters?: FilterOptions;
  highlightFields?: string[];
}
```

#### Return Type

```typescript
interface AutocompleteResult<T> {
  suggestions: AutocompleteSuggestion<T>[];
  query: string;
  processingTime: number;
}

interface AutocompleteSuggestion<T> {
  text: string;
  document: T;
  score: number;
  highlight?: Record<string, string>;
}
```

#### Examples

**Basic Autocomplete**

```javascript
const results = await client.autocomplete('products', {
  query: 'lapt',
  limit: 5,
  returnFields: ['id', 'title', 'price', 'image']
});

results.suggestions.forEach(suggestion => {
  console.log(suggestion.text);
  console.log(suggestion.document.title);
  console.log(`$${suggestion.document.price}`);
});
```

**Autocomplete with Highlighting**

```javascript
const results = await client.autocomplete('products', {
  query: 'dell lap',
  highlightFields: ['title', 'brand'],
  returnFields: ['id', 'title', 'brand', 'price']
});

results.suggestions.forEach(suggestion => {
  console.log(suggestion.highlight?.title); // <em>Dell</em> <em>Lap</em>top
});
```

**TypeScript Example**

```typescript
interface ProductSuggestion {
  id: string;
  title: string;
  price: number;
  image: string;
}

const results = await client.autocomplete<ProductSuggestion>('products', {
  query: 'lap',
  limit: 10
});

results.suggestions.forEach(suggestion => {
  const product: ProductSuggestion = suggestion.document;
  console.log(`${product.title}: $${product.price}`);
});
```

---

## Indexing Methods

Methods for indexing, updating, and deleting documents.

### index()

Indexes multiple documents in a collection.

#### Signature

```typescript
index<T = any>(
  collection: string,
  documents: T[],
  options?: IndexOptions
): Promise<IndexResult>
```

#### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| collection | `string` | Yes | Name of the collection |
| documents | `T[]` | Yes | Array of documents to index |
| options | `IndexOptions` | No | Indexing options |

#### IndexOptions Interface

```typescript
interface IndexOptions {
  batchSize?: number;
  updateStrategy?: 'merge' | 'replace' | 'skip';
  validate?: boolean;
  async?: boolean;
}
```

#### Return Type

```typescript
interface IndexResult {
  indexed: number;
  updated: number;
  failed: number;
  errors?: IndexError[];
  processingTime: number;
}
```

#### Examples

**Bulk Indexing**

```javascript
const documents = [
  { id: '1', title: 'Product 1', price: 29.99, category: 'Electronics' },
  { id: '2', title: 'Product 2', price: 39.99, category: 'Electronics' },
  { id: '3', title: 'Product 3', price: 49.99, category: 'Books' }
];

const result = await client.index('products', documents);
console.log(`Indexed ${result.indexed} documents`);
```

**Batch Indexing with Options**

```javascript
const result = await client.index('products', documents, {
  batchSize: 100,
  updateStrategy: 'merge',
  validate: true
});

if (result.failed > 0) {
  console.error('Some documents failed to index:');
  result.errors.forEach(error => {
    console.error(`Document ${error.id}: ${error.message}`);
  });
}
```

**Async Indexing**

```javascript
const result = await client.index('products', largeDocumentArray, {
  async: true,
  batchSize: 1000
});

console.log(`Started async indexing job: ${result.jobId}`);
```

---

### indexDocument()

Indexes a single document in a collection.

#### Signature

```typescript
indexDocument<T = any>(
  collection: string,
  document: T,
  options?: IndexDocumentOptions
): Promise<IndexDocumentResult>
```

#### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| collection | `string` | Yes | Name of the collection |
| document | `T` | Yes | Document to index |
| options | `IndexDocumentOptions` | No | Indexing options |

#### Return Type

```typescript
interface IndexDocumentResult {
  id: string;
  indexed: boolean;
  updated: boolean;
  version: number;
}
```

#### Examples

**Index Single Document**

```javascript
const result = await client.indexDocument('products', {
  id: '123',
  title: 'Laptop Computer',
  description: 'High-performance laptop',
  price: 999.99,
  category: 'Electronics',
  inStock: true
});

console.log(`Document indexed with ID: ${result.id}`);
```

**Auto-Generated ID**

```javascript
const result = await client.indexDocument('products', {
  title: 'New Product',
  price: 49.99
}); // ID will be auto-generated

console.log(`Document indexed with ID: ${result.id}`);
```

**TypeScript Example**

```typescript
interface Product {
  id?: string;
  title: string;
  price: number;
  category: string;
}

const product: Product = {
  title: 'Wireless Mouse',
  price: 29.99,
  category: 'Electronics'
};

const result = await client.indexDocument<Product>('products', product);
```

---

### updateDocument()

Updates an existing document in a collection.

#### Signature

```typescript
updateDocument<T = any>(
  collection: string,
  id: string,
  updates: Partial<T>,
  options?: UpdateOptions
): Promise<UpdateResult>
```

#### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| collection | `string` | Yes | Name of the collection |
| id | `string` | Yes | Document ID |
| updates | `Partial<T>` | Yes | Fields to update |
| options | `UpdateOptions` | No | Update options |

#### UpdateOptions Interface

```typescript
interface UpdateOptions {
  partial?: boolean;
  upsert?: boolean;
  version?: number;
}
```

#### Return Type

```typescript
interface UpdateResult {
  id: string;
  updated: boolean;
  version: number;
}
```

#### Examples

**Partial Update**

```javascript
const result = await client.updateDocument('products', '123', {
  price: 899.99,
  inStock: true
}, { partial: true });
```

**Full Document Replace**

```javascript
const result = await client.updateDocument('products', '123', {
  id: '123',
  title: 'Updated Laptop',
  price: 899.99,
  category: 'Electronics',
  inStock: true
}, { partial: false });
```

**Upsert (Update or Insert)**

```javascript
const result = await client.updateDocument('products', '123', {
  title: 'New Product',
  price: 49.99
}, { upsert: true }); // Will insert if document doesn't exist
```

**Optimistic Concurrency Control**

```javascript
try {
  const result = await client.updateDocument('products', '123', {
    price: 899.99
  }, { version: 5 }); // Only update if current version is 5
} catch (error) {
  if (error instanceof VersionConflictError) {
    console.error('Document was modified by another process');
  }
}
```

---

### deleteDocument()

Deletes a single document from a collection.

#### Signature

```typescript
deleteDocument(
  collection: string,
  id: string
): Promise<DeleteResult>
```

#### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| collection | `string` | Yes | Name of the collection |
| id | `string` | Yes | Document ID to delete |

#### Return Type

```typescript
interface DeleteResult {
  id: string;
  deleted: boolean;
}
```

#### Example

```javascript
const result = await client.deleteDocument('products', '123');

if (result.deleted) {
  console.log('Document deleted successfully');
} else {
  console.log('Document not found');
}
```

---

### deleteDocuments()

Deletes multiple documents from a collection.

#### Signature

```typescript
deleteDocuments(
  collection: string,
  ids: string[]
): Promise<DeleteMultipleResult>
```

#### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| collection | `string` | Yes | Name of the collection |
| ids | `string[]` | Yes | Array of document IDs to delete |

#### Return Type

```typescript
interface DeleteMultipleResult {
  deleted: number;
  failed: number;
  errors?: DeleteError[];
}
```

#### Example

```javascript
const result = await client.deleteDocuments('products', ['123', '124', '125']);

console.log(`Deleted ${result.deleted} documents`);
if (result.failed > 0) {
  console.error(`Failed to delete ${result.failed} documents`);
}
```

---

### deleteByQuery()

Deletes documents matching a query.

#### Signature

```typescript
deleteByQuery(
  collection: string,
  options: DeleteByQueryOptions
): Promise<DeleteByQueryResult>
```

#### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| collection | `string` | Yes | Name of the collection |
| options | `DeleteByQueryOptions` | Yes | Query options |

#### DeleteByQueryOptions Interface

```typescript
interface DeleteByQueryOptions {
  filters: FilterOptions;
  limit?: number;
  async?: boolean;
}
```

#### Return Type

```typescript
interface DeleteByQueryResult {
  deleted: number;
  jobId?: string; // For async operations
}
```

#### Examples

**Delete by Filter**

```javascript
const result = await client.deleteByQuery('products', {
  filters: {
    inStock: { $eq: false },
    lastUpdated: { $lt: '2024-01-01' }
  }
});

console.log(`Deleted ${result.deleted} out-of-stock products`);
```

**Async Bulk Delete**

```javascript
const result = await client.deleteByQuery('products', {
  filters: {
    category: { $eq: 'Discontinued' }
  },
  async: true
});

console.log(`Started deletion job: ${result.jobId}`);
```

---

## Collection Methods

Methods for managing collections (indexes).

### createCollection()

Creates a new collection with a specified schema.

#### Signature

```typescript
createCollection(
  name: string,
  schema: CollectionSchema
): Promise<Collection>
```

#### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| name | `string` | Yes | Collection name |
| schema | `CollectionSchema` | Yes | Collection schema definition |

#### CollectionSchema Interface

```typescript
interface CollectionSchema {
  fields: FieldDefinition[];
  defaultSearchFields?: string[];
  defaultSortField?: string;
  settings?: CollectionSettings;
}

interface FieldDefinition {
  name: string;
  type: 'string' | 'number' | 'boolean' | 'date' | 'geo' | 'string[]' | 'number[]';
  index?: boolean;
  facet?: boolean;
  sort?: boolean;
  optional?: boolean;
}

interface CollectionSettings {
  typoTolerance?: boolean;
  synonyms?: boolean;
  stopwords?: string[];
  language?: string;
}
```

#### Return Type

```typescript
interface Collection {
  name: string;
  schema: CollectionSchema;
  documentCount: number;
  createdAt: string;
  updatedAt: string;
}
```

#### Examples

**Create Basic Collection**

```javascript
const collection = await client.createCollection('products', {
  fields: [
    { name: 'id', type: 'string', index: false },
    { name: 'title', type: 'string', index: true },
    { name: 'description', type: 'string', index: true },
    { name: 'price', type: 'number', index: true, sort: true },
    { name: 'category', type: 'string', facet: true },
    { name: 'inStock', type: 'boolean', facet: true }
  ],
  defaultSearchFields: ['title', 'description']
});
```

**Create Collection with Advanced Settings**

```javascript
const collection = await client.createCollection('articles', {
  fields: [
    { name: 'id', type: 'string' },
    { name: 'title', type: 'string', index: true },
    { name: 'content', type: 'string', index: true },
    { name: 'author', type: 'string', facet: true },
    { name: 'publishDate', type: 'date', sort: true },
    { name: 'tags', type: 'string[]', facet: true },
    { name: 'views', type: 'number', sort: true }
  ],
  defaultSearchFields: ['title', 'content'],
  defaultSortField: 'publishDate',
  settings: {
    typoTolerance: true,
    synonyms: true,
    language: 'en',
    stopwords: ['the', 'a', 'an', 'and', 'or', 'but']
  }
});
```

---

### listCollections()

Lists all collections.

#### Signature

```typescript
listCollections(): Promise<Collection[]>
```

#### Return Type

Array of `Collection` objects.

#### Example

```javascript
const collections = await client.listCollections();

collections.forEach(collection => {
  console.log(`${collection.name}: ${collection.documentCount} documents`);
});
```

---

### getCollection()

Gets details of a specific collection.

#### Signature

```typescript
getCollection(name: string): Promise<Collection>
```

#### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| name | `string` | Yes | Collection name |

#### Example

```javascript
const collection = await client.getCollection('products');

console.log(`Collection: ${collection.name}`);
console.log(`Documents: ${collection.documentCount}`);
console.log(`Created: ${collection.createdAt}`);
```

---

### updateCollection()

Updates a collection's schema or settings.

#### Signature

```typescript
updateCollection(
  name: string,
  updates: Partial<CollectionSchema>
): Promise<Collection>
```

#### Example

```javascript
const collection = await client.updateCollection('products', {
  fields: [
    { name: 'rating', type: 'number', sort: true, optional: true }
  ],
  settings: {
    typoTolerance: true
  }
});
```

---

### deleteCollection()

Deletes a collection and all its documents.

#### Signature

```typescript
deleteCollection(name: string): Promise<DeleteCollectionResult>
```

#### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| name | `string` | Yes | Collection name |

#### Return Type

```typescript
interface DeleteCollectionResult {
  name: string;
  deleted: boolean;
}
```

#### Example

```javascript
const result = await client.deleteCollection('products');

if (result.deleted) {
  console.log('Collection deleted successfully');
}
```

---

## Analytics Methods

Methods for tracking and retrieving analytics data.

### trackEvent()

Tracks a custom event for analytics.

#### Signature

```typescript
trackEvent(event: AnalyticsEvent): Promise<TrackEventResult>
```

#### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| event | `AnalyticsEvent` | Yes | Event to track |

#### AnalyticsEvent Interface

```typescript
interface AnalyticsEvent {
  type: 'search' | 'click' | 'conversion' | 'view' | 'custom';
  collection: string;
  query?: string;
  documentId?: string;
  userId?: string;
  sessionId?: string;
  metadata?: Record<string, any>;
  timestamp?: string;
}
```

#### Examples

**Track Search Event**

```javascript
await client.trackEvent({
  type: 'search',
  collection: 'products',
  query: 'laptop',
  userId: 'user123',
  sessionId: 'session456'
});
```

**Track Click Event**

```javascript
await client.trackEvent({
  type: 'click',
  collection: 'products',
  documentId: '123',
  query: 'laptop',
  userId: 'user123',
  sessionId: 'session456',
  metadata: {
    position: 1,
    page: 1
  }
});
```

**Track Conversion Event**

```javascript
await client.trackEvent({
  type: 'conversion',
  collection: 'products',
  documentId: '123',
  userId: 'user123',
  sessionId: 'session456',
  metadata: {
    revenue: 999.99,
    quantity: 1
  }
});
```

---

### getAnalytics()

Retrieves analytics data for a collection.

#### Signature

```typescript
getAnalytics(
  collection: string,
  options: AnalyticsOptions
): Promise<AnalyticsData>
```

#### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| collection | `string` | Yes | Collection name |
| options | `AnalyticsOptions` | Yes | Analytics query options |

#### AnalyticsOptions Interface

```typescript
interface AnalyticsOptions {
  startDate: string;
  endDate: string;
  metrics?: ('searches' | 'clicks' | 'conversions' | 'ctr' | 'revenue')[];
  groupBy?: 'day' | 'week' | 'month';
  filters?: Record<string, any>;
}
```

#### Return Type

```typescript
interface AnalyticsData {
  collection: string;
  period: { start: string; end: string };
  metrics: Record<string, number>;
  timeseries?: TimeseriesData[];
}
```

#### Examples

**Get Overall Analytics**

```javascript
const analytics = await client.getAnalytics('products', {
  startDate: '2024-01-01',
  endDate: '2024-01-31',
  metrics: ['searches', 'clicks', 'conversions', 'ctr', 'revenue']
});

console.log(`Total searches: ${analytics.metrics.searches}`);
console.log(`Total clicks: ${analytics.metrics.clicks}`);
console.log(`Conversion rate: ${analytics.metrics.ctr}%`);
```

**Get Time-Series Analytics**

```javascript
const analytics = await client.getAnalytics('products', {
  startDate: '2024-01-01',
  endDate: '2024-03-31',
  metrics: ['searches', 'conversions'],
  groupBy: 'week'
});

analytics.timeseries.forEach(data => {
  console.log(`${data.date}: ${data.searches} searches, ${data.conversions} conversions`);
});
```

---

### getSearchAnalytics()

Retrieves search-specific analytics.

#### Signature

```typescript
getSearchAnalytics(
  collection: string,
  options: SearchAnalyticsOptions
): Promise<SearchAnalyticsData>
```

#### Return Type

```typescript
interface SearchAnalyticsData {
  topQueries: QueryAnalytics[];
  noResultsQueries: string[];
  avgResultsPerQuery: number;
  avgSearchTime: number;
}

interface QueryAnalytics {
  query: string;
  count: number;
  clickThroughRate: number;
  avgPosition: number;
}
```

#### Example

```javascript
const searchAnalytics = await client.getSearchAnalytics('products', {
  startDate: '2024-01-01',
  endDate: '2024-01-31',
  limit: 20
});

console.log('Top Queries:');
searchAnalytics.topQueries.forEach(query => {
  console.log(`${query.query}: ${query.count} searches, ${query.clickThroughRate}% CTR`);
});

console.log('\nQueries with no results:');
searchAnalytics.noResultsQueries.forEach(query => {
  console.log(`- ${query}`);
});
```

---

## Authentication Methods

Methods for managing API tokens and authentication.

### createToken()

Creates a new API token with specified permissions.

#### Signature

```typescript
createToken(options: CreateTokenOptions): Promise<TokenResult>
```

#### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| options | `CreateTokenOptions` | Yes | Token creation options |

#### CreateTokenOptions Interface

```typescript
interface CreateTokenOptions {
  name: string;
  expiresIn?: number; // Seconds
  permissions?: string[];
  collections?: string[];
  metadata?: Record<string, any>;
}
```

#### Return Type

```typescript
interface TokenResult {
  token: string;
  id: string;
  name: string;
  expiresAt: string;
  permissions: string[];
}
```

#### Example

```javascript
const token = await client.createToken({
  name: 'Frontend Search Token',
  expiresIn: 86400 * 30, // 30 days
  permissions: ['search', 'suggest', 'autocomplete'],
  collections: ['products', 'articles']
});

console.log(`Token created: ${token.token}`);
console.log(`Expires: ${token.expiresAt}`);
```

---

### verifyToken()

Verifies the validity of an API token.

#### Signature

```typescript
verifyToken(token: string): Promise<VerifyTokenResult>
```

#### Return Type

```typescript
interface VerifyTokenResult {
  valid: boolean;
  id?: string;
  permissions?: string[];
  expiresAt?: string;
}
```

#### Example

```javascript
const verification = await client.verifyToken('token_here');

if (verification.valid) {
  console.log('Token is valid');
  console.log(`Permissions: ${verification.permissions.join(', ')}`);
} else {
  console.log('Token is invalid or expired');
}
```

---

### refreshToken()

Refreshes an API token, extending its expiration.

#### Signature

```typescript
refreshToken(
  token: string,
  expiresIn?: number
): Promise<TokenResult>
```

#### Example

```javascript
const newToken = await client.refreshToken('old_token', 86400 * 30);

console.log(`New token: ${newToken.token}`);
console.log(`Expires: ${newToken.expiresAt}`);
```

---

### revokeToken()

Revokes an API token, making it invalid.

#### Signature

```typescript
revokeToken(token: string): Promise<RevokeTokenResult>
```

#### Return Type

```typescript
interface RevokeTokenResult {
  revoked: boolean;
  id: string;
}
```

#### Example

```javascript
const result = await client.revokeToken('token_to_revoke');

if (result.revoked) {
  console.log('Token revoked successfully');
}
```

---

## Utility Methods

Utility methods for client management.

### clearCache()

Clears the response cache.

#### Signature

```typescript
clearCache(pattern?: string): Promise<void>
```

#### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| pattern | `string` | No | Optional pattern to match cache keys |

#### Examples

**Clear All Cache**

```javascript
await client.clearCache();
console.log('Cache cleared');
```

**Clear Specific Cache Entries**

```javascript
await client.clearCache('/search/products*');
console.log('Product search cache cleared');
```

---

### healthCheck()

Checks the health status of the API.

#### Signature

```typescript
healthCheck(): Promise<HealthStatus>
```

#### Return Type

```typescript
interface HealthStatus {
  status: 'healthy' | 'degraded' | 'down';
  version: string;
  uptime: number;
  responseTime: number;
}
```

#### Example

```javascript
const health = await client.healthCheck();

console.log(`API Status: ${health.status}`);
console.log(`Version: ${health.version}`);
console.log(`Uptime: ${health.uptime}s`);
```

---

### getVersion()

Gets the SDK and API version information.

#### Signature

```typescript
getVersion(): { sdk: string; api: string }
```

#### Example

```javascript
const version = client.getVersion();

console.log(`SDK Version: ${version.sdk}`);
console.log(`API Version: ${version.api}`);
```

---

## Event Listeners

The client emits events that you can listen to.

### Available Events

```typescript
client.on('request', (event) => {
  // Emitted before each API request
  console.log(`Making request to: ${event.url}`);
});

client.on('response', (event) => {
  // Emitted after each successful response
  console.log(`Response received: ${event.status}`);
});

client.on('error', (error) => {
  // Emitted when an error occurs
  console.error('Error:', error);
});

client.on('rateLimit', (event) => {
  // Emitted when rate limit is hit
  console.warn(`Rate limited. Retry after: ${event.retryAfter}s`);
});

client.on('retry', (event) => {
  // Emitted when a request is retried
  console.log(`Retrying request (attempt ${event.attempt})`);
});

client.on('cache', (event) => {
  // Emitted when a cached response is used
  console.log(`Cache ${event.hit ? 'hit' : 'miss'}: ${event.key}`);
});
```

---

## Best Practices

### Error Handling

Always wrap API calls in try-catch blocks:

```javascript
try {
  const results = await client.search('products', { query: 'laptop' });
} catch (error) {
  console.error('Search failed:', error);
}
```

### TypeScript Usage

Use generics for type safety:

```typescript
interface Product {
  id: string;
  title: string;
  price: number;
}

const results = await client.search<Product>('products', {
  query: 'laptop'
});
```

### Resource Cleanup

Close the client when done:

```javascript
// When your application is shutting down
await client.close();
```

### Rate Limiting

Implement exponential backoff for rate-limited requests:

```javascript
async function searchWithBackoff(query, maxRetries = 5) {
  for (let i = 0; i < maxRetries; i++) {
    try {
      return await client.search('products', { query });
    } catch (error) {
      if (error instanceof RateLimitError && i < maxRetries - 1) {
        await sleep(Math.pow(2, i) * 1000);
        continue;
      }
      throw error;
    }
  }
}
```

---

**Previous**: [Getting Started](./getting-started.md) | **Next**: [Type Definitions](./types.md)
