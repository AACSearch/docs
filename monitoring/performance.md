# Performance Monitoring

Monitor and optimize search application performance with comprehensive metrics, real-time dashboards, and intelligent alerting.

## Key Metrics

### Response Time Metrics

Track search query latency and performance:

#### Average Response Time

```javascript
import { PerformanceMonitor } from '@yoursearch/monitoring';

const monitor = new PerformanceMonitor({
  apiKey: process.env.MONITORING_API_KEY,
  environment: 'production'
});

// Get average response time
const avgResponseTime = await monitor.getMetric({
  metric: 'response_time.avg',
  startTime: Date.now() - 3600000, // Last hour
  endTime: Date.now(),
  granularity: '1m' // 1 minute intervals
});

console.log(avgResponseTime);
// {
//   metric: 'response_time.avg',
//   value: 245.3, // milliseconds
//   unit: 'ms',
//   samples: 60,
//   trend: {
//     direction: 'down',
//     change: -12.5 // 12.5ms improvement
//   }
// }
```

#### Percentile Response Times

Track P50, P95, P99 latencies:

```javascript
// Get percentile metrics
const percentiles = await monitor.getMetrics({
  metrics: [
    'response_time.p50',
    'response_time.p95',
    'response_time.p99'
  ],
  startTime: Date.now() - 3600000,
  endTime: Date.now()
});

console.log(percentiles);
// {
//   'response_time.p50': 180.5, // 50% of requests under 180ms
//   'response_time.p95': 425.2, // 95% under 425ms
//   'response_time.p99': 892.1  // 99% under 892ms
// }
```

#### Response Time Distribution

```javascript
// Get response time histogram
const distribution = await monitor.getHistogram({
  metric: 'response_time',
  startTime: Date.now() - 3600000,
  endTime: Date.now(),
  buckets: [50, 100, 200, 500, 1000, 2000, 5000]
});

console.log(distribution);
// {
//   buckets: [
//     { range: '0-50ms', count: 1234, percentage: 12.3 },
//     { range: '50-100ms', count: 2345, percentage: 23.5 },
//     { range: '100-200ms', count: 3456, percentage: 34.6 },
//     { range: '200-500ms', count: 2123, percentage: 21.2 },
//     { range: '500-1000ms', count: 567, percentage: 5.7 },
//     { range: '1000-2000ms', count: 189, percentage: 1.9 },
//     { range: '2000-5000ms', count: 45, percentage: 0.5 },
//     { range: '5000+ms', count: 41, percentage: 0.4 }
//   ],
//   totalRequests: 10000
// }
```

### Throughput Metrics

Measure request volume and capacity:

#### Requests Per Second (RPS)

```javascript
// Get current RPS
const rps = await monitor.getMetric({
  metric: 'throughput.rps',
  startTime: Date.now() - 300000, // Last 5 minutes
  endTime: Date.now(),
  granularity: '10s'
});

console.log(rps);
// {
//   current: 234.5,
//   avg: 245.2,
//   peak: 312.8,
//   min: 189.4,
//   unit: 'requests/second'
// }
```

#### Query Volume

```javascript
// Get total queries
const volume = await monitor.getMetric({
  metric: 'queries.total',
  startTime: Date.now() - 86400000, // Last 24 hours
  endTime: Date.now(),
  granularity: '1h'
});

console.log(volume);
// {
//   total: 1234567,
//   hourly: [
//     { hour: '00:00', count: 23456 },
//     { hour: '01:00', count: 18234 },
//     { hour: '02:00', count: 15678 },
//     ...
//   ],
//   peakHour: { hour: '14:00', count: 78901 }
// }
```

#### Concurrent Requests

```javascript
// Get concurrent request metrics
const concurrency = await monitor.getMetric({
  metric: 'concurrency',
  startTime: Date.now() - 3600000,
  endTime: Date.now()
});

console.log(concurrency);
// {
//   current: 45,
//   avg: 52.3,
//   peak: 123,
//   capacity: 200,
//   utilizationPercentage: 22.5
// }
```

### Error Rate Metrics

Track errors and failures:

#### Overall Error Rate

```javascript
// Get error rate
const errorRate = await monitor.getMetric({
  metric: 'errors.rate',
  startTime: Date.now() - 3600000,
  endTime: Date.now()
});

console.log(errorRate);
// {
//   errorRate: 0.023, // 2.3%
//   totalRequests: 50000,
//   totalErrors: 1150,
//   threshold: 0.05, // 5% threshold
//   status: 'healthy'
// }
```

#### Error Breakdown

```javascript
// Get errors by type
const errorBreakdown = await monitor.getMetric({
  metric: 'errors.by_type',
  startTime: Date.now() - 3600000,
  endTime: Date.now()
});

console.log(errorBreakdown);
// {
//   errors: [
//     { type: 'timeout', count: 456, percentage: 39.7 },
//     { type: 'invalid_query', count: 234, percentage: 20.3 },
//     { type: 'rate_limit', count: 178, percentage: 15.5 },
//     { type: 'server_error', count: 156, percentage: 13.6 },
//     { type: 'authentication', count: 89, percentage: 7.7 },
//     { type: 'other', count: 37, percentage: 3.2 }
//   ],
//   total: 1150
// }
```

#### HTTP Status Codes

```javascript
// Get status code distribution
const statusCodes = await monitor.getMetric({
  metric: 'http.status_codes',
  startTime: Date.now() - 3600000,
  endTime: Date.now()
});

console.log(statusCodes);
// {
//   '2xx': { count: 48850, percentage: 97.7 },
//   '4xx': { count: 894, percentage: 1.8 },
//   '5xx': { count: 256, percentage: 0.5 },
//   breakdown: {
//     200: 48234,
//     201: 616,
//     400: 234,
//     401: 89,
//     404: 345,
//     429: 178,
//     500: 123,
//     502: 45,
//     503: 78,
//     504: 10
//   }
// }
```

### Availability Metrics

Monitor uptime and service health:

#### Uptime Percentage

```javascript
// Get uptime metrics
const uptime = await monitor.getMetric({
  metric: 'availability.uptime',
  startTime: Date.now() - 2592000000, // Last 30 days
  endTime: Date.now()
});

console.log(uptime);
// {
//   uptime: 99.97,
//   downtime: 0.03,
//   totalTime: 2592000, // seconds
//   downtimeSeconds: 777.6,
//   incidents: [
//     {
//       start: '2024-01-15T03:23:45Z',
//       end: '2024-01-15T03:36:12Z',
//       duration: 747, // seconds
//       reason: 'database_maintenance'
//     },
//     {
//       start: '2024-01-22T14:15:30Z',
//       end: '2024-01-22T14:16:00Z',
//       duration: 30,
//       reason: 'deployment'
//     }
//   ],
//   sla: {
//     target: 99.9,
//     actual: 99.97,
//     status: 'met'
//   }
// }
```

#### Health Check Status

```javascript
// Get current health status
const health = await monitor.getHealthStatus();

console.log(health);
// {
//   status: 'healthy', // healthy, degraded, down
//   components: {
//     api: { status: 'healthy', responseTime: 45 },
//     search_engine: { status: 'healthy', responseTime: 123 },
//     database: { status: 'healthy', responseTime: 12 },
//     cache: { status: 'healthy', responseTime: 3 },
//     queue: { status: 'healthy', backlog: 234 }
//   },
//   lastCheck: '2024-01-31T10:30:45Z',
//   nextCheck: '2024-01-31T10:31:45Z'
// }
```

### Resource Utilization

Monitor system resources:

#### CPU Usage

```javascript
// Get CPU metrics
const cpu = await monitor.getMetric({
  metric: 'system.cpu',
  startTime: Date.now() - 3600000,
  endTime: Date.now()
});

console.log(cpu);
// {
//   current: 45.2,
//   avg: 42.8,
//   peak: 78.5,
//   unit: 'percentage',
//   threshold: 80,
//   status: 'healthy'
// }
```

#### Memory Usage

```javascript
// Get memory metrics
const memory = await monitor.getMetric({
  metric: 'system.memory',
  startTime: Date.now() - 3600000,
  endTime: Date.now()
});

console.log(memory);
// {
//   used: 6.4, // GB
//   total: 16, // GB
//   percentage: 40,
//   available: 9.6,
//   threshold: 80,
//   status: 'healthy'
// }
```

#### Cache Performance

```javascript
// Get cache metrics
const cache = await monitor.getMetric({
  metric: 'cache.performance',
  startTime: Date.now() - 3600000,
  endTime: Date.now()
});

console.log(cache);
// {
//   hitRate: 0.87, // 87% hit rate
//   missRate: 0.13,
//   totalRequests: 234567,
//   hits: 204073,
//   misses: 30494,
//   evictions: 1234,
//   size: {
//     current: 2.4, // GB
//     max: 4.0
//   }
// }
```

## Performance Alerting Setup

### Configuring Alerts

Create performance-based alerts:

```javascript
const alerting = new AlertingService({
  apiKey: process.env.MONITORING_API_KEY
});

// Create response time alert
const responseTimeAlert = await alerting.createAlert({
  name: 'High Response Time',
  description: 'Alert when P95 response time exceeds threshold',
  metric: 'response_time.p95',
  condition: {
    operator: 'greater_than',
    threshold: 500, // ms
    duration: 300 // seconds - must be above threshold for 5 minutes
  },
  severity: 'warning',
  channels: ['slack', 'email'],
  enabled: true
});

// Create critical response time alert
const criticalResponseAlert = await alerting.createAlert({
  name: 'Critical Response Time',
  description: 'Alert when P99 response time is critically high',
  metric: 'response_time.p99',
  condition: {
    operator: 'greater_than',
    threshold: 2000, // ms
    duration: 60 // Must be above threshold for 1 minute
  },
  severity: 'critical',
  channels: ['pagerduty', 'slack', 'email'],
  enabled: true
});

// Create error rate alert
const errorRateAlert = await alerting.createAlert({
  name: 'High Error Rate',
  description: 'Alert when error rate exceeds 5%',
  metric: 'errors.rate',
  condition: {
    operator: 'greater_than',
    threshold: 0.05, // 5%
    duration: 180
  },
  severity: 'critical',
  channels: ['pagerduty', 'slack'],
  enabled: true
});

// Create availability alert
const availabilityAlert = await alerting.createAlert({
  name: 'Service Down',
  description: 'Alert when service health check fails',
  metric: 'availability.health',
  condition: {
    operator: 'equals',
    value: 'down',
    duration: 30 // Alert after 30 seconds
  },
  severity: 'critical',
  channels: ['pagerduty', 'slack', 'sms'],
  enabled: true
});

// Create throughput alert
const throughputAlert = await alerting.createAlert({
  name: 'Low Throughput',
  description: 'Alert when RPS drops significantly',
  metric: 'throughput.rps',
  condition: {
    operator: 'less_than',
    threshold: 50,
    duration: 300,
    compareWith: 'baseline' // Compare with historical baseline
  },
  severity: 'warning',
  channels: ['slack'],
  enabled: true
});
```

### Alert Rules with Composite Conditions

Create complex alert rules:

```javascript
// Alert on multiple conditions
const compositeAlert = await alerting.createAlert({
  name: 'Performance Degradation',
  description: 'Alert when multiple performance indicators degrade',
  conditions: [
    {
      metric: 'response_time.p95',
      operator: 'greater_than',
      threshold: 500
    },
    {
      metric: 'errors.rate',
      operator: 'greater_than',
      threshold: 0.02
    }
  ],
  logic: 'AND', // Both conditions must be true
  duration: 300,
  severity: 'warning',
  channels: ['slack', 'email'],
  enabled: true
});

// Alert with anomaly detection
const anomalyAlert = await alerting.createAlert({
  name: 'Traffic Anomaly',
  description: 'Alert on unusual traffic patterns',
  metric: 'throughput.rps',
  condition: {
    type: 'anomaly',
    sensitivity: 'medium', // low, medium, high
    baseline: 'auto' // Auto-learn from historical data
  },
  severity: 'warning',
  channels: ['slack'],
  enabled: true
});

// Alert with rate of change
const rateOfChangeAlert = await alerting.createAlert({
  name: 'Sudden Traffic Spike',
  description: 'Alert on rapid increase in traffic',
  metric: 'throughput.rps',
  condition: {
    type: 'rate_of_change',
    threshold: 50, // 50% increase
    window: 300, // Over 5 minutes
    operator: 'greater_than'
  },
  severity: 'warning',
  channels: ['slack'],
  enabled: true
});
```

### Alert Escalation

Configure alert escalation policies:

```javascript
// Create escalation policy
const escalationPolicy = await alerting.createEscalationPolicy({
  name: 'Critical Service Issues',
  description: 'Escalation for critical performance problems',
  levels: [
    {
      level: 1,
      delay: 0, // Immediate
      channels: ['slack'],
      recipients: ['oncall-engineer@company.com']
    },
    {
      level: 2,
      delay: 300, // After 5 minutes
      channels: ['pagerduty', 'email'],
      recipients: ['team-lead@company.com']
    },
    {
      level: 3,
      delay: 900, // After 15 minutes
      channels: ['pagerduty', 'sms'],
      recipients: ['director@company.com']
    }
  ],
  resolveOnAck: false // Continue escalation until resolved
});

// Assign policy to alert
await alerting.updateAlert(criticalResponseAlert.id, {
  escalationPolicy: escalationPolicy.id
});
```

## Monitoring Dashboards

### Creating Performance Dashboard

```javascript
const dashboards = new DashboardService({
  apiKey: process.env.MONITORING_API_KEY
});

const perfDashboard = await dashboards.createDashboard({
  name: 'Search Performance Dashboard',
  description: 'Real-time search performance metrics',
  refreshInterval: 30, // seconds

  rows: [
    {
      title: 'Response Time Metrics',
      height: 300,
      panels: [
        {
          type: 'graph',
          title: 'Response Time Percentiles',
          metrics: [
            'response_time.p50',
            'response_time.p95',
            'response_time.p99'
          ],
          span: 8,
          yAxis: {
            label: 'Latency (ms)',
            min: 0
          },
          thresholds: [
            { value: 500, color: 'yellow', label: 'Warning' },
            { value: 1000, color: 'red', label: 'Critical' }
          ]
        },
        {
          type: 'stat',
          title: 'Current P95',
          metric: 'response_time.p95',
          span: 4,
          format: 'ms',
          thresholds: [
            { value: 500, color: 'green' },
            { value: 1000, color: 'yellow' },
            { value: 2000, color: 'red' }
          ]
        }
      ]
    },

    {
      title: 'Throughput Metrics',
      height: 300,
      panels: [
        {
          type: 'graph',
          title: 'Requests Per Second',
          metrics: ['throughput.rps'],
          span: 8,
          yAxis: {
            label: 'RPS',
            min: 0
          }
        },
        {
          type: 'stat',
          title: 'Current RPS',
          metric: 'throughput.rps',
          span: 4,
          format: 'number',
          decimals: 1
        }
      ]
    },

    {
      title: 'Error Metrics',
      height: 300,
      panels: [
        {
          type: 'graph',
          title: 'Error Rate',
          metrics: ['errors.rate'],
          span: 6,
          yAxis: {
            label: 'Error Rate (%)',
            min: 0,
            format: 'percent'
          },
          thresholds: [
            { value: 0.01, color: 'yellow' },
            { value: 0.05, color: 'red' }
          ]
        },
        {
          type: 'pie',
          title: 'Errors by Type',
          metric: 'errors.by_type',
          span: 6
        }
      ]
    },

    {
      title: 'System Resources',
      height: 300,
      panels: [
        {
          type: 'gauge',
          title: 'CPU Usage',
          metric: 'system.cpu',
          span: 4,
          max: 100,
          thresholds: [
            { value: 70, color: 'green' },
            { value: 85, color: 'yellow' },
            { value: 95, color: 'red' }
          ]
        },
        {
          type: 'gauge',
          title: 'Memory Usage',
          metric: 'system.memory',
          span: 4,
          max: 100,
          thresholds: [
            { value: 70, color: 'green' },
            { value: 85, color: 'yellow' },
            { value: 95, color: 'red' }
          ]
        },
        {
          type: 'gauge',
          title: 'Cache Hit Rate',
          metric: 'cache.hit_rate',
          span: 4,
          max: 100,
          thresholds: [
            { value: 60, color: 'red' },
            { value: 80, color: 'yellow' },
            { value: 90, color: 'green' }
          ]
        }
      ]
    }
  ]
});

console.log(`Dashboard created: ${perfDashboard.url}`);
```

## Integration with Monitoring Tools

### Grafana Integration

Export metrics to Grafana:

```javascript
const grafana = new GrafanaIntegration({
  apiKey: process.env.MONITORING_API_KEY,
  grafanaUrl: 'https://grafana.company.com',
  grafanaApiKey: process.env.GRAFANA_API_KEY
});

// Create data source
const dataSource = await grafana.createDataSource({
  name: 'YourSearch Metrics',
  type: 'prometheus',
  url: 'https://metrics.yoursearch.com/prometheus',
  access: 'proxy',
  basicAuth: true,
  basicAuthUser: process.env.METRICS_USER,
  basicAuthPassword: process.env.METRICS_PASSWORD
});

// Import dashboard
const dashboard = await grafana.importDashboard({
  dashboard: {
    title: 'Search Performance',
    tags: ['search', 'performance'],
    timezone: 'browser',
    panels: [
      {
        title: 'Query Rate',
        type: 'graph',
        targets: [
          {
            expr: 'rate(search_queries_total[5m])',
            legendFormat: 'Queries/sec'
          }
        ],
        gridPos: { x: 0, y: 0, w: 12, h: 8 }
      },
      {
        title: 'Response Time',
        type: 'graph',
        targets: [
          {
            expr: 'histogram_quantile(0.50, search_response_time_bucket)',
            legendFormat: 'p50'
          },
          {
            expr: 'histogram_quantile(0.95, search_response_time_bucket)',
            legendFormat: 'p95'
          },
          {
            expr: 'histogram_quantile(0.99, search_response_time_bucket)',
            legendFormat: 'p99'
          }
        ],
        gridPos: { x: 12, y: 0, w: 12, h: 8 }
      }
    ]
  },
  overwrite: true,
  folderId: 0
});

console.log(`Grafana dashboard: ${dashboard.url}`);
```

### Prometheus Integration

Configure Prometheus scraping:

```yaml
# prometheus.yml
scrape_configs:
  - job_name: 'yoursearch-api'
    scrape_interval: 15s
    scrape_timeout: 10s
    metrics_path: '/metrics'
    static_configs:
      - targets:
          - 'api.yoursearch.com:9090'
    relabel_configs:
      - source_labels: [__address__]
        target_label: instance
      - source_labels: [__address__]
        target_label: __param_target
      - source_labels: [__param_target]
        target_label: instance
      - target_label: __address__
        replacement: 'api.yoursearch.com:9090'

  - job_name: 'yoursearch-search-engine'
    scrape_interval: 15s
    static_configs:
      - targets:
          - 'search1.yoursearch.com:9091'
          - 'search2.yoursearch.com:9091'
          - 'search3.yoursearch.com:9091'
    labels:
      service: 'search-engine'
```

Example metrics endpoint implementation:

```javascript
const express = require('express');
const client = require('prom-client');

const app = express();
const register = new client.Registry();

// Create metrics
const searchCounter = new client.Counter({
  name: 'search_queries_total',
  help: 'Total number of search queries',
  labelNames: ['status', 'type'],
  registers: [register]
});

const searchDuration = new client.Histogram({
  name: 'search_response_time',
  help: 'Search response time in milliseconds',
  labelNames: ['status'],
  buckets: [10, 50, 100, 200, 500, 1000, 2000, 5000],
  registers: [register]
});

const activeQueries = new client.Gauge({
  name: 'search_active_queries',
  help: 'Number of currently active search queries',
  registers: [register]
});

// Collect default metrics
client.collectDefaultMetrics({ register });

// Expose metrics endpoint
app.get('/metrics', async (req, res) => {
  res.set('Content-Type', register.contentType);
  res.end(await register.metrics());
});

// Track search metrics
app.post('/search', async (req, res) => {
  const start = Date.now();
  activeQueries.inc();

  try {
    const results = await searchEngine.search(req.body);
    const duration = Date.now() - start;

    searchCounter.inc({ status: 'success', type: req.body.type || 'standard' });
    searchDuration.observe({ status: 'success' }, duration);

    res.json(results);
  } catch (error) {
    const duration = Date.now() - start;

    searchCounter.inc({ status: 'error', type: req.body.type || 'standard' });
    searchDuration.observe({ status: 'error' }, duration);

    res.status(500).json({ error: error.message });
  } finally {
    activeQueries.dec();
  }
});

app.listen(9090);
```

### Datadog Integration

Send metrics to Datadog:

```javascript
const { StatsD } = require('node-dogstatsd');

const dogstatsd = new StatsD({
  host: 'localhost',
  port: 8125,
  globalTags: {
    env: 'production',
    service: 'search-api'
  }
});

class DatadogMonitor {
  // Track search latency
  trackSearch(query, duration, status) {
    // Send timing metric
    dogstatsd.timing('search.response_time', duration, {
      status: status,
      query_type: query.type || 'standard'
    });

    // Increment counter
    dogstatsd.increment('search.queries', 1, {
      status: status,
      query_type: query.type || 'standard'
    });

    // Track distribution
    dogstatsd.distribution('search.latency', duration, {
      status: status
    });
  }

  // Track concurrent queries
  trackConcurrency(count) {
    dogstatsd.gauge('search.concurrent_queries', count);
  }

  // Track cache performance
  trackCache(hit) {
    dogstatsd.increment('search.cache', 1, {
      result: hit ? 'hit' : 'miss'
    });

    dogstatsd.gauge('search.cache.hit_rate',
      this.calculateHitRate(),
      {
        interval: '1m'
      }
    );
  }

  // Track errors
  trackError(error, context) {
    dogstatsd.increment('search.errors', 1, {
      error_type: error.type,
      severity: error.severity
    });

    // Send event to Datadog
    dogstatsd.event(
      'Search Error',
      `Error occurred: ${error.message}`,
      {
        alert_type: error.severity === 'critical' ? 'error' : 'warning',
        tags: {
          error_type: error.type,
          environment: 'production'
        }
      }
    );
  }

  // Send custom metrics
  trackCustomMetric(name, value, tags = {}) {
    dogstatsd.gauge(`search.custom.${name}`, value, tags);
  }

  calculateHitRate() {
    // Calculate cache hit rate
    return 0.87; // Example
  }
}

// Usage
const monitor = new DatadogMonitor();

app.post('/search', async (req, res) => {
  const start = Date.now();

  try {
    monitor.trackConcurrency(getCurrentConcurrency());

    const results = await searchEngine.search(req.body);
    const duration = Date.now() - start;

    monitor.trackSearch(req.body, duration, 'success');
    monitor.trackCache(results.fromCache);

    res.json(results);
  } catch (error) {
    const duration = Date.now() - start;

    monitor.trackSearch(req.body, duration, 'error');
    monitor.trackError(error, { query: req.body });

    res.status(500).json({ error: error.message });
  }
});
```

### New Relic Integration

```javascript
const newrelic = require('newrelic');

class NewRelicMonitor {
  // Track custom transaction
  trackSearch(query, callback) {
    return newrelic.startWebTransaction('search-query', async function() {
      const transaction = newrelic.getTransaction();

      // Add custom attributes
      newrelic.addCustomAttributes({
        'query.text': query.text,
        'query.type': query.type,
        'query.filters': JSON.stringify(query.filters)
      });

      try {
        const results = await callback();

        // Track success metric
        newrelic.recordMetric('Custom/Search/Success', 1);
        newrelic.recordMetric('Custom/Search/ResultCount', results.total);

        return results;
      } catch (error) {
        // Track error
        newrelic.noticeError(error, {
          'query.text': query.text,
          'error.type': error.constructor.name
        });

        newrelic.recordMetric('Custom/Search/Error', 1);
        throw error;
      } finally {
        transaction.end();
      }
    });
  }

  // Track custom metrics
  recordMetric(name, value) {
    newrelic.recordMetric(`Custom/Search/${name}`, value);
  }

  // Record custom event
  recordEvent(eventType, attributes) {
    newrelic.recordCustomEvent(eventType, attributes);
  }
}

// Usage
const monitor = new NewRelicMonitor();

app.post('/search', async (req, res) => {
  try {
    const results = await monitor.trackSearch(req.body, async () => {
      return await searchEngine.search(req.body);
    });

    res.json(results);
  } catch (error) {
    res.status(500).json({ error: error.message });
  }
});
```

## Best Practices

1. **Set Appropriate Thresholds**: Base alert thresholds on historical data and SLAs
2. **Use Multiple Percentiles**: Track P50, P95, and P99 for complete latency picture
3. **Monitor Trends**: Watch for gradual degradation, not just absolute values
4. **Test Alerts**: Regularly test alert configurations and escalation policies
5. **Avoid Alert Fatigue**: Configure meaningful alerts with appropriate severity levels
6. **Document Runbooks**: Create runbooks for common alert scenarios
7. **Regular Review**: Review and adjust monitoring configurations quarterly
8. **Correlate Metrics**: Look at multiple metrics together for better insights

## Next Steps

- [Alert Configuration](./alerts.md) - Configure detailed alerting rules
- [Analytics Overview](../analytics/overview.md) - View analytics dashboards
- [Custom Events](../analytics/custom-events.md) - Track custom events
- [API Reference](../api/reference.md) - Complete API documentation
