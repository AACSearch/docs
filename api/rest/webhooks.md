# REST API Webhooks

## Overview

Webhooks allow you to receive real-time notifications when events occur in your system. Instead of polling for changes, your application will receive HTTP POST requests whenever subscribed events happen.

## Webhook Events

### Available Event Types

| Event Type | Description |
|------------|-------------|
| `document.created` | Triggered when a new document is indexed |
| `document.updated` | Triggered when a document is updated |
| `document.deleted` | Triggered when a document is deleted |
| `search.performed` | Triggered when a search is executed |
| `search.zero_results` | Triggered when a search returns no results |
| `collection.created` | Triggered when a collection is created |
| `collection.updated` | Triggered when a collection is modified |
| `collection.deleted` | Triggered when a collection is deleted |
| `index.reindexed` | Triggered when reindexing is completed |
| `api.rate_limit` | Triggered when rate limit threshold is reached |
| `report.generated` | Triggered when a scheduled report is generated |

## Managing Webhooks

### Create Webhook

Register a new webhook endpoint.

```bash
curl -X POST https://api.example.com/api/v1/webhooks \
  -H "Authorization: Bearer sk_live_abc123def456ghi789" \
  -H "Content-Type: application/json" \
  -d '{
    "url": "https://example.com/webhooks/events",
    "events": [
      "document.created",
      "document.updated",
      "document.deleted"
    ],
    "description": "Document change notifications",
    "active": true,
    "secret": "whsec_abc123def456ghi789"
  }'
```

#### Response

```json
{
  "status": "success",
  "data": {
    "webhook": {
      "id": "webhook_123",
      "url": "https://example.com/webhooks/events",
      "events": [
        "document.created",
        "document.updated",
        "document.deleted"
      ],
      "description": "Document change notifications",
      "active": true,
      "secret": "whsec_abc123def456ghi789",
      "created_at": "2025-10-22T10:30:00Z"
    }
  },
  "message": "Webhook created successfully"
}
```

### List Webhooks

Get all configured webhooks.

```bash
curl -X GET https://api.example.com/api/v1/webhooks \
  -H "Authorization: Bearer sk_live_abc123def456ghi789"
```

#### Response

```json
{
  "status": "success",
  "data": {
    "webhooks": [
      {
        "id": "webhook_123",
        "url": "https://example.com/webhooks/events",
        "events": ["document.created", "document.updated", "document.deleted"],
        "description": "Document change notifications",
        "active": true,
        "created_at": "2025-10-22T10:30:00Z",
        "last_triggered": "2025-10-22T15:45:00Z",
        "success_rate": 0.998
      }
    ],
    "total": 1
  }
}
```

### Get Webhook Details

Retrieve details of a specific webhook.

```bash
curl -X GET https://api.example.com/api/v1/webhooks/webhook_123 \
  -H "Authorization: Bearer sk_live_abc123def456ghi789"
```

#### Response

```json
{
  "status": "success",
  "data": {
    "webhook": {
      "id": "webhook_123",
      "url": "https://example.com/webhooks/events",
      "events": ["document.created", "document.updated", "document.deleted"],
      "description": "Document change notifications",
      "active": true,
      "secret": "whsec_abc123def456ghi789",
      "created_at": "2025-10-22T10:30:00Z",
      "updated_at": "2025-10-22T10:30:00Z",
      "statistics": {
        "total_deliveries": 1234,
        "successful_deliveries": 1231,
        "failed_deliveries": 3,
        "success_rate": 0.998,
        "last_delivery": "2025-10-22T15:45:00Z",
        "last_success": "2025-10-22T15:45:00Z",
        "last_failure": "2025-10-20T08:15:00Z"
      }
    }
  }
}
```

### Update Webhook

Modify an existing webhook.

```bash
curl -X PUT https://api.example.com/api/v1/webhooks/webhook_123 \
  -H "Authorization: Bearer sk_live_abc123def456ghi789" \
  -H "Content-Type: application/json" \
  -d '{
    "url": "https://example.com/webhooks/events-v2",
    "events": [
      "document.created",
      "document.updated",
      "document.deleted",
      "search.zero_results"
    ],
    "active": true
  }'
```

#### Response

```json
{
  "status": "success",
  "data": {
    "webhook": {
      "id": "webhook_123",
      "url": "https://example.com/webhooks/events-v2",
      "events": [
        "document.created",
        "document.updated",
        "document.deleted",
        "search.zero_results"
      ],
      "updated_at": "2025-10-22T16:00:00Z"
    }
  },
  "message": "Webhook updated successfully"
}
```

### Delete Webhook

Remove a webhook.

```bash
curl -X DELETE https://api.example.com/api/v1/webhooks/webhook_123 \
  -H "Authorization: Bearer sk_live_abc123def456ghi789"
```

#### Response

```json
{
  "status": "success",
  "message": "Webhook deleted successfully"
}
```

### Activate/Deactivate Webhook

Toggle webhook active status.

```bash
curl -X PATCH https://api.example.com/api/v1/webhooks/webhook_123/activate \
  -H "Authorization: Bearer sk_live_abc123def456ghi789"
```

```bash
curl -X PATCH https://api.example.com/api/v1/webhooks/webhook_123/deactivate \
  -H "Authorization: Bearer sk_live_abc123def456ghi789"
```

## Webhook Payload Formats

### Document Created Event

```json
{
  "id": "evt_1a2b3c4d5e",
  "type": "document.created",
  "timestamp": "2025-10-22T10:30:00Z",
  "data": {
    "document": {
      "id": "doc_123",
      "title": "Introduction to Machine Learning",
      "content": "Machine learning is a subset of artificial intelligence...",
      "metadata": {
        "author": "Jane Doe",
        "category": "Technology",
        "tags": ["AI", "ML", "Data Science"]
      },
      "created_at": "2025-10-22T10:30:00Z"
    }
  },
  "webhook_id": "webhook_123"
}
```

### Document Updated Event

```json
{
  "id": "evt_2b3c4d5e6f",
  "type": "document.updated",
  "timestamp": "2025-10-22T11:45:00Z",
  "data": {
    "document": {
      "id": "doc_123",
      "title": "Introduction to Machine Learning - Updated",
      "updated_at": "2025-10-22T11:45:00Z"
    },
    "changes": {
      "title": {
        "old": "Introduction to Machine Learning",
        "new": "Introduction to Machine Learning - Updated"
      },
      "metadata.views": {
        "old": 1250,
        "new": 2500
      }
    }
  },
  "webhook_id": "webhook_123"
}
```

### Document Deleted Event

```json
{
  "id": "evt_3c4d5e6f7g",
  "type": "document.deleted",
  "timestamp": "2025-10-22T12:15:00Z",
  "data": {
    "document": {
      "id": "doc_123",
      "title": "Introduction to Machine Learning",
      "deleted_at": "2025-10-22T12:15:00Z"
    }
  },
  "webhook_id": "webhook_123"
}
```

### Search Performed Event

```json
{
  "id": "evt_4d5e6f7g8h",
  "type": "search.performed",
  "timestamp": "2025-10-22T13:20:00Z",
  "data": {
    "search": {
      "query": "machine learning",
      "results_count": 156,
      "response_time_ms": 45,
      "user_id": "user_789",
      "filters": {
        "category": "Technology"
      }
    }
  },
  "webhook_id": "webhook_123"
}
```

### Search Zero Results Event

```json
{
  "id": "evt_5e6f7g8h9i",
  "type": "search.zero_results",
  "timestamp": "2025-10-22T14:30:00Z",
  "data": {
    "search": {
      "query": "quantum computing basics",
      "response_time_ms": 23,
      "user_id": "user_890",
      "suggested_queries": [
        "quantum computing",
        "quantum mechanics basics"
      ]
    }
  },
  "webhook_id": "webhook_123"
}
```

### Collection Created Event

```json
{
  "id": "evt_6f7g8h9i0j",
  "type": "collection.created",
  "timestamp": "2025-10-22T15:00:00Z",
  "data": {
    "collection": {
      "id": "col_abc123",
      "name": "Tech Articles",
      "description": "Collection of technology articles",
      "document_count": 0,
      "created_at": "2025-10-22T15:00:00Z"
    }
  },
  "webhook_id": "webhook_123"
}
```

### Collection Updated Event

```json
{
  "id": "evt_7g8h9i0j1k",
  "type": "collection.updated",
  "timestamp": "2025-10-22T15:30:00Z",
  "data": {
    "collection": {
      "id": "col_abc123",
      "name": "Tech Articles - Updated",
      "document_count": 15,
      "updated_at": "2025-10-22T15:30:00Z"
    },
    "changes": {
      "name": {
        "old": "Tech Articles",
        "new": "Tech Articles - Updated"
      },
      "document_count": {
        "old": 0,
        "new": 15
      }
    }
  },
  "webhook_id": "webhook_123"
}
```

### Index Reindexed Event

```json
{
  "id": "evt_8h9i0j1k2l",
  "type": "index.reindexed",
  "timestamp": "2025-10-22T16:00:00Z",
  "data": {
    "reindex": {
      "job_id": "reindex_job_123",
      "documents_processed": 156,
      "duration_ms": 45000,
      "started_at": "2025-10-22T15:15:00Z",
      "completed_at": "2025-10-22T16:00:00Z"
    }
  },
  "webhook_id": "webhook_123"
}
```

### API Rate Limit Event

```json
{
  "id": "evt_9i0j1k2l3m",
  "type": "api.rate_limit",
  "timestamp": "2025-10-22T16:30:00Z",
  "data": {
    "rate_limit": {
      "api_key_prefix": "sk_live_abc...",
      "limit": 1000,
      "current": 950,
      "percentage": 0.95,
      "reset_at": "2025-10-22T17:00:00Z",
      "threshold_reached": "90%"
    }
  },
  "webhook_id": "webhook_123"
}
```

### Report Generated Event

```json
{
  "id": "evt_0j1k2l3m4n",
  "type": "report.generated",
  "timestamp": "2025-10-22T17:00:00Z",
  "data": {
    "report": {
      "id": "report_123",
      "name": "Weekly Search Performance",
      "type": "search",
      "period": {
        "start": "2025-10-15T00:00:00Z",
        "end": "2025-10-22T00:00:00Z"
      },
      "download_url": "https://api.example.com/api/v1/analytics/reports/report_123/download",
      "expires_at": "2025-10-29T17:00:00Z"
    }
  },
  "webhook_id": "webhook_123"
}
```

## Webhook Security

### Signature Verification

All webhook requests include a signature in the `X-Webhook-Signature` header that you should verify to ensure the request came from our service.

#### Signature Format

```
X-Webhook-Signature: t=1635083600,v1=5257a869e7ecebeda32affa62cdca3fa51cad7e77a0e56ff536d0ce8e108d8bd
```

The signature contains:
- `t` - Timestamp when the signature was generated
- `v1` - HMAC-SHA256 signature of the payload

#### Verification Steps

1. Extract the timestamp (`t`) and signature (`v1`) from the header
2. Concatenate the timestamp, the character `.`, and the raw request body
3. Compute an HMAC-SHA256 hash using your webhook secret
4. Compare the computed signature with the provided signature

#### Example Verification (Node.js)

```javascript
const crypto = require('crypto');

function verifyWebhookSignature(payload, signature, secret) {
  const parts = signature.split(',');
  const timestamp = parts[0].split('=')[1];
  const receivedSignature = parts[1].split('=')[1];

  // Check timestamp to prevent replay attacks (within 5 minutes)
  const currentTime = Math.floor(Date.now() / 1000);
  if (Math.abs(currentTime - timestamp) > 300) {
    return false;
  }

  // Compute expected signature
  const signedPayload = `${timestamp}.${payload}`;
  const expectedSignature = crypto
    .createHmac('sha256', secret)
    .update(signedPayload)
    .digest('hex');

  // Compare signatures
  return crypto.timingSafeEqual(
    Buffer.from(expectedSignature),
    Buffer.from(receivedSignature)
  );
}
```

#### Example Verification (Python)

```python
import hmac
import hashlib
import time

def verify_webhook_signature(payload, signature, secret):
    parts = signature.split(',')
    timestamp = parts[0].split('=')[1]
    received_signature = parts[1].split('=')[1]

    # Check timestamp (within 5 minutes)
    current_time = int(time.time())
    if abs(current_time - int(timestamp)) > 300:
        return False

    # Compute expected signature
    signed_payload = f"{timestamp}.{payload}"
    expected_signature = hmac.new(
        secret.encode(),
        signed_payload.encode(),
        hashlib.sha256
    ).hexdigest()

    # Compare signatures
    return hmac.compare_digest(expected_signature, received_signature)
```

#### Example Verification (cURL Test)

```bash
# Generate signature for testing
echo -n "1635083600.{\"id\":\"evt_123\",\"type\":\"document.created\"}" | \
  openssl dgst -sha256 -hmac "whsec_abc123def456ghi789" | \
  awk '{print $2}'
```

### Webhook Headers

All webhook requests include these headers:

```
POST /webhooks/events HTTP/1.1
Host: example.com
Content-Type: application/json
X-Webhook-ID: webhook_123
X-Webhook-Event: document.created
X-Webhook-Signature: t=1635083600,v1=5257a869e7ecebeda32affa62cdca3fa51cad7e77a0e56ff536d0ce8e108d8bd
X-Webhook-Delivery: delivery_abc123
User-Agent: API-Webhooks/1.0
```

| Header | Description |
|--------|-------------|
| `X-Webhook-ID` | ID of the webhook that triggered this delivery |
| `X-Webhook-Event` | Type of event that triggered the webhook |
| `X-Webhook-Signature` | HMAC signature for verification |
| `X-Webhook-Delivery` | Unique ID for this delivery attempt |

### IP Whitelisting

Webhook requests originate from these IP addresses:

```
52.89.214.238
34.212.75.30
54.218.53.128
52.32.178.7
```

You can optionally restrict your webhook endpoint to only accept requests from these IPs.

## Webhook Response

### Expected Response

Your webhook endpoint should return a 2xx status code (200-299) within 30 seconds to acknowledge receipt.

```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "received": true
}
```

### Retry Logic

If your endpoint fails to respond with a 2xx status code, we will retry the delivery:

- **Attempt 1**: Immediately
- **Attempt 2**: 1 minute later
- **Attempt 3**: 5 minutes later
- **Attempt 4**: 30 minutes later
- **Attempt 5**: 2 hours later
- **Attempt 6**: 6 hours later
- **Attempt 7**: 24 hours later

After 7 failed attempts, the webhook will be automatically disabled and you'll receive an email notification.

## Testing Webhooks

### Test Webhook

Send a test event to your webhook.

```bash
curl -X POST https://api.example.com/api/v1/webhooks/webhook_123/test \
  -H "Authorization: Bearer sk_live_abc123def456ghi789" \
  -H "Content-Type: application/json" \
  -d '{
    "event_type": "document.created"
  }'
```

#### Response

```json
{
  "status": "success",
  "data": {
    "delivery": {
      "id": "delivery_test_123",
      "status": "delivered",
      "response_code": 200,
      "response_time_ms": 234,
      "delivered_at": "2025-10-22T10:30:00Z"
    }
  },
  "message": "Test webhook delivered successfully"
}
```

### Webhook Delivery History

View recent webhook deliveries.

```bash
curl -X GET "https://api.example.com/api/v1/webhooks/webhook_123/deliveries?limit=50" \
  -H "Authorization: Bearer sk_live_abc123def456ghi789"
```

#### Response

```json
{
  "status": "success",
  "data": {
    "deliveries": [
      {
        "id": "delivery_abc123",
        "event_id": "evt_1a2b3c4d5e",
        "event_type": "document.created",
        "status": "delivered",
        "response_code": 200,
        "response_time_ms": 145,
        "attempts": 1,
        "delivered_at": "2025-10-22T15:45:00Z"
      },
      {
        "id": "delivery_def456",
        "event_id": "evt_2b3c4d5e6f",
        "event_type": "document.updated",
        "status": "failed",
        "response_code": 500,
        "response_time_ms": 5000,
        "attempts": 3,
        "last_attempted_at": "2025-10-22T14:20:00Z",
        "error": "Internal Server Error"
      }
    ],
    "total": 1234,
    "limit": 50
  }
}
```

### Retry Failed Delivery

Manually retry a failed webhook delivery.

```bash
curl -X POST https://api.example.com/api/v1/webhooks/webhook_123/deliveries/delivery_def456/retry \
  -H "Authorization: Bearer sk_live_abc123def456ghi789"
```

#### Response

```json
{
  "status": "success",
  "data": {
    "delivery": {
      "id": "delivery_def456",
      "status": "delivered",
      "response_code": 200,
      "attempts": 4,
      "delivered_at": "2025-10-22T16:45:00Z"
    }
  },
  "message": "Webhook delivery retried successfully"
}
```

## Best Practices

1. **Verify Signatures**: Always verify webhook signatures to ensure authenticity
2. **Respond Quickly**: Return a 200 response immediately, then process asynchronously
3. **Handle Idempotency**: Use the event ID to prevent processing duplicate events
4. **Monitor Failures**: Set up alerts for webhook delivery failures
5. **Use HTTPS**: Webhook endpoints must use HTTPS for security
6. **Validate Payloads**: Validate the structure and content of received payloads
7. **Implement Logging**: Log all webhook deliveries for debugging and auditing
8. **Handle Retries**: Design your endpoint to handle duplicate deliveries gracefully
9. **Set Timeouts**: Configure reasonable timeouts on your webhook processing
10. **Test Regularly**: Use the test endpoint to verify your webhook is working

## Error Responses

### Invalid Webhook URL

```json
{
  "status": "error",
  "error": {
    "code": "invalid_url",
    "message": "Webhook URL must be a valid HTTPS URL"
  }
}
```

### Webhook Not Found

```json
{
  "status": "error",
  "error": {
    "code": "not_found",
    "message": "Webhook with ID 'webhook_123' not found"
  }
}
```

### Invalid Event Type

```json
{
  "status": "error",
  "error": {
    "code": "invalid_event_type",
    "message": "Event type 'invalid.event' is not supported"
  }
}
```
