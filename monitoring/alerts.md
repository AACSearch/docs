# Alert Configuration

Configure comprehensive alerting for your search application with support for multiple alert types, notification channels, and intelligent escalation policies.

## Alert Types

### Performance Alerts

Monitor and alert on performance degradation:

#### Response Time Alerts

```javascript
import { AlertManager } from '@yoursearch/monitoring';

const alerts = new AlertManager({
  apiKey: process.env.MONITORING_API_KEY,
  environment: 'production'
});

// Warning: P95 latency elevated
const p95Warning = await alerts.create({
  name: 'Elevated P95 Response Time',
  type: 'performance',
  metric: 'response_time.p95',
  condition: {
    operator: 'greater_than',
    threshold: 500, // milliseconds
    duration: 300, // Must persist for 5 minutes
    evaluationInterval: 60 // Check every minute
  },
  severity: 'warning',
  message: 'P95 response time is {{value}}ms (threshold: {{threshold}}ms)',
  channels: ['slack', 'email'],
  tags: ['performance', 'latency'],
  enabled: true
});

// Critical: P99 latency very high
const p99Critical = await alerts.create({
  name: 'Critical P99 Response Time',
  type: 'performance',
  metric: 'response_time.p99',
  condition: {
    operator: 'greater_than',
    threshold: 2000,
    duration: 60 // Alert after 1 minute
  },
  severity: 'critical',
  message: 'P99 response time critically high at {{value}}ms',
  channels: ['pagerduty', 'slack', 'sms'],
  escalationPolicy: 'critical-performance',
  runbook: 'https://docs.company.com/runbooks/high-latency',
  enabled: true
});

// Anomaly: Unusual response time pattern
const latencyAnomaly = await alerts.create({
  name: 'Response Time Anomaly',
  type: 'performance',
  metric: 'response_time.avg',
  condition: {
    type: 'anomaly',
    sensitivity: 'medium', // low, medium, high
    trainingWindow: '7d', // Use last 7 days as baseline
    deviationThreshold: 2.5 // Standard deviations
  },
  severity: 'warning',
  message: 'Unusual response time pattern detected',
  channels: ['slack'],
  enabled: true
});
```

#### Throughput Alerts

```javascript
// Alert on low throughput
const lowThroughput = await alerts.create({
  name: 'Low Query Throughput',
  type: 'performance',
  metric: 'throughput.rps',
  condition: {
    operator: 'less_than',
    threshold: 50, // RPS
    duration: 300,
    compareWith: 'baseline', // Compare with historical baseline
    baselineWindow: '7d'
  },
  severity: 'warning',
  message: 'Query throughput dropped to {{value}} RPS (baseline: {{baseline}})',
  channels: ['slack'],
  enabled: true
});

// Alert on sudden traffic spike
const trafficSpike = await alerts.create({
  name: 'Traffic Spike Detected',
  type: 'performance',
  metric: 'throughput.rps',
  condition: {
    type: 'rate_of_change',
    threshold: 100, // 100% increase
    window: 300, // Over 5 minutes
    operator: 'greater_than'
  },
  severity: 'warning',
  message: 'Traffic increased by {{change_percent}}% in last {{window}} seconds',
  channels: ['slack'],
  actions: [
    {
      type: 'autoscale',
      targetCapacity: 'increase',
      percentage: 50
    }
  ],
  enabled: true
});

// Alert on capacity utilization
const highConcurrency = await alerts.create({
  name: 'High Concurrent Requests',
  type: 'performance',
  metric: 'concurrency.percentage',
  condition: {
    operator: 'greater_than',
    threshold: 80, // 80% of capacity
    duration: 180
  },
  severity: 'warning',
  message: 'Concurrent request utilization at {{value}}%',
  channels: ['slack', 'email'],
  actions: [
    {
      type: 'autoscale',
      targetCapacity: 'increase'
    }
  ],
  enabled: true
});
```

### Error Alerts

Monitor application errors and failures:

#### Error Rate Alerts

```javascript
// Warning: Elevated error rate
const errorRateWarning = await alerts.create({
  name: 'Elevated Error Rate',
  type: 'error',
  metric: 'errors.rate',
  condition: {
    operator: 'greater_than',
    threshold: 0.02, // 2%
    duration: 300
  },
  severity: 'warning',
  message: 'Error rate at {{value}}% (threshold: {{threshold}}%)',
  channels: ['slack'],
  tags: ['errors', 'reliability'],
  enabled: true
});

// Critical: High error rate
const errorRateCritical = await alerts.create({
  name: 'Critical Error Rate',
  type: 'error',
  metric: 'errors.rate',
  condition: {
    operator: 'greater_than',
    threshold: 0.05, // 5%
    duration: 60
  },
  severity: 'critical',
  message: 'Error rate critically high at {{value}}%',
  channels: ['pagerduty', 'slack', 'email'],
  escalationPolicy: 'critical-errors',
  runbook: 'https://docs.company.com/runbooks/high-error-rate',
  enabled: true
});

// Alert on specific error types
const timeoutErrors = await alerts.create({
  name: 'High Timeout Error Rate',
  type: 'error',
  metric: 'errors.by_type',
  condition: {
    operator: 'greater_than',
    threshold: 100, // count
    duration: 300,
    filter: {
      error_type: 'timeout'
    }
  },
  severity: 'warning',
  message: '{{value}} timeout errors in last 5 minutes',
  channels: ['slack'],
  enabled: true
});

// Alert on HTTP status codes
const serverErrors = await alerts.create({
  name: 'High 5xx Error Rate',
  type: 'error',
  metric: 'http.status_codes.5xx',
  condition: {
    operator: 'greater_than',
    threshold: 50, // count
    duration: 60
  },
  severity: 'critical',
  message: '{{value}} server errors detected',
  channels: ['pagerduty', 'slack'],
  enabled: true
});
```

#### Error Spike Detection

```javascript
// Detect sudden error spikes
const errorSpike = await alerts.create({
  name: 'Error Spike Detected',
  type: 'error',
  metric: 'errors.count',
  condition: {
    type: 'spike',
    threshold: 200, // 200% increase
    window: 300,
    baseline: 'auto'
  },
  severity: 'critical',
  message: 'Error count spiked by {{change_percent}}%',
  channels: ['pagerduty', 'slack'],
  actions: [
    {
      type: 'circuit_breaker',
      enabled: true
    }
  ],
  enabled: true
});

// Alert on new error types
const newErrorType = await alerts.create({
  name: 'New Error Type Detected',
  type: 'error',
  metric: 'errors.types',
  condition: {
    type: 'new_value',
    lookbackWindow: '24h'
  },
  severity: 'warning',
  message: 'New error type detected: {{error_type}}',
  channels: ['slack'],
  enabled: true
});
```

### Usage Alerts

Monitor usage patterns and quotas:

#### Quota Alerts

```javascript
// Alert on API quota usage
const quotaWarning = await alerts.create({
  name: 'API Quota Warning',
  type: 'usage',
  metric: 'usage.quota_percentage',
  condition: {
    operator: 'greater_than',
    threshold: 80, // 80% of quota
    duration: 0 // Immediate
  },
  severity: 'warning',
  message: 'API quota at {{value}}% for account {{account_id}}',
  channels: ['email'],
  groupBy: ['account_id'],
  enabled: true
});

// Critical quota threshold
const quotaCritical = await alerts.create({
  name: 'API Quota Critical',
  type: 'usage',
  metric: 'usage.quota_percentage',
  condition: {
    operator: 'greater_than',
    threshold: 95,
    duration: 0
  },
  severity: 'critical',
  message: 'API quota at {{value}}% for account {{account_id}}',
  channels: ['email', 'slack'],
  actions: [
    {
      type: 'notify_customer',
      template: 'quota_warning'
    }
  ],
  enabled: true
});
```

#### Rate Limit Alerts

```javascript
// Alert on rate limit hits
const rateLimitHits = await alerts.create({
  name: 'Rate Limit Exceeded',
  type: 'usage',
  metric: 'rate_limit.hits',
  condition: {
    operator: 'greater_than',
    threshold: 100, // count
    duration: 300,
    groupBy: ['account_id']
  },
  severity: 'warning',
  message: 'Account {{account_id}} hit rate limit {{value}} times',
  channels: ['slack'],
  enabled: true
});

// Alert on abnormal usage
const abnormalUsage = await alerts.create({
  name: 'Abnormal Usage Pattern',
  type: 'usage',
  metric: 'usage.requests_per_hour',
  condition: {
    type: 'anomaly',
    sensitivity: 'high',
    groupBy: ['account_id']
  },
  severity: 'warning',
  message: 'Abnormal usage detected for account {{account_id}}',
  channels: ['slack', 'email'],
  actions: [
    {
      type: 'flag_for_review',
      reason: 'abnormal_usage'
    }
  ],
  enabled: true
});
```

### Security Alerts

Monitor security-related events:

#### Authentication Alerts

```javascript
// Multiple failed login attempts
const failedLogins = await alerts.create({
  name: 'Multiple Failed Login Attempts',
  type: 'security',
  metric: 'auth.failed_attempts',
  condition: {
    operator: 'greater_than',
    threshold: 5,
    duration: 300,
    groupBy: ['ip_address', 'account_id']
  },
  severity: 'warning',
  message: '{{value}} failed login attempts from {{ip_address}}',
  channels: ['security', 'slack'],
  actions: [
    {
      type: 'block_ip',
      duration: 3600 // 1 hour
    }
  ],
  enabled: true
});

// Unauthorized access attempts
const unauthorizedAccess = await alerts.create({
  name: 'Unauthorized Access Attempts',
  type: 'security',
  metric: 'auth.unauthorized_attempts',
  condition: {
    operator: 'greater_than',
    threshold: 10,
    duration: 60
  },
  severity: 'critical',
  message: '{{value}} unauthorized access attempts detected',
  channels: ['security', 'pagerduty'],
  runbook: 'https://docs.company.com/security/unauthorized-access',
  enabled: true
});
```

#### Suspicious Activity

```javascript
// Detect credential stuffing
const credentialStuffing = await alerts.create({
  name: 'Potential Credential Stuffing',
  type: 'security',
  metric: 'auth.failed_attempts',
  condition: {
    operator: 'greater_than',
    threshold: 100,
    duration: 300,
    groupBy: ['ip_address']
  },
  severity: 'critical',
  message: 'Potential credential stuffing from {{ip_address}}',
  channels: ['security', 'pagerduty'],
  actions: [
    {
      type: 'block_ip',
      duration: 86400 // 24 hours
    },
    {
      type: 'trigger_captcha',
      enabled: true
    }
  ],
  enabled: true
});

// Unusual API key usage
const suspiciousApiUsage = await alerts.create({
  name: 'Suspicious API Key Usage',
  type: 'security',
  metric: 'api.requests',
  condition: {
    type: 'anomaly',
    sensitivity: 'high',
    groupBy: ['api_key'],
    additionalFilters: {
      unusual_patterns: ['geographic_mismatch', 'time_anomaly', 'volume_spike']
    }
  },
  severity: 'warning',
  message: 'Suspicious activity detected for API key {{api_key}}',
  channels: ['security', 'email'],
  actions: [
    {
      type: 'flag_api_key',
      reason: 'suspicious_activity'
    }
  ],
  enabled: true
});
```

## Notification Channels

### Email Notifications

```javascript
// Configure email channel
const emailChannel = await alerts.createChannel({
  type: 'email',
  name: 'Engineering Team',
  config: {
    recipients: [
      'engineering@company.com',
      'devops@company.com'
    ],
    subject: '[{{severity}}] {{alert_name}}',
    template: 'standard',
    includeMetrics: true,
    includeGraphs: true,
    sendResolved: true
  },
  enabled: true
});

// HTML email template
const customEmailTemplate = {
  subject: '[{{severity}}] {{alert_name}}',
  html: `
    <h2 style="color: {{severity_color}}">{{alert_name}}</h2>
    <p><strong>Severity:</strong> {{severity}}</p>
    <p><strong>Time:</strong> {{timestamp}}</p>
    <p><strong>Message:</strong> {{message}}</p>

    <h3>Metrics</h3>
    <ul>
      <li>Current Value: {{current_value}}</li>
      <li>Threshold: {{threshold}}</li>
      <li>Duration: {{duration}}s</li>
    </ul>

    <h3>Actions</h3>
    <a href="{{dashboard_url}}" style="background: #007bff; color: white; padding: 10px 20px; text-decoration: none; border-radius: 4px;">
      View Dashboard
    </a>
    <a href="{{runbook_url}}" style="background: #28a745; color: white; padding: 10px 20px; text-decoration: none; border-radius: 4px; margin-left: 10px;">
      View Runbook
    </a>
  `,
  includeAttachments: true,
  attachments: [
    {
      type: 'graph',
      metric: '{{metric}}',
      timeRange: '1h'
    }
  ]
};
```

### Slack Notifications

```javascript
// Configure Slack channel
const slackChannel = await alerts.createChannel({
  type: 'slack',
  name: 'Alerts Channel',
  config: {
    webhookUrl: process.env.SLACK_WEBHOOK_URL,
    channel: '#alerts',
    username: 'Search Monitoring',
    iconEmoji: ':warning:',
    mentionUsers: {
      critical: ['@oncall', '@team-lead'],
      warning: [],
      info: []
    },
    includeMetrics: true,
    includeActions: true,
    sendResolved: true
  },
  enabled: true
});

// Custom Slack message format
const slackMessageTemplate = {
  attachments: [
    {
      color: '{{severity_color}}',
      title: '{{alert_name}}',
      title_link: '{{dashboard_url}}',
      text: '{{message}}',
      fields: [
        {
          title: 'Severity',
          value: '{{severity}}',
          short: true
        },
        {
          title: 'Environment',
          value: '{{environment}}',
          short: true
        },
        {
          title: 'Current Value',
          value: '{{current_value}}',
          short: true
        },
        {
          title: 'Threshold',
          value: '{{threshold}}',
          short: true
        },
        {
          title: 'Time',
          value: '{{timestamp}}',
          short: false
        }
      ],
      actions: [
        {
          type: 'button',
          text: 'View Dashboard',
          url: '{{dashboard_url}}'
        },
        {
          type: 'button',
          text: 'View Runbook',
          url: '{{runbook_url}}',
          style: 'primary'
        },
        {
          type: 'button',
          text: 'Acknowledge',
          url: '{{acknowledge_url}}',
          style: 'danger'
        }
      ],
      footer: 'Search Monitoring',
      footer_icon: 'https://platform.slack-edge.com/img/default_application_icon.png',
      ts: '{{timestamp_unix}}'
    }
  ]
};
```

### Webhook Notifications

```javascript
// Configure webhook channel
const webhookChannel = await alerts.createChannel({
  type: 'webhook',
  name: 'Custom Integration',
  config: {
    url: 'https://api.company.com/alerts',
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      'Authorization': `Bearer ${process.env.WEBHOOK_TOKEN}`,
      'X-Alert-Source': 'search-monitoring'
    },
    payload: {
      alert: {
        name: '{{alert_name}}',
        severity: '{{severity}}',
        message: '{{message}}',
        timestamp: '{{timestamp}}',
        metric: {
          name: '{{metric}}',
          value: '{{current_value}}',
          threshold: '{{threshold}}'
        },
        environment: '{{environment}}',
        tags: '{{tags}}',
        dashboardUrl: '{{dashboard_url}}',
        runbookUrl: '{{runbook_url}}'
      }
    },
    retryPolicy: {
      maxRetries: 3,
      retryDelay: 1000,
      backoffMultiplier: 2
    },
    timeout: 5000
  },
  enabled: true
});

// Webhook with authentication
const authenticatedWebhook = await alerts.createChannel({
  type: 'webhook',
  name: 'Authenticated Webhook',
  config: {
    url: 'https://api.company.com/alerts',
    method: 'POST',
    auth: {
      type: 'oauth2',
      clientId: process.env.OAUTH_CLIENT_ID,
      clientSecret: process.env.OAUTH_CLIENT_SECRET,
      tokenUrl: 'https://auth.company.com/oauth/token',
      scope: 'alerts:write'
    },
    headers: {
      'Content-Type': 'application/json'
    },
    payload: '{{alert_json}}'
  },
  enabled: true
});
```

### SMS Notifications

```javascript
// Configure SMS channel
const smsChannel = await alerts.createChannel({
  type: 'sms',
  name: 'On-Call SMS',
  config: {
    provider: 'twilio', // twilio, aws_sns
    credentials: {
      accountSid: process.env.TWILIO_ACCOUNT_SID,
      authToken: process.env.TWILIO_AUTH_TOKEN,
      from: '+1234567890'
    },
    recipients: [
      {
        name: 'On-Call Engineer',
        number: '+1234567891',
        severities: ['critical']
      },
      {
        name: 'Team Lead',
        number: '+1234567892',
        severities: ['critical']
      }
    ],
    messageTemplate: '[{{severity}}] {{alert_name}}: {{message}}',
    rateLimit: {
      maxPerHour: 10,
      maxPerDay: 50
    },
    quietHours: {
      enabled: false
    }
  },
  enabled: true
});
```

### PagerDuty Integration

```javascript
// Configure PagerDuty channel
const pagerdutyChannel = await alerts.createChannel({
  type: 'pagerduty',
  name: 'PagerDuty Incidents',
  config: {
    integrationKey: process.env.PAGERDUTY_INTEGRATION_KEY,
    apiKey: process.env.PAGERDUTY_API_KEY,
    serviceId: 'PXXXXXX',
    urgency: {
      critical: 'high',
      warning: 'low',
      info: 'low'
    },
    dedupKey: '{{alert_id}}',
    autoResolve: true,
    includeMetrics: true,
    includeLinks: {
      dashboard: '{{dashboard_url}}',
      runbook: '{{runbook_url}}'
    }
  },
  enabled: true
});

// Create PagerDuty incident with custom payload
const pagerdutyPayload = {
  routing_key: process.env.PAGERDUTY_INTEGRATION_KEY,
  event_action: 'trigger',
  dedup_key: '{{alert_id}}',
  payload: {
    summary: '{{alert_name}}: {{message}}',
    severity: '{{severity}}',
    source: 'search-monitoring',
    timestamp: '{{timestamp}}',
    component: '{{component}}',
    group: '{{environment}}',
    class: '{{alert_type}}',
    custom_details: {
      metric: '{{metric}}',
      current_value: '{{current_value}}',
      threshold: '{{threshold}}',
      duration: '{{duration}}',
      dashboard_url: '{{dashboard_url}}',
      runbook_url: '{{runbook_url}}'
    }
  },
  links: [
    {
      href: '{{dashboard_url}}',
      text: 'View Dashboard'
    },
    {
      href: '{{runbook_url}}',
      text: 'View Runbook'
    }
  ]
};
```

## Custom Alert Rules

### Composite Conditions

Create alerts with multiple conditions:

```javascript
// Alert when multiple metrics degrade
const compositeAlert = await alerts.create({
  name: 'Performance Degradation',
  type: 'composite',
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
    },
    {
      metric: 'cache.hit_rate',
      operator: 'less_than',
      threshold: 0.70
    }
  ],
  logic: 'AND', // All conditions must be true
  duration: 300,
  severity: 'warning',
  message: 'Multiple performance indicators degraded',
  channels: ['slack', 'email'],
  enabled: true
});

// Alert when any critical metric fails
const criticalAnyAlert = await alerts.create({
  name: 'Critical Service Issue',
  type: 'composite',
  conditions: [
    {
      metric: 'availability.health',
      operator: 'equals',
      value: 'down'
    },
    {
      metric: 'errors.rate',
      operator: 'greater_than',
      threshold: 0.10
    },
    {
      metric: 'response_time.p99',
      operator: 'greater_than',
      threshold: 5000
    }
  ],
  logic: 'OR', // Any condition triggers alert
  duration: 60,
  severity: 'critical',
  message: 'Critical service issue detected',
  channels: ['pagerduty', 'slack', 'sms'],
  escalationPolicy: 'critical-service',
  enabled: true
});
```

### Time-Based Rules

Configure alerts with time-based conditions:

```javascript
// Alert only during business hours
const businessHoursAlert = await alerts.create({
  name: 'Business Hours Performance',
  type: 'performance',
  metric: 'response_time.p95',
  condition: {
    operator: 'greater_than',
    threshold: 300
  },
  timeRestrictions: {
    days: ['monday', 'tuesday', 'wednesday', 'thursday', 'friday'],
    hours: {
      start: '09:00',
      end: '17:00',
      timezone: 'America/New_York'
    }
  },
  severity: 'warning',
  channels: ['slack'],
  enabled: true
});

// Different thresholds by time of day
const dynamicThreshold = await alerts.create({
  name: 'Dynamic Traffic Threshold',
  type: 'performance',
  metric: 'throughput.rps',
  condition: {
    type: 'dynamic_threshold',
    thresholds: [
      {
        hours: { start: '00:00', end: '06:00' },
        threshold: 50,
        operator: 'less_than'
      },
      {
        hours: { start: '06:00', end: '22:00' },
        threshold: 200,
        operator: 'less_than'
      },
      {
        hours: { start: '22:00', end: '23:59' },
        threshold: 100,
        operator: 'less_than'
      }
    ],
    timezone: 'America/New_York'
  },
  severity: 'warning',
  channels: ['slack'],
  enabled: true
});

// Maintenance window silence
const maintenanceWindow = await alerts.createSilence({
  name: 'Weekly Maintenance',
  alerts: ['*'], // All alerts
  schedule: {
    type: 'recurring',
    day: 'sunday',
    time: '02:00',
    duration: 7200, // 2 hours
    timezone: 'UTC'
  },
  reason: 'Scheduled maintenance',
  enabled: true
});
```

### Conditional Alert Routing

Route alerts based on conditions:

```javascript
// Route based on severity
const severityRouting = await alerts.create({
  name: 'Error Rate Monitor',
  type: 'error',
  metric: 'errors.rate',
  condition: {
    operator: 'greater_than',
    threshold: 0.01
  },
  routing: [
    {
      condition: {
        metric: 'errors.rate',
        operator: 'greater_than',
        threshold: 0.05
      },
      severity: 'critical',
      channels: ['pagerduty', 'sms']
    },
    {
      condition: {
        metric: 'errors.rate',
        operator: 'greater_than',
        threshold: 0.02
      },
      severity: 'warning',
      channels: ['slack', 'email']
    },
    {
      default: true,
      severity: 'info',
      channels: ['slack']
    }
  ],
  enabled: true
});

// Route based on customer tier
const customerTierRouting = await alerts.create({
  name: 'Customer API Errors',
  type: 'error',
  metric: 'api.errors',
  condition: {
    operator: 'greater_than',
    threshold: 10,
    groupBy: ['customer_id']
  },
  routing: [
    {
      condition: {
        filter: {
          customer_tier: 'enterprise'
        }
      },
      severity: 'critical',
      channels: ['pagerduty', 'customer-success'],
      actions: [
        {
          type: 'notify_customer',
          immediate: true
        }
      ]
    },
    {
      condition: {
        filter: {
          customer_tier: 'professional'
        }
      },
      severity: 'warning',
      channels: ['email', 'slack']
    },
    {
      default: true,
      severity: 'info',
      channels: ['slack']
    }
  ],
  enabled: true
});
```

## Alert Conditions

### Threshold Conditions

```javascript
// Simple threshold
{
  operator: 'greater_than',
  threshold: 500,
  duration: 300
}

// Range condition
{
  operator: 'between',
  min: 100,
  max: 500,
  duration: 60
}

// Percentage change
{
  operator: 'changed_by',
  percentage: 50, // 50% change
  direction: 'increase', // increase, decrease, any
  window: 300
}

// Missing data
{
  operator: 'no_data',
  duration: 600 // No data for 10 minutes
}
```

### Anomaly Detection

```javascript
// Statistical anomaly
{
  type: 'anomaly',
  algorithm: 'statistical',
  sensitivity: 'medium',
  trainingWindow: '7d',
  deviationThreshold: 2.5, // Standard deviations
  seasonality: 'daily' // daily, weekly, monthly
}

// Machine learning anomaly
{
  type: 'anomaly',
  algorithm: 'ml',
  model: 'isolation_forest',
  sensitivity: 'high',
  trainingData: {
    window: '30d',
    minSamples: 1000
  }
}

// Forecast-based
{
  type: 'anomaly',
  algorithm: 'forecast',
  sensitivity: 'medium',
  forecastWindow: '1h',
  confidenceInterval: 0.95
}
```

### Pattern Matching

```javascript
// Spike detection
{
  type: 'spike',
  threshold: 200, // 200% increase
  window: 300,
  baseline: 'auto' // auto, custom
}

// Drop detection
{
  type: 'drop',
  threshold: -50, // 50% decrease
  window: 300,
  baseline: 'auto'
}

// Flatline detection
{
  type: 'flatline',
  duration: 600, // No change for 10 minutes
  tolerance: 0.01 // 1% tolerance
}

// Oscillation detection
{
  type: 'oscillation',
  period: 300, // 5 minute cycles
  amplitude: 50, // Min amplitude
  cycles: 3 // Min cycles to detect
}
```

## Best Practices

### 1. Alert Design

```javascript
// Good: Specific, actionable alert
const goodAlert = await alerts.create({
  name: 'P95 Response Time Above SLA',
  type: 'performance',
  metric: 'response_time.p95',
  condition: {
    operator: 'greater_than',
    threshold: 500, // Based on SLA
    duration: 300 // Avoid flapping
  },
  severity: 'warning',
  message: 'P95 response time ({{value}}ms) exceeds SLA threshold ({{threshold}}ms)',
  channels: ['slack'],
  runbook: 'https://docs.company.com/runbooks/high-latency',
  tags: ['sla', 'customer-impact'],
  enabled: true
});

// Bad: Vague, noisy alert
const badAlert = await alerts.create({
  name: 'Something Wrong',
  metric: 'some_metric',
  condition: {
    operator: 'greater_than',
    threshold: 1,
    duration: 0 // Will trigger constantly
  },
  severity: 'critical', // Everything is critical
  message: 'Check the system', // No context
  channels: ['pagerduty', 'sms', 'email', 'slack'], // Too many channels
  enabled: true
});
```

### 2. Alert Fatigue Prevention

```javascript
// Use appropriate durations
const sustainedIssue = await alerts.create({
  name: 'Sustained High Latency',
  metric: 'response_time.p95',
  condition: {
    operator: 'greater_than',
    threshold: 500,
    duration: 300 // Only alert if sustained
  },
  severity: 'warning',
  channels: ['slack'],
  enabled: true
});

// Implement alert grouping
const groupedAlert = await alerts.create({
  name: 'Multiple Server Errors',
  metric: 'errors.count',
  condition: {
    operator: 'greater_than',
    threshold: 10
  },
  grouping: {
    enabled: true,
    window: 600, // Group alerts within 10 minutes
    maxAlerts: 1 // Send only one notification
  },
  severity: 'warning',
  channels: ['slack'],
  enabled: true
});

// Use escalation appropriately
const escalatedAlert = await alerts.create({
  name: 'Critical Database Issue',
  metric: 'database.connection_errors',
  condition: {
    operator: 'greater_than',
    threshold: 5
  },
  severity: 'critical',
  channels: ['slack'],
  escalationPolicy: {
    enabled: true,
    levels: [
      { delay: 0, channels: ['slack'] },
      { delay: 300, channels: ['pagerduty'] }, // Escalate after 5 min
      { delay: 900, channels: ['sms'] } // Further escalate after 15 min
    ],
    resolveOnAck: false
  },
  enabled: true
});
```

### 3. Alert Documentation

```javascript
// Well-documented alert
const documentedAlert = await alerts.create({
  name: 'High Memory Usage',
  description: 'Alerts when memory usage exceeds 85% for sustained period',
  type: 'performance',
  metric: 'system.memory.percentage',
  condition: {
    operator: 'greater_than',
    threshold: 85,
    duration: 300
  },
  severity: 'warning',
  message: 'Memory usage at {{value}}% (threshold: {{threshold}}%)',
  channels: ['slack'],
  runbook: 'https://docs.company.com/runbooks/high-memory',
  tags: ['infrastructure', 'capacity'],
  metadata: {
    owner: 'platform-team',
    sla: 'tier-1',
    impact: 'May cause service degradation if not addressed',
    troubleshooting: [
      'Check for memory leaks in application',
      'Review recent deployments',
      'Consider scaling up instances'
    ]
  },
  enabled: true
});
```

### 4. Testing Alerts

```javascript
// Test alert configuration
const testAlert = async (alertId) => {
  // Trigger test notification
  await alerts.test(alertId, {
    mockData: {
      current_value: 750,
      threshold: 500,
      duration: 300
    },
    channels: ['slack'] // Test specific channel
  });
};

// Validate alert before enabling
const validateAlert = async (config) => {
  const validation = await alerts.validate(config);

  if (!validation.valid) {
    console.error('Alert validation failed:', validation.errors);
    return false;
  }

  console.log('Alert validation passed');
  return true;
};
```

## Complete Examples

### Example 1: Production-Ready Alert Setup

```javascript
class ProductionAlertSetup {
  constructor() {
    this.alerts = new AlertManager({
      apiKey: process.env.MONITORING_API_KEY,
      environment: 'production'
    });
  }

  async setupAll() {
    // Setup channels
    await this.setupChannels();

    // Setup performance alerts
    await this.setupPerformanceAlerts();

    // Setup error alerts
    await this.setupErrorAlerts();

    // Setup security alerts
    await this.setupSecurityAlerts();

    // Setup escalation policies
    await this.setupEscalationPolicies();
  }

  async setupChannels() {
    // Slack for general alerts
    await this.alerts.createChannel({
      type: 'slack',
      name: 'general-alerts',
      config: {
        webhookUrl: process.env.SLACK_WEBHOOK_URL,
        channel: '#alerts',
        sendResolved: true
      }
    });

    // PagerDuty for critical alerts
    await this.alerts.createChannel({
      type: 'pagerduty',
      name: 'critical-alerts',
      config: {
        integrationKey: process.env.PAGERDUTY_KEY,
        autoResolve: true
      }
    });

    // Email for team notifications
    await this.alerts.createChannel({
      type: 'email',
      name: 'team-email',
      config: {
        recipients: ['team@company.com'],
        includeGraphs: true
      }
    });
  }

  async setupPerformanceAlerts() {
    // Response time alerts
    await this.alerts.create({
      name: 'High P95 Latency',
      metric: 'response_time.p95',
      condition: {
        operator: 'greater_than',
        threshold: 500,
        duration: 300
      },
      severity: 'warning',
      channels: ['general-alerts'],
      runbook: 'https://docs.company.com/runbooks/latency',
      enabled: true
    });

    // Throughput alerts
    await this.alerts.create({
      name: 'Low Throughput',
      metric: 'throughput.rps',
      condition: {
        type: 'anomaly',
        sensitivity: 'medium'
      },
      severity: 'warning',
      channels: ['general-alerts'],
      enabled: true
    });
  }

  async setupErrorAlerts() {
    // Error rate
    await this.alerts.create({
      name: 'High Error Rate',
      metric: 'errors.rate',
      condition: {
        operator: 'greater_than',
        threshold: 0.05,
        duration: 180
      },
      severity: 'critical',
      channels: ['critical-alerts', 'general-alerts'],
      escalationPolicy: 'critical-errors',
      enabled: true
    });

    // Specific error types
    await this.alerts.create({
      name: 'Database Connection Errors',
      metric: 'errors.by_type',
      condition: {
        operator: 'greater_than',
        threshold: 10,
        filter: { error_type: 'database_connection' }
      },
      severity: 'critical',
      channels: ['critical-alerts'],
      enabled: true
    });
  }

  async setupSecurityAlerts() {
    // Authentication failures
    await this.alerts.create({
      name: 'Multiple Failed Logins',
      metric: 'auth.failed_attempts',
      condition: {
        operator: 'greater_than',
        threshold: 5,
        duration: 300,
        groupBy: ['ip_address']
      },
      severity: 'warning',
      channels: ['general-alerts'],
      actions: [
        { type: 'block_ip', duration: 3600 }
      ],
      enabled: true
    });
  }

  async setupEscalationPolicies() {
    await this.alerts.createEscalationPolicy({
      name: 'critical-errors',
      levels: [
        { delay: 0, channels: ['general-alerts'] },
        { delay: 300, channels: ['critical-alerts'] },
        { delay: 900, channels: ['team-email'] }
      ]
    });
  }
}

// Setup alerts
const setup = new ProductionAlertSetup();
await setup.setupAll();
```

## Next Steps

- [Performance Monitoring](./performance.md) - Monitor system performance metrics
- [Analytics Overview](../analytics/overview.md) - View analytics dashboards
- [Custom Events](../analytics/custom-events.md) - Track custom analytics events
- [API Reference](../api/reference.md) - Complete API documentation
