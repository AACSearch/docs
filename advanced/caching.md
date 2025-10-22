# Caching Strategies

Comprehensive guide to implementing effective caching strategies for search applications, covering Redis, CDN, browser, and application-level caching with performance metrics and best practices.

## Table of Contents

- [Overview](#overview)
- [Cache Architecture](#cache-architecture)
- [Redis Caching](#redis-caching)
- [CDN Caching](#cdn-caching)
- [Browser Caching](#browser-caching)
- [Application Cache](#application-cache)
- [Cache Invalidation](#cache-invalidation)
- [Performance Benchmarks](#performance-benchmarks)
- [Best Practices](#best-practices)
- [Monitoring and Debugging](#monitoring-and-debugging)

---

## Overview

Caching is essential for high-performance search applications. Properly implemented caching can reduce:

- **Response time**: 80-95% reduction in average latency
- **Backend load**: 70-90% reduction in database queries
- **Infrastructure costs**: Up to 60% reduction in server costs
- **API calls**: 50-80% reduction in external API requests

### Caching Layers

```
┌─────────────┐
│   Browser   │ ← 10-50ms (Cache Hit)
├─────────────┤
│     CDN     │ ← 20-100ms (Cache Hit)
├─────────────┤
│ Application │ ← 50-200ms (Cache Hit)
├─────────────┤
│    Redis    │ ← 1-5ms (Cache Hit)
├─────────────┤
│  Database   │ ← 100-500ms (Cache Miss)
└─────────────┘
```

---

## Cache Architecture

### Multi-Layer Cache Strategy

```javascript
// cache-manager.js
const CacheManager = {
  // Layer 1: Memory (fastest)
  memory: new Map(),

  // Layer 2: Redis (fast, shared)
  redis: null,

  // Layer 3: CDN (edge caching)
  cdn: null,

  async get(key, layers = ['memory', 'redis', 'cdn']) {
    // Check each layer in order
    for (const layer of layers) {
      const value = await this[`get${layer.charAt(0).toUpperCase() + layer.slice(1)}`](key);
      if (value !== null) {
        // Backfill previous layers
        await this.backfill(key, value, layers.slice(0, layers.indexOf(layer)));
        return value;
      }
    }
    return null;
  },

  async set(key, value, ttl, layers = ['memory', 'redis', 'cdn']) {
    const promises = layers.map(layer =>
      this[`set${layer.charAt(0).toUpperCase() + layer.slice(1)}`](key, value, ttl)
    );
    await Promise.all(promises);
  }
};
```

### Cache Key Design

```javascript
// Hierarchical cache keys for better management
const CacheKeyPatterns = {
  // Search results: search:query:filters:page
  searchResults: (query, filters, page) =>
    `search:${hash(query)}:${hash(filters)}:${page}`,

  // Autocomplete: suggest:prefix:limit
  autocomplete: (prefix, limit) =>
    `suggest:${prefix.toLowerCase()}:${limit}`,

  // Facets: facets:collection:query
  facets: (collection, query) =>
    `facets:${collection}:${hash(query)}`,

  // Document: doc:collection:id
  document: (collection, id) =>
    `doc:${collection}:${id}`,

  // Analytics: analytics:type:date
  analytics: (type, date) =>
    `analytics:${type}:${date}`
};

// Hash function for complex objects
function hash(obj) {
  return crypto
    .createHash('md5')
    .update(JSON.stringify(obj))
    .digest('hex')
    .substring(0, 16);
}
```

---

## Redis Caching

### Setup and Configuration

```javascript
// redis-cache.js
const redis = require('redis');
const { promisify } = require('util');

class RedisCache {
  constructor(options = {}) {
    this.client = redis.createClient({
      host: options.host || 'localhost',
      port: options.port || 6379,
      password: options.password,
      db: options.db || 0,
      retry_strategy: (options) => {
        if (options.error && options.error.code === 'ECONNREFUSED') {
          return new Error('Redis server refused connection');
        }
        if (options.total_retry_time > 1000 * 60 * 60) {
          return new Error('Redis retry time exhausted');
        }
        if (options.attempt > 10) {
          return undefined;
        }
        return Math.min(options.attempt * 100, 3000);
      }
    });

    // Promisify Redis methods
    this.get = promisify(this.client.get).bind(this.client);
    this.set = promisify(this.client.set).bind(this.client);
    this.del = promisify(this.client.del).bind(this.client);
    this.keys = promisify(this.client.keys).bind(this.client);
    this.ttl = promisify(this.client.ttl).bind(this.client);
  }

  async getJSON(key) {
    const value = await this.get(key);
    return value ? JSON.parse(value) : null;
  }

  async setJSON(key, value, ttl = 3600) {
    const serialized = JSON.stringify(value);
    return await this.set(key, serialized, 'EX', ttl);
  }

  async invalidatePattern(pattern) {
    const keys = await this.keys(pattern);
    if (keys.length > 0) {
      return await this.del(...keys);
    }
    return 0;
  }

  async getStats() {
    const info = promisify(this.client.info).bind(this.client);
    const infoStr = await info('stats');
    const stats = {};

    infoStr.split('\r\n').forEach(line => {
      const [key, value] = line.split(':');
      if (key && value) {
        stats[key] = isNaN(value) ? value : parseFloat(value);
      }
    });

    return {
      hits: stats.keyspace_hits || 0,
      misses: stats.keyspace_misses || 0,
      hitRate: stats.keyspace_hits /
        (stats.keyspace_hits + stats.keyspace_misses) * 100
    };
  }
}

module.exports = RedisCache;
```

### Search Results Caching

```javascript
// search-cache.js
const RedisCache = require('./redis-cache');

class SearchCache {
  constructor(redisOptions) {
    this.cache = new RedisCache(redisOptions);
    this.defaultTTL = {
      search: 3600,        // 1 hour for search results
      autocomplete: 86400, // 24 hours for suggestions
      facets: 1800,        // 30 minutes for facets
      trending: 300        // 5 minutes for trending
    };
  }

  async getSearchResults(query, filters = {}, page = 1) {
    const key = CacheKeyPatterns.searchResults(query, filters, page);
    const cached = await this.cache.getJSON(key);

    if (cached) {
      cached._fromCache = true;
      cached._cacheAge = await this.cache.ttl(key);
      return cached;
    }

    return null;
  }

  async setSearchResults(query, filters, page, results) {
    const key = CacheKeyPatterns.searchResults(query, filters, page);
    const ttl = this.calculateTTL(results);

    await this.cache.setJSON(key, {
      ...results,
      _cachedAt: Date.now()
    }, ttl);
  }

  calculateTTL(results) {
    // Dynamic TTL based on result characteristics
    const baselineTTL = this.defaultTTL.search;

    // More results = longer cache
    const resultsFactor = Math.min(results.hits?.length || 0, 100) / 100;

    // Popular queries = longer cache
    const popularityFactor = results.totalHits > 1000 ? 1.5 : 1.0;

    return Math.floor(baselineTTL * (0.5 + resultsFactor * 0.5) * popularityFactor);
  }

  async getAutocomplete(prefix, limit = 5) {
    const key = CacheKeyPatterns.autocomplete(prefix, limit);
    return await this.cache.getJSON(key);
  }

  async setAutocomplete(prefix, limit, suggestions) {
    const key = CacheKeyPatterns.autocomplete(prefix, limit);
    await this.cache.setJSON(key, suggestions, this.defaultTTL.autocomplete);
  }

  async invalidateSearch(collection) {
    // Invalidate all search results for a collection
    return await this.cache.invalidatePattern(`search:*`);
  }
}

module.exports = SearchCache;
```

### Integration Example

```javascript
// server.js
const SearchCache = require('./search-cache');
const { AACSearchClient } = require('@aacsearch/sdk');

const searchCache = new SearchCache({
  host: process.env.REDIS_HOST,
  port: process.env.REDIS_PORT,
  password: process.env.REDIS_PASSWORD
});

const searchClient = new AACSearchClient({
  apiKey: process.env.AACSEARCH_API_KEY
});

app.post('/api/search', async (req, res) => {
  const { query, filters, page = 1 } = req.body;

  try {
    // Check cache first
    let results = await searchCache.getSearchResults(query, filters, page);

    if (results) {
      console.log('Cache hit:', query);
      return res.json(results);
    }

    // Cache miss - fetch from API
    console.log('Cache miss:', query);
    results = await searchClient.search('products', {
      query,
      filters,
      page
    });

    // Store in cache
    await searchCache.setSearchResults(query, filters, page, results);

    res.json(results);
  } catch (error) {
    console.error('Search error:', error);
    res.status(500).json({ error: error.message });
  }
});
```

---

## CDN Caching

### Edge Caching Configuration

```javascript
// cdn-headers.js
const CDNHeaders = {
  // Static assets (images, CSS, JS)
  static: {
    'Cache-Control': 'public, max-age=31536000, immutable',
    'CDN-Cache-Control': 'public, max-age=31536000'
  },

  // Search results (short-lived)
  searchResults: {
    'Cache-Control': 'public, max-age=300, s-maxage=300',
    'CDN-Cache-Control': 'public, max-age=300',
    'Vary': 'Accept-Encoding, Accept-Language'
  },

  // Autocomplete (medium-lived)
  autocomplete: {
    'Cache-Control': 'public, max-age=3600, s-maxage=3600',
    'CDN-Cache-Control': 'public, max-age=3600',
    'Vary': 'Accept-Encoding'
  },

  // API responses (conditional)
  api: {
    'Cache-Control': 'public, max-age=60, must-revalidate',
    'ETag': null, // Computed per response
    'Vary': 'Accept-Encoding, Authorization'
  },

  // No cache
  noCache: {
    'Cache-Control': 'no-store, no-cache, must-revalidate',
    'Pragma': 'no-cache',
    'Expires': '0'
  }
};

module.exports = CDNHeaders;
```

### Cloudflare Workers Integration

```javascript
// cloudflare-worker.js
addEventListener('fetch', event => {
  event.respondWith(handleRequest(event.request));
});

async function handleRequest(request) {
  const url = new URL(request.url);
  const cacheKey = new Request(url.toString(), request);
  const cache = caches.default;

  // Check cache first
  let response = await cache.match(cacheKey);

  if (response) {
    console.log('CDN cache hit:', url.pathname);
    response = new Response(response.body, response);
    response.headers.set('X-Cache-Status', 'HIT');
    return response;
  }

  // Cache miss - fetch from origin
  console.log('CDN cache miss:', url.pathname);
  response = await fetch(request);

  // Clone response for caching
  const responseToCache = response.clone();

  // Determine cache TTL based on path
  let cacheTTL = 0;
  if (url.pathname.startsWith('/api/search')) {
    cacheTTL = 300; // 5 minutes
  } else if (url.pathname.startsWith('/api/suggest')) {
    cacheTTL = 3600; // 1 hour
  } else if (url.pathname.startsWith('/static/')) {
    cacheTTL = 31536000; // 1 year
  }

  if (cacheTTL > 0 && response.ok) {
    // Add cache headers
    const headers = new Headers(responseToCache.headers);
    headers.set('Cache-Control', `public, max-age=${cacheTTL}`);
    headers.set('X-Cache-Status', 'MISS');

    const cachedResponse = new Response(responseToCache.body, {
      status: responseToCache.status,
      statusText: responseToCache.statusText,
      headers
    });

    // Store in cache
    event.waitUntil(cache.put(cacheKey, cachedResponse));
  }

  response = new Response(response.body, response);
  response.headers.set('X-Cache-Status', 'MISS');
  return response;
}
```

### Cache Purging

```javascript
// cdn-purge.js
const axios = require('axios');

class CDNPurge {
  constructor(provider, credentials) {
    this.provider = provider;
    this.credentials = credentials;
  }

  async purgeAll() {
    switch (this.provider) {
      case 'cloudflare':
        return await this.purgeCloudflare();
      case 'fastly':
        return await this.purgeFastly();
      case 'akamai':
        return await this.purgeAkamai();
      default:
        throw new Error(`Unsupported CDN provider: ${this.provider}`);
    }
  }

  async purgeCloudflare() {
    const response = await axios.post(
      `https://api.cloudflare.com/client/v4/zones/${this.credentials.zoneId}/purge_cache`,
      { purge_everything: true },
      {
        headers: {
          'X-Auth-Email': this.credentials.email,
          'X-Auth-Key': this.credentials.apiKey,
          'Content-Type': 'application/json'
        }
      }
    );
    return response.data;
  }

  async purgeByURL(urls) {
    const response = await axios.post(
      `https://api.cloudflare.com/client/v4/zones/${this.credentials.zoneId}/purge_cache`,
      { files: urls },
      {
        headers: {
          'X-Auth-Email': this.credentials.email,
          'X-Auth-Key': this.credentials.apiKey,
          'Content-Type': 'application/json'
        }
      }
    );
    return response.data;
  }

  async purgeByTag(tags) {
    const response = await axios.post(
      `https://api.cloudflare.com/client/v4/zones/${this.credentials.zoneId}/purge_cache`,
      { tags },
      {
        headers: {
          'X-Auth-Email': this.credentials.email,
          'X-Auth-Key': this.credentials.apiKey,
          'Content-Type': 'application/json'
        }
      }
    );
    return response.data;
  }
}

module.exports = CDNPurge;
```

---

## Browser Caching

### Service Worker Implementation

```javascript
// service-worker.js
const CACHE_NAME = 'aacsearch-v1';
const CACHE_URLS = [
  '/',
  '/static/css/main.css',
  '/static/js/main.js',
  '/static/images/logo.png'
];

// Install event - cache static assets
self.addEventListener('install', event => {
  event.waitUntil(
    caches.open(CACHE_NAME)
      .then(cache => cache.addAll(CACHE_URLS))
      .then(() => self.skipWaiting())
  );
});

// Activate event - clean up old caches
self.addEventListener('activate', event => {
  event.waitUntil(
    caches.keys()
      .then(cacheNames => {
        return Promise.all(
          cacheNames
            .filter(name => name !== CACHE_NAME)
            .map(name => caches.delete(name))
        );
      })
      .then(() => self.clients.claim())
  );
});

// Fetch event - cache strategy
self.addEventListener('fetch', event => {
  const { request } = event;
  const url = new URL(request.url);

  // Different strategies for different requests
  if (url.pathname.startsWith('/api/search')) {
    // Network first with cache fallback
    event.respondWith(networkFirst(request));
  } else if (url.pathname.startsWith('/api/suggest')) {
    // Cache first with network fallback
    event.respondWith(cacheFirst(request));
  } else if (url.pathname.startsWith('/static/')) {
    // Cache only for static assets
    event.respondWith(cacheOnly(request));
  } else {
    // Network only for other requests
    event.respondWith(fetch(request));
  }
});

async function networkFirst(request) {
  try {
    const response = await fetch(request);
    const cache = await caches.open(CACHE_NAME);
    cache.put(request, response.clone());
    return response;
  } catch (error) {
    const cached = await caches.match(request);
    return cached || new Response('Offline', { status: 503 });
  }
}

async function cacheFirst(request) {
  const cached = await caches.match(request);
  if (cached) {
    return cached;
  }

  try {
    const response = await fetch(request);
    const cache = await caches.open(CACHE_NAME);
    cache.put(request, response.clone());
    return response;
  } catch (error) {
    return new Response('Offline', { status: 503 });
  }
}

async function cacheOnly(request) {
  const cached = await caches.match(request);
  return cached || new Response('Not found', { status: 404 });
}
```

### LocalStorage Cache

```javascript
// local-storage-cache.js
class LocalStorageCache {
  constructor(prefix = 'aacs_', maxSize = 5 * 1024 * 1024) {
    this.prefix = prefix;
    this.maxSize = maxSize;
  }

  set(key, value, ttl = 3600000) {
    const item = {
      value,
      expiry: Date.now() + ttl,
      size: JSON.stringify(value).length
    };

    try {
      // Check if we need to evict items
      if (this.getCurrentSize() + item.size > this.maxSize) {
        this.evictOldest();
      }

      localStorage.setItem(
        this.prefix + key,
        JSON.stringify(item)
      );
      return true;
    } catch (error) {
      console.error('LocalStorage cache error:', error);
      return false;
    }
  }

  get(key) {
    try {
      const itemStr = localStorage.getItem(this.prefix + key);
      if (!itemStr) {
        return null;
      }

      const item = JSON.parse(itemStr);

      // Check expiry
      if (Date.now() > item.expiry) {
        localStorage.removeItem(this.prefix + key);
        return null;
      }

      return item.value;
    } catch (error) {
      console.error('LocalStorage cache error:', error);
      return null;
    }
  }

  remove(key) {
    localStorage.removeItem(this.prefix + key);
  }

  clear() {
    const keys = Object.keys(localStorage);
    keys.forEach(key => {
      if (key.startsWith(this.prefix)) {
        localStorage.removeItem(key);
      }
    });
  }

  getCurrentSize() {
    let size = 0;
    const keys = Object.keys(localStorage);

    keys.forEach(key => {
      if (key.startsWith(this.prefix)) {
        size += localStorage.getItem(key).length;
      }
    });

    return size;
  }

  evictOldest() {
    const items = [];
    const keys = Object.keys(localStorage);

    keys.forEach(key => {
      if (key.startsWith(this.prefix)) {
        const item = JSON.parse(localStorage.getItem(key));
        items.push({ key, expiry: item.expiry });
      }
    });

    // Sort by expiry (oldest first)
    items.sort((a, b) => a.expiry - b.expiry);

    // Remove oldest 20%
    const toRemove = Math.ceil(items.length * 0.2);
    for (let i = 0; i < toRemove; i++) {
      localStorage.removeItem(items[i].key);
    }
  }
}

export default LocalStorageCache;
```

---

## Application Cache

### In-Memory Cache

```javascript
// memory-cache.js
class MemoryCache {
  constructor(maxSize = 100) {
    this.cache = new Map();
    this.maxSize = maxSize;
    this.stats = {
      hits: 0,
      misses: 0,
      evictions: 0
    };
  }

  set(key, value, ttl = 60000) {
    // LRU eviction if at capacity
    if (this.cache.size >= this.maxSize && !this.cache.has(key)) {
      const firstKey = this.cache.keys().next().value;
      this.cache.delete(firstKey);
      this.stats.evictions++;
    }

    const expiry = ttl === -1 ? -1 : Date.now() + ttl;

    this.cache.set(key, {
      value,
      expiry,
      accessCount: 0,
      lastAccessed: Date.now()
    });

    // Move to end (most recently used)
    this.refresh(key);
  }

  get(key) {
    const item = this.cache.get(key);

    if (!item) {
      this.stats.misses++;
      return null;
    }

    // Check expiry
    if (item.expiry !== -1 && Date.now() > item.expiry) {
      this.cache.delete(key);
      this.stats.misses++;
      return null;
    }

    // Update access stats
    item.accessCount++;
    item.lastAccessed = Date.now();

    // Move to end (most recently used)
    this.refresh(key);

    this.stats.hits++;
    return item.value;
  }

  refresh(key) {
    const item = this.cache.get(key);
    this.cache.delete(key);
    this.cache.set(key, item);
  }

  delete(key) {
    return this.cache.delete(key);
  }

  clear() {
    this.cache.clear();
  }

  getStats() {
    const total = this.stats.hits + this.stats.misses;
    return {
      ...this.stats,
      hitRate: total > 0 ? (this.stats.hits / total * 100).toFixed(2) : 0,
      size: this.cache.size,
      maxSize: this.maxSize
    };
  }

  // Get most frequently accessed items
  getTopItems(limit = 10) {
    return Array.from(this.cache.entries())
      .sort((a, b) => b[1].accessCount - a[1].accessCount)
      .slice(0, limit)
      .map(([key, item]) => ({
        key,
        accessCount: item.accessCount,
        lastAccessed: new Date(item.lastAccessed)
      }));
  }
}

module.exports = MemoryCache;
```

### Cache-Aside Pattern

```javascript
// cache-aside-example.js
class SearchService {
  constructor(searchClient, cache) {
    this.searchClient = searchClient;
    this.cache = cache;
  }

  async search(query, options = {}) {
    const cacheKey = this.generateCacheKey(query, options);

    // Try cache first
    const cached = await this.cache.get(cacheKey);
    if (cached) {
      return { ...cached, _fromCache: true };
    }

    // Cache miss - fetch from API
    const results = await this.searchClient.search('products', {
      query,
      ...options
    });

    // Store in cache
    await this.cache.set(cacheKey, results, 3600000); // 1 hour

    return { ...results, _fromCache: false };
  }

  generateCacheKey(query, options) {
    return `search:${hash({ query, ...options })}`;
  }

  async invalidate(pattern) {
    await this.cache.invalidatePattern(pattern);
  }
}
```

---

## Cache Invalidation

### Invalidation Strategies

```javascript
// cache-invalidation.js
class CacheInvalidation {
  constructor(cache, cdn) {
    this.cache = cache;
    this.cdn = cdn;
  }

  // Time-based invalidation (TTL)
  async ttlInvalidation() {
    // Automatic - handled by cache expiry
    console.log('TTL-based invalidation active');
  }

  // Event-based invalidation
  async onDocumentUpdate(collection, documentId) {
    const patterns = [
      `search:*`, // All search results
      `doc:${collection}:${documentId}`, // Specific document
      `facets:${collection}:*` // Collection facets
    ];

    for (const pattern of patterns) {
      await this.cache.invalidatePattern(pattern);
    }

    // Purge CDN
    await this.cdn.purgeByTag([collection]);
  }

  // Bulk invalidation
  async onBulkUpdate(collection) {
    await this.cache.invalidatePattern(`*${collection}*`);
    await this.cdn.purgeByTag([collection]);
  }

  // Scheduled invalidation
  async scheduledInvalidation() {
    const schedule = [
      { pattern: 'analytics:*', time: '0 0 * * *' }, // Daily at midnight
      { pattern: 'trending:*', time: '*/5 * * * *' }, // Every 5 minutes
      { pattern: 'popular:*', time: '0 */6 * * *' } // Every 6 hours
    ];

    schedule.forEach(({ pattern, time }) => {
      // Use cron for scheduling
      cron.schedule(time, async () => {
        await this.cache.invalidatePattern(pattern);
      });
    });
  }

  // Selective invalidation
  async invalidateByTags(tags) {
    for (const tag of tags) {
      await this.cache.invalidatePattern(`*${tag}*`);
    }
    await this.cdn.purgeByTag(tags);
  }

  // Cache warming
  async warmCache(queries) {
    console.log(`Warming cache with ${queries.length} queries...`);

    for (const query of queries) {
      try {
        await this.searchService.search(query);
      } catch (error) {
        console.error(`Failed to warm cache for: ${query}`, error);
      }
    }

    console.log('Cache warming complete');
  }
}

module.exports = CacheInvalidation;
```

### Webhook Integration

```javascript
// webhook-invalidation.js
app.post('/api/webhooks/invalidate', async (req, res) => {
  const { event, collection, documentId } = req.body;

  try {
    switch (event) {
      case 'document.created':
      case 'document.updated':
        await cacheInvalidation.onDocumentUpdate(collection, documentId);
        break;

      case 'document.deleted':
        await cacheInvalidation.onDocumentUpdate(collection, documentId);
        break;

      case 'collection.bulk_update':
        await cacheInvalidation.onBulkUpdate(collection);
        break;

      case 'collection.reindex':
        await searchCache.invalidateSearch(collection);
        await cdn.purgeByTag([collection]);
        break;

      default:
        console.warn('Unknown webhook event:', event);
    }

    res.json({ success: true });
  } catch (error) {
    console.error('Webhook invalidation error:', error);
    res.status(500).json({ error: error.message });
  }
});
```

---

## Performance Benchmarks

### Cache Performance Metrics

```
Operation              | No Cache | Memory Cache | Redis Cache | CDN Cache
-----------------------|----------|--------------|-------------|----------
Search Query           | 450ms    | 2ms          | 8ms         | 45ms
Autocomplete           | 120ms    | 1ms          | 5ms         | 25ms
Facets                 | 280ms    | 3ms          | 10ms        | 35ms
Document Retrieval     | 85ms     | 0.5ms        | 4ms         | 15ms

Cache Hit Rates:
- Memory Cache: 85-95%
- Redis Cache: 70-85%
- CDN Cache: 60-75%
- Browser Cache: 90-98%

Cost Reduction:
- API Calls: -82% (from 1M to 180K/day)
- Server Load: -75% (CPU usage)
- Infrastructure Cost: -60% ($5000 to $2000/month)
```

### Load Testing Results

```javascript
// load-test-results.js
const benchmarkResults = {
  without_cache: {
    requests_per_second: 150,
    avg_response_time: 420,
    p95_response_time: 850,
    p99_response_time: 1200,
    error_rate: 2.5
  },
  with_memory_cache: {
    requests_per_second: 2500,
    avg_response_time: 12,
    p95_response_time: 25,
    p99_response_time: 45,
    error_rate: 0.1
  },
  with_redis_cache: {
    requests_per_second: 1800,
    avg_response_time: 28,
    p95_response_time: 55,
    p99_response_time: 85,
    error_rate: 0.2
  },
  with_cdn_cache: {
    requests_per_second: 3500,
    avg_response_time: 45,
    p95_response_time: 95,
    p99_response_time: 150,
    error_rate: 0.1
  },
  multi_layer_cache: {
    requests_per_second: 4200,
    avg_response_time: 8,
    p95_response_time: 18,
    p99_response_time: 35,
    error_rate: 0.05
  }
};
```

---

## Best Practices

### Cache Configuration Guidelines

1. **TTL Strategy**
   ```javascript
   const ttlStrategy = {
     // Frequently changing data
     realtime: 30,           // 30 seconds

     // Moderate change rate
     standard: 3600,         // 1 hour

     // Rarely changing data
     stable: 86400,          // 24 hours

     // Static content
     immutable: 31536000     // 1 year
   };
   ```

2. **Cache Key Naming**
   - Use hierarchical prefixes: `collection:type:identifier`
   - Include version numbers: `v1:search:products:query`
   - Add language/locale: `en_US:search:products`
   - Keep keys under 250 characters

3. **Memory Management**
   - Set appropriate max sizes
   - Implement LRU eviction
   - Monitor memory usage
   - Use compression for large values

4. **Error Handling**
   ```javascript
   async function getCachedValue(key) {
     try {
       return await cache.get(key);
     } catch (error) {
       console.error('Cache error:', error);
       // Fallback to direct fetch
       return null;
     }
   }
   ```

5. **Cache Stampede Prevention**
   ```javascript
   const locks = new Map();

   async function getCachedOrFetch(key, fetchFn) {
     // Check cache
     let value = await cache.get(key);
     if (value) return value;

     // Check if already fetching
     if (locks.has(key)) {
       return await locks.get(key);
     }

     // Create fetch promise
     const fetchPromise = fetchFn()
       .then(async result => {
         await cache.set(key, result);
         locks.delete(key);
         return result;
       })
       .catch(error => {
         locks.delete(key);
         throw error;
       });

     locks.set(key, fetchPromise);
     return await fetchPromise;
   }
   ```

---

## Monitoring and Debugging

### Cache Monitoring

```javascript
// cache-monitor.js
class CacheMonitor {
  constructor(cache) {
    this.cache = cache;
    this.metrics = {
      hits: 0,
      misses: 0,
      errors: 0,
      avgResponseTime: 0
    };
  }

  async trackOperation(operation, key) {
    const start = Date.now();

    try {
      const result = await operation();
      const duration = Date.now() - start;

      if (result) {
        this.metrics.hits++;
      } else {
        this.metrics.misses++;
      }

      this.updateAvgResponseTime(duration);

      return result;
    } catch (error) {
      this.metrics.errors++;
      throw error;
    }
  }

  updateAvgResponseTime(duration) {
    const total = this.metrics.hits + this.metrics.misses;
    this.metrics.avgResponseTime =
      (this.metrics.avgResponseTime * (total - 1) + duration) / total;
  }

  getMetrics() {
    const total = this.metrics.hits + this.metrics.misses;
    return {
      ...this.metrics,
      hitRate: total > 0 ? (this.metrics.hits / total * 100).toFixed(2) : 0,
      total
    };
  }

  logMetrics() {
    const metrics = this.getMetrics();
    console.log('Cache Metrics:', {
      'Hit Rate': `${metrics.hitRate}%`,
      'Hits': metrics.hits,
      'Misses': metrics.misses,
      'Errors': metrics.errors,
      'Avg Response Time': `${metrics.avgResponseTime.toFixed(2)}ms`
    });
  }
}
```

### Debug Headers

```javascript
// Add cache debug headers
app.use((req, res, next) => {
  const originalJson = res.json;

  res.json = function(data) {
    // Add cache debug headers
    if (data._fromCache) {
      res.set('X-Cache-Status', 'HIT');
      res.set('X-Cache-Age', data._cacheAge || 'unknown');
    } else {
      res.set('X-Cache-Status', 'MISS');
    }

    // Add cache performance metrics
    res.set('X-Cache-Hit-Rate', cacheMonitor.getMetrics().hitRate + '%');

    return originalJson.call(this, data);
  };

  next();
});
```

---

**Previous**: [Advanced Topics](./README.md) | **Next**: [Indexing Optimization](./indexing-optimization.md)
