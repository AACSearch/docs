# REST API Analytics

## Overview

The Analytics API provides comprehensive insights into search behavior, document performance, user engagement, and system usage. Track metrics, generate reports, and analyze trends over time.

## Search Analytics

### Get Search Metrics

Retrieve search performance metrics for a specified time range.

```bash
curl -X GET "https://api.example.com/api/v1/analytics/search?start_date=2025-10-01&end_date=2025-10-22&granularity=day" \
  -H "Authorization: Bearer sk_live_abc123def456ghi789"
```

#### Response

```json
{
  "status": "success",
  "data": {
    "metrics": {
      "total_searches": 15678,
      "unique_queries": 3456,
      "average_results": 12.5,
      "average_response_time_ms": 45,
      "zero_result_searches": 234,
      "zero_result_rate": 0.015
    },
    "time_series": [
      {
        "date": "2025-10-01",
        "searches": 712,
        "unique_queries": 156,
        "avg_response_time_ms": 42
      },
      {
        "date": "2025-10-02",
        "searches": 698,
        "unique_queries": 149,
        "avg_response_time_ms": 48
      }
    ],
    "period": {
      "start": "2025-10-01T00:00:00Z",
      "end": "2025-10-22T23:59:59Z",
      "granularity": "day"
    }
  }
}
```

### Top Search Queries

Get the most popular search queries.

```bash
curl -X GET "https://api.example.com/api/v1/analytics/search/top-queries?limit=20&start_date=2025-10-01&end_date=2025-10-22" \
  -H "Authorization: Bearer sk_live_abc123def456ghi789"
```

#### Response

```json
{
  "status": "success",
  "data": {
    "queries": [
      {
        "query": "machine learning",
        "count": 456,
        "unique_users": 234,
        "avg_results": 15,
        "click_through_rate": 0.75,
        "zero_results": 0
      },
      {
        "query": "deep learning",
        "count": 389,
        "unique_users": 198,
        "avg_results": 12,
        "click_through_rate": 0.72,
        "zero_results": 0
      },
      {
        "query": "neural networks",
        "count": 345,
        "unique_users": 176,
        "avg_results": 18,
        "click_through_rate": 0.68,
        "zero_results": 0
      }
    ],
    "total": 3456,
    "limit": 20,
    "period": {
      "start": "2025-10-01T00:00:00Z",
      "end": "2025-10-22T23:59:59Z"
    }
  }
}
```

### Failed Searches

Identify searches that returned no results.

```bash
curl -X GET "https://api.example.com/api/v1/analytics/search/failed?limit=50&start_date=2025-10-15&end_date=2025-10-22" \
  -H "Authorization: Bearer sk_live_abc123def456ghi789"
```

#### Response

```json
{
  "status": "success",
  "data": {
    "failed_queries": [
      {
        "query": "quantum computing basics",
        "count": 23,
        "last_searched": "2025-10-22T10:30:00Z"
      },
      {
        "query": "blockchain tutorial",
        "count": 18,
        "last_searched": "2025-10-22T09:15:00Z"
      },
      {
        "query": "rust programming guide",
        "count": 15,
        "last_searched": "2025-10-21T16:45:00Z"
      }
    ],
    "total": 234,
    "limit": 50,
    "suggestions": [
      {
        "query": "quantum computing basics",
        "suggested_documents": ["doc_789", "doc_890"],
        "reason": "Similar content found"
      }
    ]
  }
}
```

### Search Performance

Analyze search performance metrics.

```bash
curl -X POST https://api.example.com/api/v1/analytics/search/performance \
  -H "Authorization: Bearer sk_live_abc123def456ghi789" \
  -H "Content-Type: application/json" \
  -d '{
    "start_date": "2025-10-01T00:00:00Z",
    "end_date": "2025-10-22T23:59:59Z",
    "metrics": ["response_time", "result_count", "click_through_rate"],
    "group_by": "day"
  }'
```

#### Response

```json
{
  "status": "success",
  "data": {
    "performance": {
      "response_time": {
        "avg": 45,
        "min": 12,
        "max": 234,
        "p50": 42,
        "p95": 89,
        "p99": 156
      },
      "result_count": {
        "avg": 12.5,
        "min": 0,
        "max": 100
      },
      "click_through_rate": {
        "avg": 0.72,
        "min": 0.0,
        "max": 1.0
      }
    },
    "trends": [
      {
        "date": "2025-10-01",
        "response_time_avg": 43,
        "result_count_avg": 12.8,
        "click_through_rate": 0.74
      },
      {
        "date": "2025-10-02",
        "response_time_avg": 47,
        "result_count_avg": 12.2,
        "click_through_rate": 0.71
      }
    ]
  }
}
```

## Document Analytics

### Document Performance

Track document views, clicks, and engagement.

```bash
curl -X GET "https://api.example.com/api/v1/analytics/documents?start_date=2025-10-01&end_date=2025-10-22&sort=views&limit=50" \
  -H "Authorization: Bearer sk_live_abc123def456ghi789"
```

#### Response

```json
{
  "status": "success",
  "data": {
    "documents": [
      {
        "id": "doc_123",
        "title": "Introduction to Machine Learning",
        "views": 2456,
        "clicks": 1845,
        "click_through_rate": 0.75,
        "avg_time_on_page_seconds": 245,
        "bounce_rate": 0.25,
        "searches_found_in": 456
      },
      {
        "id": "doc_456",
        "title": "Deep Learning Fundamentals",
        "views": 2134,
        "clicks": 1598,
        "click_through_rate": 0.75,
        "avg_time_on_page_seconds": 312,
        "bounce_rate": 0.18,
        "searches_found_in": 389
      }
    ],
    "total": 156,
    "limit": 50
  }
}
```

### Document Details

Get detailed analytics for a specific document.

```bash
curl -X GET https://api.example.com/api/v1/analytics/documents/doc_123?start_date=2025-10-01&end_date=2025-10-22 \
  -H "Authorization: Bearer sk_live_abc123def456ghi789"
```

#### Response

```json
{
  "status": "success",
  "data": {
    "document": {
      "id": "doc_123",
      "title": "Introduction to Machine Learning",
      "metrics": {
        "views": 2456,
        "clicks": 1845,
        "unique_visitors": 1234,
        "click_through_rate": 0.75,
        "avg_time_on_page_seconds": 245,
        "bounce_rate": 0.25
      },
      "time_series": [
        {
          "date": "2025-10-01",
          "views": 112,
          "clicks": 84,
          "unique_visitors": 67
        },
        {
          "date": "2025-10-02",
          "views": 98,
          "clicks": 73,
          "unique_visitors": 58
        }
      ],
      "top_queries": [
        {
          "query": "machine learning",
          "count": 234,
          "position_avg": 1.2
        },
        {
          "query": "ML tutorial",
          "count": 123,
          "position_avg": 2.1
        }
      ],
      "referrers": [
        {
          "source": "organic_search",
          "count": 1456
        },
        {
          "source": "direct",
          "count": 389
        }
      ]
    }
  }
}
```

### Trending Documents

Identify documents with increasing popularity.

```bash
curl -X GET "https://api.example.com/api/v1/analytics/documents/trending?period=7d&limit=20" \
  -H "Authorization: Bearer sk_live_abc123def456ghi789"
```

#### Response

```json
{
  "status": "success",
  "data": {
    "trending": [
      {
        "id": "doc_789",
        "title": "ChatGPT and Large Language Models",
        "current_views": 456,
        "previous_views": 89,
        "growth_rate": 4.12,
        "trend": "up"
      },
      {
        "id": "doc_890",
        "title": "Introduction to Transformers",
        "current_views": 389,
        "previous_views": 112,
        "growth_rate": 2.47,
        "trend": "up"
      }
    ],
    "period": "7d",
    "limit": 20
  }
}
```

## User Analytics

### User Behavior

Analyze user search and interaction patterns.

```bash
curl -X GET "https://api.example.com/api/v1/analytics/users?start_date=2025-10-01&end_date=2025-10-22" \
  -H "Authorization: Bearer sk_live_abc123def456ghi789"
```

#### Response

```json
{
  "status": "success",
  "data": {
    "metrics": {
      "total_users": 3456,
      "new_users": 789,
      "returning_users": 2667,
      "avg_searches_per_user": 4.5,
      "avg_session_duration_seconds": 342,
      "avg_documents_viewed": 3.2
    },
    "user_segments": [
      {
        "segment": "power_users",
        "count": 234,
        "avg_searches": 23.4,
        "percentage": 0.068
      },
      {
        "segment": "regular_users",
        "count": 1567,
        "avg_searches": 8.2,
        "percentage": 0.453
      },
      {
        "segment": "casual_users",
        "count": 1655,
        "avg_searches": 1.8,
        "percentage": 0.479
      }
    ]
  }
}
```

### User Cohort Analysis

Track user retention over time.

```bash
curl -X POST https://api.example.com/api/v1/analytics/users/cohorts \
  -H "Authorization: Bearer sk_live_abc123def456ghi789" \
  -H "Content-Type: application/json" \
  -d '{
    "cohort_type": "weekly",
    "start_date": "2025-09-01T00:00:00Z",
    "end_date": "2025-10-22T23:59:59Z"
  }'
```

#### Response

```json
{
  "status": "success",
  "data": {
    "cohorts": [
      {
        "cohort": "Week of 2025-09-01",
        "users": 456,
        "retention": {
          "week_0": 1.00,
          "week_1": 0.68,
          "week_2": 0.54,
          "week_3": 0.47,
          "week_4": 0.42
        }
      },
      {
        "cohort": "Week of 2025-09-08",
        "users": 523,
        "retention": {
          "week_0": 1.00,
          "week_1": 0.71,
          "week_2": 0.58,
          "week_3": 0.49
        }
      }
    ]
  }
}
```

## API Usage Analytics

### API Metrics

Monitor API usage and performance.

```bash
curl -X GET "https://api.example.com/api/v1/analytics/api?start_date=2025-10-01&end_date=2025-10-22" \
  -H "Authorization: Bearer sk_live_abc123def456ghi789"
```

#### Response

```json
{
  "status": "success",
  "data": {
    "metrics": {
      "total_requests": 125678,
      "successful_requests": 124123,
      "failed_requests": 1555,
      "success_rate": 0.988,
      "avg_response_time_ms": 67,
      "bandwidth_bytes": 15728640000
    },
    "by_endpoint": [
      {
        "endpoint": "POST /api/v1/search",
        "requests": 65432,
        "avg_response_time_ms": 45,
        "success_rate": 0.995
      },
      {
        "endpoint": "POST /api/v1/documents",
        "requests": 23456,
        "avg_response_time_ms": 78,
        "success_rate": 0.982
      },
      {
        "endpoint": "GET /api/v1/documents/:id",
        "requests": 34567,
        "avg_response_time_ms": 23,
        "success_rate": 0.998
      }
    ],
    "by_status_code": {
      "200": 98456,
      "201": 23456,
      "400": 1234,
      "404": 234,
      "429": 87,
      "500": 211
    }
  }
}
```

### Rate Limit Analytics

Track rate limit usage and violations.

```bash
curl -X GET "https://api.example.com/api/v1/analytics/rate-limits?start_date=2025-10-01&end_date=2025-10-22" \
  -H "Authorization: Bearer sk_live_abc123def456ghi789"
```

#### Response

```json
{
  "status": "success",
  "data": {
    "summary": {
      "total_requests": 125678,
      "rate_limited_requests": 234,
      "rate_limit_violations": 0.0019,
      "unique_keys_affected": 12
    },
    "by_api_key": [
      {
        "api_key_prefix": "sk_live_abc...",
        "total_requests": 12456,
        "rate_limited": 45,
        "violation_rate": 0.0036
      },
      {
        "api_key_prefix": "sk_live_def...",
        "total_requests": 9876,
        "rate_limited": 23,
        "violation_rate": 0.0023
      }
    ],
    "time_series": [
      {
        "date": "2025-10-01",
        "rate_limited": 12
      },
      {
        "date": "2025-10-02",
        "rate_limited": 8
      }
    ]
  }
}
```

## Custom Reports

### Create Custom Report

Generate a custom analytics report.

```bash
curl -X POST https://api.example.com/api/v1/analytics/reports \
  -H "Authorization: Bearer sk_live_abc123def456ghi789" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Weekly Search Performance",
    "type": "search",
    "metrics": [
      "total_searches",
      "unique_queries",
      "avg_response_time",
      "zero_result_rate",
      "click_through_rate"
    ],
    "dimensions": ["date", "category"],
    "filters": {
      "category": "Technology"
    },
    "date_range": {
      "type": "relative",
      "value": "7d"
    },
    "schedule": {
      "frequency": "weekly",
      "day": "monday",
      "time": "09:00:00",
      "timezone": "America/New_York"
    },
    "format": "json",
    "delivery": {
      "email": ["analytics@example.com"],
      "webhook": "https://example.com/webhooks/analytics"
    }
  }'
```

#### Response

```json
{
  "status": "success",
  "data": {
    "report": {
      "id": "report_123",
      "name": "Weekly Search Performance",
      "created_at": "2025-10-22T10:30:00Z",
      "next_run": "2025-10-28T09:00:00Z"
    }
  },
  "message": "Report created successfully"
}
```

### Get Report

Retrieve a generated report.

```bash
curl -X GET https://api.example.com/api/v1/analytics/reports/report_123/latest \
  -H "Authorization: Bearer sk_live_abc123def456ghi789"
```

#### Response

```json
{
  "status": "success",
  "data": {
    "report": {
      "id": "report_123",
      "name": "Weekly Search Performance",
      "generated_at": "2025-10-21T09:00:00Z",
      "period": {
        "start": "2025-10-14T00:00:00Z",
        "end": "2025-10-21T23:59:59Z"
      },
      "data": {
        "total_searches": 5678,
        "unique_queries": 1234,
        "avg_response_time_ms": 45,
        "zero_result_rate": 0.012,
        "click_through_rate": 0.73,
        "by_date": [
          {
            "date": "2025-10-14",
            "searches": 812,
            "unique_queries": 176
          }
        ]
      }
    }
  }
}
```

### Export Report

Export report in different formats.

```bash
curl -X GET "https://api.example.com/api/v1/analytics/reports/report_123/export?format=csv" \
  -H "Authorization: Bearer sk_live_abc123def456ghi789" \
  --output report.csv
```

Supported formats: `json`, `csv`, `xlsx`, `pdf`

## Time Ranges

### Supported Time Range Formats

#### Absolute Dates

```json
{
  "start_date": "2025-10-01T00:00:00Z",
  "end_date": "2025-10-22T23:59:59Z"
}
```

#### Relative Ranges

```json
{
  "date_range": {
    "type": "relative",
    "value": "7d"
  }
}
```

Supported values:
- `1h`, `6h`, `12h`, `24h` - Hours
- `1d`, `7d`, `14d`, `30d`, `90d` - Days
- `1w`, `2w`, `4w` - Weeks
- `1m`, `3m`, `6m`, `12m` - Months
- `1y` - Year

#### Named Ranges

```json
{
  "date_range": {
    "type": "named",
    "value": "this_week"
  }
}
```

Supported values:
- `today`, `yesterday`
- `this_week`, `last_week`
- `this_month`, `last_month`
- `this_quarter`, `last_quarter`
- `this_year`, `last_year`

### Granularity Options

Control the time bucket size for aggregated data:

- `minute` - 1-minute intervals
- `hour` - Hourly intervals
- `day` - Daily intervals (default)
- `week` - Weekly intervals
- `month` - Monthly intervals
- `quarter` - Quarterly intervals
- `year` - Yearly intervals

```bash
curl -X GET "https://api.example.com/api/v1/analytics/search?start_date=2025-10-01&end_date=2025-10-22&granularity=hour" \
  -H "Authorization: Bearer sk_live_abc123def456ghi789"
```

## Real-Time Analytics

### Get Real-Time Metrics

Monitor current activity in real-time.

```bash
curl -X GET https://api.example.com/api/v1/analytics/realtime \
  -H "Authorization: Bearer sk_live_abc123def456ghi789"
```

#### Response

```json
{
  "status": "success",
  "data": {
    "timestamp": "2025-10-22T10:30:00Z",
    "active_users": 234,
    "searches_last_minute": 23,
    "searches_last_hour": 1234,
    "avg_response_time_ms": 45,
    "current_rate_limit_usage": 0.67,
    "top_queries_now": [
      {
        "query": "machine learning",
        "count": 5
      },
      {
        "query": "deep learning",
        "count": 3
      }
    ]
  }
}
```

### Stream Real-Time Events

WebSocket endpoint for real-time event streaming.

```bash
# WebSocket connection
wscat -c wss://api.example.com/api/v1/analytics/stream \
  -H "Authorization: Bearer sk_live_abc123def456ghi789"
```

#### Event Format

```json
{
  "event": "search",
  "timestamp": "2025-10-22T10:30:15Z",
  "data": {
    "query": "machine learning",
    "results_count": 15,
    "response_time_ms": 42
  }
}
```

## Error Responses

### Invalid Date Range

```json
{
  "status": "error",
  "error": {
    "code": "invalid_date_range",
    "message": "End date must be after start date"
  }
}
```

### Date Range Too Large

```json
{
  "status": "error",
  "error": {
    "code": "date_range_too_large",
    "message": "Date range cannot exceed 365 days",
    "max_days": 365
  }
}
```

## Best Practices

1. **Use Appropriate Granularity**: Choose granularity based on date range (minute for hours, day for months)
2. **Cache Reports**: Cache frequently accessed reports to reduce API load
3. **Use Relative Ranges**: For recurring reports, use relative ranges instead of absolute dates
4. **Monitor Performance**: Track slow queries and optimize based on analytics data
5. **Set Up Alerts**: Create alerts for critical metrics (zero results, errors, rate limits)
6. **Regular Reviews**: Schedule regular analytics reviews to identify trends and issues
7. **Export Data**: Export historical data periodically for long-term storage
8. **Real-Time for Critical**: Use real-time analytics only for critical monitoring
