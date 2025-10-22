# Analytics Overview

Comprehensive analytics and insights for your search application, providing visibility into user behavior, search performance, and business metrics.

## Dashboard Overview

The analytics dashboard provides a unified view of your search application's performance and user engagement. Access your dashboard at:

```
https://dashboard.yoursearch.com/analytics
```

### Key Sections

#### 1. Performance Metrics
- **Response Times**: Average, P50, P95, P99 latency metrics
- **Query Volume**: Total searches per hour/day/month
- **Error Rates**: Failed queries and error distribution
- **Availability**: Uptime and service health status

#### 2. User Engagement
- **Active Users**: Daily/Monthly active users (DAU/MAU)
- **Session Duration**: Average time users spend on search
- **Query Patterns**: Most common search terms and phrases
- **Retention**: User return rates and cohort analysis

#### 3. Search Quality
- **Click-Through Rate (CTR)**: Percentage of searches resulting in clicks
- **Zero Results**: Queries with no results returned
- **Result Position**: Average position of clicked results
- **Query Refinement**: Rate of query modifications

#### 4. Business Impact
- **Conversions**: Search-to-conversion attribution
- **Revenue**: Revenue generated from search interactions
- **Product Performance**: Top performing content/products
- **A/B Test Results**: Experiment performance comparison

## Available Metrics

### Search Volume Metrics

Track search activity across your application:

```javascript
// Get search volume for date range
const volumeData = await analytics.getMetric({
  metric: 'search_volume',
  startDate: '2024-01-01',
  endDate: '2024-01-31',
  granularity: 'day' // hour, day, week, month
});

console.log(volumeData);
// {
//   period: '2024-01',
//   total: 45230,
//   data: [
//     { date: '2024-01-01', count: 1450 },
//     { date: '2024-01-02', count: 1523 },
//     ...
//   ]
// }
```

**Available Dimensions:**
- Time period (hour, day, week, month)
- User segment (new, returning, premium)
- Device type (desktop, mobile, tablet)
- Geographic location (country, region, city)
- Search interface (main search, autocomplete, filters)

### Popular Queries

Understand what users are searching for:

```javascript
// Get top search queries
const topQueries = await analytics.getTopQueries({
  startDate: '2024-01-01',
  endDate: '2024-01-31',
  limit: 50,
  minOccurrences: 10
});

console.log(topQueries);
// [
//   { query: 'laptop deals', count: 3420, ctr: 0.78, avgPosition: 2.3 },
//   { query: 'wireless headphones', count: 2890, ctr: 0.82, avgPosition: 1.8 },
//   { query: 'gaming monitor', count: 2456, ctr: 0.75, avgPosition: 2.1 }
// ]
```

**Query Analysis Includes:**
- Search frequency
- Click-through rate
- Average clicked position
- Conversion rate
- Zero results rate
- Query refinement patterns

### Click-Through Rate (CTR)

Measure search result relevance:

```javascript
// Get CTR metrics
const ctrData = await analytics.getMetric({
  metric: 'ctr',
  startDate: '2024-01-01',
  endDate: '2024-01-31',
  groupBy: 'query_type' // all, autocomplete, filter
});

console.log(ctrData);
// {
//   overall_ctr: 0.73,
//   by_query_type: {
//     search: { ctr: 0.71, searches: 35000, clicks: 24850 },
//     autocomplete: { ctr: 0.82, searches: 8000, clicks: 6560 },
//     filter: { ctr: 0.85, searches: 2230, clicks: 1896 }
//   },
//   trend: [
//     { date: '2024-01-01', ctr: 0.70 },
//     { date: '2024-01-02', ctr: 0.72 },
//     ...
//   ]
// }
```

**CTR Breakdown:**
- Overall CTR across all searches
- CTR by position (first result vs. lower positions)
- CTR by query type (broad, specific, branded)
- CTR by device and platform
- Time-based CTR trends

### Conversion Metrics

Track business impact of search:

```javascript
// Get conversion data
const conversionData = await analytics.getMetric({
  metric: 'conversions',
  startDate: '2024-01-01',
  endDate: '2024-01-31',
  attributionWindow: 7 // days
});

console.log(conversionData);
// {
//   total_conversions: 4250,
//   conversion_rate: 0.094, // 9.4%
//   revenue: 425000.00,
//   avg_order_value: 100.00,
//   by_query: [
//     {
//       query: 'laptop deals',
//       conversions: 245,
//       revenue: 36750.00,
//       conversion_rate: 0.072
//     },
//     {
//       query: 'wireless headphones',
//       conversions: 198,
//       revenue: 14850.00,
//       conversion_rate: 0.068
//     }
//   ],
//   funnel: {
//     searches: 45230,
//     clicks: 33018,
//     add_to_cart: 8457,
//     checkout: 5520,
//     purchase: 4250
//   }
// }
```

### Engagement Metrics

Measure user interaction depth:

```javascript
// Get engagement metrics
const engagementData = await analytics.getMetric({
  metric: 'engagement',
  startDate: '2024-01-01',
  endDate: '2024-01-31'
});

console.log(engagementData);
// {
//   avg_session_duration: 425, // seconds
//   avg_searches_per_session: 3.2,
//   avg_results_clicked: 2.1,
//   bounce_rate: 0.23,
//   scroll_depth: {
//     to_3rd_result: 0.89,
//     to_10th_result: 0.45,
//     to_20th_result: 0.12
//   },
//   filter_usage: {
//     rate: 0.34,
//     avg_filters_per_search: 1.8,
//     most_used: ['price', 'category', 'rating', 'brand']
//   }
// }
```

## Reporting Capabilities

### Standard Reports

Pre-built reports for common analytics needs:

#### 1. Search Performance Report

```javascript
const report = await analytics.generateReport({
  type: 'search_performance',
  startDate: '2024-01-01',
  endDate: '2024-01-31',
  format: 'json' // json, csv, pdf
});

// Report includes:
// - Total searches
// - Unique searchers
// - Average searches per user
// - Top queries
// - CTR trends
// - Response time metrics
// - Error rates
```

#### 2. User Behavior Report

```javascript
const report = await analytics.generateReport({
  type: 'user_behavior',
  startDate: '2024-01-01',
  endDate: '2024-01-31',
  segment: 'all' // all, new_users, returning_users, premium
});

// Report includes:
// - User demographics
// - Search patterns
// - Session analysis
// - Device and platform distribution
// - Time of day usage
// - Geographic distribution
```

#### 3. Business Impact Report

```javascript
const report = await analytics.generateReport({
  type: 'business_impact',
  startDate: '2024-01-01',
  endDate: '2024-01-31'
});

// Report includes:
// - Conversion funnel
// - Revenue attribution
// - Top converting queries
// - Product performance
// - ROI metrics
```

#### 4. Query Analysis Report

```javascript
const report = await analytics.generateReport({
  type: 'query_analysis',
  startDate: '2024-01-01',
  endDate: '2024-01-31',
  minOccurrences: 10
});

// Report includes:
// - Query distribution
// - Zero result queries
// - Query refinement patterns
// - Spelling corrections
// - Synonym usage
// - Long-tail queries
```

### Scheduled Reports

Automate report delivery:

```javascript
const schedule = await analytics.createSchedule({
  name: 'Weekly Search Performance',
  reportType: 'search_performance',
  frequency: 'weekly', // daily, weekly, monthly
  dayOfWeek: 'monday',
  time: '09:00',
  timezone: 'America/New_York',
  recipients: [
    'team@company.com',
    'analytics@company.com'
  ],
  format: 'pdf',
  includeCharts: true
});

console.log(schedule);
// {
//   id: 'sched_abc123',
//   name: 'Weekly Search Performance',
//   status: 'active',
//   nextRun: '2024-01-08T09:00:00Z'
// }
```

### Report Export

Export data in multiple formats:

```javascript
// Export to CSV
await analytics.exportData({
  metric: 'search_volume',
  startDate: '2024-01-01',
  endDate: '2024-01-31',
  format: 'csv',
  destination: 's3://mybucket/analytics/exports/',
  filename: 'search_volume_january_2024.csv'
});

// Export to BigQuery
await analytics.exportData({
  metric: 'all',
  startDate: '2024-01-01',
  endDate: '2024-01-31',
  format: 'bigquery',
  destination: 'project.dataset.table',
  mode: 'append' // append, overwrite
});

// Export to Data Warehouse
await analytics.exportData({
  metrics: ['search_volume', 'ctr', 'conversions'],
  startDate: '2024-01-01',
  endDate: '2024-01-31',
  format: 'parquet',
  destination: 'warehouse://analytics/search_data/',
  partitionBy: 'date'
});
```

## Custom Dashboards

Create personalized dashboards for different stakeholders:

### Creating a Dashboard

```javascript
const dashboard = await analytics.createDashboard({
  name: 'Executive Search Dashboard',
  description: 'Key search metrics for executive team',
  widgets: [
    {
      type: 'metric_card',
      metric: 'search_volume',
      title: 'Total Searches',
      comparison: 'previous_period',
      position: { x: 0, y: 0, width: 3, height: 2 }
    },
    {
      type: 'metric_card',
      metric: 'ctr',
      title: 'Click-Through Rate',
      comparison: 'previous_period',
      position: { x: 3, y: 0, width: 3, height: 2 }
    },
    {
      type: 'metric_card',
      metric: 'conversions',
      title: 'Search Conversions',
      comparison: 'previous_period',
      position: { x: 6, y: 0, width: 3, height: 2 }
    },
    {
      type: 'line_chart',
      metric: 'search_volume',
      title: 'Search Volume Trend',
      granularity: 'day',
      position: { x: 0, y: 2, width: 6, height: 4 }
    },
    {
      type: 'bar_chart',
      metric: 'top_queries',
      title: 'Top 10 Queries',
      limit: 10,
      position: { x: 6, y: 2, width: 6, height: 4 }
    },
    {
      type: 'funnel_chart',
      title: 'Conversion Funnel',
      stages: ['search', 'click', 'add_to_cart', 'checkout', 'purchase'],
      position: { x: 0, y: 6, width: 6, height: 4 }
    }
  ],
  dateRange: 'last_30_days',
  refreshInterval: 300 // seconds
});

console.log(dashboard);
// {
//   id: 'dash_xyz789',
//   name: 'Executive Search Dashboard',
//   url: 'https://dashboard.yoursearch.com/d/dash_xyz789',
//   widgets: 6
// }
```

### Widget Types

Available widget types for custom dashboards:

**1. Metric Cards**
```javascript
{
  type: 'metric_card',
  metric: 'search_volume',
  title: 'Total Searches',
  format: 'number', // number, percentage, currency, duration
  comparison: 'previous_period', // previous_period, previous_year, custom
  threshold: { warning: 10000, critical: 5000 },
  trend: true
}
```

**2. Line Charts**
```javascript
{
  type: 'line_chart',
  metrics: ['search_volume', 'ctr'],
  title: 'Search Metrics Over Time',
  granularity: 'day',
  smooth: true,
  fillArea: true
}
```

**3. Bar Charts**
```javascript
{
  type: 'bar_chart',
  metric: 'top_queries',
  title: 'Top Performing Queries',
  limit: 20,
  orientation: 'horizontal',
  sort: 'desc'
}
```

**4. Pie Charts**
```javascript
{
  type: 'pie_chart',
  metric: 'device_distribution',
  title: 'Searches by Device',
  showPercentage: true,
  showLegend: true
}
```

**5. Heatmaps**
```javascript
{
  type: 'heatmap',
  metric: 'search_volume',
  title: 'Search Activity by Time',
  xAxis: 'hour_of_day',
  yAxis: 'day_of_week'
}
```

**6. Tables**
```javascript
{
  type: 'table',
  metric: 'query_performance',
  title: 'Query Performance Details',
  columns: ['query', 'searches', 'ctr', 'conversions', 'revenue'],
  sortBy: 'conversions',
  sortOrder: 'desc',
  pageSize: 25
}
```

### Dashboard Sharing

Share dashboards with team members:

```javascript
// Share dashboard
await analytics.shareDashboard({
  dashboardId: 'dash_xyz789',
  users: ['user1@company.com', 'user2@company.com'],
  permissions: 'view' // view, edit, admin
});

// Create public link
const publicLink = await analytics.createPublicLink({
  dashboardId: 'dash_xyz789',
  expiresIn: 2592000, // 30 days in seconds
  password: 'optional-password'
});

console.log(publicLink);
// {
//   url: 'https://dashboard.yoursearch.com/public/abc123def456',
//   expiresAt: '2024-02-01T00:00:00Z'
// }

// Embed dashboard
const embedCode = await analytics.getEmbedCode({
  dashboardId: 'dash_xyz789',
  theme: 'light', // light, dark
  interactive: true
});

console.log(embedCode);
// <iframe src="https://dashboard.yoursearch.com/embed/dash_xyz789?theme=light"
//         width="100%" height="600" frameborder="0"></iframe>
```

## Complete Examples

### Example 1: E-commerce Analytics Dashboard

Complete setup for an e-commerce search analytics dashboard:

```javascript
const ecommerceAnalytics = {
  // Initialize analytics client
  client: new SearchAnalytics({
    apiKey: process.env.ANALYTICS_API_KEY,
    environment: 'production'
  }),

  // Create comprehensive e-commerce dashboard
  async createDashboard() {
    const dashboard = await this.client.createDashboard({
      name: 'E-commerce Search Analytics',
      description: 'Complete search performance and business metrics',

      widgets: [
        // Row 1: Key Metrics
        {
          type: 'metric_card',
          metric: 'search_volume',
          title: 'Total Searches',
          comparison: 'previous_period',
          position: { x: 0, y: 0, width: 3, height: 2 }
        },
        {
          type: 'metric_card',
          metric: 'ctr',
          title: 'CTR',
          format: 'percentage',
          comparison: 'previous_period',
          threshold: { warning: 0.60, critical: 0.50 },
          position: { x: 3, y: 0, width: 3, height: 2 }
        },
        {
          type: 'metric_card',
          metric: 'conversion_rate',
          title: 'Conversion Rate',
          format: 'percentage',
          comparison: 'previous_period',
          position: { x: 6, y: 0, width: 3, height: 2 }
        },
        {
          type: 'metric_card',
          metric: 'revenue',
          title: 'Search Revenue',
          format: 'currency',
          comparison: 'previous_period',
          position: { x: 9, y: 0, width: 3, height: 2 }
        },

        // Row 2: Trends
        {
          type: 'line_chart',
          metrics: ['search_volume', 'ctr', 'conversion_rate'],
          title: 'Performance Trends',
          granularity: 'day',
          smooth: true,
          position: { x: 0, y: 2, width: 8, height: 4 }
        },
        {
          type: 'funnel_chart',
          title: 'Conversion Funnel',
          stages: ['search', 'click', 'add_to_cart', 'checkout', 'purchase'],
          position: { x: 8, y: 2, width: 4, height: 4 }
        },

        // Row 3: Query Analysis
        {
          type: 'table',
          metric: 'top_queries',
          title: 'Top Converting Queries',
          columns: ['query', 'searches', 'ctr', 'conversions', 'revenue'],
          sortBy: 'revenue',
          limit: 10,
          position: { x: 0, y: 6, width: 6, height: 5 }
        },
        {
          type: 'table',
          metric: 'zero_results',
          title: 'Queries with No Results',
          columns: ['query', 'count', 'last_seen'],
          sortBy: 'count',
          limit: 10,
          position: { x: 6, y: 6, width: 6, height: 5 }
        },

        // Row 4: User Behavior
        {
          type: 'pie_chart',
          metric: 'device_distribution',
          title: 'Searches by Device',
          showPercentage: true,
          position: { x: 0, y: 11, width: 4, height: 4 }
        },
        {
          type: 'heatmap',
          metric: 'search_volume',
          title: 'Search Activity Heatmap',
          xAxis: 'hour_of_day',
          yAxis: 'day_of_week',
          position: { x: 4, y: 11, width: 8, height: 4 }
        }
      ],

      dateRange: 'last_30_days',
      refreshInterval: 300
    });

    return dashboard;
  },

  // Generate weekly report
  async generateWeeklyReport() {
    const report = await this.client.generateReport({
      type: 'business_impact',
      startDate: new Date(Date.now() - 7 * 24 * 60 * 60 * 1000),
      endDate: new Date(),
      includeCharts: true,
      sections: [
        'executive_summary',
        'search_volume',
        'top_queries',
        'conversion_funnel',
        'revenue_attribution',
        'user_behavior',
        'recommendations'
      ]
    });

    return report;
  },

  // Track daily metrics
  async trackDailyMetrics() {
    const metrics = await this.client.getMetrics({
      metrics: ['search_volume', 'ctr', 'conversions', 'revenue'],
      startDate: new Date().setHours(0, 0, 0, 0),
      endDate: new Date(),
      granularity: 'hour'
    });

    // Check for anomalies
    if (metrics.ctr < 0.50) {
      await this.alertTeam({
        severity: 'warning',
        message: `CTR dropped to ${metrics.ctr}. Investigation needed.`,
        metrics: metrics
      });
    }

    return metrics;
  }
};

// Initialize and use
const analytics = await ecommerceAnalytics.createDashboard();
console.log(`Dashboard created: ${analytics.url}`);
```

### Example 2: Real-time Search Monitoring

Monitor search performance in real-time:

```javascript
const realtimeMonitor = {
  client: new SearchAnalytics({
    apiKey: process.env.ANALYTICS_API_KEY,
    realtime: true
  }),

  // Start real-time monitoring
  async startMonitoring() {
    // Subscribe to real-time events
    const stream = await this.client.subscribe({
      events: ['search', 'click', 'conversion'],
      filters: {
        environment: 'production'
      }
    });

    stream.on('data', async (event) => {
      // Track metrics
      await this.processEvent(event);

      // Check thresholds
      await this.checkThresholds(event);
    });

    stream.on('error', (error) => {
      console.error('Stream error:', error);
    });

    return stream;
  },

  // Process incoming events
  async processEvent(event) {
    const metrics = {
      timestamp: Date.now(),
      eventType: event.type,
      userId: event.userId,
      query: event.query,
      resultCount: event.resultCount,
      responseTime: event.responseTime
    };

    // Update real-time dashboard
    await this.client.updateRealtimeMetric(metrics);

    // Log slow queries
    if (metrics.responseTime > 1000) {
      console.warn(`Slow query detected: ${metrics.query} (${metrics.responseTime}ms)`);
    }

    // Log zero results
    if (metrics.resultCount === 0) {
      await this.client.logZeroResults({
        query: metrics.query,
        timestamp: metrics.timestamp,
        userId: metrics.userId
      });
    }
  },

  // Check metric thresholds
  async checkThresholds(event) {
    const currentMetrics = await this.client.getCurrentMetrics({
      window: '5m' // 5 minute window
    });

    const thresholds = {
      errorRate: 0.05, // 5%
      avgResponseTime: 500, // ms
      zeroResultsRate: 0.10 // 10%
    };

    if (currentMetrics.errorRate > thresholds.errorRate) {
      await this.alert({
        severity: 'critical',
        message: `Error rate exceeded: ${currentMetrics.errorRate * 100}%`,
        threshold: thresholds.errorRate
      });
    }

    if (currentMetrics.avgResponseTime > thresholds.avgResponseTime) {
      await this.alert({
        severity: 'warning',
        message: `Response time degraded: ${currentMetrics.avgResponseTime}ms`,
        threshold: thresholds.avgResponseTime
      });
    }
  },

  // Send alert
  async alert(details) {
    await this.client.sendAlert({
      channel: 'slack',
      severity: details.severity,
      message: details.message,
      webhook: process.env.SLACK_WEBHOOK_URL
    });
  }
};

// Start monitoring
const monitor = await realtimeMonitor.startMonitoring();
console.log('Real-time monitoring started');
```

### Example 3: Query Performance Analysis

Analyze query performance to improve relevance:

```javascript
const queryAnalysis = {
  client: new SearchAnalytics({
    apiKey: process.env.ANALYTICS_API_KEY
  }),

  // Analyze query performance
  async analyzeQueries(dateRange) {
    // Get all queries
    const queries = await this.client.getQueries({
      startDate: dateRange.start,
      endDate: dateRange.end,
      minOccurrences: 5
    });

    const analysis = {
      total: queries.length,
      highPerforming: [],
      lowPerforming: [],
      zeroResults: [],
      needsImprovement: []
    };

    for (const query of queries) {
      const performance = await this.analyzeQueryPerformance(query);

      if (performance.score >= 0.8) {
        analysis.highPerforming.push(query);
      } else if (performance.score < 0.5) {
        analysis.lowPerforming.push(query);
      }

      if (performance.zeroResultsRate > 0) {
        analysis.zeroResults.push(query);
      }

      if (performance.ctr < 0.5 || performance.bounceRate > 0.7) {
        analysis.needsImprovement.push({
          ...query,
          recommendations: this.getRecommendations(performance)
        });
      }
    }

    return analysis;
  },

  // Calculate query performance score
  async analyzeQueryPerformance(query) {
    const metrics = await this.client.getQueryMetrics({
      query: query.text,
      metrics: ['ctr', 'conversion_rate', 'bounce_rate', 'zero_results_rate']
    });

    const score = (
      metrics.ctr * 0.4 +
      metrics.conversion_rate * 0.4 +
      (1 - metrics.bounce_rate) * 0.1 +
      (1 - metrics.zero_results_rate) * 0.1
    );

    return {
      ...metrics,
      score: score
    };
  },

  // Get improvement recommendations
  getRecommendations(performance) {
    const recommendations = [];

    if (performance.ctr < 0.5) {
      recommendations.push({
        type: 'relevance',
        message: 'Low CTR suggests results may not be relevant. Review ranking algorithm.',
        priority: 'high'
      });
    }

    if (performance.bounceRate > 0.7) {
      recommendations.push({
        type: 'engagement',
        message: 'High bounce rate. Consider improving result snippets or thumbnails.',
        priority: 'medium'
      });
    }

    if (performance.zeroResultsRate > 0.1) {
      recommendations.push({
        type: 'coverage',
        message: 'Frequent zero results. Add synonyms or expand index coverage.',
        priority: 'high'
      });
    }

    return recommendations;
  },

  // Generate improvement report
  async generateImprovementReport() {
    const dateRange = {
      start: new Date(Date.now() - 30 * 24 * 60 * 60 * 1000),
      end: new Date()
    };

    const analysis = await this.analyzeQueries(dateRange);

    const report = {
      summary: {
        totalQueries: analysis.total,
        highPerforming: analysis.highPerforming.length,
        needsImprovement: analysis.needsImprovement.length,
        zeroResults: analysis.zeroResults.length
      },

      priorities: analysis.needsImprovement
        .sort((a, b) => b.searches - a.searches)
        .slice(0, 20),

      quickWins: analysis.zeroResults
        .filter(q => q.count > 10)
        .sort((a, b) => b.count - a.count)
        .slice(0, 10)
    };

    return report;
  }
};

// Run analysis
const report = await queryAnalysis.generateImprovementReport();
console.log('Improvement Report:', JSON.stringify(report, null, 2));
```

## Next Steps

- [Custom Events](./custom-events.md) - Track custom analytics events
- [Performance Monitoring](../monitoring/performance.md) - Monitor system performance
- [Alert Configuration](../monitoring/alerts.md) - Set up alerts and notifications
- [API Reference](../api/reference.md) - Complete API documentation
