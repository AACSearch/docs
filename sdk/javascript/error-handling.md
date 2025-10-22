# JavaScript/TypeScript SDK - Error Handling

Comprehensive guide to error handling in the AACSearch JavaScript/TypeScript SDK.

## Table of Contents

- [Error Types](#error-types)
  - [AACSearchError](#aacsearcherror)
  - [AuthenticationError](#authenticationerror)
  - [RateLimitError](#ratelimiterror)
  - [ValidationError](#validationerror)
  - [NetworkError](#networkerror)
  - [TimeoutError](#timeouterror)
  - [NotFoundError](#notfounderror)
  - [ConflictError](#conflicterror)
  - [ServerError](#servererror)
- [Error Properties](#error-properties)
- [Error Handling Patterns](#error-handling-patterns)
  - [Basic Try-Catch](#basic-try-catch)
  - [Type-Specific Handling](#type-specific-handling)
  - [Async Error Handling](#async-error-handling)
- [Retry Strategies](#retry-strategies)
  - [Simple Retry](#simple-retry)
  - [Exponential Backoff](#exponential-backoff)
  - [Smart Retry](#smart-retry)
- [Error Recovery](#error-recovery)
- [Error Logging](#error-logging)
- [Error Monitoring](#error-monitoring)
- [Best Practices](#best-practices)
- [Real-World Examples](#real-world-examples)

---

## Error Types

The SDK provides a hierarchy of error types to help you handle different failure scenarios appropriately.

### AACSearchError

Base error class for all SDK errors.

#### Definition

```typescript
class AACSearchError extends Error {
  /**
   * Error name
   */
  name: string;

  /**
   * Error message
   */
  message: string;

  /**
   * Error code
   */
  code: string;

  /**
   * HTTP status code (if applicable)
   */
  statusCode?: number;

  /**
   * Request ID for tracking
   */
  requestId?: string;

  /**
   * Additional error details
   */
  details?: any;

  /**
   * Original error (if wrapped)
   */
  cause?: Error;

  /**
   * Timestamp when error occurred
   */
  timestamp: string;
}
```

#### Example

```typescript
try {
  const results = await client.search('products', { query: 'laptop' });
} catch (error) {
  if (error instanceof AACSearchError) {
    console.error('AACSearch Error:', error.message);
    console.error('Error Code:', error.code);
    console.error('Request ID:', error.requestId);
    console.error('Details:', error.details);
  }
}
```

---

### AuthenticationError

Thrown when authentication fails.

#### Definition

```typescript
class AuthenticationError extends AACSearchError {
  name: 'AuthenticationError';
  code: 'AUTH_ERROR' | 'INVALID_API_KEY' | 'TOKEN_EXPIRED' | 'INSUFFICIENT_PERMISSIONS';
  statusCode: 401 | 403;
}
```

#### Common Causes

- Invalid API key
- Expired API token
- Missing authentication credentials
- Insufficient permissions for the requested operation

#### Example

```typescript
import { AuthenticationError } from '@aacsearch/sdk';

try {
  const results = await client.search('products', { query: 'laptop' });
} catch (error) {
  if (error instanceof AuthenticationError) {
    console.error('Authentication failed:', error.message);

    if (error.code === 'TOKEN_EXPIRED') {
      // Refresh token
      const newToken = await refreshAuthToken();
      // Retry with new token
    } else if (error.code === 'INVALID_API_KEY') {
      // Redirect to configuration
      console.error('Please check your API key configuration');
    } else if (error.code === 'INSUFFICIENT_PERMISSIONS') {
      console.error('Your API key does not have permission for this operation');
    }
  }
}
```

#### Best Practices

```typescript
// Centralized auth error handling
function handleAuthError(error: AuthenticationError) {
  switch (error.code) {
    case 'TOKEN_EXPIRED':
      return refreshToken();
    case 'INVALID_API_KEY':
      return redirectToLogin();
    case 'INSUFFICIENT_PERMISSIONS':
      return showPermissionError();
    default:
      return showGenericAuthError();
  }
}

try {
  await client.search('products', { query: 'laptop' });
} catch (error) {
  if (error instanceof AuthenticationError) {
    await handleAuthError(error);
  }
}
```

---

### RateLimitError

Thrown when API rate limits are exceeded.

#### Definition

```typescript
class RateLimitError extends AACSearchError {
  name: 'RateLimitError';
  code: 'RATE_LIMIT_EXCEEDED';
  statusCode: 429;

  /**
   * Number of seconds to wait before retrying
   */
  retryAfter: number;

  /**
   * Current rate limit
   */
  limit: number;

  /**
   * Number of requests remaining
   */
  remaining: number;

  /**
   * Timestamp when rate limit resets
   */
  resetAt: string;
}
```

#### Example

```typescript
import { RateLimitError } from '@aacsearch/sdk';

try {
  const results = await client.search('products', { query: 'laptop' });
} catch (error) {
  if (error instanceof RateLimitError) {
    console.warn(`Rate limit exceeded. Retry after ${error.retryAfter}s`);
    console.log(`Limit: ${error.limit}, Remaining: ${error.remaining}`);
    console.log(`Resets at: ${error.resetAt}`);

    // Wait and retry
    await sleep(error.retryAfter * 1000);
    const results = await client.search('products', { query: 'laptop' });
  }
}

function sleep(ms: number): Promise<void> {
  return new Promise(resolve => setTimeout(resolve, ms));
}
```

#### Advanced Handling

```typescript
async function searchWithRateLimit<T>(
  collection: string,
  options: SearchOptions,
  maxRetries = 3
): Promise<SearchResult<T>> {
  for (let attempt = 0; attempt < maxRetries; attempt++) {
    try {
      return await client.search<T>(collection, options);
    } catch (error) {
      if (error instanceof RateLimitError) {
        if (attempt < maxRetries - 1) {
          console.log(`Rate limited. Waiting ${error.retryAfter}s before retry ${attempt + 1}/${maxRetries}`);
          await sleep(error.retryAfter * 1000);
          continue;
        }
      }
      throw error;
    }
  }
  throw new Error('Max retries exceeded');
}
```

---

### ValidationError

Thrown when request validation fails.

#### Definition

```typescript
class ValidationError extends AACSearchError {
  name: 'ValidationError';
  code: 'VALIDATION_ERROR';
  statusCode: 400;

  /**
   * Field-specific validation errors
   */
  errors: ValidationErrorDetail[];
}

interface ValidationErrorDetail {
  /**
   * Field that failed validation
   */
  field: string;

  /**
   * Error message for this field
   */
  message: string;

  /**
   * Validation rule that failed
   */
  rule: string;

  /**
   * Invalid value
   */
  value?: any;
}
```

#### Example

```typescript
import { ValidationError } from '@aacsearch/sdk';

try {
  await client.search('products', {
    query: '', // Invalid: empty query
    limit: 1000 // Invalid: exceeds max limit
  });
} catch (error) {
  if (error instanceof ValidationError) {
    console.error('Validation failed:');

    error.errors.forEach(err => {
      console.error(`- ${err.field}: ${err.message}`);
      console.error(`  Rule: ${err.rule}, Value: ${err.value}`);
    });

    // Output:
    // Validation failed:
    // - query: Query cannot be empty
    //   Rule: required, Value: ""
    // - limit: Limit must be between 1 and 100
    //   Rule: max, Value: 1000
  }
}
```

#### User-Friendly Error Messages

```typescript
function formatValidationErrors(error: ValidationError): string[] {
  return error.errors.map(err => {
    switch (err.field) {
      case 'query':
        return 'Please enter a search query';
      case 'limit':
        return `Number of results must be between 1 and 100 (got ${err.value})`;
      case 'price':
        return 'Please enter a valid price';
      default:
        return err.message;
    }
  });
}

try {
  await client.search('products', options);
} catch (error) {
  if (error instanceof ValidationError) {
    const messages = formatValidationErrors(error);
    messages.forEach(msg => showUserError(msg));
  }
}
```

---

### NetworkError

Thrown when network connectivity issues occur.

#### Definition

```typescript
class NetworkError extends AACSearchError {
  name: 'NetworkError';
  code: 'NETWORK_ERROR' | 'CONNECTION_REFUSED' | 'DNS_ERROR' | 'SSL_ERROR';

  /**
   * Whether this is a transient error that can be retried
   */
  retryable: boolean;
}
```

#### Example

```typescript
import { NetworkError } from '@aacsearch/sdk';

try {
  const results = await client.search('products', { query: 'laptop' });
} catch (error) {
  if (error instanceof NetworkError) {
    console.error('Network error:', error.message);

    if (error.retryable) {
      console.log('This error can be retried');
      // Implement retry logic
    } else {
      console.log('Fatal network error - cannot retry');
      // Show offline message
    }
  }
}
```

#### Offline Detection

```typescript
async function searchWithOfflineDetection<T>(
  collection: string,
  options: SearchOptions
): Promise<SearchResult<T>> {
  try {
    return await client.search<T>(collection, options);
  } catch (error) {
    if (error instanceof NetworkError) {
      // Check if user is offline
      if (!navigator.onLine) {
        throw new Error('You are currently offline. Please check your internet connection.');
      }

      // Check if it's a transient error
      if (error.retryable) {
        // Retry after delay
        await sleep(2000);
        return await client.search<T>(collection, options);
      }
    }
    throw error;
  }
}
```

---

### TimeoutError

Thrown when requests exceed the configured timeout.

#### Definition

```typescript
class TimeoutError extends AACSearchError {
  name: 'TimeoutError';
  code: 'TIMEOUT_ERROR';

  /**
   * Timeout duration in milliseconds
   */
  timeout: number;
}
```

#### Example

```typescript
import { TimeoutError } from '@aacsearch/sdk';

try {
  const results = await client.search('products', { query: 'laptop' });
} catch (error) {
  if (error instanceof TimeoutError) {
    console.error(`Request timed out after ${error.timeout}ms`);

    // Retry with longer timeout
    const clientWithLongerTimeout = new AACSearchClient({
      apiKey: process.env.AACSEARCH_API_KEY!,
      timeout: 60000 // 60 seconds
    });

    const results = await clientWithLongerTimeout.search('products', {
      query: 'laptop'
    });
  }
}
```

---

### NotFoundError

Thrown when a requested resource is not found.

#### Definition

```typescript
class NotFoundError extends AACSearchError {
  name: 'NotFoundError';
  code: 'NOT_FOUND';
  statusCode: 404;

  /**
   * Type of resource that was not found
   */
  resourceType: 'collection' | 'document' | 'token';

  /**
   * ID of the resource
   */
  resourceId: string;
}
```

#### Example

```typescript
import { NotFoundError } from '@aacsearch/sdk';

try {
  await client.deleteDocument('products', 'nonexistent-id');
} catch (error) {
  if (error instanceof NotFoundError) {
    console.error(`${error.resourceType} not found: ${error.resourceId}`);

    if (error.resourceType === 'document') {
      console.log('Document may have already been deleted');
    } else if (error.resourceType === 'collection') {
      console.log('Collection does not exist. Create it first.');
    }
  }
}
```

---

### ConflictError

Thrown when a resource conflict occurs.

#### Definition

```typescript
class ConflictError extends AACSearchError {
  name: 'ConflictError';
  code: 'CONFLICT' | 'VERSION_CONFLICT' | 'DUPLICATE_KEY';
  statusCode: 409;

  /**
   * Current version (for version conflicts)
   */
  currentVersion?: number;

  /**
   * Expected version (for version conflicts)
   */
  expectedVersion?: number;
}
```

#### Example

```typescript
import { ConflictError } from '@aacsearch/sdk';

try {
  await client.updateDocument('products', '123', {
    price: 899.99
  }, { version: 5 }); // Optimistic locking
} catch (error) {
  if (error instanceof ConflictError) {
    if (error.code === 'VERSION_CONFLICT') {
      console.error(
        `Version conflict: expected ${error.expectedVersion}, ` +
        `but current is ${error.currentVersion}`
      );

      // Fetch latest version and retry
      const latest = await client.getDocument('products', '123');
      await client.updateDocument('products', '123', {
        price: 899.99
      }, { version: latest.version });
    }
  }
}
```

---

### ServerError

Thrown when the server encounters an error.

#### Definition

```typescript
class ServerError extends AACSearchError {
  name: 'ServerError';
  code: 'INTERNAL_SERVER_ERROR' | 'SERVICE_UNAVAILABLE' | 'BAD_GATEWAY';
  statusCode: 500 | 502 | 503;

  /**
   * Whether the service is temporarily unavailable
   */
  temporary: boolean;
}
```

#### Example

```typescript
import { ServerError } from '@aacsearch/sdk';

try {
  const results = await client.search('products', { query: 'laptop' });
} catch (error) {
  if (error instanceof ServerError) {
    console.error('Server error:', error.message);

    if (error.temporary && error.statusCode === 503) {
      console.log('Service temporarily unavailable, retrying...');
      await sleep(5000);
      // Retry the request
    } else {
      console.error('Fatal server error');
      // Report to monitoring service
    }
  }
}
```

---

## Error Properties

All errors inherit from `AACSearchError` and include these properties:

```typescript
interface ErrorProperties {
  // Core properties
  name: string;           // Error class name
  message: string;        // Human-readable error message
  code: string;          // Machine-readable error code

  // HTTP properties
  statusCode?: number;   // HTTP status code

  // Tracking
  requestId?: string;    // Unique request identifier
  timestamp: string;     // ISO timestamp

  // Additional context
  details?: any;         // Additional error details
  cause?: Error;         // Original error if wrapped

  // Stack trace
  stack?: string;        // Error stack trace
}
```

---

## Error Handling Patterns

### Basic Try-Catch

The simplest error handling pattern:

```typescript
try {
  const results = await client.search('products', {
    query: 'laptop'
  });
  console.log(`Found ${results.total} results`);
} catch (error) {
  console.error('Search failed:', error.message);
}
```

---

### Type-Specific Handling

Handle different error types appropriately:

```typescript
import {
  AuthenticationError,
  RateLimitError,
  ValidationError,
  NetworkError,
  TimeoutError,
  ServerError
} from '@aacsearch/sdk';

async function performSearch(query: string) {
  try {
    return await client.search('products', { query });
  } catch (error) {
    // Authentication errors
    if (error instanceof AuthenticationError) {
      console.error('Authentication failed');
      await handleAuthError(error);
      return null;
    }

    // Rate limiting
    if (error instanceof RateLimitError) {
      console.warn(`Rate limited, retry after ${error.retryAfter}s`);
      await sleep(error.retryAfter * 1000);
      return performSearch(query); // Retry
    }

    // Validation errors
    if (error instanceof ValidationError) {
      console.error('Invalid request:');
      error.errors.forEach(err => {
        console.error(`  ${err.field}: ${err.message}`);
      });
      return null;
    }

    // Network errors
    if (error instanceof NetworkError) {
      console.error('Network error:', error.message);
      if (error.retryable) {
        await sleep(2000);
        return performSearch(query); // Retry
      }
      return null;
    }

    // Timeout errors
    if (error instanceof TimeoutError) {
      console.error('Request timed out');
      return null;
    }

    // Server errors
    if (error instanceof ServerError) {
      console.error('Server error:', error.message);
      if (error.temporary) {
        await sleep(5000);
        return performSearch(query); // Retry
      }
      return null;
    }

    // Unknown errors
    console.error('Unexpected error:', error);
    throw error;
  }
}
```

---

### Async Error Handling

Handle errors in async contexts:

```typescript
// Promise.catch()
client.search('products', { query: 'laptop' })
  .then(results => {
    console.log(`Found ${results.total} results`);
  })
  .catch(error => {
    console.error('Search failed:', error);
  });

// Async/await with try-catch
async function search() {
  try {
    const results = await client.search('products', { query: 'laptop' });
    return results;
  } catch (error) {
    console.error('Search failed:', error);
    throw error;
  }
}

// Promise.allSettled() for multiple operations
const operations = [
  client.search('products', { query: 'laptop' }),
  client.search('articles', { query: 'tutorial' }),
  client.suggest('products', { query: 'lap' })
];

const results = await Promise.allSettled(operations);

results.forEach((result, index) => {
  if (result.status === 'fulfilled') {
    console.log(`Operation ${index} succeeded:`, result.value);
  } else {
    console.error(`Operation ${index} failed:`, result.reason);
  }
});
```

---

## Retry Strategies

### Simple Retry

Basic retry with fixed delay:

```typescript
async function searchWithRetry<T>(
  collection: string,
  options: SearchOptions,
  maxRetries = 3
): Promise<SearchResult<T>> {
  let lastError: Error;

  for (let attempt = 1; attempt <= maxRetries; attempt++) {
    try {
      return await client.search<T>(collection, options);
    } catch (error) {
      lastError = error;
      console.log(`Attempt ${attempt} failed, retrying...`);

      if (attempt < maxRetries) {
        await sleep(1000); // Wait 1 second
      }
    }
  }

  throw lastError!;
}
```

---

### Exponential Backoff

Retry with increasing delays:

```typescript
async function searchWithExponentialBackoff<T>(
  collection: string,
  options: SearchOptions,
  maxRetries = 5
): Promise<SearchResult<T>> {
  let lastError: Error;

  for (let attempt = 0; attempt < maxRetries; attempt++) {
    try {
      return await client.search<T>(collection, options);
    } catch (error) {
      lastError = error;

      // Don't retry on certain errors
      if (error instanceof ValidationError ||
          error instanceof AuthenticationError) {
        throw error;
      }

      if (attempt < maxRetries - 1) {
        // Exponential backoff: 1s, 2s, 4s, 8s, 16s
        const delay = Math.pow(2, attempt) * 1000;

        // Add jitter to prevent thundering herd
        const jitter = Math.random() * 1000;

        console.log(`Retrying in ${delay + jitter}ms (attempt ${attempt + 1}/${maxRetries})`);
        await sleep(delay + jitter);
      }
    }
  }

  throw lastError!;
}

function sleep(ms: number): Promise<void> {
  return new Promise(resolve => setTimeout(resolve, ms));
}
```

---

### Smart Retry

Intelligent retry based on error type:

```typescript
interface RetryConfig {
  maxRetries: number;
  baseDelay: number;
  maxDelay: number;
  retryableErrors: Array<typeof AACSearchError>;
}

class SmartRetry {
  private config: RetryConfig;

  constructor(config: Partial<RetryConfig> = {}) {
    this.config = {
      maxRetries: 3,
      baseDelay: 1000,
      maxDelay: 30000,
      retryableErrors: [RateLimitError, NetworkError, TimeoutError, ServerError],
      ...config
    };
  }

  async execute<T>(
    operation: () => Promise<T>
  ): Promise<T> {
    let lastError: Error;

    for (let attempt = 0; attempt < this.config.maxRetries; attempt++) {
      try {
        return await operation();
      } catch (error) {
        lastError = error;

        // Check if error is retryable
        const isRetryable = this.config.retryableErrors.some(
          ErrorClass => error instanceof ErrorClass
        );

        if (!isRetryable) {
          throw error;
        }

        // Handle rate limiting specifically
        if (error instanceof RateLimitError) {
          const delay = error.retryAfter * 1000;
          console.log(`Rate limited, waiting ${delay}ms`);
          await sleep(delay);
          continue;
        }

        // Handle temporary server errors
        if (error instanceof ServerError && !error.temporary) {
          throw error;
        }

        // Calculate delay with exponential backoff
        if (attempt < this.config.maxRetries - 1) {
          const exponentialDelay = Math.pow(2, attempt) * this.config.baseDelay;
          const delay = Math.min(exponentialDelay, this.config.maxDelay);
          const jitter = Math.random() * this.config.baseDelay;

          console.log(`Retrying in ${delay + jitter}ms (attempt ${attempt + 1}/${this.config.maxRetries})`);
          await sleep(delay + jitter);
        }
      }
    }

    throw lastError!;
  }
}

// Usage
const retry = new SmartRetry({
  maxRetries: 5,
  baseDelay: 1000,
  maxDelay: 30000
});

const results = await retry.execute(() =>
  client.search('products', { query: 'laptop' })
);
```

---

## Error Recovery

### Graceful Degradation

```typescript
async function searchWithFallback(query: string) {
  try {
    // Try primary search
    return await client.search('products', {
      query,
      searchMode: 'semantic'
    });
  } catch (error) {
    console.warn('Semantic search failed, falling back to fuzzy search');

    try {
      // Fallback to simpler search
      return await client.search('products', {
        query,
        searchMode: 'fuzzy'
      });
    } catch (fallbackError) {
      console.error('All search attempts failed');

      // Return empty results instead of throwing
      return {
        hits: [],
        total: 0,
        offset: 0,
        limit: 10,
        query,
        processingTime: 0
      };
    }
  }
}
```

---

### Circuit Breaker

Prevent cascading failures:

```typescript
class CircuitBreaker {
  private failureCount = 0;
  private lastFailureTime = 0;
  private state: 'closed' | 'open' | 'half-open' = 'closed';

  constructor(
    private threshold = 5,
    private timeout = 60000, // 1 minute
    private resetTimeout = 30000 // 30 seconds
  ) {}

  async execute<T>(operation: () => Promise<T>): Promise<T> {
    if (this.state === 'open') {
      const now = Date.now();
      if (now - this.lastFailureTime >= this.resetTimeout) {
        this.state = 'half-open';
        console.log('Circuit breaker half-open, attempting request');
      } else {
        throw new Error('Circuit breaker is open - too many failures');
      }
    }

    try {
      const result = await operation();

      // Success - reset circuit breaker
      if (this.state === 'half-open') {
        this.state = 'closed';
        this.failureCount = 0;
        console.log('Circuit breaker closed - service recovered');
      }

      return result;
    } catch (error) {
      this.failureCount++;
      this.lastFailureTime = Date.now();

      if (this.failureCount >= this.threshold) {
        this.state = 'open';
        console.error('Circuit breaker opened - too many failures');
      }

      throw error;
    }
  }

  getState() {
    return {
      state: this.state,
      failures: this.failureCount,
      lastFailure: this.lastFailureTime
    };
  }
}

// Usage
const circuitBreaker = new CircuitBreaker(5, 60000, 30000);

try {
  const results = await circuitBreaker.execute(() =>
    client.search('products', { query: 'laptop' })
  );
} catch (error) {
  console.error('Request failed:', error.message);
  console.log('Circuit breaker state:', circuitBreaker.getState());
}
```

---

## Error Logging

### Basic Logging

```typescript
function logError(error: Error, context?: any) {
  const logEntry = {
    timestamp: new Date().toISOString(),
    error: {
      name: error.name,
      message: error.message,
      stack: error.stack
    },
    context
  };

  if (error instanceof AACSearchError) {
    logEntry.error = {
      ...logEntry.error,
      code: error.code,
      statusCode: error.statusCode,
      requestId: error.requestId,
      details: error.details
    };
  }

  console.error(JSON.stringify(logEntry, null, 2));
}

try {
  await client.search('products', { query: 'laptop' });
} catch (error) {
  logError(error, {
    operation: 'search',
    collection: 'products',
    query: 'laptop'
  });
}
```

---

### Structured Logging

```typescript
interface LogContext {
  userId?: string;
  sessionId?: string;
  operation: string;
  collection?: string;
  [key: string]: any;
}

class ErrorLogger {
  private logs: any[] = [];

  log(error: Error, context: LogContext) {
    const entry = {
      timestamp: new Date().toISOString(),
      level: 'error',
      message: error.message,
      error: {
        name: error.name,
        stack: error.stack
      },
      context
    };

    if (error instanceof AACSearchError) {
      entry.error = {
        ...entry.error,
        code: error.code,
        statusCode: error.statusCode,
        requestId: error.requestId
      };
    }

    this.logs.push(entry);
    console.error(entry);

    // Send to logging service
    this.sendToLoggingService(entry);
  }

  private async sendToLoggingService(entry: any) {
    // Send to your logging service (e.g., Loggly, Papertrail)
    // await fetch('https://logs.example.com/api/logs', {
    //   method: 'POST',
    //   body: JSON.stringify(entry)
    // });
  }

  getLogs() {
    return this.logs;
  }
}

// Usage
const logger = new ErrorLogger();

try {
  await client.search('products', { query: 'laptop' });
} catch (error) {
  logger.log(error, {
    userId: 'user123',
    sessionId: 'session456',
    operation: 'search',
    collection: 'products',
    query: 'laptop'
  });
}
```

---

## Error Monitoring

### Integration with Sentry

```typescript
import * as Sentry from '@sentry/node';

Sentry.init({
  dsn: 'your-sentry-dsn',
  environment: process.env.NODE_ENV
});

// Set up error listener
client.on('error', (error) => {
  if (error instanceof AACSearchError) {
    Sentry.captureException(error, {
      tags: {
        errorCode: error.code,
        statusCode: error.statusCode?.toString()
      },
      extra: {
        requestId: error.requestId,
        details: error.details
      }
    });
  } else {
    Sentry.captureException(error);
  }
});

// Manual error reporting
try {
  await client.search('products', { query: 'laptop' });
} catch (error) {
  Sentry.captureException(error, {
    contexts: {
      search: {
        collection: 'products',
        query: 'laptop'
      }
    }
  });
  throw error;
}
```

---

### Custom Error Tracking

```typescript
class ErrorTracker {
  private errors: Map<string, number> = new Map();

  track(error: Error) {
    const key = error instanceof AACSearchError
      ? error.code
      : error.name;

    const count = this.errors.get(key) || 0;
    this.errors.set(key, count + 1);
  }

  getStats() {
    const stats = Array.from(this.errors.entries())
      .map(([code, count]) => ({ code, count }))
      .sort((a, b) => b.count - a.count);

    return stats;
  }

  reset() {
    this.errors.clear();
  }
}

// Usage
const tracker = new ErrorTracker();

client.on('error', (error) => {
  tracker.track(error);
});

// Periodically log stats
setInterval(() => {
  const stats = tracker.getStats();
  console.log('Error statistics:', stats);

  // Alert if too many errors
  const totalErrors = stats.reduce((sum, s) => sum + s.count, 0);
  if (totalErrors > 100) {
    console.error('High error rate detected!');
    // Send alert
  }
}, 60000); // Every minute
```

---

## Best Practices

### 1. Always Handle Errors

Never leave API calls without error handling:

```typescript
// Bad
const results = await client.search('products', { query: 'laptop' });

// Good
try {
  const results = await client.search('products', { query: 'laptop' });
} catch (error) {
  console.error('Search failed:', error);
}
```

---

### 2. Use Type Guards

Check error types before accessing specific properties:

```typescript
// Bad
try {
  await client.search('products', { query: 'laptop' });
} catch (error) {
  console.log(error.retryAfter); // May not exist
}

// Good
try {
  await client.search('products', { query: 'laptop' });
} catch (error) {
  if (error instanceof RateLimitError) {
    console.log(error.retryAfter); // Safe
  }
}
```

---

### 3. Implement Retry Logic

Use exponential backoff for transient errors:

```typescript
async function searchWithRetry<T>(
  collection: string,
  options: SearchOptions
): Promise<SearchResult<T>> {
  const retry = new SmartRetry({ maxRetries: 5 });
  return await retry.execute(() =>
    client.search<T>(collection, options)
  );
}
```

---

### 4. Log Errors with Context

Include relevant context when logging errors:

```typescript
try {
  await client.search('products', { query: 'laptop' });
} catch (error) {
  logger.log(error, {
    operation: 'search',
    collection: 'products',
    query: 'laptop',
    userId: currentUser.id,
    timestamp: Date.now()
  });
}
```

---

### 5. Provide User-Friendly Messages

Don't show technical errors to end users:

```typescript
function getUserFriendlyMessage(error: Error): string {
  if (error instanceof ValidationError) {
    return 'Please check your input and try again';
  }
  if (error instanceof NetworkError) {
    return 'Connection error. Please check your internet connection';
  }
  if (error instanceof RateLimitError) {
    return 'Too many requests. Please wait a moment and try again';
  }
  if (error instanceof AuthenticationError) {
    return 'Authentication failed. Please log in again';
  }
  return 'Something went wrong. Please try again later';
}

try {
  await client.search('products', { query: 'laptop' });
} catch (error) {
  const message = getUserFriendlyMessage(error);
  showNotification(message);
}
```

---

## Real-World Examples

### E-commerce Search with Comprehensive Error Handling

```typescript
import {
  AACSearchClient,
  SearchOptions,
  SearchResult,
  RateLimitError,
  NetworkError,
  ValidationError
} from '@aacsearch/sdk';

class ProductSearchService {
  private client: AACSearchClient;
  private retry: SmartRetry;
  private logger: ErrorLogger;

  constructor(apiKey: string) {
    this.client = new AACSearchClient({ apiKey });
    this.retry = new SmartRetry({ maxRetries: 3 });
    this.logger = new ErrorLogger();
  }

  async search(query: string, filters?: any): Promise<SearchResult> {
    const options: SearchOptions = {
      query,
      filters,
      limit: 20,
      facets: ['category', 'brand', 'price_range']
    };

    try {
      return await this.retry.execute(() =>
        this.client.search('products', options)
      );
    } catch (error) {
      // Log error with context
      this.logger.log(error, {
        operation: 'search',
        query,
        filters
      });

      // Handle specific errors
      if (error instanceof ValidationError) {
        throw new Error('Invalid search parameters');
      }

      if (error instanceof NetworkError) {
        throw new Error('Unable to connect. Please check your internet connection');
      }

      if (error instanceof RateLimitError) {
        throw new Error('Too many searches. Please wait a moment');
      }

      // Generic error
      throw new Error('Search failed. Please try again');
    }
  }
}

// Usage
const searchService = new ProductSearchService(process.env.AACSEARCH_API_KEY!);

async function handleSearch(query: string) {
  try {
    const results = await searchService.search(query);
    displayResults(results);
  } catch (error) {
    showErrorToUser(error.message);
  }
}
```

---

### Analytics Tracking with Error Resilience

```typescript
class AnalyticsService {
  private client: AACSearchClient;
  private queue: AnalyticsEvent[] = [];
  private processing = false;

  constructor(apiKey: string) {
    this.client = new AACSearchClient({ apiKey });
    this.startProcessing();
  }

  async trackSearch(query: string, userId: string, sessionId: string) {
    const event: AnalyticsEvent = {
      type: 'search',
      collection: 'products',
      query,
      userId,
      sessionId,
      timestamp: new Date().toISOString()
    };

    // Add to queue instead of tracking immediately
    this.queue.push(event);
  }

  private async startProcessing() {
    setInterval(async () => {
      if (this.processing || this.queue.length === 0) {
        return;
      }

      this.processing = true;

      // Process events in batches
      const batch = this.queue.splice(0, 10);

      for (const event of batch) {
        try {
          await this.client.trackEvent(event);
        } catch (error) {
          console.error('Failed to track event:', error);

          // Re-queue if it's a transient error
          if (error instanceof NetworkError && error.retryable) {
            this.queue.push(event);
          }
        }
      }

      this.processing = false;
    }, 1000);
  }
}
```

---

**Previous**: [Type Definitions](./types.md) | **Next**: [Advanced Features](../../advanced/)
