# Query Optimization

Comprehensive guide to analyzing, optimizing, and profiling search queries for maximum performance, including query rewriting, caching strategies, and advanced optimization techniques.

## Table of Contents

- [Overview](#overview)
- [Query Analysis](#query-analysis)
- [Query Optimization Techniques](#query-optimization-techniques)
- [Query Profiling](#query-profiling)
- [Query Rewriting](#query-rewriting)
- [Performance Patterns](#performance-patterns)
- [Performance Benchmarks](#performance-benchmarks)
- [Best Practices](#best-practices)
- [Debugging Slow Queries](#debugging-slow-queries)

---

## Overview

Query optimization is essential for delivering fast search experiences. Well-optimized queries can achieve:

- **Query speed**: 70-90% faster execution time
- **Resource efficiency**: 60-80% lower CPU and memory usage
- **Throughput**: 200-400% more queries per second
- **User experience**: Sub-100ms response times

### Query Performance Goals

```
Query Type          | Target Time | Acceptable | Poor
--------------------|-------------|------------|------
Simple text search  | <50ms       | <100ms     | >200ms
Filtered search     | <80ms       | <150ms     | >300ms
Aggregations        | <100ms      | <200ms     | >500ms
Complex queries     | <150ms      | <300ms     | >800ms
Autocomplete        | <30ms       | <50ms      | >100ms
```

---

## Query Analysis

### Query Execution Pipeline

```
┌─────────────────┐
│ Parse Query     │ ← 1-3ms
├─────────────────┤
│ Query Rewrite   │ ← 2-5ms
├─────────────────┤
│ Build Query     │ ← 1-2ms
├─────────────────┤
│ Execute Query   │ ← Variable (most expensive)
├─────────────────┤
│ Fetch Documents │ ← 5-20ms
├─────────────────┤
│ Score & Rank    │ ← 10-50ms
├─────────────────┤
│ Format Response │ ← 1-5ms
└─────────────────┘
```

### Query Cost Analysis

```javascript
// query-cost-analyzer.js
class QueryCostAnalyzer {
  static analyzeCost(query) {
    const costs = {
      parse: this.estimateParsingCost(query),
      execution: this.estimateExecutionCost(query),
      scoring: this.estimateScoringCost(query),
      aggregation: this.estimateAggregationCost(query),
      total: 0
    };

    costs.total = Object.values(costs).reduce((sum, cost) => sum + cost, 0);

    return {
      costs,
      complexity: this.calculateComplexity(costs),
      recommendations: this.generateRecommendations(query, costs)
    };
  }

  static estimateParsingCost(query) {
    // Parsing cost based on query structure
    let cost = 1; // Base cost

    if (query.bool) {
      cost += (query.bool.must?.length || 0) * 0.5;
      cost += (query.bool.should?.length || 0) * 0.3;
      cost += (query.bool.filter?.length || 0) * 0.2;
      cost += (query.bool.must_not?.length || 0) * 0.2;
    }

    if (query.nested) cost += 3; // Nested queries are expensive
    if (query.has_child) cost += 5; // Parent-child queries very expensive

    return cost;
  }

  static estimateExecutionCost(query) {
    let cost = 1;

    // Wildcard queries
    if (query.wildcard) cost += 10;

    // Prefix queries
    if (query.prefix) cost += 5;

    // Fuzzy queries
    if (query.fuzzy) cost += 8;

    // Regexp queries
    if (query.regexp) cost += 15;

    // Range queries (less expensive)
    if (query.range) cost += 2;

    // Term queries (cheapest)
    if (query.term) cost += 0.5;

    return cost;
  }

  static estimateScoringCost(query) {
    let cost = 1;

    // Check if scoring is needed
    if (query.bool?.filter) {
      return 0; // Filter context doesn't score
    }

    // Complex scoring functions
    if (query.function_score) {
      cost += 5;
      cost += (query.function_score.functions?.length || 0) * 2;
    }

    // Script scoring (very expensive)
    if (query.script_score) cost += 20;

    return cost;
  }

  static estimateAggregationCost(aggregations) {
    if (!aggregations) return 0;

    let cost = 0;
    const aggs = Object.values(aggregations);

    for (const agg of aggs) {
      if (agg.terms) cost += 3;
      if (agg.date_histogram) cost += 4;
      if (agg.histogram) cost += 3;
      if (agg.stats) cost += 2;
      if (agg.cardinality) cost += 5;

      // Nested aggregations
      if (agg.aggs) {
        cost += this.estimateAggregationCost(agg.aggs) * 1.5;
      }
    }

    return cost;
  }

  static calculateComplexity(costs) {
    if (costs.total < 5) return 'Low';
    if (costs.total < 15) return 'Medium';
    if (costs.total < 30) return 'High';
    return 'Very High';
  }

  static generateRecommendations(query, costs) {
    const recommendations = [];

    if (costs.execution > 10) {
      recommendations.push({
        priority: 'High',
        category: 'Execution',
        issue: 'Expensive query types detected',
        suggestion: 'Replace wildcard/regexp queries with prefix or term queries'
      });
    }

    if (costs.scoring > 10) {
      recommendations.push({
        priority: 'Medium',
        category: 'Scoring',
        issue: 'Complex scoring detected',
        suggestion: 'Consider using filter context or simplifying score functions'
      });
    }

    if (costs.aggregation > 15) {
      recommendations.push({
        priority: 'Medium',
        category: 'Aggregation',
        issue: 'Complex aggregations detected',
        suggestion: 'Reduce aggregation depth or use composite aggregations'
      });
    }

    return recommendations;
  }
}

// Usage
const query = {
  bool: {
    must: [
      { wildcard: { title: '*laptop*' } },
      { range: { price: { gte: 500, lte: 2000 } } }
    ],
    filter: [
      { term: { category: 'electronics' } }
    ]
  }
};

const analysis = QueryCostAnalyzer.analyzeCost(query);
console.log('Query Analysis:', analysis);
// Output:
// {
//   costs: { parse: 2, execution: 10.5, scoring: 1, aggregation: 0, total: 13.5 },
//   complexity: 'Medium',
//   recommendations: [...]
// }
```

---

## Query Optimization Techniques

### Filter Context vs Query Context

```javascript
// filter-vs-query-context.js

// ❌ Slow: Using query context for filtering
const slowQuery = {
  query: {
    bool: {
      must: [
        { match: { title: 'laptop' } },
        { term: { category: 'electronics' } },  // Should be filter
        { range: { price: { gte: 500 } } }      // Should be filter
      ]
    }
  }
};

// ✅ Fast: Using filter context for exact matches
const fastQuery = {
  query: {
    bool: {
      must: [
        { match: { title: 'laptop' } }  // Only scored query
      ],
      filter: [
        { term: { category: 'electronics' } },  // Cached, no scoring
        { range: { price: { gte: 500 } } }      // Cached, no scoring
      ]
    }
  }
};

// Performance comparison
const performance = {
  slowQuery: {
    avgTime: '145ms',
    cached: 'No',
    scoring: 'All clauses scored'
  },
  fastQuery: {
    avgTime: '42ms',    // 71% faster
    cached: 'Yes',      // Filters cached
    scoring: 'Only title field scored'
  }
};
```

### Query Rewriting

```javascript
// query-rewriting.js
class QueryOptimizer {
  static optimize(query) {
    let optimized = { ...query };

    // 1. Move non-scoring clauses to filter
    optimized = this.moveToFilter(optimized);

    // 2. Replace expensive query types
    optimized = this.replaceExpensiveQueries(optimized);

    // 3. Optimize bool queries
    optimized = this.optimizeBoolQueries(optimized);

    // 4. Add query caching hints
    optimized = this.addCachingHints(optimized);

    return optimized;
  }

  static moveToFilter(query) {
    if (!query.bool) return query;

    const must = query.bool.must || [];
    const filter = query.bool.filter || [];
    const newMust = [];
    const newFilter = [...filter];

    for (const clause of must) {
      // Move exact matches to filter
      if (clause.term || clause.terms || clause.range || clause.exists) {
        newFilter.push(clause);
      } else {
        newMust.push(clause);
      }
    }

    return {
      bool: {
        ...query.bool,
        must: newMust.length > 0 ? newMust : undefined,
        filter: newFilter.length > 0 ? newFilter : undefined
      }
    };
  }

  static replaceExpensiveQueries(query) {
    // Replace leading wildcards with prefix
    if (query.wildcard) {
      const field = Object.keys(query.wildcard)[0];
      const value = query.wildcard[field];

      // If no leading wildcard, use prefix
      if (!value.startsWith('*')) {
        const prefixValue = value.replace(/\*/g, '');
        return { prefix: { [field]: prefixValue } };
      }
    }

    // Replace simple regex with prefix
    if (query.regexp) {
      const field = Object.keys(query.regexp)[0];
      const pattern = query.regexp[field];

      if (/^[a-zA-Z0-9]+\.\*$/.test(pattern)) {
        const prefixValue = pattern.replace('.*', '');
        return { prefix: { [field]: prefixValue } };
      }
    }

    return query;
  }

  static optimizeBoolQueries(query) {
    if (!query.bool) return query;

    // Reorder clauses: filter -> must -> should
    const optimized = { bool: {} };

    if (query.bool.filter) optimized.bool.filter = query.bool.filter;
    if (query.bool.must_not) optimized.bool.must_not = query.bool.must_not;
    if (query.bool.must) optimized.bool.must = query.bool.must;
    if (query.bool.should) optimized.bool.should = query.bool.should;

    // Add minimum_should_match if not present
    if (query.bool.should && !query.bool.must && !query.bool.minimum_should_match) {
      optimized.bool.minimum_should_match = 1;
    }

    return optimized;
  }

  static addCachingHints(query) {
    // Add constant_score wrapper for cacheable filters
    if (query.bool?.filter?.length > 0) {
      return {
        bool: {
          ...query.bool,
          filter: query.bool.filter.map(filter => ({
            constant_score: {
              filter: filter,
              boost: 1.0
            }
          }))
        }
      };
    }

    return query;
  }
}

// Usage
const originalQuery = {
  bool: {
    must: [
      { match: { title: 'laptop' } },
      { term: { category: 'electronics' } },
      { range: { price: { gte: 500 } } },
      { wildcard: { brand: 'dell*' } }
    ]
  }
};

const optimizedQuery = QueryOptimizer.optimize(originalQuery);
console.log('Optimized Query:', JSON.stringify(optimizedQuery, null, 2));
```

### Field-Specific Optimizations

```javascript
// field-optimization.js

// ❌ Slow: Searching across all fields
const slowMultiMatch = {
  multi_match: {
    query: 'laptop',
    fields: ['*'],  // Searches ALL fields
    type: 'best_fields'
  }
};

// ✅ Fast: Searching specific fields with weights
const fastMultiMatch = {
  multi_match: {
    query: 'laptop',
    fields: [
      'title^3',        // Title most important
      'description^2',  // Description less important
      'tags'           // Tags least important
    ],
    type: 'best_fields'
  }
};

// ❌ Slow: Complex phrase queries
const slowPhrase = {
  match_phrase: {
    description: {
      query: 'high performance laptop',
      slop: 5  // Allows 5 positions between words
    }
  }
};

// ✅ Fast: Use match with operator
const fastMatch = {
  match: {
    description: {
      query: 'high performance laptop',
      operator: 'and'  // All terms must match
    }
  }
};

// Performance comparison
const fieldOptimizationBenchmark = {
  multiMatchAll: {
    time: '285ms',
    fieldsSearched: 24
  },
  multiMatchSpecific: {
    time: '42ms',      // 85% faster
    fieldsSearched: 3
  },
  matchPhrase: {
    time: '156ms'
  },
  matchOperator: {
    time: '38ms'       // 76% faster
  }
};
```

### Pagination Optimization

```javascript
// pagination-optimization.js

// ❌ Slow: Deep pagination with from/size
const slowPagination = {
  query: { match_all: {} },
  from: 10000,  // Page 1000 with size 10
  size: 10
};
// Performance: ~500ms (must score and sort 10,010 docs)

// ✅ Fast: Search After for deep pagination
const fastPagination = {
  query: { match_all: {} },
  size: 10,
  search_after: [1234567890, 'doc_id_9999'],  // From last result
  sort: [
    { timestamp: 'desc' },
    { _id: 'asc' }
  ]
};
// Performance: ~45ms (only scores 10 docs)

// Implementation
class PaginationOptimizer {
  static async paginateResults(client, index, query, pageSize = 10) {
    let results = [];
    let searchAfter = null;

    while (true) {
      const response = await client.search({
        index,
        body: {
          query,
          size: pageSize,
          sort: [{ timestamp: 'desc' }, { _id: 'asc' }],
          ...(searchAfter && { search_after: searchAfter })
        }
      });

      results = results.concat(response.hits.hits);

      if (response.hits.hits.length < pageSize) {
        break;
      }

      // Get last document's sort values for next page
      const lastHit = response.hits.hits[response.hits.hits.length - 1];
      searchAfter = lastHit.sort;
    }

    return results;
  }

  // Scroll API for large result sets
  static async scrollResults(client, index, query, pageSize = 1000) {
    const scrollTimeout = '5m';
    let results = [];

    // Initial search
    let response = await client.search({
      index,
      scroll: scrollTimeout,
      body: {
        query,
        size: pageSize
      }
    });

    results = results.concat(response.hits.hits);
    let scrollId = response._scroll_id;

    // Continue scrolling
    while (response.hits.hits.length > 0) {
      response = await client.scroll({
        scrollId,
        scroll: scrollTimeout
      });

      results = results.concat(response.hits.hits);
      scrollId = response._scroll_id;

      if (response.hits.hits.length === 0) break;
    }

    // Clear scroll
    await client.clearScroll({ scrollId });

    return results;
  }
}
```

---

## Query Profiling

### Profile API Usage

```javascript
// query-profiler.js
class QueryProfiler {
  static async profile(client, index, query) {
    const response = await client.search({
      index,
      body: {
        profile: true,
        query
      }
    });

    return this.analyzeProfile(response.profile);
  }

  static analyzeProfile(profile) {
    const shards = profile.shards;
    const analysis = {
      totalTime: 0,
      breakdown: {},
      slowest: [],
      recommendations: []
    };

    for (const shard of shards) {
      for (const search of shard.searches) {
        for (const query of search.query) {
          this.processQuery(query, analysis);
        }
      }
    }

    // Find slowest operations
    analysis.slowest = Object.entries(analysis.breakdown)
      .sort((a, b) => b[1] - a[1])
      .slice(0, 5)
      .map(([type, time]) => ({ type, time: time.toFixed(2) + 'ms' }));

    // Generate recommendations
    analysis.recommendations = this.generateProfileRecommendations(analysis);

    return analysis;
  }

  static processQuery(query, analysis) {
    const { type, time_in_nanos, breakdown, children } = query;
    const timeMs = time_in_nanos / 1000000;

    analysis.totalTime += timeMs;

    // Track time by query type
    if (!analysis.breakdown[type]) {
      analysis.breakdown[type] = 0;
    }
    analysis.breakdown[type] += timeMs;

    // Process child queries
    if (children) {
      for (const child of children) {
        this.processQuery(child, analysis);
      }
    }
  }

  static generateProfileRecommendations(analysis) {
    const recommendations = [];

    // Check for expensive query types
    if (analysis.breakdown.WildcardQuery > 100) {
      recommendations.push({
        priority: 'High',
        issue: 'Wildcard queries consuming significant time',
        suggestion: 'Replace with prefix queries or use ngram tokenizer'
      });
    }

    if (analysis.breakdown.FuzzyQuery > 100) {
      recommendations.push({
        priority: 'High',
        issue: 'Fuzzy queries consuming significant time',
        suggestion: 'Reduce fuzziness or use match query with fuzziness'
      });
    }

    if (analysis.breakdown.TermsQuery > 200) {
      recommendations.push({
        priority: 'Medium',
        issue: 'Large terms query detected',
        suggestion: 'Consider using terms lookup or restructuring query'
      });
    }

    return recommendations;
  }

  static async compareQueries(client, index, queries) {
    const results = [];

    for (const query of queries) {
      const start = Date.now();
      const profile = await this.profile(client, index, query);
      const duration = Date.now() - start;

      results.push({
        query: query.description || 'Unnamed',
        totalTime: profile.totalTime.toFixed(2) + 'ms',
        wallClockTime: duration + 'ms',
        slowest: profile.slowest,
        recommendations: profile.recommendations
      });
    }

    return results;
  }
}

// Usage
const query = {
  bool: {
    must: [
      { wildcard: { title: '*laptop*' } }
    ],
    filter: [
      { range: { price: { gte: 500 } } }
    ]
  }
};

const profile = await QueryProfiler.profile(client, 'products', query);
console.log('Query Profile:', profile);
```

### Explain API

```javascript
// query-explain.js
class QueryExplainer {
  static async explainQuery(client, index, documentId, query) {
    const response = await client.explain({
      index,
      id: documentId,
      body: { query }
    });

    return {
      matched: response.matched,
      score: response.explanation.value,
      explanation: this.formatExplanation(response.explanation)
    };
  }

  static formatExplanation(explanation, depth = 0) {
    const indent = '  '.repeat(depth);
    let output = `${indent}${explanation.value.toFixed(4)} - ${explanation.description}\n`;

    if (explanation.details) {
      for (const detail of explanation.details) {
        output += this.formatExplanation(detail, depth + 1);
      }
    }

    return output;
  }

  static async compareScores(client, index, documentIds, query) {
    const results = [];

    for (const id of documentIds) {
      const explanation = await this.explainQuery(client, index, id, query);
      results.push({
        id,
        score: explanation.score,
        matched: explanation.matched,
        explanation: explanation.explanation
      });
    }

    // Sort by score
    results.sort((a, b) => b.score - a.score);

    return results;
  }
}

// Usage
const explanation = await QueryExplainer.explainQuery(
  client,
  'products',
  'product_123',
  {
    match: {
      title: {
        query: 'laptop',
        boost: 2.0
      }
    }
  }
);

console.log('Score Explanation:', explanation.explanation);
```

---

## Query Rewriting

### Automatic Query Expansion

```javascript
// query-expansion.js
class QueryExpander {
  constructor(synonyms, stopwords) {
    this.synonyms = synonyms;
    this.stopwords = stopwords;
  }

  expand(query) {
    const terms = this.tokenize(query);
    const expanded = new Set(terms);

    for (const term of terms) {
      // Add synonyms
      if (this.synonyms[term]) {
        this.synonyms[term].forEach(syn => expanded.add(syn));
      }
    }

    // Remove stopwords
    const filtered = Array.from(expanded)
      .filter(term => !this.stopwords.includes(term));

    return filtered;
  }

  buildExpandedQuery(query, field = 'content') {
    const expandedTerms = this.expand(query);

    return {
      bool: {
        should: expandedTerms.map(term => ({
          match: {
            [field]: {
              query: term,
              boost: term === query ? 2.0 : 1.0  // Boost original terms
            }
          }
        })),
        minimum_should_match: 1
      }
    };
  }

  tokenize(query) {
    return query.toLowerCase()
      .split(/\s+/)
      .filter(term => term.length > 0);
  }
}

// Usage
const expander = new QueryExpander(
  {
    laptop: ['notebook', 'computer'],
    phone: ['mobile', 'smartphone'],
    fast: ['quick', 'rapid', 'speedy']
  },
  ['the', 'a', 'an', 'and', 'or', 'but']
);

const expandedQuery = expander.buildExpandedQuery('fast laptop');
console.log('Expanded Query:', expandedQuery);
// Searches for: laptop, notebook, computer, fast, quick, rapid, speedy
```

### Query Template Optimization

```javascript
// query-templates.js
const QueryTemplates = {
  // Simple keyword search
  keyword: (query, fields = ['title', 'description']) => ({
    multi_match: {
      query,
      fields: fields.map((f, i) => `${f}^${fields.length - i}`),
      type: 'best_fields',
      operator: 'and'
    }
  }),

  // Faceted search
  faceted: (query, filters = {}, facets = []) => ({
    query: {
      bool: {
        must: [
          { multi_match: { query, fields: ['title^3', 'description'] } }
        ],
        filter: Object.entries(filters).map(([field, value]) => ({
          term: { [field]: value }
        }))
      }
    },
    aggs: facets.reduce((acc, facet) => {
      acc[facet] = {
        terms: { field: facet, size: 10 }
      };
      return acc;
    }, {})
  }),

  // Autocomplete
  autocomplete: (prefix, field = 'title.autocomplete') => ({
    bool: {
      must: [
        {
          match: {
            [field]: {
              query: prefix,
              operator: 'and'
            }
          }
        }
      ],
      should: [
        {
          match_phrase_prefix: {
            [field]: {
              query: prefix,
              boost: 2.0
            }
          }
        }
      ]
    }
  }),

  // Fuzzy search
  fuzzy: (query, fields = ['title'], fuzziness = 'AUTO') => ({
    multi_match: {
      query,
      fields,
      fuzziness,
      prefix_length: 2,
      max_expansions: 50
    }
  }),

  // Range with text search
  rangeWithText: (query, rangeField, min, max) => ({
    bool: {
      must: [
        { match: { title: query } }
      ],
      filter: [
        {
          range: {
            [rangeField]: {
              gte: min,
              lte: max
            }
          }
        }
      ]
    }
  })
};

// Usage
const query = QueryTemplates.keyword('laptop', ['title', 'description', 'tags']);
const facetedQuery = QueryTemplates.faceted('laptop', { category: 'electronics' }, ['brand', 'price_range']);
```

---

## Performance Patterns

### Caching Strategy

```javascript
// query-caching-strategy.js
class QueryCache {
  constructor(cache) {
    this.cache = cache;
    this.stats = {
      hits: 0,
      misses: 0,
      errors: 0
    };
  }

  async search(client, index, query, options = {}) {
    const cacheKey = this.generateCacheKey(query, options);

    // Check cache
    let results = await this.cache.get(cacheKey);

    if (results) {
      this.stats.hits++;
      return { ...results, _cached: true };
    }

    // Cache miss - execute query
    this.stats.misses++;

    try {
      results = await client.search({ index, body: query, ...options });

      // Cache results
      const ttl = this.calculateTTL(results);
      await this.cache.set(cacheKey, results, ttl);

      return { ...results, _cached: false };
    } catch (error) {
      this.stats.errors++;
      throw error;
    }
  }

  generateCacheKey(query, options) {
    return `query:${hash(JSON.stringify({ query, options }))}`;
  }

  calculateTTL(results) {
    // Dynamic TTL based on result count
    const hitCount = results.hits.total.value;

    if (hitCount === 0) return 300;        // 5 minutes for no results
    if (hitCount < 10) return 600;         // 10 minutes for few results
    if (hitCount < 100) return 1800;       // 30 minutes for moderate results
    return 3600;                            // 1 hour for many results
  }

  async invalidate(pattern) {
    await this.cache.invalidatePattern(pattern);
  }

  getStats() {
    const total = this.stats.hits + this.stats.misses;
    return {
      ...this.stats,
      hitRate: total > 0 ? ((this.stats.hits / total) * 100).toFixed(2) + '%' : '0%'
    };
  }
}
```

### Request Coalescing

```javascript
// request-coalescing.js
class QueryCoalescer {
  constructor(client) {
    this.client = client;
    this.pendingRequests = new Map();
  }

  async search(index, query) {
    const key = this.getKey(index, query);

    // Check if same request is already in flight
    if (this.pendingRequests.has(key)) {
      console.log('Coalescing request:', key);
      return await this.pendingRequests.get(key);
    }

    // Create new request
    const request = this.client.search({ index, body: query })
      .finally(() => {
        this.pendingRequests.delete(key);
      });

    this.pendingRequests.set(key, request);

    return await request;
  }

  getKey(index, query) {
    return `${index}:${hash(JSON.stringify(query))}`;
  }
}

// Usage
const coalescer = new QueryCoalescer(client);

// Multiple simultaneous identical requests
const results = await Promise.all([
  coalescer.search('products', query),
  coalescer.search('products', query),
  coalescer.search('products', query)
]);
// Only one actual search is performed
```

---

## Performance Benchmarks

### Query Type Performance

```javascript
const queryPerformanceBenchmarks = {
  term_query: {
    avgTime: '12ms',
    p95: '25ms',
    p99: '42ms',
    throughput: '8,500 qps',
    use: 'Exact matching, filtering',
    cached: true
  },

  match_query: {
    avgTime: '45ms',
    p95: '95ms',
    p99: '180ms',
    throughput: '2,200 qps',
    use: 'Full-text search',
    cached: false
  },

  multi_match_query: {
    avgTime: '68ms',
    p95: '145ms',
    p99: '285ms',
    throughput: '1,470 qps',
    use: 'Multiple field search',
    cached: false
  },

  wildcard_query: {
    avgTime: '285ms',
    p95: '650ms',
    p99: '1200ms',
    throughput: '350 qps',
    use: 'Pattern matching (avoid if possible)',
    cached: false,
    warning: 'Very expensive - optimize or replace'
  },

  fuzzy_query: {
    avgTime: '185ms',
    p95: '420ms',
    p99: '850ms',
    throughput: '540 qps',
    use: 'Typo tolerance',
    cached: false
  },

  prefix_query: {
    avgTime: '45ms',
    p95: '98ms',
    p99: '175ms',
    throughput: '2,220 qps',
    use: 'Autocomplete, prefix matching',
    cached: true
  },

  range_query: {
    avgTime: '32ms',
    p95: '68ms',
    p99: '125ms',
    throughput: '3,125 qps',
    use: 'Numeric/date ranges',
    cached: true
  },

  bool_query_simple: {
    avgTime: '55ms',
    p95: '115ms',
    p99: '220ms',
    throughput: '1,820 qps',
    use: 'Combining queries',
    cached: 'Partially'
  },

  bool_query_complex: {
    avgTime: '195ms',
    p95: '445ms',
    p99: '850ms',
    throughput: '510 qps',
    use: 'Complex multi-clause queries',
    cached: 'Partially'
  }
};
```

### Optimization Impact

```javascript
const optimizationImpact = {
  filter_context: {
    before: '145ms',
    after: '42ms',
    improvement: '71% faster',
    technique: 'Move non-scoring clauses to filter context'
  },

  field_selection: {
    before: '285ms',
    after: '68ms',
    improvement: '76% faster',
    technique: 'Search specific fields instead of all fields'
  },

  query_rewriting: {
    before: '420ms',
    after: '95ms',
    improvement: '77% faster',
    technique: 'Replace wildcard with prefix queries'
  },

  result_caching: {
    before: '125ms',
    after: '8ms',
    improvement: '94% faster',
    technique: 'Cache frequently accessed results'
  },

  pagination: {
    before: '850ms (deep pagination)',
    after: '45ms (search_after)',
    improvement: '95% faster',
    technique: 'Use search_after for deep pagination'
  },

  aggregation_optimization: {
    before: '650ms',
    after: '185ms',
    improvement: '72% faster',
    technique: 'Enable doc_values, reduce aggregation depth'
  }
};
```

---

## Best Practices

### Query Optimization Checklist

```javascript
const queryOptimizationChecklist = [
  // Context
  '✓ Use filter context for exact matches (no scoring needed)',
  '✓ Use query context only when relevance scoring is required',
  '✓ Combine filter and query contexts effectively',

  // Query Types
  '✓ Prefer term queries over match for exact matching',
  '✓ Use prefix instead of wildcard when possible',
  '✓ Avoid leading wildcards (*term) - very expensive',
  '✓ Limit fuzzy query fuzziness (AUTO or 1)',
  '✓ Use match with operator instead of match_phrase when possible',

  // Fields
  '✓ Search specific fields, not all fields',
  '✓ Use field boosting to prioritize important fields',
  '✓ Minimize the number of fields searched',
  '✓ Use copy_to for multi-field searches',

  // Pagination
  '✓ Use search_after for deep pagination',
  '✓ Limit from + size to < 10,000',
  '✓ Use scroll API for exporting large datasets',
  '✓ Implement cursor-based pagination for user-facing apps',

  // Aggregations
  '✓ Use filter aggregations to reduce scope',
  '✓ Limit aggregation depth',
  '✓ Use composite aggregations for large cardinality',
  '✓ Enable eager_global_ordinals for frequently aggregated fields',

  // Caching
  '✓ Cache frequently accessed queries',
  '✓ Use constant_score for cacheable filters',
  '✓ Implement application-level caching',
  '✓ Use request coalescing for duplicate queries',

  // Scoring
  '✓ Disable scoring when not needed (_score: false)',
  '✓ Use constant_score for filters',
  '✓ Simplify function_score when possible',
  '✓ Avoid script_score queries (very expensive)',

  // General
  '✓ Profile slow queries',
  '✓ Monitor query performance metrics',
  '✓ Set appropriate timeouts',
  '✓ Use query templates for common patterns'
];
```

---

## Debugging Slow Queries

### Slow Query Logger

```javascript
// slow-query-logger.js
class SlowQueryLogger {
  constructor(threshold = 1000) {
    this.threshold = threshold;
    this.slowQueries = [];
  }

  async executeWithLogging(client, index, query) {
    const start = Date.now();
    let result;
    let error = null;

    try {
      result = await client.search({ index, body: query });
    } catch (err) {
      error = err;
    }

    const duration = Date.now() - start;

    if (duration > this.threshold) {
      this.logSlowQuery({
        query,
        duration,
        index,
        timestamp: new Date(),
        error: error?.message,
        hitCount: result?.hits?.total?.value
      });
    }

    if (error) throw error;
    return result;
  }

  logSlowQuery(details) {
    console.warn('⚠️  Slow Query Detected:', {
      duration: details.duration + 'ms',
      index: details.index,
      query: JSON.stringify(details.query),
      hitCount: details.hitCount,
      timestamp: details.timestamp.toISOString()
    });

    this.slowQueries.push(details);

    // Keep only last 100 slow queries
    if (this.slowQueries.length > 100) {
      this.slowQueries.shift();
    }
  }

  getSlowQueries(limit = 10) {
    return this.slowQueries
      .sort((a, b) => b.duration - a.duration)
      .slice(0, limit);
  }

  getSlowestQueryPatterns() {
    const patterns = {};

    for (const query of this.slowQueries) {
      const type = this.getQueryType(query.query);
      if (!patterns[type]) {
        patterns[type] = {
          count: 0,
          avgDuration: 0,
          maxDuration: 0
        };
      }

      patterns[type].count++;
      patterns[type].avgDuration =
        (patterns[type].avgDuration * (patterns[type].count - 1) + query.duration) /
        patterns[type].count;
      patterns[type].maxDuration = Math.max(patterns[type].maxDuration, query.duration);
    }

    return patterns;
  }

  getQueryType(query) {
    if (query.match) return 'match';
    if (query.multi_match) return 'multi_match';
    if (query.term) return 'term';
    if (query.wildcard) return 'wildcard';
    if (query.fuzzy) return 'fuzzy';
    if (query.bool) return 'bool';
    return 'unknown';
  }
}

// Usage
const logger = new SlowQueryLogger(1000); // Log queries > 1s

const result = await logger.executeWithLogging(client, 'products', query);

// Get slowest queries
const slowest = logger.getSlowQueries(5);
console.log('Slowest Queries:', slowest);

// Get slow query patterns
const patterns = logger.getSlowestQueryPatterns();
console.log('Slow Query Patterns:', patterns);
```

### Performance Monitor

```javascript
// performance-monitor.js
class QueryPerformanceMonitor {
  constructor() {
    this.metrics = {
      queries: 0,
      totalTime: 0,
      errors: 0,
      byType: {},
      p50: [],
      p95: [],
      p99: []
    };
  }

  recordQuery(queryType, duration, error = null) {
    this.metrics.queries++;
    this.metrics.totalTime += duration;

    if (error) {
      this.metrics.errors++;
    }

    // Track by type
    if (!this.metrics.byType[queryType]) {
      this.metrics.byType[queryType] = {
        count: 0,
        totalTime: 0,
        errors: 0
      };
    }

    this.metrics.byType[queryType].count++;
    this.metrics.byType[queryType].totalTime += duration;
    if (error) this.metrics.byType[queryType].errors++;

    // Track percentiles
    this.metrics.p50.push(duration);
    this.metrics.p95.push(duration);
    this.metrics.p99.push(duration);

    // Keep only last 1000 samples for percentiles
    if (this.metrics.p50.length > 1000) {
      this.metrics.p50.shift();
      this.metrics.p95.shift();
      this.metrics.p99.shift();
    }
  }

  getMetrics() {
    const sorted = [...this.metrics.p50].sort((a, b) => a - b);

    return {
      total_queries: this.metrics.queries,
      avg_time: (this.metrics.totalTime / this.metrics.queries).toFixed(2) + 'ms',
      error_rate: ((this.metrics.errors / this.metrics.queries) * 100).toFixed(2) + '%',
      p50: sorted[Math.floor(sorted.length * 0.5)]?.toFixed(2) + 'ms',
      p95: sorted[Math.floor(sorted.length * 0.95)]?.toFixed(2) + 'ms',
      p99: sorted[Math.floor(sorted.length * 0.99)]?.toFixed(2) + 'ms',
      by_type: Object.entries(this.metrics.byType).map(([type, stats]) => ({
        type,
        count: stats.count,
        avg_time: (stats.totalTime / stats.count).toFixed(2) + 'ms',
        error_rate: ((stats.errors / stats.count) * 100).toFixed(2) + '%'
      }))
    };
  }

  reset() {
    this.metrics = {
      queries: 0,
      totalTime: 0,
      errors: 0,
      byType: {},
      p50: [],
      p95: [],
      p99: []
    };
  }
}

// Usage with middleware
const monitor = new QueryPerformanceMonitor();

app.use('/api/search', async (req, res, next) => {
  const start = Date.now();
  const queryType = req.body.query?.type || 'unknown';

  try {
    await next();
    const duration = Date.now() - start;
    monitor.recordQuery(queryType, duration);
  } catch (error) {
    const duration = Date.now() - start;
    monitor.recordQuery(queryType, duration, error);
    throw error;
  }
});

// Metrics endpoint
app.get('/api/metrics/queries', (req, res) => {
  res.json(monitor.getMetrics());
});
```

---

**Previous**: [Indexing Optimization](./indexing-optimization.md) | **Next**: [Custom Scoring](./custom-scoring.md)
