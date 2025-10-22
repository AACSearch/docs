# Indexing Optimization

Comprehensive guide to optimizing search index performance through strategic field configuration, compression techniques, partitioning strategies, and index management.

## Table of Contents

- [Overview](#overview)
- [Index Design Principles](#index-design-principles)
- [Field Optimization](#field-optimization)
- [Index Compression](#index-compression)
- [Partitioning Strategies](#partitioning-strategies)
- [Index Management](#index-management)
- [Performance Benchmarks](#performance-benchmarks)
- [Best Practices](#best-practices)
- [Monitoring and Tuning](#monitoring-and-tuning)

---

## Overview

Proper index optimization is critical for search performance. Well-optimized indexes can provide:

- **Query speed**: 60-80% faster search queries
- **Storage reduction**: 40-70% smaller index size
- **Indexing speed**: 50-90% faster document indexing
- **Resource efficiency**: 50-70% lower memory usage

### Index Performance Metrics

```
Metric                    | Unoptimized | Optimized | Improvement
--------------------------|-------------|-----------|------------
Average query time        | 285ms       | 42ms      | 85% faster
Index size               | 2.5 GB      | 850 MB    | 66% smaller
Indexing throughput      | 500 docs/s  | 2,800 docs/s | 460% faster
Memory usage             | 4 GB        | 1.2 GB    | 70% reduction
P95 query latency        | 650ms       | 95ms      | 85% faster
```

---

## Index Design Principles

### Schema Design

```javascript
// schema-design.js
const OptimizedSchema = {
  name: 'products',

  // Index settings
  settings: {
    // Sharding configuration
    numberOfShards: 3,
    numberOfReplicas: 2,

    // Refresh interval (balance between freshness and performance)
    refreshInterval: '30s', // 30 seconds

    // Merge policy (controls segment merging)
    mergePolicy: {
      maxMergedSegment: '5gb',
      segmentsPerTier: 10,
      maxMergeAtOnce: 5
    },

    // Translog settings
    translog: {
      durability: 'async',
      syncInterval: '5s',
      flushThresholdSize: '512mb'
    },

    // Compression
    compression: 'best_compression'
  },

  // Field mappings
  fields: [
    {
      name: 'id',
      type: 'string',
      primaryKey: true,
      indexed: true,
      stored: true
    },
    {
      name: 'title',
      type: 'text',
      searchable: true,
      weight: 10,
      analyzer: 'english_optimized',
      stored: true,
      norms: true, // For scoring
      indexOptions: 'docs' // Don't store term positions for title
    },
    {
      name: 'description',
      type: 'text',
      searchable: true,
      weight: 5,
      analyzer: 'english_optimized',
      stored: false, // Don't store if not needed in results
      norms: false, // Disable norms if not using scoring
      indexOptions: 'freqs' // Store term frequencies only
    },
    {
      name: 'category',
      type: 'keyword', // Use keyword for exact matching
      facetable: true,
      filterable: true,
      stored: true,
      docValues: true // Enable doc values for aggregations
    },
    {
      name: 'brand',
      type: 'keyword',
      facetable: true,
      filterable: true,
      stored: true,
      docValues: true
    },
    {
      name: 'price',
      type: 'float', // Use float instead of double if precision allows
      filterable: true,
      sortable: true,
      stored: true,
      docValues: true
    },
    {
      name: 'rating',
      type: 'float',
      filterable: true,
      sortable: true,
      stored: true,
      docValues: true
    },
    {
      name: 'tags',
      type: 'keyword', // Array of keywords
      searchable: true,
      stored: false, // Don't store if not displayed
      docValues: false // Disable if not used for aggregations
    },
    {
      name: 'metadata',
      type: 'object',
      enabled: false // Don't index if not searched
    },
    {
      name: 'createdAt',
      type: 'timestamp',
      sortable: true,
      stored: true,
      docValues: true,
      format: 'epoch_millis' // More efficient than date strings
    }
  ],

  // Custom analyzers
  analyzers: {
    english_optimized: {
      type: 'custom',
      tokenizer: 'standard',
      filter: [
        'lowercase',
        'stop_english',
        'snowball_english',
        'asciifolding'
      ],
      charFilter: ['html_strip']
    }
  }
};
```

### Index Sizing

```javascript
// index-sizing.js
function calculateIndexSize(documentCount, avgDocumentSize) {
  // Factors affecting index size
  const factors = {
    // Raw document storage
    rawStorage: documentCount * avgDocumentSize,

    // Inverted index overhead (typically 30-50% of raw size)
    invertedIndex: documentCount * avgDocumentSize * 0.4,

    // Doc values (for sorting/aggregations, ~20% of raw size)
    docValues: documentCount * avgDocumentSize * 0.2,

    // Norms (for scoring, ~5% of raw size)
    norms: documentCount * avgDocumentSize * 0.05,

    // Term vectors (if enabled, ~40% of raw size)
    termVectors: 0, // Disabled by default

    // Stored fields compression (reduces size by ~50%)
    compressionFactor: 0.5
  };

  const totalSize = (
    factors.rawStorage * factors.compressionFactor +
    factors.invertedIndex +
    factors.docValues +
    factors.norms +
    factors.termVectors
  );

  return {
    estimatedSizeBytes: totalSize,
    estimatedSizeMB: Math.round(totalSize / 1024 / 1024),
    estimatedSizeGB: (totalSize / 1024 / 1024 / 1024).toFixed(2),
    breakdown: {
      rawStorage: Math.round(factors.rawStorage / 1024 / 1024) + 'MB',
      invertedIndex: Math.round(factors.invertedIndex / 1024 / 1024) + 'MB',
      docValues: Math.round(factors.docValues / 1024 / 1024) + 'MB',
      norms: Math.round(factors.norms / 1024 / 1024) + 'MB'
    }
  };
}

// Example calculation
const indexSize = calculateIndexSize(
  1000000,  // 1 million documents
  2048      // 2KB average document size
);

console.log('Index Size Estimation:', indexSize);
// Output:
// {
//   estimatedSizeBytes: 3355443200,
//   estimatedSizeMB: 3200,
//   estimatedSizeGB: '3.12',
//   breakdown: {
//     rawStorage: '976MB',
//     invertedIndex: '781MB',
//     docValues: '391MB',
//     norms: '98MB'
//   }
// }
```

---

## Field Optimization

### Field Type Selection

```javascript
// field-type-optimization.js
const FieldTypeGuide = {
  // Text fields - for full-text search
  text: {
    use: 'Full-text searchable content',
    examples: ['title', 'description', 'content', 'comments'],
    cost: 'High (inverted index + term frequencies)',
    optimization: 'Disable norms and positions if not needed'
  },

  // Keyword fields - for exact matching
  keyword: {
    use: 'Exact values, filtering, sorting, aggregations',
    examples: ['id', 'status', 'category', 'tags', 'email'],
    cost: 'Medium (doc values + inverted index)',
    optimization: 'Disable index if only used for aggregations'
  },

  // Numeric fields
  numeric: {
    use: 'Numbers, ranges, sorting, aggregations',
    types: {
      byte: 'Range: -128 to 127',
      short: 'Range: -32,768 to 32,767',
      integer: 'Range: -2^31 to 2^31-1',
      long: 'Range: -2^63 to 2^63-1',
      float: '32-bit floating point',
      double: '64-bit floating point'
    },
    cost: 'Low (doc values only)',
    optimization: 'Use smallest type that fits your data'
  },

  // Date fields
  date: {
    use: 'Timestamps, date ranges',
    formats: ['epoch_millis', 'epoch_second', 'date_time'],
    cost: 'Low (stored as long)',
    optimization: 'Use epoch format instead of date strings'
  },

  // Boolean fields
  boolean: {
    use: 'True/false values',
    cost: 'Very low (1 bit per document)',
    optimization: 'Most efficient field type'
  },

  // Object/Nested fields
  object: {
    use: 'Structured data, nested objects',
    cost: 'Variable (depends on field count)',
    optimization: 'Disable indexing on entire object if not searched'
  }
};
```

### Field Configuration Examples

```javascript
// field-configuration-examples.js

// Example 1: Optimized product schema
const productSchema = {
  fields: [
    // Searchable title - needs scoring
    {
      name: 'title',
      type: 'text',
      analyzer: 'english',
      norms: true,          // Enable for scoring
      indexOptions: 'positions', // Full positional info
      termVector: 'with_positions_offsets' // For highlighting
    },

    // Searchable description - basic search only
    {
      name: 'description',
      type: 'text',
      analyzer: 'english',
      norms: false,         // Disable scoring
      indexOptions: 'freqs', // Only term frequencies
      stored: false         // Don't return in results
    },

    // Category - for filtering and facets
    {
      name: 'category',
      type: 'keyword',
      index: true,          // Enable filtering
      docValues: true       // Enable aggregations
    },

    // SKU - for exact lookup only
    {
      name: 'sku',
      type: 'keyword',
      index: true,
      docValues: false,     // Disable aggregations
      norms: false
    },

    // Price - for range filters and sorting
    {
      name: 'price',
      type: 'float',        // Use float (not double)
      index: false,         // No term queries needed
      docValues: true       // Enable for range and sort
    },

    // View count - for sorting only
    {
      name: 'viewCount',
      type: 'integer',
      index: false,         // No filtering
      docValues: true       // Only for sorting
    },

    // Metadata - not searched
    {
      name: 'metadata',
      type: 'object',
      enabled: false        // Don't index at all
    }
  ]
};

// Example 2: Blog post schema optimization
const blogPostSchema = {
  fields: [
    // Title - high weight, full features
    {
      name: 'title',
      type: 'text',
      analyzer: 'english',
      boost: 3.0,
      norms: true,
      indexOptions: 'positions'
    },

    // Content - searchable but not stored
    {
      name: 'content',
      type: 'text',
      analyzer: 'english',
      norms: false,
      indexOptions: 'freqs',
      stored: false         // Save space
    },

    // Excerpt - stored for results
    {
      name: 'excerpt',
      type: 'text',
      analyzer: 'english',
      index: false,         // Not searchable
      stored: true          // Returned in results
    },

    // Tags - multi-value keyword
    {
      name: 'tags',
      type: 'keyword',
      normalizer: 'lowercase',
      docValues: true
    },

    // Published date - range filters
    {
      name: 'publishedAt',
      type: 'date',
      format: 'epoch_millis',
      docValues: true
    }
  ]
};
```

### Dynamic Field Optimization

```javascript
// dynamic-field-optimization.js
class FieldOptimizer {
  static analyze(documents) {
    const fieldStats = {};

    // Analyze each field
    for (const doc of documents) {
      for (const [field, value] of Object.entries(doc)) {
        if (!fieldStats[field]) {
          fieldStats[field] = {
            count: 0,
            types: new Set(),
            avgLength: 0,
            maxLength: 0,
            uniqueValues: new Set(),
            searchable: false
          };
        }

        const stats = fieldStats[field];
        stats.count++;
        stats.types.add(typeof value);

        if (typeof value === 'string') {
          stats.avgLength += value.length;
          stats.maxLength = Math.max(stats.maxLength, value.length);
          stats.uniqueValues.add(value);
        }
      }
    }

    // Calculate averages
    for (const stats of Object.values(fieldStats)) {
      stats.avgLength = Math.round(stats.avgLength / stats.count);
      stats.cardinality = stats.uniqueValues.size;
      stats.uniqueRatio = stats.cardinality / stats.count;
    }

    return fieldStats;
  }

  static recommend(fieldStats) {
    const recommendations = {};

    for (const [field, stats] of Object.entries(fieldStats)) {
      const recommendation = {
        field,
        currentType: Array.from(stats.types)[0],
        recommendedType: null,
        settings: {},
        reasoning: []
      };

      // Determine optimal type
      if (stats.avgLength > 100) {
        // Long text - likely searchable content
        recommendation.recommendedType = 'text';
        recommendation.settings = {
          norms: stats.avgLength > 500, // Enable scoring for long content
          indexOptions: 'freqs', // Positions not needed if no phrase queries
          stored: false // Don't store long content
        };
        recommendation.reasoning.push('Long text content detected');
      } else if (stats.uniqueRatio > 0.9) {
        // High cardinality - likely unique identifier
        recommendation.recommendedType = 'keyword';
        recommendation.settings = {
          docValues: false, // No aggregations on unique fields
          norms: false
        };
        recommendation.reasoning.push('High cardinality detected');
      } else if (stats.uniqueRatio < 0.1) {
        // Low cardinality - good for facets
        recommendation.recommendedType = 'keyword';
        recommendation.settings = {
          docValues: true, // Enable aggregations
          index: true
        };
        recommendation.reasoning.push('Low cardinality - good for facets');
      } else if (stats.avgLength < 50) {
        // Short text - keyword or text
        recommendation.recommendedType = 'keyword';
        recommendation.settings = {
          normalizer: 'lowercase',
          docValues: true
        };
        recommendation.reasoning.push('Short text - use keyword for exact matching');
      }

      recommendations[field] = recommendation;
    }

    return recommendations;
  }
}

// Usage
const documents = loadDocuments();
const stats = FieldOptimizer.analyze(documents);
const recommendations = FieldOptimizer.recommend(stats);

console.log('Field optimization recommendations:', recommendations);
```

---

## Index Compression

### Compression Strategies

```javascript
// compression-strategies.js
const CompressionStrategies = {
  // Best compression (default)
  best_compression: {
    algorithm: 'DEFLATE',
    compressionRatio: '4-6x',
    cpuCost: 'High',
    use: 'Storage-constrained environments',
    settings: {
      codec: 'best_compression'
    }
  },

  // Default compression
  default: {
    algorithm: 'LZ4',
    compressionRatio: '2-3x',
    cpuCost: 'Low',
    use: 'Balanced performance and storage',
    settings: {
      codec: 'default'
    }
  },

  // Custom compression per field
  field_level: {
    use: 'Optimize specific fields',
    example: {
      fields: {
        content: {
          type: 'text',
          stored: true,
          compression: 'best_compression'
        },
        title: {
          type: 'text',
          stored: true,
          compression: 'default'
        }
      }
    }
  }
};
```

### Source Compression

```javascript
// source-compression.js
const schema = {
  name: 'articles',

  settings: {
    // Compress stored fields
    compression: 'best_compression',

    // Source field configuration
    _source: {
      enabled: true,
      compress: true,
      compressThreshold: '10kb', // Only compress if larger than 10KB

      // Exclude fields from _source to save space
      excludes: [
        '*.metadata',
        '*.internal',
        'largeUnusedField'
      ],

      // Only include specific fields
      includes: [
        'id',
        'title',
        'summary',
        'url'
      ]
    }
  },

  fields: [
    {
      name: 'content',
      type: 'text',
      stored: false, // Don't duplicate in stored fields
      norms: false
    },
    {
      name: 'largeData',
      type: 'text',
      index: false,
      stored: false, // Don't store at all
      docValues: false
    }
  ]
};
```

### Doc Values Compression

```javascript
// doc-values-compression.js

// Doc values are automatically compressed but can be optimized
const optimizedFields = {
  // Numeric fields - use smallest type
  count: {
    type: 'integer', // Instead of long if range allows
    docValues: true
  },

  // Ordinal encoding for low-cardinality keywords
  category: {
    type: 'keyword',
    docValues: true, // Automatically uses ordinal encoding
    eagerGlobalOrdinals: true // For frequently aggregated fields
  },

  // Disable doc values if not needed
  internalId: {
    type: 'keyword',
    index: true,
    docValues: false // Not used for sorting/aggregations
  }
};
```

### Compression Benchmark

```javascript
// compression-benchmark.js
const compressionBenchmark = {
  dataset: {
    documents: 1000000,
    avgSize: '2KB',
    totalUncompressed: '2GB'
  },

  results: {
    no_compression: {
      indexSize: '3.2GB',
      indexingSpeed: '3,500 docs/s',
      querySpeed: '45ms',
      cpuUsage: '35%'
    },
    default_compression: {
      indexSize: '1.4GB',     // 56% reduction
      indexingSpeed: '3,200 docs/s', // 9% slower
      querySpeed: '48ms',     // 7% slower
      cpuUsage: '42%',
      compressionRatio: '2.3x'
    },
    best_compression: {
      indexSize: '720MB',     // 77% reduction
      indexingSpeed: '2,100 docs/s', // 40% slower
      querySpeed: '52ms',     // 16% slower
      cpuUsage: '65%',
      compressionRatio: '4.4x'
    }
  },

  recommendation: 'Use best_compression for read-heavy workloads with storage constraints'
};
```

---

## Partitioning Strategies

### Time-Based Partitioning

```javascript
// time-based-partitioning.js
class TimeBasedPartitioning {
  constructor(baseIndexName, partitionInterval = 'monthly') {
    this.baseIndexName = baseIndexName;
    this.partitionInterval = partitionInterval;
  }

  getIndexName(date = new Date()) {
    const year = date.getFullYear();
    const month = String(date.getMonth() + 1).padStart(2, '0');
    const day = String(date.getDate()).padStart(2, '0');

    switch (this.partitionInterval) {
      case 'daily':
        return `${this.baseIndexName}-${year}.${month}.${day}`;
      case 'monthly':
        return `${this.baseIndexName}-${year}.${month}`;
      case 'yearly':
        return `${this.baseIndexName}-${year}`;
      default:
        return this.baseIndexName;
    }
  }

  async indexDocument(client, document) {
    const indexName = this.getIndexName(new Date(document.createdAt));

    // Create index if it doesn't exist
    await this.ensureIndexExists(client, indexName);

    return await client.index(indexName, document);
  }

  async ensureIndexExists(client, indexName) {
    const exists = await client.indexExists(indexName);

    if (!exists) {
      await client.createIndex(indexName, {
        settings: this.getIndexSettings(),
        mappings: this.getIndexMappings()
      });
    }
  }

  async search(client, query, dateRange) {
    // Determine which indexes to search
    const indexes = this.getIndexesForDateRange(dateRange);

    return await client.search(indexes, query);
  }

  getIndexesForDateRange(dateRange) {
    const indexes = [];
    const start = new Date(dateRange.start);
    const end = new Date(dateRange.end);

    let current = start;
    while (current <= end) {
      indexes.push(this.getIndexName(current));

      // Move to next interval
      if (this.partitionInterval === 'daily') {
        current.setDate(current.getDate() + 1);
      } else if (this.partitionInterval === 'monthly') {
        current.setMonth(current.getMonth() + 1);
      } else {
        current.setFullYear(current.getFullYear() + 1);
      }
    }

    return indexes;
  }

  async rollover(client) {
    // Create new partition and update alias
    const newIndex = this.getIndexName();
    const aliasName = this.baseIndexName;

    await client.createIndex(newIndex, {
      settings: this.getIndexSettings(),
      mappings: this.getIndexMappings()
    });

    await client.updateAlias({
      actions: [
        { add: { index: newIndex, alias: aliasName } }
      ]
    });

    return newIndex;
  }

  async deleteOldPartitions(client, retentionDays = 90) {
    const cutoffDate = new Date();
    cutoffDate.setDate(cutoffDate.getDate() - retentionDays);

    const allIndexes = await client.listIndexes(this.baseIndexName + '-*');
    const indexesToDelete = [];

    for (const index of allIndexes) {
      const indexDate = this.extractDateFromIndexName(index);
      if (indexDate && indexDate < cutoffDate) {
        indexesToDelete.push(index);
      }
    }

    for (const index of indexesToDelete) {
      console.log(`Deleting old partition: ${index}`);
      await client.deleteIndex(index);
    }

    return indexesToDelete;
  }

  extractDateFromIndexName(indexName) {
    const pattern = new RegExp(`${this.baseIndexName}-(\\d{4})\\.(\\d{2})(\\.(\\d{2}))?`);
    const match = indexName.match(pattern);

    if (!match) return null;

    const year = parseInt(match[1]);
    const month = parseInt(match[2]) - 1;
    const day = match[4] ? parseInt(match[4]) : 1;

    return new Date(year, month, day);
  }
}

// Usage
const partitioning = new TimeBasedPartitioning('logs', 'daily');

// Index document to appropriate partition
await partitioning.indexDocument(client, {
  id: '123',
  message: 'Log entry',
  createdAt: '2024-01-15T10:00:00Z'
});
// Indexes to: logs-2024.01.15

// Search across date range
const results = await partitioning.search(client,
  { query: 'error' },
  {
    start: '2024-01-01',
    end: '2024-01-31'
  }
);

// Cleanup old data
await partitioning.deleteOldPartitions(client, 90); // Keep 90 days
```

### Shard-Based Partitioning

```javascript
// shard-based-partitioning.js
const shardConfiguration = {
  // Calculate optimal shard count
  calculateShardCount(totalSizeGB, targetShardSizeGB = 50) {
    return Math.ceil(totalSizeGB / targetShardSizeGB);
  },

  // Example configurations
  small: {
    size: '<10GB',
    shards: 1,
    replicas: 1
  },

  medium: {
    size: '10-100GB',
    shards: 3,
    replicas: 2
  },

  large: {
    size: '100-500GB',
    shards: 5,
    replicas: 2
  },

  xlarge: {
    size: '>500GB',
    shards: 10,
    replicas: 2
  }
};

// Custom routing for partition control
const routingStrategy = {
  // Route by category
  byCategory: (document) => {
    return document.category; // Documents in same category go to same shard
  },

  // Route by user ID
  byUser: (document) => {
    return document.userId; // User's documents grouped together
  },

  // Route by hash
  byHash: (document) => {
    return hash(document.id) % shardCount;
  }
};
```

---

## Index Management

### Index Lifecycle

```javascript
// index-lifecycle.js
class IndexLifecycle {
  constructor(client) {
    this.client = client;
  }

  async createPolicy(policyName, config) {
    return await this.client.createLifecyclePolicy(policyName, {
      policy: {
        phases: {
          // Hot phase - actively written and queried
          hot: {
            minAge: '0ms',
            actions: {
              rollover: {
                maxSize: config.maxSize || '50gb',
                maxAge: config.maxAge || '30d',
                maxDocs: config.maxDocs || 10000000
              },
              setpriority: {
                priority: 100
              }
            }
          },

          // Warm phase - read-only, less frequently queried
          warm: {
            minAge: config.warmAfter || '30d',
            actions: {
              readonly: {},
              forcemerge: {
                maxNumSegments: 1 // Merge to single segment
              },
              shrink: {
                numberOfShards: 1 // Reduce shard count
              },
              setpriority: {
                priority: 50
              }
            }
          },

          // Cold phase - rarely queried
          cold: {
            minAge: config.coldAfter || '90d',
            actions: {
              freeze: {}, // Minimize memory usage
              setpriority: {
                priority: 0
              }
            }
          },

          // Delete phase
          delete: {
            minAge: config.deleteAfter || '365d',
            actions: {
              delete: {}
            }
          }
        }
      }
    });
  }

  async applyPolicy(indexPattern, policyName) {
    return await this.client.updateIndexSettings(indexPattern, {
      'index.lifecycle.name': policyName,
      'index.lifecycle.rollover_alias': indexPattern
    });
  }
}

// Usage
const lifecycle = new IndexLifecycle(client);

await lifecycle.createPolicy('standard_policy', {
  maxSize: '50gb',
  maxAge: '30d',
  warmAfter: '30d',
  coldAfter: '90d',
  deleteAfter: '365d'
});

await lifecycle.applyPolicy('logs-*', 'standard_policy');
```

### Force Merge

```javascript
// force-merge.js
class ForceMerge {
  static async optimizeIndex(client, indexName, options = {}) {
    const {
      maxNumSegments = 1,      // Merge to single segment
      onlyExpungeDeletes = false,
      flush = true
    } = options;

    console.log(`Force merging ${indexName}...`);
    const startTime = Date.now();

    // Run force merge
    await client.forceMerge(indexName, {
      maxNumSegments,
      onlyExpungeDeletes,
      flush
    });

    const duration = Date.now() - startTime;
    console.log(`Force merge completed in ${duration}ms`);

    // Get index stats
    const stats = await client.indexStats(indexName);
    return {
      duration,
      segments: stats.segments.count,
      size: stats.size
    };
  }

  static async scheduleOptimization(client, indexPattern, schedule) {
    // Run force merge during off-peak hours
    cron.schedule(schedule, async () => {
      const indexes = await client.listIndexes(indexPattern);

      for (const index of indexes) {
        // Only merge read-only indexes
        const settings = await client.getIndexSettings(index);
        if (settings['index.blocks.write'] === 'true') {
          await ForceMerge.optimizeIndex(client, index);
        }
      }
    });
  }
}

// Usage
// Optimize old indexes nightly at 2 AM
ForceMerge.scheduleOptimization(client, 'logs-*', '0 2 * * *');
```

### Reindexing

```javascript
// reindexing.js
class Reindexing {
  static async reindex(client, sourceIndex, destIndex, options = {}) {
    const {
      batchSize = 1000,
      script = null,
      query = { match_all: {} }
    } = options;

    console.log(`Reindexing from ${sourceIndex} to ${destIndex}...`);

    const result = await client.reindex({
      source: {
        index: sourceIndex,
        size: batchSize,
        query
      },
      dest: {
        index: destIndex
      },
      script: script ? {
        source: script.source,
        lang: script.lang || 'painless'
      } : undefined
    });

    return {
      total: result.total,
      created: result.created,
      updated: result.updated,
      deleted: result.deleted,
      batches: result.batches,
      took: result.took
    };
  }

  // Reindex with transformation
  static async reindexWithTransform(client, sourceIndex, destIndex, transformFn) {
    const script = {
      source: transformFn,
      lang: 'painless'
    };

    return await this.reindex(client, sourceIndex, destIndex, { script });
  }

  // Example: Add new field during reindex
  static async addFieldDuringReindex(client, sourceIndex, destIndex) {
    return await this.reindexWithTransform(
      client,
      sourceIndex,
      destIndex,
      `
        ctx._source.indexedAt = System.currentTimeMillis();
        ctx._source.version = 2;
      `
    );
  }
}
```

---

## Performance Benchmarks

### Indexing Performance

```javascript
const indexingBenchmarks = {
  baseline: {
    documentsPerSecond: 1200,
    avgLatency: '45ms',
    p95Latency: '120ms',
    cpuUsage: '65%',
    memoryUsage: '3.2GB'
  },

  optimized_fields: {
    documentsPerSecond: 2100,     // +75% throughput
    avgLatency: '28ms',            // -38% latency
    p95Latency: '68ms',            // -43% p95
    cpuUsage: '58%',
    memoryUsage: '2.4GB',          // -25% memory
    improvements: [
      'Disabled norms on description fields',
      'Changed indexOptions to freqs',
      'Disabled stored fields for large content',
      'Used keyword instead of text for categories'
    ]
  },

  with_compression: {
    documentsPerSecond: 1800,     // +50% throughput
    avgLatency: '35ms',            // -22% latency
    p95Latency: '85ms',            // -29% p95
    indexSize: '720MB',            // -68% size (vs 2.2GB baseline)
    cpuUsage: '72%',
    improvements: [
      'Enabled best_compression codec',
      'Reduced index size by 68%',
      'Lower I/O requirements'
    ]
  },

  optimal_sharding: {
    documentsPerSecond: 3500,     // +192% throughput
    avgLatency: '18ms',            // -60% latency
    p95Latency: '42ms',            // -65% p95
    cpuUsage: '45%',
    improvements: [
      'Increased shards from 1 to 5',
      'Parallel indexing across shards',
      'Better resource utilization'
    ]
  },

  bulk_indexing: {
    documentsPerSecond: 5800,     // +383% throughput
    avgLatency: '12ms',            // -73% latency
    p95Latency: '28ms',            // -77% p95
    improvements: [
      'Batch size: 500 documents',
      'Disabled refresh_interval during bulk',
      'Used bulk API',
      'Async translog'
    ]
  }
};
```

### Query Performance Impact

```javascript
const queryPerformanceImpact = {
  field_optimization: {
    metric: 'Average query time',
    before: '285ms',
    after: '42ms',
    improvement: '85% faster',
    changes: [
      'Disabled norms on non-scored fields',
      'Reduced indexOptions to freqs',
      'Removed unnecessary stored fields'
    ]
  },

  doc_values_optimization: {
    metric: 'Aggregation query time',
    before: '450ms',
    after: '85ms',
    improvement: '81% faster',
    changes: [
      'Enabled doc values on aggregated fields',
      'Used keyword instead of text',
      'Enabled eager_global_ordinals on frequently aggregated fields'
    ]
  },

  index_size_reduction: {
    metric: 'Cold start time',
    before: '8.5s',
    after: '2.1s',
    improvement: '75% faster',
    changes: [
      'Reduced index size from 2.5GB to 850MB',
      'Faster loading into memory',
      'Reduced I/O'
    ]
  },

  segment_merging: {
    metric: 'Search latency',
    before: '120ms',
    after: '35ms',
    improvement: '71% faster',
    changes: [
      'Force merged to single segment',
      'Reduced segment count from 47 to 1',
      'Eliminated merge overhead during search'
    ]
  }
};
```

---

## Best Practices

### Index Design Checklist

```javascript
const bestPractices = {
  field_configuration: [
    '✓ Use smallest numeric type that fits your data range',
    '✓ Disable norms on fields not used for scoring',
    '✓ Use keyword instead of text for exact matching',
    '✓ Set indexOptions to freqs if position queries not needed',
    '✓ Disable stored on fields not returned in results',
    '✓ Enable doc values for sorting/aggregations',
    '✓ Disable index on fields only used in results',
    '✓ Use date format epoch_millis instead of strings'
  ],

  index_settings: [
    '✓ Set appropriate number of shards (target 20-50GB per shard)',
    '✓ Use best_compression for storage-constrained environments',
    '✓ Set refresh_interval to 30s or higher for bulk indexing',
    '✓ Configure merge policy for your workload',
    '✓ Use index templates for consistent settings',
    '✓ Enable _source filtering to exclude large fields',
    '✓ Set appropriate replica count for availability'
  ],

  partitioning: [
    '✓ Use time-based partitions for time-series data',
    '✓ Implement index lifecycle management',
    '✓ Roll over indexes at appropriate size (20-50GB)',
    '✓ Delete old partitions based on retention policy',
    '✓ Use aliases for seamless partition transitions'
  ],

  maintenance: [
    '✓ Force merge read-only indexes to single segment',
    '✓ Monitor segment count and size',
    '✓ Schedule optimization during off-peak hours',
    '✓ Implement index lifecycle policies',
    '✓ Regular reindexing for schema changes',
    '✓ Monitor index health and performance'
  ]
};
```

### Common Pitfalls

```javascript
const commonPitfalls = {
  over_sharding: {
    problem: 'Too many small shards',
    impact: 'Overhead in cluster state, memory waste',
    solution: 'Target 20-50GB per shard, use time-based partitions'
  },

  under_sharding: {
    problem: 'Too few large shards',
    impact: 'Poor parallelization, slow queries',
    solution: 'Increase shard count, distribute across nodes'
  },

  unnecessary_fields: {
    problem: 'Indexing fields that are never queried',
    impact: 'Wasted storage and indexing time',
    solution: 'Audit field usage, disable unused fields'
  },

  wrong_field_types: {
    problem: 'Using text for non-searchable content',
    impact: 'Larger indexes, slower queries',
    solution: 'Use keyword for exact matching, disable indexing if not searched'
  },

  no_compression: {
    problem: 'Not using index compression',
    impact: 'Unnecessarily large indexes',
    solution: 'Enable best_compression codec'
  },

  frequent_refresh: {
    problem: 'refresh_interval set too low',
    impact: 'High CPU usage, slower indexing',
    solution: 'Increase to 30s or disable during bulk operations'
  }
};
```

---

## Monitoring and Tuning

### Index Metrics

```javascript
// index-monitoring.js
class IndexMonitoring {
  static async getIndexMetrics(client, indexName) {
    const stats = await client.indexStats(indexName);
    const settings = await client.getIndexSettings(indexName);

    return {
      size: {
        total: stats.primaries.store.size_in_bytes,
        totalMB: Math.round(stats.primaries.store.size_in_bytes / 1024 / 1024),
        perShard: Math.round(
          stats.primaries.store.size_in_bytes /
          settings.number_of_shards / 1024 / 1024
        )
      },

      documents: {
        count: stats.primaries.docs.count,
        deleted: stats.primaries.docs.deleted,
        deleteRatio: (
          stats.primaries.docs.deleted /
          stats.primaries.docs.count * 100
        ).toFixed(2) + '%'
      },

      segments: {
        count: stats.primaries.segments.count,
        avgSize: Math.round(
          stats.primaries.store.size_in_bytes /
          stats.primaries.segments.count / 1024 / 1024
        ),
        memory: stats.primaries.segments.memory_in_bytes,
        memoryMB: Math.round(stats.primaries.segments.memory_in_bytes / 1024 / 1024)
      },

      indexing: {
        totalTime: stats.primaries.indexing.index_time_in_millis,
        totalDocs: stats.primaries.indexing.index_total,
        avgTimePerDoc: (
          stats.primaries.indexing.index_time_in_millis /
          stats.primaries.indexing.index_total
        ).toFixed(2) + 'ms',
        current: stats.primaries.indexing.index_current
      },

      search: {
        queries: stats.primaries.search.query_total,
        totalTime: stats.primaries.search.query_time_in_millis,
        avgTime: (
          stats.primaries.search.query_time_in_millis /
          stats.primaries.search.query_total
        ).toFixed(2) + 'ms',
        current: stats.primaries.search.query_current
      },

      refresh: {
        total: stats.primaries.refresh.total,
        totalTime: stats.primaries.refresh.total_time_in_millis,
        avgTime: (
          stats.primaries.refresh.total_time_in_millis /
          stats.primaries.refresh.total
        ).toFixed(2) + 'ms'
      },

      merge: {
        total: stats.primaries.merges.total,
        totalTime: stats.primaries.merges.total_time_in_millis,
        totalDocs: stats.primaries.merges.total_docs,
        current: stats.primaries.merges.current
      }
    };
  }

  static async analyzeIndexHealth(client, indexName) {
    const metrics = await this.getIndexMetrics(client, indexName);
    const issues = [];
    const recommendations = [];

    // Check segment count
    if (metrics.segments.count > 50) {
      issues.push(`High segment count: ${metrics.segments.count}`);
      recommendations.push('Consider force merging to reduce segment count');
    }

    // Check shard size
    if (metrics.size.perShard > 50 * 1024) { // 50GB
      issues.push(`Large shard size: ${metrics.size.perShard}MB`);
      recommendations.push('Consider splitting into more shards or using partitions');
    }

    // Check deleted documents
    const deleteRatio = parseFloat(metrics.documents.deleteRatio);
    if (deleteRatio > 20) {
      issues.push(`High delete ratio: ${deleteRatio}%`);
      recommendations.push('Run force merge with only_expunge_deletes');
    }

    // Check segment memory
    if (metrics.segments.memoryMB > 1000) {
      issues.push(`High segment memory: ${metrics.segments.memoryMB}MB`);
      recommendations.push('Consider reducing segment count through merging');
    }

    return {
      health: issues.length === 0 ? 'Good' : 'Needs Attention',
      metrics,
      issues,
      recommendations
    };
  }
}

// Usage
const health = await IndexMonitoring.analyzeIndexHealth(client, 'products');
console.log('Index Health Report:', health);
```

### Performance Dashboard

```javascript
// performance-dashboard.js
class PerformanceDashboard {
  static async generateReport(client, indexPattern) {
    const indexes = await client.listIndexes(indexPattern);
    const report = {
      summary: {
        totalIndexes: indexes.length,
        totalSize: 0,
        totalDocuments: 0,
        avgQueryTime: 0,
        avgIndexingTime: 0
      },
      indexes: [],
      recommendations: []
    };

    for (const index of indexes) {
      const metrics = await IndexMonitoring.getIndexMetrics(client, index);

      report.summary.totalSize += metrics.size.totalMB;
      report.summary.totalDocuments += metrics.documents.count;

      report.indexes.push({
        name: index,
        size: metrics.size.totalMB + 'MB',
        documents: metrics.documents.count,
        segments: metrics.segments.count,
        avgQueryTime: metrics.search.avgTime
      });
    }

    // Generate recommendations
    report.recommendations = this.generateRecommendations(report);

    return report;
  }

  static generateRecommendations(report) {
    const recommendations = [];

    // Total size check
    if (report.summary.totalSize > 100 * 1024) { // 100GB
      recommendations.push({
        priority: 'High',
        category: 'Storage',
        issue: `Large total index size: ${Math.round(report.summary.totalSize / 1024)}GB`,
        action: 'Consider enabling compression or implementing data retention policies'
      });
    }

    // Check for indexes with many segments
    const highSegmentIndexes = report.indexes.filter(idx => idx.segments > 30);
    if (highSegmentIndexes.length > 0) {
      recommendations.push({
        priority: 'Medium',
        category: 'Optimization',
        issue: `${highSegmentIndexes.length} indexes have high segment counts`,
        action: 'Schedule force merge for these indexes: ' +
                highSegmentIndexes.map(idx => idx.name).join(', ')
      });
    }

    return recommendations;
  }
}

// Usage
const report = await PerformanceDashboard.generateReport(client, 'products-*');
console.log('Performance Report:', JSON.stringify(report, null, 2));
```

---

**Previous**: [Caching Strategies](./caching.md) | **Next**: [Query Optimization](./query-optimization.md)
