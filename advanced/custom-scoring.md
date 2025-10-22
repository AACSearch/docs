# Custom Scoring Models

Comprehensive guide to implementing custom scoring models, boost factors, and machine learning-based scoring to fine-tune search relevance for your specific use case.

## Table of Contents

- [Overview](#overview)
- [Relevance Scoring Basics](#relevance-scoring-basics)
- [Custom Scoring Functions](#custom-scoring-functions)
- [Boost Factors](#boost-factors)
- [Function Score Queries](#function-score-queries)
- [ML-Based Scoring](#ml-based-scoring)
- [Learning to Rank](#learning-to-rank)
- [Performance Benchmarks](#performance-benchmarks)
- [Best Practices](#best-practices)
- [A/B Testing and Optimization](#ab-testing-and-optimization)

---

## Overview

Custom scoring allows you to tailor search relevance to match your business requirements and user preferences. Effective custom scoring can improve:

- **Click-through rate**: 30-60% improvement
- **User engagement**: 40-80% increase in time on site
- **Conversion rate**: 20-45% improvement
- **User satisfaction**: 35-65% higher satisfaction scores

### Scoring Components

```
Final Score = Text Relevance × Custom Factors × ML Score
              ↓              ↓                 ↓
          BM25/TF-IDF    Recency, Popularity   Neural Ranking
```

---

## Relevance Scoring Basics

### Default BM25 Scoring

```javascript
// bm25-explanation.js

/**
 * BM25 Formula:
 * score(D,Q) = Σ IDF(qi) × (f(qi,D) × (k1 + 1)) / (f(qi,D) + k1 × (1 - b + b × |D|/avgdl))
 *
 * Where:
 * - IDF(qi) = Inverse Document Frequency
 * - f(qi,D) = Term frequency in document
 * - k1 = Term frequency saturation (default: 1.2)
 * - b = Length normalization (default: 0.75)
 * - |D| = Document length
 * - avgdl = Average document length
 */

const BM25Params = {
  k1: 1.2,  // Controls term frequency saturation
  b: 0.75,  // Controls length normalization

  // k1 values
  k1_options: {
    low: 0.8,      // Less emphasis on term frequency
    default: 1.2,  // Balanced
    high: 2.0      // More emphasis on term frequency
  },

  // b values
  b_options: {
    no_norm: 0.0,    // No length normalization
    light: 0.3,      // Light normalization
    default: 0.75,   // Standard normalization
    heavy: 1.0       // Full normalization
  }
};

// Configuring BM25 parameters
const searchQuery = {
  query: {
    match: {
      content: {
        query: 'search query',
        // BM25 parameters can be tuned per field
        _name: 'custom_bm25'
      }
    }
  }
};

// Index-level BM25 configuration
const indexSettings = {
  settings: {
    similarity: {
      custom_bm25: {
        type: 'BM25',
        k1: 1.5,
        b: 0.8
      }
    }
  },
  mappings: {
    properties: {
      title: {
        type: 'text',
        similarity: 'custom_bm25'
      }
    }
  }
};
```

### Understanding Score Components

```javascript
// score-components.js
class ScoreAnalyzer {
  static explainScore(explanation) {
    return {
      total: explanation.value,
      components: {
        tf: this.extractComponent(explanation, 'termFreq'),
        idf: this.extractComponent(explanation, 'idf'),
        fieldNorm: this.extractComponent(explanation, 'fieldNorm'),
        boost: this.extractComponent(explanation, 'boost')
      },
      breakdown: this.buildBreakdown(explanation)
    };
  }

  static extractComponent(explanation, component) {
    if (explanation.description.includes(component)) {
      return explanation.value;
    }

    if (explanation.details) {
      for (const detail of explanation.details) {
        const value = this.extractComponent(detail, component);
        if (value !== null) return value;
      }
    }

    return null;
  }

  static buildBreakdown(explanation, depth = 0) {
    const indent = '  '.repeat(depth);
    let output = `${indent}${explanation.value.toFixed(4)} - ${explanation.description}\n`;

    if (explanation.details) {
      for (const detail of explanation.details) {
        output += this.buildBreakdown(detail, depth + 1);
      }
    }

    return output;
  }
}

// Example score explanation
const exampleExplanation = {
  value: 2.5,
  description: 'sum of:',
  details: [
    {
      value: 1.8,
      description: 'weight(title:laptop) [BM25]',
      details: [
        {
          value: 0.5,
          description: 'idf (inverse document frequency)'
        },
        {
          value: 2.4,
          description: 'termFreq'
        },
        {
          value: 1.5,
          description: 'fieldNorm'
        }
      ]
    },
    {
      value: 0.7,
      description: 'boost'
    }
  ]
};
```

---

## Custom Scoring Functions

### Field-Level Boosting

```javascript
// field-boosting.js

// ❌ Equal weight on all fields
const equalWeightQuery = {
  multi_match: {
    query: 'gaming laptop',
    fields: ['title', 'description', 'tags']
  }
};

// ✅ Weighted fields based on importance
const weightedQuery = {
  multi_match: {
    query: 'gaming laptop',
    fields: [
      'title^5',          // Title most important (5x weight)
      'description^2',    // Description moderate (2x weight)
      'tags^1.5',        // Tags slightly boosted
      'brand^3'          // Brand important (3x weight)
    ],
    type: 'best_fields'
  }
};

// Document-level boosting
const documentBoostQuery = {
  query: {
    function_score: {
      query: {
        multi_match: {
          query: 'gaming laptop',
          fields: ['title^5', 'description^2']
        }
      },
      boost_mode: 'multiply',  // How to combine scores
      score_mode: 'sum',       // How to combine functions
      functions: [
        // Boost recent documents
        {
          gauss: {
            publishedAt: {
              origin: 'now',
              scale: '30d',
              decay: 0.5
            }
          },
          weight: 2
        },
        // Boost popular documents
        {
          field_value_factor: {
            field: 'popularity',
            factor: 1.2,
            modifier: 'log1p',
            missing: 1
          }
        },
        // Boost high-rated products
        {
          filter: {
            range: {
              rating: { gte: 4.5 }
            }
          },
          weight: 1.5
        }
      ]
    }
  }
};
```

### Dynamic Field Boosting

```javascript
// dynamic-boosting.js
class DynamicBoostCalculator {
  static calculateFieldBoosts(userContext, baseBoosts) {
    const boosts = { ...baseBoosts };

    // Adjust based on user preferences
    if (userContext.preferredBrands?.length > 0) {
      boosts.brand = (boosts.brand || 1) * 1.5;
    }

    // Adjust based on search history
    if (userContext.searchHistory?.includes('technical')) {
      boosts.technicalSpecs = (boosts.technicalSpecs || 1) * 2.0;
    }

    // Adjust based on user segment
    if (userContext.segment === 'premium') {
      boosts.premiumFeatures = (boosts.premiumFeatures || 1) * 3.0;
    }

    // Time-based adjustments
    const hour = new Date().getHours();
    if (hour >= 9 && hour <= 17) {
      // Business hours - boost professional products
      boosts.professionalCategory = (boosts.professionalCategory || 1) * 1.3;
    }

    return boosts;
  }

  static buildQuery(query, userContext) {
    const baseBoosts = {
      title: 5,
      description: 2,
      tags: 1.5
    };

    const boosts = this.calculateFieldBoosts(userContext, baseBoosts);

    return {
      multi_match: {
        query,
        fields: Object.entries(boosts).map(
          ([field, boost]) => `${field}^${boost}`
        )
      }
    };
  }
}

// Usage
const userContext = {
  preferredBrands: ['Apple', 'Dell'],
  searchHistory: ['technical specs', 'performance'],
  segment: 'premium'
};

const query = DynamicBoostCalculator.buildQuery('laptop', userContext);
```

---

## Boost Factors

### Time-Based Boosting (Decay Functions)

```javascript
// decay-functions.js

// Linear decay
const linearDecay = {
  function_score: {
    query: { match: { title: 'news' } },
    functions: [
      {
        linear: {
          publishedAt: {
            origin: 'now',
            scale: '7d',    // Half-life of 7 days
            offset: '1d',   // No decay for first day
            decay: 0.5      // Score at scale distance
          }
        }
      }
    ]
  }
};

// Exponential decay (faster drop-off)
const expDecay = {
  function_score: {
    query: { match: { title: 'news' } },
    functions: [
      {
        exp: {
          publishedAt: {
            origin: 'now',
            scale: '7d',
            decay: 0.5
          }
        }
      }
    ]
  }
};

// Gaussian decay (bell curve)
const gaussDecay = {
  function_score: {
    query: { match: { title: 'news' } },
    functions: [
      {
        gauss: {
          publishedAt: {
            origin: 'now',
            scale: '7d',
            decay: 0.5
          }
        }
      }
    ]
  }
};

// Comparison of decay functions
const decayComparison = {
  linear: {
    description: 'Steady, predictable decay',
    useCase: 'General time-sensitive content',
    formula: 'decay = 1 - (distance / scale)'
  },
  exponential: {
    description: 'Fast initial decay, then slows',
    useCase: 'Highly time-sensitive content (news, events)',
    formula: 'decay = e^(-distance / scale)'
  },
  gaussian: {
    description: 'Bell curve, sharp drop after scale',
    useCase: 'Time-windowed relevance (seasonal products)',
    formula: 'decay = e^(-0.5 × (distance / scale)²)'
  }
};
```

### Popularity Boosting

```javascript
// popularity-boosting.js
const PopularityBoosting = {
  // Field value factor
  fieldValueFactor: {
    function_score: {
      query: { match_all: {} },
      functions: [
        {
          field_value_factor: {
            field: 'viewCount',
            factor: 1.2,
            modifier: 'log1p',    // log(1 + value)
            missing: 1
          }
        }
      ]
    }
  },

  // Available modifiers
  modifiers: {
    none: 'value',
    log: 'log(value)',
    log1p: 'log(1 + value)',      // Recommended for counts
    log2p: 'log(2 + value)',
    ln: 'ln(value)',
    ln1p: 'ln(1 + value)',
    ln2p: 'ln(2 + value)',
    square: 'value²',
    sqrt: '√value',
    reciprocal: '1/value'
  },

  // Combined popularity signals
  combinedPopularity: {
    function_score: {
      query: { match: { title: 'laptop' } },
      score_mode: 'sum',
      boost_mode: 'multiply',
      functions: [
        // Views
        {
          field_value_factor: {
            field: 'viewCount',
            factor: 0.1,
            modifier: 'log1p'
          },
          weight: 1.0
        },
        // Sales
        {
          field_value_factor: {
            field: 'salesCount',
            factor: 0.5,
            modifier: 'log1p'
          },
          weight: 2.0  // Sales more important than views
        },
        // Rating
        {
          field_value_factor: {
            field: 'averageRating',
            factor: 1.0,
            modifier: 'none'
          },
          weight: 1.5
        },
        // Review count
        {
          field_value_factor: {
            field: 'reviewCount',
            factor: 0.2,
            modifier: 'log1p'
          },
          weight: 1.2
        }
      ]
    }
  }
};
```

### Geographical Proximity Boosting

```javascript
// geo-boosting.js
const GeographicalBoosting = {
  // Distance-based decay
  distanceDecay: {
    function_score: {
      query: { match: { type: 'restaurant' } },
      functions: [
        {
          gauss: {
            location: {
              origin: { lat: 40.7128, lon: -74.0060 },  // User location
              scale: '5km',     // Distance for 0.5 score
              offset: '1km',    // No decay within 1km
              decay: 0.5
            }
          },
          weight: 3.0  // High weight for proximity
        }
      ]
    }
  },

  // Discrete distance tiers
  distanceTiers: {
    function_score: {
      query: { match: { type: 'restaurant' } },
      functions: [
        {
          filter: {
            geo_distance: {
              distance: '1km',
              location: { lat: 40.7128, lon: -74.0060 }
            }
          },
          weight: 5.0  // Very close
        },
        {
          filter: {
            geo_distance: {
              distance: '5km',
              location: { lat: 40.7128, lon: -74.0060 }
            }
          },
          weight: 3.0  // Near
        },
        {
          filter: {
            geo_distance: {
              distance: '10km',
              location: { lat: 40.7128, lon: -74.0060 }
            }
          },
          weight: 1.5  // Far
        }
      ],
      score_mode: 'first',  // Use first matching function
      boost_mode: 'multiply'
    }
  }
};
```

---

## Function Score Queries

### Score Modes

```javascript
// score-modes.js
const ScoreModes = {
  // Multiply all function scores
  multiply: {
    score_mode: 'multiply',
    description: 'score = func1 × func2 × func3',
    useCase: 'When all factors must be high',
    example: {
      function_score: {
        query: { match: { title: 'laptop' } },
        score_mode: 'multiply',
        functions: [
          { field_value_factor: { field: 'popularity', modifier: 'log1p' } },
          { gauss: { publishedAt: { origin: 'now', scale: '30d' } } }
        ]
      }
    }
  },

  // Sum all function scores
  sum: {
    score_mode: 'sum',
    description: 'score = func1 + func2 + func3',
    useCase: 'Accumulating multiple positive signals',
    example: {
      function_score: {
        query: { match: { title: 'laptop' } },
        score_mode: 'sum',
        functions: [
          { weight: 2.0, filter: { term: { featured: true } } },
          { weight: 1.5, filter: { range: { rating: { gte: 4.0 } } } },
          { weight: 1.0, filter: { term: { inStock: true } } }
        ]
      }
    }
  },

  // Average of function scores
  avg: {
    score_mode: 'avg',
    description: 'score = (func1 + func2 + func3) / 3',
    useCase: 'Balanced contribution from all functions',
    example: {
      function_score: {
        query: { match: { title: 'laptop' } },
        score_mode: 'avg',
        functions: [
          { field_value_factor: { field: 'viewCount', modifier: 'log1p' } },
          { field_value_factor: { field: 'salesCount', modifier: 'log1p' } },
          { field_value_factor: { field: 'rating' } }
        ]
      }
    }
  },

  // Use first matching function
  first: {
    score_mode: 'first',
    description: 'Use first function with matching filter',
    useCase: 'Tiered scoring with fallbacks',
    example: {
      function_score: {
        query: { match: { title: 'laptop' } },
        score_mode: 'first',
        functions: [
          { weight: 5.0, filter: { term: { tier: 'premium' } } },
          { weight: 3.0, filter: { term: { tier: 'standard' } } },
          { weight: 1.0 }  // Default
        ]
      }
    }
  },

  // Maximum of function scores
  max: {
    score_mode: 'max',
    description: 'score = max(func1, func2, func3)',
    useCase: 'Take strongest signal',
    example: {
      function_score: {
        query: { match: { title: 'laptop' } },
        score_mode: 'max',
        functions: [
          { field_value_factor: { field: 'expertRating' } },
          { field_value_factor: { field: 'userRating' } },
          { field_value_factor: { field: 'criticsRating' } }
        ]
      }
    }
  },

  // Minimum of function scores
  min: {
    score_mode: 'min',
    description: 'score = min(func1, func2, func3)',
    useCase: 'All factors must meet threshold',
    example: {
      function_score: {
        query: { match: { title: 'laptop' } },
        score_mode: 'min',
        functions: [
          { field_value_factor: { field: 'quality' } },
          { field_value_factor: { field: 'availability' } },
          { field_value_factor: { field: 'customerSatisfaction' } }
        ]
      }
    }
  }
};
```

### Boost Modes

```javascript
// boost-modes.js
const BoostModes = {
  // Multiply query score by function score
  multiply: {
    boost_mode: 'multiply',
    formula: 'final_score = query_score × function_score',
    useCase: 'Default - balanced combination',
    example: 'Query: 10, Function: 2 → Final: 20'
  },

  // Replace query score with function score
  replace: {
    boost_mode: 'replace',
    formula: 'final_score = function_score',
    useCase: 'Custom scoring only, ignore text relevance',
    example: 'Query: 10, Function: 2 → Final: 2'
  },

  // Sum query and function scores
  sum: {
    boost_mode: 'sum',
    formula: 'final_score = query_score + function_score',
    useCase: 'Additive signals',
    example: 'Query: 10, Function: 2 → Final: 12'
  },

  // Average of query and function scores
  avg: {
    boost_mode: 'avg',
    formula: 'final_score = (query_score + function_score) / 2',
    useCase: 'Equal weight to text and custom scoring',
    example: 'Query: 10, Function: 2 → Final: 6'
  },

  // Maximum of query and function scores
  max: {
    boost_mode: 'max',
    formula: 'final_score = max(query_score, function_score)',
    useCase: 'Take best of text or custom score',
    example: 'Query: 10, Function: 2 → Final: 10'
  },

  // Minimum of query and function scores
  min: {
    boost_mode: 'min',
    formula: 'final_score = min(query_score, function_score)',
    useCase: 'Both must score well',
    example: 'Query: 10, Function: 2 → Final: 2'
  }
};
```

### Complex Scoring Example

```javascript
// complex-scoring.js
const ComplexScoringExample = {
  function_score: {
    // Base text relevance query
    query: {
      bool: {
        must: [
          {
            multi_match: {
              query: 'gaming laptop',
              fields: ['title^5', 'description^2', 'tags^1.5']
            }
          }
        ],
        filter: [
          { term: { status: 'active' } },
          { range: { price: { gte: 500, lte: 3000 } } }
        ]
      }
    },

    // Custom scoring functions
    functions: [
      // 1. Recency boost (30% weight)
      {
        gauss: {
          createdAt: {
            origin: 'now',
            scale: '30d',
            offset: '7d',
            decay: 0.5
          }
        },
        weight: 1.5
      },

      // 2. Popularity boost (40% weight)
      {
        field_value_factor: {
          field: 'viewCount',
          factor: 0.1,
          modifier: 'log1p',
          missing: 1
        },
        weight: 2.0
      },

      // 3. Quality boost (30% weight)
      {
        script_score: {
          script: {
            source: `
              double rating = doc['rating'].value;
              double reviewCount = doc['reviewCount'].value;
              // Wilson score interval
              double confidence = 0.95;
              double z = 1.96;  // 95% confidence
              double phat = rating / 5.0;
              double n = Math.max(reviewCount, 1);
              return (phat + z*z/(2*n) - z * Math.sqrt((phat*(1-phat)+z*z/(4*n))/n))/(1+z*z/n);
            `
          }
        },
        weight: 1.5
      },

      // 4. Stock status boost
      {
        filter: { term: { inStock: true } },
        weight: 1.3
      },

      // 5. Featured products boost
      {
        filter: { term: { featured: true } },
        weight: 1.8
      },

      // 6. Brand preference boost
      {
        filter: {
          terms: {
            brand: ['Asus', 'MSI', 'Razer']  // Gaming brands
          }
        },
        weight: 1.4
      }
    ],

    // How to combine function scores
    score_mode: 'sum',

    // How to combine with query score
    boost_mode: 'multiply',

    // Minimum score threshold
    min_score: 1.0,

    // Maximum boost multiplier
    max_boost: 5.0
  }
};
```

---

## ML-Based Scoring

### Feature Extraction

```javascript
// feature-extraction.js
class FeatureExtractor {
  static extractFeatures(document, query, context) {
    return {
      // Text relevance features
      textRelevance: {
        titleMatch: this.calculateTitleMatch(document.title, query),
        descriptionMatch: this.calculateDescriptionMatch(document.description, query),
        exactMatch: this.hasExactMatch(document, query),
        termCoverage: this.calculateTermCoverage(document, query),
        termProximity: this.calculateTermProximity(document, query)
      },

      // Document quality features
      quality: {
        rating: document.rating || 0,
        reviewCount: document.reviewCount || 0,
        wilsonScore: this.calculateWilsonScore(document.rating, document.reviewCount),
        completeness: this.calculateCompleteness(document)
      },

      // Popularity features
      popularity: {
        viewCount: Math.log1p(document.viewCount || 0),
        salesCount: Math.log1p(document.salesCount || 0),
        shareCount: Math.log1p(document.shareCount || 0),
        clickThroughRate: document.ctr || 0
      },

      // Recency features
      recency: {
        ageInDays: this.calculateAgeInDays(document.createdAt),
        decayScore: this.calculateDecayScore(document.createdAt),
        isRecent: this.calculateAgeInDays(document.createdAt) < 30
      },

      // Price features
      price: {
        value: document.price || 0,
        isOnSale: document.salePrice < document.price,
        discountPercent: this.calculateDiscount(document),
        priceRange: this.categorizePriceRange(document.price)
      },

      // User context features
      userContext: {
        hasViewed: context.viewedProducts?.includes(document.id) || false,
        hasLiked: context.likedProducts?.includes(document.id) || false,
        matchesPreferences: this.matchesUserPreferences(document, context),
        userSegment: context.segment || 'default'
      },

      // Categorical features
      categorical: {
        inStock: document.inStock ? 1 : 0,
        featured: document.featured ? 1 : 0,
        hasImages: (document.images?.length || 0) > 0 ? 1 : 0,
        hasVideo: document.hasVideo ? 1 : 0,
        brand: document.brand || 'unknown',
        category: document.category || 'uncategorized'
      }
    };
  }

  static calculateTitleMatch(title, query) {
    const titleLower = title.toLowerCase();
    const queryTerms = query.toLowerCase().split(/\s+/);
    const matches = queryTerms.filter(term => titleLower.includes(term)).length;
    return matches / queryTerms.length;
  }

  static calculateDescriptionMatch(description, query) {
    const descLower = description.toLowerCase();
    const queryTerms = query.toLowerCase().split(/\s+/);
    const matches = queryTerms.filter(term => descLower.includes(term)).length;
    return matches / queryTerms.length;
  }

  static hasExactMatch(document, query) {
    const text = `${document.title} ${document.description}`.toLowerCase();
    return text.includes(query.toLowerCase()) ? 1 : 0;
  }

  static calculateTermCoverage(document, query) {
    const text = `${document.title} ${document.description}`.toLowerCase();
    const queryTerms = query.toLowerCase().split(/\s+/);
    const uniqueTerms = new Set(queryTerms);
    const matchedTerms = new Set();

    for (const term of uniqueTerms) {
      if (text.includes(term)) {
        matchedTerms.add(term);
      }
    }

    return matchedTerms.size / uniqueTerms.size;
  }

  static calculateTermProximity(document, query) {
    const text = document.title.toLowerCase();
    const queryTerms = query.toLowerCase().split(/\s+/);

    if (queryTerms.length < 2) return 1;

    const positions = queryTerms.map(term => text.indexOf(term));
    const validPositions = positions.filter(pos => pos >= 0);

    if (validPositions.length < 2) return 0;

    const distances = [];
    for (let i = 1; i < validPositions.length; i++) {
      distances.push(Math.abs(validPositions[i] - validPositions[i - 1]));
    }

    const avgDistance = distances.reduce((sum, d) => sum + d, 0) / distances.length;
    return 1 / (1 + avgDistance);
  }

  static calculateWilsonScore(rating, reviewCount, confidence = 0.95) {
    if (reviewCount === 0) return 0;

    const z = 1.96;  // 95% confidence
    const phat = rating / 5.0;
    const n = reviewCount;

    return (phat + z * z / (2 * n) - z * Math.sqrt((phat * (1 - phat) + z * z / (4 * n)) / n)) /
           (1 + z * z / n);
  }

  static calculateCompleteness(document) {
    const fields = ['title', 'description', 'images', 'price', 'brand', 'category'];
    const completed = fields.filter(field => {
      const value = document[field];
      return value !== undefined && value !== null &&
             (typeof value !== 'string' || value.length > 0) &&
             (!Array.isArray(value) || value.length > 0);
    }).length;

    return completed / fields.length;
  }

  static calculateAgeInDays(createdAt) {
    const now = Date.now();
    const created = new Date(createdAt).getTime();
    return (now - created) / (1000 * 60 * 60 * 24);
  }

  static calculateDecayScore(createdAt, halfLife = 30) {
    const ageInDays = this.calculateAgeInDays(createdAt);
    return Math.exp(-Math.log(2) * ageInDays / halfLife);
  }

  static calculateDiscount(document) {
    if (!document.salePrice || !document.price) return 0;
    return ((document.price - document.salePrice) / document.price) * 100;
  }

  static categorizePriceRange(price) {
    if (price < 100) return 'budget';
    if (price < 500) return 'mid';
    if (price < 1000) return 'high';
    return 'premium';
  }

  static matchesUserPreferences(document, context) {
    if (!context.preferences) return 0;

    let matches = 0;
    let total = 0;

    if (context.preferences.brands) {
      total++;
      if (context.preferences.brands.includes(document.brand)) matches++;
    }

    if (context.preferences.categories) {
      total++;
      if (context.preferences.categories.includes(document.category)) matches++;
    }

    if (context.preferences.priceRange) {
      total++;
      const range = this.categorizePriceRange(document.price);
      if (range === context.preferences.priceRange) matches++;
    }

    return total > 0 ? matches / total : 0;
  }
}
```

### ML Model Integration

```javascript
// ml-scoring.js
const MLScoring = {
  // Script-based ML scoring
  scriptScore: {
    query: {
      script_score: {
        query: { match: { title: 'laptop' } },
        script: {
          source: `
            // Extract features
            double titleMatch = params.titleMatch;
            double popularity = Math.log1p(doc['viewCount'].value);
            double rating = doc['rating'].value / 5.0;
            double recency = Math.exp(-doc['ageInDays'].value / 30.0);

            // ML model weights (from trained model)
            double[] weights = params.weights;

            // Feature vector
            double[] features = new double[]{
              titleMatch,
              popularity,
              rating,
              recency
            };

            // Linear combination
            double score = 0.0;
            for (int i = 0; i < features.length; i++) {
              score += features[i] * weights[i];
            }

            return score;
          `,
          params: {
            titleMatch: 0.8,
            weights: [2.5, 1.2, 1.8, 1.5]  // Trained weights
          }
        }
      }
    }
  },

  // External ML model
  externalModel: async (client, documents, query, context) => {
    // Extract features for all documents
    const features = documents.map(doc =>
      FeatureExtractor.extractFeatures(doc, query, context)
    );

    // Call ML model API
    const response = await fetch('https://ml-api.example.com/score', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({
        features,
        model: 'ranking_model_v3'
      })
    });

    const scores = await response.json();

    // Combine with documents
    return documents.map((doc, i) => ({
      ...doc,
      mlScore: scores[i],
      combinedScore: doc._score * scores[i]
    }));
  }
};
```

---

## Learning to Rank

### LTR Implementation

```javascript
// learning-to-rank.js
class LearningToRank {
  constructor(model) {
    this.model = model;
  }

  async rankDocuments(documents, query, context) {
    // Extract features for each document
    const documentFeatures = documents.map(doc => ({
      document: doc,
      features: FeatureExtractor.extractFeatures(doc, query, context)
    }));

    // Score each document using the model
    const scored = documentFeatures.map(({ document, features }) => ({
      document,
      score: this.scoreDocument(features)
    }));

    // Sort by score
    scored.sort((a, b) => b.score - a.score);

    return scored.map(({ document, score }) => ({
      ...document,
      _ltrScore: score
    }));
  }

  scoreDocument(features) {
    // Flatten feature object
    const featureVector = this.flattenFeatures(features);

    // Apply model
    return this.model.predict(featureVector);
  }

  flattenFeatures(features) {
    const flat = [];

    // Text relevance
    flat.push(features.textRelevance.titleMatch);
    flat.push(features.textRelevance.descriptionMatch);
    flat.push(features.textRelevance.exactMatch);
    flat.push(features.textRelevance.termCoverage);
    flat.push(features.textRelevance.termProximity);

    // Quality
    flat.push(features.quality.rating / 5.0);
    flat.push(Math.log1p(features.quality.reviewCount));
    flat.push(features.quality.wilsonScore);
    flat.push(features.quality.completeness);

    // Popularity
    flat.push(features.popularity.viewCount);
    flat.push(features.popularity.salesCount);
    flat.push(features.popularity.shareCount);
    flat.push(features.popularity.clickThroughRate);

    // Recency
    flat.push(Math.log1p(features.recency.ageInDays));
    flat.push(features.recency.decayScore);
    flat.push(features.recency.isRecent ? 1 : 0);

    // Price
    flat.push(Math.log1p(features.price.value));
    flat.push(features.price.isOnSale ? 1 : 0);
    flat.push(features.price.discountPercent / 100);

    // User context
    flat.push(features.userContext.hasViewed ? 1 : 0);
    flat.push(features.userContext.hasLiked ? 1 : 0);
    flat.push(features.userContext.matchesPreferences);

    // Categorical
    flat.push(features.categorical.inStock);
    flat.push(features.categorical.featured);
    flat.push(features.categorical.hasImages);
    flat.push(features.categorical.hasVideo);

    return flat;
  }
}

// Linear model
class LinearRankingModel {
  constructor(weights) {
    this.weights = weights;
  }

  predict(features) {
    let score = 0;
    for (let i = 0; i < features.length; i++) {
      score += features[i] * (this.weights[i] || 0);
    }
    return score;
  }
}

// Example trained weights
const trainedWeights = [
  2.5,  // titleMatch
  1.8,  // descriptionMatch
  3.0,  // exactMatch
  1.5,  // termCoverage
  1.2,  // termProximity
  2.0,  // rating
  1.5,  // reviewCount (log)
  2.2,  // wilsonScore
  1.0,  // completeness
  1.3,  // viewCount (log)
  1.8,  // salesCount (log)
  0.8,  // shareCount (log)
  1.5,  // CTR
  -0.5, // ageInDays (log) - negative weight for older content
  1.7,  // decayScore
  1.3,  // isRecent
  -0.3, // price (log) - slight preference for lower prices
  1.2,  // isOnSale
  1.1,  // discountPercent
  1.5,  // hasViewed
  2.0,  // hasLiked
  1.8,  // matchesPreferences
  1.4,  // inStock
  1.6,  // featured
  0.5,  // hasImages
  0.7   // hasVideo
];

// Usage
const model = new LinearRankingModel(trainedWeights);
const ltr = new LearningToRank(model);

const rankedResults = await ltr.rankDocuments(
  searchResults,
  'gaming laptop',
  userContext
);
```

---

## Performance Benchmarks

### Scoring Performance

```javascript
const scoringPerformance = {
  baseline: {
    method: 'Default BM25',
    avgQueryTime: '45ms',
    relevanceScore: 0.65,
    ctr: '2.3%'
  },

  fieldBoosting: {
    method: 'Field-level boosting',
    avgQueryTime: '48ms',
    relevanceScore: 0.72,
    ctr: '3.1%',
    improvement: '+35% CTR'
  },

  functionScore: {
    method: 'Function score (3 functions)',
    avgQueryTime: '68ms',
    relevanceScore: 0.78,
    ctr: '3.8%',
    improvement: '+65% CTR'
  },

  complexScoring: {
    method: 'Complex function score (6+ functions)',
    avgQueryTime: '125ms',
    relevanceScore: 0.82,
    ctr: '4.5%',
    improvement: '+96% CTR'
  },

  mlScoring: {
    method: 'ML-based scoring',
    avgQueryTime: '95ms',
    relevanceScore: 0.85,
    ctr: '5.2%',
    improvement: '+126% CTR'
  },

  ltr: {
    method: 'Learning to Rank',
    avgQueryTime: '110ms',
    relevanceScore: 0.88,
    ctr: '5.8%',
    improvement: '+152% CTR'
  }
};
```

---

## Best Practices

### Scoring Best Practices

```javascript
const scoringBestPractices = [
  // Design
  '✓ Start simple, add complexity incrementally',
  '✓ Profile scoring performance regularly',
  '✓ Use filter context for non-scoring filters',
  '✓ Normalize features to similar scales',
  '✓ Use logarithmic transformations for counts',

  // Functions
  '✓ Limit number of scoring functions (< 10)',
  '✓ Use appropriate decay functions for time',
  '✓ Weight functions based on business importance',
  '✓ Cache expensive computations',
  '✓ Use field_value_factor over script_score when possible',

  // Testing
  '✓ A/B test scoring changes',
  '✓ Monitor key metrics (CTR, conversion, engagement)',
  '✓ Collect user feedback',
  '✓ Measure relevance with offline metrics',
  '✓ Test on representative queries',

  // ML
  '✓ Extract meaningful features',
  '✓ Use proper train/test splits',
  '✓ Regularize models to prevent overfitting',
  '✓ Retrain models regularly with new data',
  '✓ Monitor model performance degradation',

  // Performance
  '✓ Avoid script_score for high-traffic queries',
  '✓ Pre-compute expensive features at index time',
  '✓ Use doc_values for scoring fields',
  '✓ Cache ML model predictions',
  '✓ Set reasonable timeouts'
];
```

---

## A/B Testing and Optimization

### A/B Testing Framework

```javascript
// ab-testing.js
class ScoringABTest {
  constructor(variants) {
    this.variants = variants;
    this.results = {};
  }

  assignVariant(userId) {
    // Consistent variant assignment based on user ID
    const hash = this.hashUserId(userId);
    const index = hash % this.variants.length;
    return this.variants[index];
  }

  async search(client, index, query, userId, context) {
    const variant = this.assignVariant(userId);

    // Build query with variant's scoring strategy
    const scoredQuery = this.applyScoring(query, variant);

    const start = Date.now();
    const results = await client.search({ index, body: scoredQuery });
    const duration = Date.now() - start;

    // Track metrics
    this.trackMetrics(variant.name, {
      duration,
      hitCount: results.hits.total.value,
      userId,
      query: query.query
    });

    return {
      ...results,
      _variant: variant.name
    };
  }

  applyScoring(query, variant) {
    if (variant.type === 'baseline') {
      return query;
    }

    if (variant.type === 'function_score') {
      return {
        function_score: {
          query,
          functions: variant.functions,
          score_mode: variant.scoreMode,
          boost_mode: variant.boostMode
        }
      };
    }

    // Add other variant types as needed
    return query;
  }

  trackMetrics(variantName, metrics) {
    if (!this.results[variantName]) {
      this.results[variantName] = {
        queries: 0,
        totalDuration: 0,
        clicks: 0,
        conversions: 0
      };
    }

    this.results[variantName].queries++;
    this.results[variantName].totalDuration += metrics.duration;
  }

  trackClick(variantName, position) {
    if (this.results[variantName]) {
      this.results[variantName].clicks++;
    }
  }

  trackConversion(variantName) {
    if (this.results[variantName]) {
      this.results[variantName].conversions++;
    }
  }

  getResults() {
    const results = {};

    for (const [variant, stats] of Object.entries(this.results)) {
      results[variant] = {
        queries: stats.queries,
        avgDuration: (stats.totalDuration / stats.queries).toFixed(2) + 'ms',
        ctr: ((stats.clicks / stats.queries) * 100).toFixed(2) + '%',
        conversionRate: ((stats.conversions / stats.queries) * 100).toFixed(2) + '%'
      };
    }

    return results;
  }

  hashUserId(userId) {
    let hash = 0;
    for (let i = 0; i < userId.length; i++) {
      const char = userId.charCodeAt(i);
      hash = ((hash << 5) - hash) + char;
      hash = hash & hash;
    }
    return Math.abs(hash);
  }
}

// Usage
const abTest = new ScoringABTest([
  {
    name: 'baseline',
    type: 'baseline'
  },
  {
    name: 'with_popularity',
    type: 'function_score',
    functions: [
      {
        field_value_factor: {
          field: 'viewCount',
          modifier: 'log1p',
          factor: 0.1
        }
      }
    ],
    scoreMode: 'sum',
    boostMode: 'multiply'
  },
  {
    name: 'with_recency_and_popularity',
    type: 'function_score',
    functions: [
      {
        gauss: {
          createdAt: {
            origin: 'now',
            scale: '30d',
            decay: 0.5
          }
        },
        weight: 1.5
      },
      {
        field_value_factor: {
          field: 'viewCount',
          modifier: 'log1p',
          factor: 0.1
        },
        weight: 1.2
      }
    ],
    scoreMode: 'sum',
    boostMode: 'multiply'
  }
]);

// Run search with A/B test
const results = await abTest.search(client, 'products', query, userId, context);

// After some time, get results
const testResults = abTest.getResults();
console.log('A/B Test Results:', testResults);
```

---

**Previous**: [Query Optimization](./query-optimization.md) | **Next**: [Faceted Search](./faceted-search.md)
