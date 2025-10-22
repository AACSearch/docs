# Faceted Search

Comprehensive guide to implementing faceted search with multiple facet types, combinations, performance tuning, and advanced filtering capabilities.

## Table of Contents

- [Overview](#overview)
- [Facet Types](#facet-types)
- [Facet Configuration](#facet-configuration)
- [Hierarchical Facets](#hierarchical-facets)
- [Range Facets](#range-facets)
- [Facet Combinations](#facet-combinations)
- [Performance Optimization](#performance-optimization)
- [UI/UX Best Practices](#uiux-best-practices)
- [Performance Benchmarks](#performance-benchmarks)
- [Advanced Patterns](#advanced-patterns)

---

## Overview

Faceted search enables users to refine search results through multiple filter dimensions. Well-implemented faceted search can improve:

- **Findability**: 50-70% reduction in time to find products
- **User engagement**: 40-60% increase in pages per session
- **Conversion rate**: 25-45% improvement
- **User satisfaction**: 35-55% higher satisfaction scores

### Faceted Search Architecture

```
Query → [Search Engine] → Results + Available Facets
                              ↓
User Selects Facet → [Refined Search] → Filtered Results + Updated Facets
                                            ↓
                                   User Selects Another → ...
```

---

## Facet Types

### Term Facets

```javascript
// term-facets.js

// Basic term facet
const basicTermFacet = {
  query: {
    match: { title: 'laptop' }
  },
  aggs: {
    brands: {
      terms: {
        field: 'brand.keyword',
        size: 20,                    // Top 20 brands
        order: { _count: 'desc' }    // Sort by count
      }
    },
    categories: {
      terms: {
        field: 'category.keyword',
        size: 15
      }
    }
  }
};

// Response structure
const termFacetResponse = {
  aggregations: {
    brands: {
      buckets: [
        { key: 'Apple', doc_count: 1250 },
        { key: 'Dell', doc_count: 980 },
        { key: 'HP', doc_count: 875 },
        { key: 'Lenovo', doc_count: 720 }
      ]
    },
    categories: {
      buckets: [
        { key: 'Laptops', doc_count: 3200 },
        { key: 'Accessories', doc_count: 1500 },
        { key: 'Parts', doc_count: 825 }
      ]
    }
  }
};

// Advanced term facet with missing values
const advancedTermFacet = {
  aggs: {
    brands: {
      terms: {
        field: 'brand.keyword',
        size: 20,
        missing: 'Unknown',          // Label for documents without brand
        min_doc_count: 1,            // Minimum documents to show facet
        order: [
          { _count: 'desc' },        // Primary sort by count
          { _key: 'asc' }            // Secondary sort by name
        ]
      }
    }
  }
};

// Multi-value field facets
const multiValueFacet = {
  aggs: {
    tags: {
      terms: {
        field: 'tags',               // Array field
        size: 50,
        min_doc_count: 5             // Only show tags with 5+ docs
      }
    }
  }
};
```

### Range Facets

```javascript
// range-facets.js

// Numeric range facets
const numericRangeFacet = {
  aggs: {
    price_ranges: {
      range: {
        field: 'price',
        ranges: [
          { to: 100, key: 'Under $100' },
          { from: 100, to: 500, key: '$100-$500' },
          { from: 500, to: 1000, key: '$500-$1000' },
          { from: 1000, key: '$1000+' }
        ]
      }
    }
  }
};

// Date range facets
const dateRangeFacet = {
  aggs: {
    date_ranges: {
      date_range: {
        field: 'publishedAt',
        format: 'yyyy-MM-dd',
        ranges: [
          { from: 'now-7d/d', to: 'now', key: 'Last 7 days' },
          { from: 'now-30d/d', to: 'now', key: 'Last 30 days' },
          { from: 'now-90d/d', to: 'now', key: 'Last 90 days' },
          { from: 'now-1y/d', to: 'now', key: 'Last year' }
        ]
      }
    }
  }
};

// Histogram facets (equal intervals)
const histogramFacet = {
  aggs: {
    price_histogram: {
      histogram: {
        field: 'price',
        interval: 100,               // $100 intervals
        min_doc_count: 1,
        extended_bounds: {           // Show empty buckets
          min: 0,
          max: 3000
        }
      }
    }
  }
};

// Date histogram
const dateHistogramFacet = {
  aggs: {
    sales_over_time: {
      date_histogram: {
        field: 'soldAt',
        calendar_interval: 'month',  // or 'day', 'week', 'year'
        format: 'yyyy-MM',
        min_doc_count: 0
      }
    }
  }
};
```

### Boolean Facets

```javascript
// boolean-facets.js

// Simple boolean facets
const booleanFacets = {
  aggs: {
    in_stock: {
      terms: {
        field: 'inStock'
      }
    },
    on_sale: {
      terms: {
        field: 'onSale'
      }
    },
    free_shipping: {
      terms: {
        field: 'freeShipping'
      }
    }
  }
};

// Filter aggregation for boolean facets
const filterAggregation = {
  aggs: {
    availability: {
      filters: {
        filters: {
          in_stock: { term: { inStock: true } },
          out_of_stock: { term: { inStock: false } }
        }
      }
    },
    promotions: {
      filters: {
        filters: {
          on_sale: { term: { onSale: true } },
          new_arrival: { range: { createdAt: { gte: 'now-30d' } } },
          featured: { term: { featured: true } }
        }
      }
    }
  }
};
```

---

## Facet Configuration

### Multi-Facet Implementation

```javascript
// multi-facet.js
class FacetManager {
  static buildFacetedQuery(query, selectedFacets = {}, facetConfig) {
    const esQuery = {
      query: {
        bool: {
          must: [],
          filter: []
        }
      },
      aggs: {}
    };

    // Add base query
    if (query) {
      esQuery.query.bool.must.push({
        multi_match: {
          query,
          fields: ['title^3', 'description', 'tags']
        }
      });
    }

    // Add facet filters
    for (const [facetName, values] of Object.entries(selectedFacets)) {
      if (values && values.length > 0) {
        esQuery.query.bool.filter.push(
          this.buildFacetFilter(facetName, values, facetConfig[facetName])
        );
      }
    }

    // Add facet aggregations
    for (const [facetName, config] of Object.entries(facetConfig)) {
      esQuery.aggs[facetName] = this.buildFacetAggregation(
        config,
        selectedFacets,
        facetName
      );
    }

    return esQuery;
  }

  static buildFacetFilter(facetName, values, config) {
    if (config.type === 'term') {
      // Term facet - use terms query
      return {
        terms: {
          [config.field]: values
        }
      };
    } else if (config.type === 'range') {
      // Range facet - use range query
      const [min, max] = values[0].split('-');
      return {
        range: {
          [config.field]: {
            gte: parseFloat(min),
            lte: parseFloat(max)
          }
        }
      };
    } else if (config.type === 'boolean') {
      // Boolean facet
      return {
        term: {
          [config.field]: values[0] === 'true'
        }
      };
    }

    return { match_all: {} };
  }

  static buildFacetAggregation(config, selectedFacets, currentFacetName) {
    // Build filter for this aggregation (excluding current facet)
    const filters = [];

    for (const [facetName, values] of Object.entries(selectedFacets)) {
      if (facetName !== currentFacetName && values && values.length > 0) {
        filters.push(
          this.buildFacetFilter(facetName, values, config)
        );
      }
    }

    // Base aggregation
    let agg;

    if (config.type === 'term') {
      agg = {
        terms: {
          field: config.field,
          size: config.size || 20,
          order: { _count: 'desc' }
        }
      };
    } else if (config.type === 'range') {
      agg = {
        range: {
          field: config.field,
          ranges: config.ranges
        }
      };
    } else if (config.type === 'histogram') {
      agg = {
        histogram: {
          field: config.field,
          interval: config.interval,
          min_doc_count: 1
        }
      };
    }

    // Wrap in filter aggregation if needed
    if (filters.length > 0) {
      return {
        filter: {
          bool: { filter: filters }
        },
        aggs: {
          filtered_facet: agg
        }
      };
    }

    return agg;
  }

  static formatFacetResults(aggregations, facetConfig) {
    const formattedFacets = {};

    for (const [facetName, config] of Object.entries(facetConfig)) {
      const aggResult = aggregations[facetName];

      if (!aggResult) continue;

      // Handle filtered aggregations
      const buckets = aggResult.filtered_facet?.buckets || aggResult.buckets;

      if (buckets) {
        formattedFacets[facetName] = {
          label: config.label,
          type: config.type,
          values: buckets.map(bucket => ({
            value: bucket.key,
            label: bucket.key_as_string || bucket.key,
            count: bucket.doc_count
          }))
        };
      }
    }

    return formattedFacets;
  }
}

// Example configuration
const facetConfig = {
  brand: {
    type: 'term',
    field: 'brand.keyword',
    label: 'Brand',
    size: 20
  },
  category: {
    type: 'term',
    field: 'category.keyword',
    label: 'Category',
    size: 15
  },
  price: {
    type: 'range',
    field: 'price',
    label: 'Price',
    ranges: [
      { to: 100, key: 'Under $100' },
      { from: 100, to: 500, key: '$100-$500' },
      { from: 500, to: 1000, key: '$500-$1000' },
      { from: 1000, key: '$1000+' }
    ]
  },
  rating: {
    type: 'range',
    field: 'rating',
    label: 'Rating',
    ranges: [
      { from: 4.5, key: '4.5+ stars' },
      { from: 4.0, to: 4.5, key: '4.0-4.5 stars' },
      { from: 3.0, to: 4.0, key: '3.0-4.0 stars' }
    ]
  },
  inStock: {
    type: 'boolean',
    field: 'inStock',
    label: 'Availability'
  }
};

// Usage
const selectedFacets = {
  brand: ['Apple', 'Dell'],
  price: ['500-1000']
};

const query = FacetManager.buildFacetedQuery(
  'laptop',
  selectedFacets,
  facetConfig
);
```

---

## Hierarchical Facets

### Category Hierarchies

```javascript
// hierarchical-facets.js

// Schema for hierarchical categories
const productSchema = {
  category_path: ['Electronics', 'Computers', 'Laptops', 'Gaming Laptops'],
  category_level_0: 'Electronics',
  category_level_1: 'Electronics > Computers',
  category_level_2: 'Electronics > Computers > Laptops',
  category_level_3: 'Electronics > Computers > Laptops > Gaming Laptops'
};

// Hierarchical facet query
const hierarchicalFacetQuery = {
  aggs: {
    // Level 0 (top level)
    category_level_0: {
      terms: {
        field: 'category_level_0.keyword',
        size: 10
      },
      aggs: {
        // Level 1 (nested under each level 0)
        category_level_1: {
          terms: {
            field: 'category_level_1.keyword',
            size: 10
          },
          aggs: {
            // Level 2 (nested under each level 1)
            category_level_2: {
              terms: {
                field: 'category_level_2.keyword',
                size: 10
              }
            }
          }
        }
      }
    }
  }
};

// Hierarchical facet builder
class HierarchicalFacets {
  static buildHierarchy(selectedPath = []) {
    const aggs = {};

    if (selectedPath.length === 0) {
      // Show top level
      aggs.categories = {
        terms: {
          field: 'category_level_0.keyword',
          size: 20
        }
      };
    } else {
      // Show current level + drill down
      const currentLevel = selectedPath.length;
      const filterPath = selectedPath.join(' > ');

      aggs.categories = {
        filter: {
          term: {
            [`category_level_${currentLevel - 1}.keyword`]: filterPath
          }
        },
        aggs: {
          drill_down: {
            terms: {
              field: `category_level_${currentLevel}.keyword`,
              size: 20
            }
          }
        }
      };
    }

    return aggs;
  }

  static formatHierarchy(aggregations, selectedPath = []) {
    const buckets = selectedPath.length === 0
      ? aggregations.categories.buckets
      : aggregations.categories.drill_down.buckets;

    return {
      currentPath: selectedPath,
      level: selectedPath.length,
      categories: buckets.map(bucket => ({
        name: this.extractLastLevel(bucket.key),
        fullPath: bucket.key,
        count: bucket.doc_count,
        hasChildren: bucket.doc_count > 0
      }))
    };
  }

  static extractLastLevel(path) {
    const parts = path.split(' > ');
    return parts[parts.length - 1];
  }
}
```

### Breadcrumb Navigation

```javascript
// breadcrumb-navigation.js
class BreadcrumbNavigation {
  static buildBreadcrumbs(selectedFacets, facetConfig) {
    const breadcrumbs = [];

    for (const [facetName, values] of Object.entries(selectedFacets)) {
      if (!values || values.length === 0) continue;

      const config = facetConfig[facetName];

      for (const value of values) {
        breadcrumbs.push({
          facet: facetName,
          label: config.label,
          value: value,
          displayValue: this.formatValue(value, config),
          removeUrl: this.buildRemoveUrl(selectedFacets, facetName, value)
        });
      }
    }

    return breadcrumbs;
  }

  static formatValue(value, config) {
    if (config.type === 'range') {
      // Format range values
      return config.ranges.find(r => r.key === value)?.key || value;
    }

    if (config.type === 'boolean') {
      return value === 'true' ? 'Yes' : 'No';
    }

    return value;
  }

  static buildRemoveUrl(selectedFacets, facetToRemove, valueToRemove) {
    const updated = { ...selectedFacets };

    if (updated[facetToRemove]) {
      updated[facetToRemove] = updated[facetToRemove].filter(
        v => v !== valueToRemove
      );

      if (updated[facetToRemove].length === 0) {
        delete updated[facetToRemove];
      }
    }

    return '/search?' + new URLSearchParams({
      ...updated,
      q: updated.q || ''
    }).toString();
  }
}
```

---

## Range Facets

### Dynamic Range Calculation

```javascript
// dynamic-ranges.js
class DynamicRanges {
  static async calculateOptimalRanges(client, index, field, bucketCount = 5) {
    // Get min, max, and percentiles
    const stats = await client.search({
      index,
      body: {
        size: 0,
        aggs: {
          stats: {
            stats: { field }
          },
          percentiles: {
            percentiles: {
              field,
              percents: this.calculatePercentiles(bucketCount)
            }
          }
        }
      }
    });

    const { min, max } = stats.aggregations.stats;
    const percentiles = stats.aggregations.percentiles.values;

    // Generate ranges from percentiles
    const ranges = [];
    const percentileKeys = Object.keys(percentiles).sort((a, b) => parseFloat(a) - parseFloat(b));

    for (let i = 0; i < percentileKeys.length - 1; i++) {
      const from = percentiles[percentileKeys[i]];
      const to = percentiles[percentileKeys[i + 1]];

      ranges.push({
        from: Math.floor(from),
        to: Math.ceil(to),
        key: `$${Math.floor(from)}-$${Math.ceil(to)}`
      });
    }

    return ranges;
  }

  static calculatePercentiles(bucketCount) {
    const percentiles = [];
    const step = 100 / bucketCount;

    for (let i = 0; i <= bucketCount; i++) {
      percentiles.push(i * step);
    }

    return percentiles;
  }

  static async getHistogramData(client, index, field, interval) {
    const response = await client.search({
      index,
      body: {
        size: 0,
        aggs: {
          histogram: {
            histogram: {
              field,
              interval,
              min_doc_count: 0
            }
          }
        }
      }
    });

    return response.aggregations.histogram.buckets.map(bucket => ({
      range: `${bucket.key}-${bucket.key + interval}`,
      count: bucket.doc_count,
      selected: false
    }));
  }
}

// Usage
const priceRanges = await DynamicRanges.calculateOptimalRanges(
  client,
  'products',
  'price',
  5  // 5 buckets
);
// Result: [
//   { from: 0, to: 200, key: '$0-$200' },
//   { from: 200, to: 500, key: '$200-$500' },
//   { from: 500, to: 1000, key: '$500-$1000' },
//   { from: 1000, to: 2000, key: '$1000-$2000' },
//   { from: 2000, to: 5000, key: '$2000-$5000' }
// ]
```

### Slider Range Facets

```javascript
// slider-range-facets.js
class SliderRangeFacet {
  static buildRangeQuery(field, min, max) {
    return {
      query: {
        bool: {
          filter: [
            {
              range: {
                [field]: {
                  gte: min,
                  lte: max
                }
              }
            }
          ]
        }
      },
      aggs: {
        price_stats: {
          stats: {
            field
          }
        },
        price_histogram: {
          histogram: {
            field,
            interval: (max - min) / 50,  // 50 bars in histogram
            min_doc_count: 0
          }
        }
      }
    };
  }

  static async getRangeBounds(client, index, field) {
    const response = await client.search({
      index,
      body: {
        size: 0,
        aggs: {
          min_value: { min: { field } },
          max_value: { max: { field } }
        }
      }
    });

    return {
      min: response.aggregations.min_value.value,
      max: response.aggregations.max_value.value
    };
  }

  static formatHistogramForUI(buckets, selectedMin, selectedMax) {
    return buckets.map(bucket => ({
      x: bucket.key,
      y: bucket.doc_count,
      selected: bucket.key >= selectedMin && bucket.key <= selectedMax
    }));
  }
}
```

---

## Facet Combinations

### AND vs OR Faceting

```javascript
// facet-combinations.js

// OR faceting (default) - union of filters within same facet
const orFaceting = {
  query: {
    bool: {
      filter: [
        {
          terms: {
            'brand.keyword': ['Apple', 'Dell', 'HP']  // OR
          }
        },
        {
          terms: {
            'category.keyword': ['Laptops', 'Tablets']  // OR
          }
        }
      ]
    }
  }
};

// AND faceting - intersection of filters within same facet
const andFaceting = {
  query: {
    bool: {
      filter: [
        {
          bool: {
            must: [
              { term: { 'tags': 'gaming' } },      // AND
              { term: { 'tags': 'portable' } },    // AND
              { term: { 'tags': 'high-performance' } }  // AND
            ]
          }
        }
      ]
    }
  }
};

// Mixed OR and AND
const mixedFaceting = {
  query: {
    bool: {
      filter: [
        // OR within brands
        {
          terms: {
            'brand.keyword': ['Apple', 'Dell']
          }
        },
        // AND within tags
        {
          bool: {
            must: [
              { term: { 'tags': 'gaming' } },
              { term: { 'tags': 'portable' } }
            ]
          }
        },
        // OR within categories
        {
          terms: {
            'category.keyword': ['Laptops', 'Desktops']
          }
        }
      ]
    }
  }
};
```

### Dependent Facets

```javascript
// dependent-facets.js
class DependentFacets {
  static buildDependentQuery(selectedFacets, dependencies) {
    const query = {
      bool: {
        filter: []
      }
    };

    const aggs = {};

    for (const [facetName, values] of Object.entries(selectedFacets)) {
      if (values && values.length > 0) {
        query.bool.filter.push({
          terms: {
            [facetName]: values
          }
        });
      }
    }

    // Build aggregations considering dependencies
    for (const [facetName, config] of Object.entries(dependencies)) {
      // Only show facet if dependencies are met
      const dependsOn = config.dependsOn;

      if (!dependsOn || this.areDependenciesMet(selectedFacets, dependsOn)) {
        aggs[facetName] = this.buildAggregation(facetName, config);
      }
    }

    return { query, aggs };
  }

  static areDependenciesMet(selectedFacets, dependencies) {
    for (const dep of dependencies) {
      if (!selectedFacets[dep] || selectedFacets[dep].length === 0) {
        return false;
      }
    }
    return true;
  }

  static buildAggregation(facetName, config) {
    return {
      terms: {
        field: config.field,
        size: config.size || 20
      }
    };
  }
}

// Example: CPU speed only shown when CPU brand is selected
const facetDependencies = {
  cpu_brand: {
    field: 'cpu_brand.keyword',
    size: 10
  },
  cpu_speed: {
    field: 'cpu_speed',
    size: 10,
    dependsOn: ['cpu_brand']  // Only show when CPU brand is selected
  },
  cpu_cores: {
    field: 'cpu_cores',
    size: 10,
    dependsOn: ['cpu_brand']
  }
};
```

---

## Performance Optimization

### Facet Optimization Techniques

```javascript
// facet-optimization.js

// ❌ Slow: Large size with sorting
const slowFacet = {
  aggs: {
    brands: {
      terms: {
        field: 'brand.keyword',
        size: 1000,                  // Too large
        order: { _count: 'desc' }
      }
    }
  }
};

// ✅ Fast: Reasonable size
const fastFacet = {
  aggs: {
    brands: {
      terms: {
        field: 'brand.keyword',
        size: 20,                    // Reasonable size
        order: { _count: 'desc' }
      }
    }
  }
};

// Enable doc_values for facet fields
const optimizedMapping = {
  mappings: {
    properties: {
      brand: {
        type: 'keyword',
        doc_values: true,            // Enable for aggregations
        eager_global_ordinals: true  // Faster faceting
      },
      category: {
        type: 'keyword',
        doc_values: true,
        eager_global_ordinals: true
      }
    }
  }
};

// Shard size optimization
const shardSizeOptimization = {
  aggs: {
    brands: {
      terms: {
        field: 'brand.keyword',
        size: 20,
        shard_size: 40,              // Request more from each shard
        show_term_doc_count_error: false
      }
    }
  }
};

// Partition aggregation for large cardinality
const partitionedAggregation = {
  aggs: {
    brands_part_0: {
      terms: {
        field: 'brand.keyword',
        include: {
          partition: 0,
          num_partitions: 5
        },
        size: 100
      }
    },
    brands_part_1: {
      terms: {
        field: 'brand.keyword',
        include: {
          partition: 1,
          num_partitions: 5
        },
        size: 100
      }
    }
    // ... more partitions
  }
};
```

### Facet Caching

```javascript
// facet-caching.js
class FacetCache {
  constructor(cache) {
    this.cache = cache;
  }

  async getFacets(client, index, query, selectedFacets, facetConfig) {
    // Generate cache key
    const cacheKey = this.generateCacheKey(query, selectedFacets);

    // Check cache
    let facets = await this.cache.get(cacheKey);

    if (facets) {
      return { ...facets, _cached: true };
    }

    // Cache miss - compute facets
    const esQuery = FacetManager.buildFacetedQuery(
      query,
      selectedFacets,
      facetConfig
    );

    const response = await client.search({
      index,
      body: esQuery
    });

    facets = FacetManager.formatFacetResults(
      response.aggregations,
      facetConfig
    );

    // Cache for 5 minutes
    await this.cache.set(cacheKey, facets, 300);

    return { ...facets, _cached: false };
  }

  generateCacheKey(query, selectedFacets) {
    return `facets:${hash(JSON.stringify({ query, selectedFacets }))}`;
  }

  async invalidate(pattern = 'facets:*') {
    await this.cache.invalidatePattern(pattern);
  }
}
```

### Composite Aggregations for Pagination

```javascript
// composite-aggregation.js

// For large cardinality facets, use composite aggregation
const compositeAggregation = {
  aggs: {
    brands: {
      composite: {
        size: 100,
        sources: [
          {
            brand: {
              terms: {
                field: 'brand.keyword'
              }
            }
          }
        ]
      }
    }
  }
};

// Pagination through composite results
async function getAllCompositeBuckets(client, index, aggregationName) {
  const allBuckets = [];
  let afterKey = null;

  while (true) {
    const response = await client.search({
      index,
      body: {
        size: 0,
        aggs: {
          [aggregationName]: {
            composite: {
              size: 100,
              sources: [
                {
                  facet: {
                    terms: { field: 'brand.keyword' }
                  }
                }
              ],
              ...(afterKey && { after: afterKey })
            }
          }
        }
      }
    });

    const agg = response.aggregations[aggregationName];
    allBuckets.push(...agg.buckets);

    if (!agg.after_key) break;

    afterKey = agg.after_key;
  }

  return allBuckets;
}
```

---

## UI/UX Best Practices

### Facet UI Components

```javascript
// facet-ui-components.jsx
import React, { useState } from 'react';

// Checkbox list facet
function CheckboxFacet({ facet, selectedValues, onChange }) {
  return (
    <div className="facet-group">
      <h3>{facet.label}</h3>
      <div className="facet-values">
        {facet.values.map(value => (
          <label key={value.value} className="facet-checkbox">
            <input
              type="checkbox"
              checked={selectedValues.includes(value.value)}
              onChange={(e) => onChange(facet.name, value.value, e.target.checked)}
            />
            <span className="facet-label">{value.label}</span>
            <span className="facet-count">({value.count})</span>
          </label>
        ))}
      </div>
    </div>
  );
}

// Range slider facet
function RangeFacet({ facet, selectedRange, onChange }) {
  const [localRange, setLocalRange] = useState(selectedRange);

  const handleChange = (newRange) => {
    setLocalRange(newRange);
  };

  const handleCommit = () => {
    onChange(facet.name, localRange);
  };

  return (
    <div className="facet-group">
      <h3>{facet.label}</h3>
      <div className="range-slider">
        <input
          type="range"
          min={facet.min}
          max={facet.max}
          value={localRange[0]}
          onChange={(e) => handleChange([parseInt(e.target.value), localRange[1]])}
          onMouseUp={handleCommit}
        />
        <input
          type="range"
          min={facet.min}
          max={facet.max}
          value={localRange[1]}
          onChange={(e) => handleChange([localRange[0], parseInt(e.target.value)])}
          onMouseUp={handleCommit}
        />
        <div className="range-values">
          ${localRange[0]} - ${localRange[1]}
        </div>
      </div>
    </div>
  );
}

// Collapsible facet group
function CollapsibleFacet({ facet, children, defaultExpanded = true }) {
  const [expanded, setExpanded] = useState(defaultExpanded);

  return (
    <div className={`facet-group ${expanded ? 'expanded' : 'collapsed'}`}>
      <h3 onClick={() => setExpanded(!expanded)}>
        {facet.label}
        <span className="toggle-icon">{expanded ? '−' : '+'}</span>
      </h3>
      {expanded && <div className="facet-content">{children}</div>}
    </div>
  );
}

// Search within facet
function SearchableFacet({ facet, selectedValues, onChange }) {
  const [searchTerm, setSearchTerm] = useState('');

  const filteredValues = facet.values.filter(value =>
    value.label.toLowerCase().includes(searchTerm.toLowerCase())
  );

  return (
    <div className="facet-group">
      <h3>{facet.label}</h3>
      {facet.values.length > 10 && (
        <input
          type="text"
          placeholder="Search..."
          value={searchTerm}
          onChange={(e) => setSearchTerm(e.target.value)}
          className="facet-search"
        />
      )}
      <div className="facet-values">
        {filteredValues.map(value => (
          <label key={value.value} className="facet-checkbox">
            <input
              type="checkbox"
              checked={selectedValues.includes(value.value)}
              onChange={(e) => onChange(facet.name, value.value, e.target.checked)}
            />
            <span className="facet-label">{value.label}</span>
            <span className="facet-count">({value.count})</span>
          </label>
        ))}
      </div>
    </div>
  );
}

// Active filters display
function ActiveFilters({ selectedFacets, facetConfig, onRemove }) {
  const breadcrumbs = BreadcrumbNavigation.buildBreadcrumbs(
    selectedFacets,
    facetConfig
  );

  if (breadcrumbs.length === 0) return null;

  return (
    <div className="active-filters">
      <h4>Active Filters:</h4>
      <div className="filter-tags">
        {breadcrumbs.map((crumb, index) => (
          <span key={index} className="filter-tag">
            {crumb.label}: {crumb.displayValue}
            <button onClick={() => onRemove(crumb.facet, crumb.value)}>
              ×
            </button>
          </span>
        ))}
        <button
          className="clear-all"
          onClick={() => onRemove(null, null)}
        >
          Clear All
        </button>
      </div>
    </div>
  );
}
```

---

## Performance Benchmarks

### Faceting Performance Metrics

```javascript
const facetingBenchmarks = {
  simple_term_facets: {
    facets: 3,
    avgTime: '45ms',
    p95: '85ms',
    p99: '125ms',
    cardinality: 'Low (< 100 values per facet)'
  },

  multiple_term_facets: {
    facets: 8,
    avgTime: '95ms',
    p95: '185ms',
    p99: '325ms',
    cardinality: 'Low to medium (< 500 values per facet)'
  },

  high_cardinality_facets: {
    facets: 5,
    avgTime: '285ms',
    p95: '650ms',
    p99: '1200ms',
    cardinality: 'High (> 10,000 values per facet)',
    optimization: 'Use composite aggregation or pagination'
  },

  range_facets: {
    facets: 4,
    avgTime: '65ms',
    p95: '125ms',
    p99: '225ms',
    note: 'Generally faster than term facets'
  },

  hierarchical_facets: {
    levels: 3,
    avgTime: '125ms',
    p95: '285ms',
    p99: '485ms',
    note: 'Increases with depth'
  },

  with_eager_global_ordinals: {
    improvement: '40-60% faster',
    tradeoff: 'Slower indexing, more memory',
    avgTime: '38ms (vs 95ms baseline)',
    recommendation: 'Enable for frequently used facets'
  }
};
```

---

## Advanced Patterns

### Statistical Facets

```javascript
// statistical-facets.js
const statisticalFacets = {
  aggs: {
    price_stats: {
      stats: {
        field: 'price'
      }
    },
    price_extended_stats: {
      extended_stats: {
        field: 'price',
        sigma: 2  // Standard deviations
      }
    },
    price_percentiles: {
      percentiles: {
        field: 'price',
        percents: [25, 50, 75, 90, 95, 99]
      }
    }
  }
};

// Response includes: count, min, max, avg, sum, variance, std_deviation, percentiles
```

### Multi-Select with Counts

```javascript
// multi-select-counts.js

// Problem: When user selects a facet value, counts change
// Solution: Show counts as if filter wasn't applied

const multiSelectFacets = {
  aggs: {
    // Global aggregation (ignores query filters)
    all_brands: {
      global: {},
      aggs: {
        brands: {
          filter: {
            // Apply all filters EXCEPT brand
            bool: {
              filter: [
                { terms: { 'category.keyword': ['Laptops'] } },
                { range: { price: { gte: 500, lte: 2000 } } }
                // Brand filter NOT included
              ]
            }
          },
          aggs: {
            brand_terms: {
              terms: {
                field: 'brand.keyword',
                size: 20
              }
            }
          }
        }
      }
    }
  }
};
```

### Nested Facets

```javascript
// nested-facets.js

// For nested objects
const nestedFacets = {
  aggs: {
    variants: {
      nested: {
        path: 'variants'
      },
      aggs: {
        colors: {
          terms: {
            field: 'variants.color.keyword',
            size: 20
          }
        },
        sizes: {
          terms: {
            field: 'variants.size.keyword',
            size: 20
          }
        }
      }
    }
  }
};

// Reverse nested to get document counts
const reverseNestedFacets = {
  aggs: {
    variants: {
      nested: {
        path: 'variants'
      },
      aggs: {
        colors: {
          terms: {
            field: 'variants.color.keyword'
          },
          aggs: {
            products: {
              reverse_nested: {}  // Count parent documents
            }
          }
        }
      }
    }
  }
};
```

---

**Previous**: [Custom Scoring](./custom-scoring.md) | **Next**: [Geographic Search](./geosearch.md)
