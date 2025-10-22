# Custom Events

Track custom events and user interactions to gain deeper insights into search behavior and application usage.

## Event Tracking API

The Event Tracking API allows you to send custom events to the analytics platform for analysis and reporting.

### Initialize Event Tracking

```javascript
import { EventTracker } from '@yoursearch/analytics';

const tracker = new EventTracker({
  apiKey: process.env.ANALYTICS_API_KEY,
  environment: 'production', // production, staging, development
  options: {
    batchSize: 10, // Number of events to batch before sending
    flushInterval: 5000, // Flush interval in milliseconds
    enableDebug: false, // Enable debug logging
    anonymizeIp: true // Anonymize IP addresses for privacy
  }
});
```

### Basic Event Tracking

```javascript
// Track a simple event
await tracker.track({
  event: 'custom_event',
  userId: 'user_123',
  properties: {
    category: 'search',
    action: 'filter_applied',
    label: 'price_range'
  }
});

// Track with timestamp
await tracker.track({
  event: 'custom_event',
  userId: 'user_123',
  timestamp: Date.now(),
  properties: {
    source: 'mobile_app',
    version: '2.1.0'
  }
});

// Track anonymous event (no userId)
await tracker.track({
  event: 'page_view',
  anonymousId: 'anon_xyz789',
  properties: {
    page: '/search',
    referrer: 'google.com'
  }
});
```

### Event Properties

Standard properties for all events:

| Property | Type | Required | Description |
|----------|------|----------|-------------|
| event | string | Yes | Event name |
| userId | string | No* | User identifier |
| anonymousId | string | No* | Anonymous user identifier |
| timestamp | number | No | Event timestamp (defaults to now) |
| properties | object | No | Custom event properties |
| context | object | No | Additional context (device, location, etc.) |

*Either userId or anonymousId must be provided.

## Event Types

### 1. Search Events

Track search interactions:

```javascript
// Search performed
await tracker.track({
  event: 'search_performed',
  userId: 'user_123',
  properties: {
    query: 'wireless headphones',
    filters: {
      category: 'electronics',
      price_range: '50-100'
    },
    resultCount: 45,
    responseTime: 234, // milliseconds
    searchType: 'main_search', // main_search, autocomplete, voice
    corrections: {
      original: 'wireless hedphones',
      corrected: 'wireless headphones',
      applied: true
    }
  }
});

// Search refinement
await tracker.track({
  event: 'search_refined',
  userId: 'user_123',
  properties: {
    originalQuery: 'headphones',
    refinedQuery: 'wireless headphones',
    refinementType: 'expansion', // expansion, restriction, correction
    resultCountBefore: 1234,
    resultCountAfter: 45
  }
});

// Zero results
await tracker.track({
  event: 'search_zero_results',
  userId: 'user_123',
  properties: {
    query: 'bluetooth speakers waterproof',
    suggestedQueries: [
      'bluetooth speakers',
      'waterproof speakers'
    ],
    didSuggestCorrection: true,
    correctionShown: 'Did you mean: bluetooth speaker waterproof?'
  }
});

// Autocomplete interaction
await tracker.track({
  event: 'autocomplete_used',
  userId: 'user_123',
  properties: {
    partialQuery: 'wirele',
    selectedSuggestion: 'wireless headphones',
    suggestionPosition: 2,
    totalSuggestions: 8,
    timeToSelect: 1234 // milliseconds
  }
});

// Voice search
await tracker.track({
  event: 'voice_search_performed',
  userId: 'user_123',
  properties: {
    transcription: 'wireless headphones',
    confidence: 0.95,
    language: 'en-US',
    duration: 2.3 // seconds
  }
});
```

### 2. Click Events

Track user clicks on search results:

```javascript
// Result clicked
await tracker.track({
  event: 'result_clicked',
  userId: 'user_123',
  properties: {
    query: 'wireless headphones',
    resultId: 'prod_456',
    position: 3, // Position in search results
    resultType: 'product', // product, content, category
    title: 'Sony WH-1000XM5 Wireless Headphones',
    price: 399.99,
    clickedFrom: 'search_results', // search_results, autocomplete, recommendations
    timestamp: Date.now()
  }
});

// Quick view clicked
await tracker.track({
  event: 'quick_view_opened',
  userId: 'user_123',
  properties: {
    query: 'wireless headphones',
    resultId: 'prod_456',
    position: 3,
    timeOnSearchPage: 15.5 // seconds before clicking
  }
});

// Filter clicked
await tracker.track({
  event: 'filter_applied',
  userId: 'user_123',
  properties: {
    query: 'headphones',
    filterType: 'price',
    filterValue: '50-100',
    resultCountBefore: 234,
    resultCountAfter: 45,
    totalActiveFilters: 2
  }
});

// Sort changed
await tracker.track({
  event: 'sort_changed',
  userId: 'user_123',
  properties: {
    query: 'wireless headphones',
    previousSort: 'relevance',
    newSort: 'price_low_to_high',
    resultCount: 45
  }
});

// Pagination
await tracker.track({
  event: 'page_viewed',
  userId: 'user_123',
  properties: {
    query: 'wireless headphones',
    page: 2,
    resultsPerPage: 24,
    totalResults: 145
  }
});
```

### 3. Conversion Events

Track conversion-related events:

```javascript
// Add to cart from search
await tracker.track({
  event: 'product_added_to_cart',
  userId: 'user_123',
  properties: {
    query: 'wireless headphones',
    productId: 'prod_456',
    productName: 'Sony WH-1000XM5',
    price: 399.99,
    quantity: 1,
    position: 3,
    source: 'search_results',
    timeFromSearch: 23.5 // seconds from search to add
  }
});

// Remove from cart
await tracker.track({
  event: 'product_removed_from_cart',
  userId: 'user_123',
  properties: {
    productId: 'prod_456',
    productName: 'Sony WH-1000XM5',
    price: 399.99,
    quantity: 1,
    reason: 'changed_mind' // changed_mind, found_better, too_expensive
  }
});

// Checkout started
await tracker.track({
  event: 'checkout_started',
  userId: 'user_123',
  properties: {
    cartValue: 549.98,
    itemCount: 2,
    searchProducts: [
      { productId: 'prod_456', query: 'wireless headphones' },
      { productId: 'prod_789', query: 'phone case' }
    ]
  }
});

// Purchase completed
await tracker.track({
  event: 'purchase_completed',
  userId: 'user_123',
  properties: {
    orderId: 'order_abc123',
    revenue: 549.98,
    tax: 44.00,
    shipping: 0.00,
    total: 593.98,
    currency: 'USD',
    products: [
      {
        productId: 'prod_456',
        name: 'Sony WH-1000XM5',
        price: 399.99,
        quantity: 1,
        searchQuery: 'wireless headphones',
        position: 3
      },
      {
        productId: 'prod_789',
        name: 'iPhone Case',
        price: 149.99,
        quantity: 1,
        searchQuery: 'phone case',
        position: 1
      }
    ],
    paymentMethod: 'credit_card',
    timeFromFirstSearch: 456 // seconds
  }
});

// Wishlist interaction
await tracker.track({
  event: 'product_added_to_wishlist',
  userId: 'user_123',
  properties: {
    query: 'wireless headphones',
    productId: 'prod_456',
    productName: 'Sony WH-1000XM5',
    price: 399.99,
    position: 3
  }
});
```

### 4. Custom Events

Track application-specific events:

```javascript
// Custom engagement event
await tracker.track({
  event: 'product_comparison_started',
  userId: 'user_123',
  properties: {
    query: 'wireless headphones',
    products: ['prod_456', 'prod_789', 'prod_012'],
    comparisonAttributes: ['price', 'rating', 'features']
  }
});

// User preference saved
await tracker.track({
  event: 'search_preference_saved',
  userId: 'user_123',
  properties: {
    preferenceType: 'default_filters',
    filters: {
      category: 'electronics',
      shipping: 'prime_only',
      rating: 4
    }
  }
});

// Share action
await tracker.track({
  event: 'search_results_shared',
  userId: 'user_123',
  properties: {
    query: 'wireless headphones',
    shareMethod: 'email', // email, social, link
    resultCount: 45
  }
});

// Feedback submitted
await tracker.track({
  event: 'search_feedback_submitted',
  userId: 'user_123',
  properties: {
    query: 'wireless headphones',
    feedbackType: 'poor_results', // poor_results, helpful_results, bug_report
    rating: 2,
    comment: 'Results not relevant to my needs',
    resultCount: 45
  }
});

// Feature usage
await tracker.track({
  event: 'feature_used',
  userId: 'user_123',
  properties: {
    feature: 'advanced_search',
    context: 'from_main_search',
    fields: ['title', 'description', 'tags'],
    operators: ['AND', 'OR', 'NOT']
  }
});
```

## Analytics API Usage

### Query Analytics Data

Retrieve analytics data programmatically:

```javascript
import { AnalyticsClient } from '@yoursearch/analytics';

const analytics = new AnalyticsClient({
  apiKey: process.env.ANALYTICS_API_KEY
});

// Get events by type
const events = await analytics.getEvents({
  eventType: 'search_performed',
  startDate: '2024-01-01',
  endDate: '2024-01-31',
  filters: {
    userId: 'user_123'
  },
  limit: 100,
  offset: 0
});

console.log(events);
// {
//   total: 245,
//   events: [
//     {
//       id: 'evt_abc123',
//       event: 'search_performed',
//       userId: 'user_123',
//       timestamp: 1704067200000,
//       properties: { ... }
//     },
//     ...
//   ],
//   hasMore: true
// }
```

### Aggregate Event Data

```javascript
// Count events by type
const counts = await analytics.aggregateEvents({
  metrics: ['count'],
  groupBy: ['event'],
  startDate: '2024-01-01',
  endDate: '2024-01-31'
});

console.log(counts);
// [
//   { event: 'search_performed', count: 12450 },
//   { event: 'result_clicked', count: 8923 },
//   { event: 'product_added_to_cart', count: 2134 },
//   { event: 'purchase_completed', count: 1567 }
// ]

// Calculate conversion funnel
const funnel = await analytics.getFunnel({
  steps: [
    { event: 'search_performed' },
    { event: 'result_clicked' },
    { event: 'product_added_to_cart' },
    { event: 'checkout_started' },
    { event: 'purchase_completed' }
  ],
  startDate: '2024-01-01',
  endDate: '2024-01-31',
  conversionWindow: 24 // hours
});

console.log(funnel);
// {
//   steps: [
//     { event: 'search_performed', count: 12450, percentage: 100 },
//     { event: 'result_clicked', count: 8923, percentage: 71.7 },
//     { event: 'product_added_to_cart', count: 2134, percentage: 17.1 },
//     { event: 'checkout_started', count: 1789, percentage: 14.4 },
//     { event: 'purchase_completed', count: 1567, percentage: 12.6 }
//   ],
//   overallConversion: 0.126
// }
```

### User Journey Analysis

```javascript
// Get user journey
const journey = await analytics.getUserJourney({
  userId: 'user_123',
  startDate: '2024-01-01',
  endDate: '2024-01-31',
  includeEvents: ['search_performed', 'result_clicked', 'purchase_completed']
});

console.log(journey);
// {
//   userId: 'user_123',
//   sessions: 23,
//   totalEvents: 245,
//   firstSeen: '2024-01-01T10:23:45Z',
//   lastSeen: '2024-01-30T15:42:11Z',
//   timeline: [
//     {
//       sessionId: 'sess_1',
//       startTime: '2024-01-01T10:23:45Z',
//       duration: 342, // seconds
//       events: [
//         {
//           event: 'search_performed',
//           timestamp: '2024-01-01T10:23:45Z',
//           properties: { query: 'wireless headphones' }
//         },
//         {
//           event: 'result_clicked',
//           timestamp: '2024-01-01T10:24:12Z',
//           properties: { resultId: 'prod_456', position: 3 }
//         },
//         {
//           event: 'purchase_completed',
//           timestamp: '2024-01-01T10:29:27Z',
//           properties: { orderId: 'order_abc123', revenue: 399.99 }
//         }
//       ]
//     },
//     ...
//   ]
// }

// Analyze cohorts
const cohorts = await analytics.analyzeCohorts({
  cohortBy: 'first_search_date',
  metric: 'purchase_completed',
  startDate: '2024-01-01',
  endDate: '2024-01-31',
  periods: 4 // weeks
});

console.log(cohorts);
// {
//   cohorts: [
//     {
//       cohort: 'Week 1',
//       users: 1234,
//       retention: [
//         { period: 0, active: 1234, percentage: 100 },
//         { period: 1, active: 456, percentage: 37 },
//         { period: 2, active: 234, percentage: 19 },
//         { period: 3, active: 123, percentage: 10 }
//       ]
//     },
//     ...
//   ]
// }
```

## Real-World Examples

### Example 1: E-commerce Event Tracking

Complete event tracking implementation for an e-commerce site:

```javascript
class EcommerceEventTracker {
  constructor() {
    this.tracker = new EventTracker({
      apiKey: process.env.ANALYTICS_API_KEY,
      environment: 'production',
      options: {
        batchSize: 20,
        flushInterval: 3000,
        anonymizeIp: true
      }
    });

    this.sessionStart = Date.now();
    this.searchQueries = new Map();
  }

  // Track search with context
  async trackSearch(query, results) {
    const searchId = `search_${Date.now()}`;

    this.searchQueries.set(searchId, {
      query: query.text,
      timestamp: Date.now()
    });

    await this.tracker.track({
      event: 'search_performed',
      userId: this.getUserId(),
      properties: {
        searchId: searchId,
        query: query.text,
        filters: query.filters,
        sort: query.sort,
        resultCount: results.total,
        responseTime: results.responseTime,
        page: query.page || 1,
        resultsPerPage: query.limit || 24,
        searchType: query.type || 'main_search',
        hasSpellingCorrection: results.didYouMean !== undefined,
        appliedCorrection: results.correctionApplied || false
      },
      context: this.getContext()
    });

    return searchId;
  }

  // Track result click with attribution
  async trackResultClick(result, position, searchId) {
    const searchData = this.searchQueries.get(searchId);
    const timeFromSearch = searchData
      ? Date.now() - searchData.timestamp
      : null;

    await this.tracker.track({
      event: 'result_clicked',
      userId: this.getUserId(),
      properties: {
        searchId: searchId,
        query: searchData?.query,
        resultId: result.id,
        resultType: result.type,
        position: position,
        title: result.title,
        price: result.price,
        rating: result.rating,
        inStock: result.inStock,
        timeFromSearch: timeFromSearch,
        clickedFrom: 'search_results'
      },
      context: this.getContext()
    });
  }

  // Track add to cart with attribution
  async trackAddToCart(product, quantity, searchId) {
    const searchData = this.searchQueries.get(searchId);

    await this.tracker.track({
      event: 'product_added_to_cart',
      userId: this.getUserId(),
      properties: {
        searchId: searchId,
        query: searchData?.query,
        productId: product.id,
        productName: product.name,
        price: product.price,
        quantity: quantity,
        category: product.category,
        brand: product.brand,
        source: 'search_results',
        timeFromSearch: searchData
          ? Date.now() - searchData.timestamp
          : null
      },
      context: this.getContext()
    });
  }

  // Track purchase with full attribution
  async trackPurchase(order) {
    // Attribute products to search queries
    const searchProducts = order.items.map(item => {
      const searchId = this.findSearchForProduct(item.productId);
      const searchData = searchId ? this.searchQueries.get(searchId) : null;

      return {
        ...item,
        searchQuery: searchData?.query,
        searchId: searchId
      };
    });

    await this.tracker.track({
      event: 'purchase_completed',
      userId: this.getUserId(),
      properties: {
        orderId: order.id,
        revenue: order.subtotal,
        tax: order.tax,
        shipping: order.shipping,
        discount: order.discount,
        total: order.total,
        currency: order.currency,
        products: searchProducts.map(p => ({
          productId: p.productId,
          name: p.name,
          price: p.price,
          quantity: p.quantity,
          searchQuery: p.searchQuery,
          searchId: p.searchId
        })),
        paymentMethod: order.paymentMethod,
        timeFromFirstSearch: this.getTimeFromFirstSearch()
      },
      context: this.getContext()
    });

    // Clear search queries after purchase
    this.searchQueries.clear();
  }

  // Track filters
  async trackFilterApplied(filterType, filterValue, query, results) {
    await this.tracker.track({
      event: 'filter_applied',
      userId: this.getUserId(),
      properties: {
        query: query.text,
        filterType: filterType,
        filterValue: filterValue,
        allFilters: query.filters,
        resultCountBefore: results.before,
        resultCountAfter: results.after,
        totalActiveFilters: Object.keys(query.filters).length
      },
      context: this.getContext()
    });
  }

  // Track zero results
  async trackZeroResults(query, suggestions) {
    await this.tracker.track({
      event: 'search_zero_results',
      userId: this.getUserId(),
      properties: {
        query: query.text,
        filters: query.filters,
        suggestedQueries: suggestions.queries,
        suggestedProducts: suggestions.products,
        didYouMean: suggestions.correction
      },
      context: this.getContext()
    });
  }

  // Helper methods
  getUserId() {
    return localStorage.getItem('userId') || this.getAnonymousId();
  }

  getAnonymousId() {
    let anonId = localStorage.getItem('anonymousId');
    if (!anonId) {
      anonId = `anon_${Date.now()}_${Math.random().toString(36).substr(2, 9)}`;
      localStorage.setItem('anonymousId', anonId);
    }
    return anonId;
  }

  getContext() {
    return {
      page: {
        path: window.location.pathname,
        url: window.location.href,
        title: document.title,
        referrer: document.referrer
      },
      device: {
        type: this.getDeviceType(),
        userAgent: navigator.userAgent,
        viewport: {
          width: window.innerWidth,
          height: window.innerHeight
        }
      },
      session: {
        id: sessionStorage.getItem('sessionId'),
        duration: Date.now() - this.sessionStart
      }
    };
  }

  getDeviceType() {
    const width = window.innerWidth;
    if (width < 768) return 'mobile';
    if (width < 1024) return 'tablet';
    return 'desktop';
  }

  findSearchForProduct(productId) {
    // Find most recent search that could have led to this product
    // In production, you'd track this more precisely
    const searches = Array.from(this.searchQueries.entries());
    return searches.length > 0 ? searches[searches.length - 1][0] : null;
  }

  getTimeFromFirstSearch() {
    if (this.searchQueries.size === 0) return null;

    const firstSearch = Array.from(this.searchQueries.values())[0];
    return Date.now() - firstSearch.timestamp;
  }
}

// Usage
const tracker = new EcommerceEventTracker();

// On search
const searchId = await tracker.trackSearch(searchQuery, results);

// On result click
await tracker.trackResultClick(result, position, searchId);

// On add to cart
await tracker.trackAddToCart(product, quantity, searchId);

// On purchase
await tracker.trackPurchase(order);
```

### Example 2: Content Site Event Tracking

Event tracking for a content/blog site:

```javascript
class ContentEventTracker {
  constructor() {
    this.tracker = new EventTracker({
      apiKey: process.env.ANALYTICS_API_KEY,
      environment: 'production'
    });

    this.readingStartTime = null;
    this.scrollDepth = 0;
  }

  // Track content search
  async trackContentSearch(query, results) {
    await this.tracker.track({
      event: 'content_search_performed',
      userId: this.getUserId(),
      properties: {
        query: query.text,
        filters: {
          category: query.category,
          author: query.author,
          dateRange: query.dateRange,
          tags: query.tags
        },
        resultCount: results.total,
        contentTypes: results.types, // article, video, podcast, etc.
        topCategories: results.topCategories,
        responseTime: results.responseTime
      }
    });
  }

  // Track article click
  async trackArticleClick(article, position, query) {
    await this.tracker.track({
      event: 'article_clicked',
      userId: this.getUserId(),
      properties: {
        query: query,
        articleId: article.id,
        title: article.title,
        author: article.author,
        category: article.category,
        tags: article.tags,
        publishDate: article.publishDate,
        position: position,
        wordCount: article.wordCount,
        estimatedReadTime: article.readTime
      }
    });

    this.readingStartTime = Date.now();
  }

  // Track reading engagement
  async trackReadingEngagement(article) {
    const readingTime = this.readingStartTime
      ? (Date.now() - this.readingStartTime) / 1000
      : 0;

    await this.tracker.track({
      event: 'article_engagement',
      userId: this.getUserId(),
      properties: {
        articleId: article.id,
        title: article.title,
        readingTime: readingTime, // seconds
        scrollDepth: this.scrollDepth, // percentage
        completed: this.scrollDepth > 90,
        estimatedReadTime: article.readTime,
        engagementScore: this.calculateEngagementScore(
          readingTime,
          this.scrollDepth,
          article.readTime
        )
      }
    });
  }

  // Track social share
  async trackShare(article, platform) {
    await this.tracker.track({
      event: 'content_shared',
      userId: this.getUserId(),
      properties: {
        articleId: article.id,
        title: article.title,
        platform: platform, // twitter, facebook, linkedin, email
        category: article.category
      }
    });
  }

  // Track newsletter signup from search
  async trackNewsletterSignup(email, source) {
    await this.tracker.track({
      event: 'newsletter_subscribed',
      userId: this.getUserId(),
      properties: {
        email: email,
        source: source, // search_page, article, popup
        interests: this.getUserInterests()
      }
    });
  }

  // Calculate engagement score
  calculateEngagementScore(readingTime, scrollDepth, estimatedReadTime) {
    const timeScore = Math.min(readingTime / estimatedReadTime, 1);
    const scrollScore = scrollDepth / 100;
    return (timeScore * 0.6 + scrollScore * 0.4).toFixed(2);
  }

  getUserId() {
    return localStorage.getItem('userId') || null;
  }

  getUserInterests() {
    // Return user's reading history or preferences
    return JSON.parse(localStorage.getItem('interests') || '[]');
  }
}

// Usage
const tracker = new ContentEventTracker();

// On search
await tracker.trackContentSearch(query, results);

// On article click
await tracker.trackArticleClick(article, position, query);

// On page unload
window.addEventListener('beforeunload', async () => {
  await tracker.trackReadingEngagement(article);
});

// Track scroll depth
let maxScroll = 0;
window.addEventListener('scroll', () => {
  const scrollPercent = (window.scrollY / (document.body.scrollHeight - window.innerHeight)) * 100;
  if (scrollPercent > maxScroll) {
    maxScroll = scrollPercent;
    tracker.scrollDepth = Math.round(scrollPercent);
  }
});
```

### Example 3: Mobile App Event Tracking

Event tracking for a mobile application:

```javascript
import { EventTracker } from '@yoursearch/analytics';
import { Platform, Dimensions } from 'react-native';
import DeviceInfo from 'react-native-device-info';

class MobileEventTracker {
  constructor() {
    this.tracker = new EventTracker({
      apiKey: process.env.ANALYTICS_API_KEY,
      environment: 'production',
      options: {
        batchSize: 15,
        flushInterval: 5000
      }
    });

    this.sessionStart = Date.now();
    this.appVersion = DeviceInfo.getVersion();
    this.deviceInfo = this.getDeviceInfo();
  }

  // Track app search
  async trackAppSearch(query, results) {
    await this.tracker.track({
      event: 'app_search_performed',
      userId: await this.getUserId(),
      properties: {
        query: query.text,
        searchMethod: query.method, // typed, voice, barcode
        filters: query.filters,
        resultCount: results.total,
        responseTime: results.responseTime,
        locationEnabled: query.useLocation,
        location: query.useLocation ? await this.getLocation() : null
      },
      context: {
        app: {
          name: 'YourSearchApp',
          version: this.appVersion,
          build: DeviceInfo.getBuildNumber()
        },
        device: this.deviceInfo,
        network: await this.getNetworkInfo(),
        screen: this.getScreenInfo()
      }
    });
  }

  // Track voice search
  async trackVoiceSearch(transcription, confidence, results) {
    await this.tracker.track({
      event: 'voice_search_performed',
      userId: await this.getUserId(),
      properties: {
        transcription: transcription,
        confidence: confidence,
        language: DeviceInfo.getDeviceLocale(),
        resultCount: results.total,
        duration: results.duration
      },
      context: this.getContext()
    });
  }

  // Track barcode scan
  async trackBarcodeScan(barcode, productFound) {
    await this.tracker.track({
      event: 'barcode_scanned',
      userId: await this.getUserId(),
      properties: {
        barcode: barcode,
        barcodeType: this.getBarcodeType(barcode),
        productFound: productFound,
        product: productFound ? productFound : null
      },
      context: this.getContext()
    });
  }

  // Track offline search
  async trackOfflineSearch(query, fromCache) {
    await this.tracker.track({
      event: 'offline_search_performed',
      userId: await this.getUserId(),
      properties: {
        query: query.text,
        fromCache: fromCache,
        cacheAge: fromCache ? query.cacheAge : null,
        network: await this.getNetworkInfo()
      },
      context: this.getContext()
    });
  }

  // Track app lifecycle
  async trackAppOpened() {
    await this.tracker.track({
      event: 'app_opened',
      userId: await this.getUserId(),
      properties: {
        isFirstOpen: await this.isFirstOpen(),
        daysSinceInstall: await this.getDaysSinceInstall(),
        previousVersion: await this.getPreviousVersion(),
        currentVersion: this.appVersion
      },
      context: this.getContext()
    });
  }

  async trackAppClosed() {
    const sessionDuration = (Date.now() - this.sessionStart) / 1000;

    await this.tracker.track({
      event: 'app_closed',
      userId: await this.getUserId(),
      properties: {
        sessionDuration: sessionDuration,
        screensViewed: this.getScreensViewedCount(),
        searchesPerformed: this.getSearchCount()
      },
      context: this.getContext()
    });

    // Flush remaining events
    await this.tracker.flush();
  }

  // Helper methods
  async getUserId() {
    // Get user ID from secure storage
    const userId = await AsyncStorage.getItem('userId');
    if (!userId) {
      const anonId = await DeviceInfo.getUniqueId();
      return `anon_${anonId}`;
    }
    return userId;
  }

  getDeviceInfo() {
    return {
      platform: Platform.OS,
      platformVersion: Platform.Version,
      manufacturer: DeviceInfo.getManufacturer(),
      model: DeviceInfo.getModel(),
      deviceId: DeviceInfo.getDeviceId(),
      isTablet: DeviceInfo.isTablet()
    };
  }

  async getNetworkInfo() {
    const netInfo = await NetInfo.fetch();
    return {
      type: netInfo.type,
      isConnected: netInfo.isConnected,
      isInternetReachable: netInfo.isInternetReachable
    };
  }

  getScreenInfo() {
    const { width, height } = Dimensions.get('window');
    return {
      width: width,
      height: height,
      scale: Dimensions.get('window').scale,
      fontScale: Dimensions.get('window').fontScale
    };
  }

  async getLocation() {
    // Get location if permission granted
    try {
      const location = await Location.getCurrentPositionAsync({});
      return {
        latitude: location.coords.latitude,
        longitude: location.coords.longitude,
        accuracy: location.coords.accuracy
      };
    } catch (error) {
      return null;
    }
  }

  getContext() {
    return {
      app: {
        name: 'YourSearchApp',
        version: this.appVersion,
        build: DeviceInfo.getBuildNumber()
      },
      device: this.deviceInfo
    };
  }

  getBarcodeType(barcode) {
    if (barcode.length === 13) return 'EAN-13';
    if (barcode.length === 12) return 'UPC-A';
    return 'UNKNOWN';
  }

  // Stub methods - implement based on your app logic
  async isFirstOpen() { return false; }
  async getDaysSinceInstall() { return 30; }
  async getPreviousVersion() { return '1.0.0'; }
  getScreensViewedCount() { return 10; }
  getSearchCount() { return 5; }
}

// Usage in React Native
const tracker = new MobileEventTracker();

// Track app lifecycle
useEffect(() => {
  tracker.trackAppOpened();

  return () => {
    tracker.trackAppClosed();
  };
}, []);

// Track search
const handleSearch = async (query) => {
  const results = await searchAPI.search(query);
  await tracker.trackAppSearch(query, results);
  return results;
};
```

## Best Practices

1. **Event Naming**: Use consistent, descriptive event names (e.g., `search_performed`, `product_added_to_cart`)
2. **Property Standards**: Define standard properties for each event type
3. **User Privacy**: Anonymize PII and respect user privacy settings
4. **Batch Events**: Use batching to reduce network requests
5. **Error Handling**: Implement proper error handling and retry logic
6. **Testing**: Test event tracking in development before deploying
7. **Documentation**: Document all custom events and their properties

## Next Steps

- [Analytics Overview](./overview.md) - View analytics dashboards and reports
- [Performance Monitoring](../monitoring/performance.md) - Monitor system performance
- [Alert Configuration](../monitoring/alerts.md) - Set up alerts and notifications
