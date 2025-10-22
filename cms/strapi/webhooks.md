# Strapi Webhooks & Real-Time Sync

Complete guide to setting up webhooks for real-time content synchronization between Strapi and AACSearch.

## Table of Contents

- [Overview](#overview)
- [Lifecycle Hooks](#lifecycle-hooks)
- [Webhook Configuration](#webhook-configuration)
- [Event Handling](#event-handling)
- [Custom Webhooks](#custom-webhooks)
- [Monitoring & Debugging](#monitoring--debugging)

## Overview

### What Are Webhooks?

Webhooks enable real-time synchronization by automatically triggering index updates when content changes in Strapi:

```
Content Change → Lifecycle Hook → AACSearch API → Index Updated
```

### Supported Events

```
✓ Entry Created    - New content added to index
✓ Entry Updated    - Content updated in index
✓ Entry Deleted    - Content removed from index
✓ Entry Published  - Draft made searchable
✓ Entry Unpublished - Content removed from search
✓ Locale Added     - New translation indexed
✓ Locale Removed   - Translation removed from index
```

## Lifecycle Hooks

### Automatic Hook Registration

The AACSearch plugin automatically registers lifecycle hooks for enabled content types:

```javascript
// config/plugins.js
module.exports = ({ env }) => ({
  'aacsearch': {
    enabled: true,
    config: {
      apiKey: env('AACSEARCH_API_KEY'),
      indexId: env('AACSEARCH_INDEX_ID'),

      // Enable automatic indexing on content changes
      autoIndex: true,

      // Configure which events trigger indexing
      hooks: {
        afterCreate: true,    // Index on create
        afterUpdate: true,    // Update index on update
        afterDelete: true,    // Remove from index on delete
        afterPublish: true,   // Index when published
        afterUnpublish: true, // Remove when unpublished
      },
    },
  },
});
```

### How It Works

```javascript
// Automatically registered by plugin
// No manual code needed!

// When you create content:
await strapi.db.query('api::article.article').create({
  data: {
    title: 'New Article',
    content: 'Article content...',
  },
});
// → Automatically indexed in AACSearch

// When you update content:
await strapi.db.query('api::article.article').update({
  where: { id: 1 },
  data: { title: 'Updated Title' },
});
// → Automatically updated in AACSearch

// When you delete content:
await strapi.db.query('api::article.article').delete({
  where: { id: 1 },
});
// → Automatically removed from AACSearch
```

### Manual Hook Control

Disable automatic hooks and implement custom logic:

```javascript
// config/plugins.js
module.exports = ({ env }) => ({
  'aacsearch': {
    config: {
      // Disable automatic hooks
      autoIndex: false,
    },
  },
});
```

Then implement custom lifecycle hooks:

```javascript
// src/api/article/content-types/article/lifecycles.js
module.exports = {
  async afterCreate(event) {
    const { result } = event;

    // Custom logic before indexing
    if (result.status === 'published') {
      await strapi.plugin('aacsearch').service('indexing').indexEntry(
        'api::article.article',
        result.id
      );
    }
  },

  async afterUpdate(event) {
    const { result } = event;

    // Only re-index if specific fields changed
    if (result.title || result.content) {
      await strapi.plugin('aacsearch').service('indexing').updateEntry(
        'api::article.article',
        result.id
      );
    }
  },

  async afterDelete(event) {
    const { result } = event;

    await strapi.plugin('aacsearch').service('indexing').deleteEntry(
      'api::article.article',
      result.id
    );
  },
};
```

## Webhook Configuration

### Strapi Native Webhooks

Configure Strapi's built-in webhooks to notify AACSearch:

1. **Access Webhook Settings**
   ```
   Settings > Webhooks > Create new webhook
   ```

2. **Configure Webhook**
   ```
   Name: AACSearch Sync
   URL: https://api.aacsearch.com/v2/webhooks/strapi
   Headers:
     Authorization: Bearer YOUR_AACSEARCH_API_KEY
     X-Index-ID: YOUR_INDEX_ID
     Content-Type: application/json

   Events:
     ☑ entry.create
     ☑ entry.update
     ☑ entry.delete
     ☑ entry.publish
     ☑ entry.unpublish
   ```

3. **Save Webhook**

### Programmatic Webhook Setup

```javascript
// scripts/setup-webhooks.js
module.exports = async () => {
  const webhook = await strapi.db.query('webhook').create({
    data: {
      name: 'AACSearch Sync',
      url: 'https://api.aacsearch.com/v2/webhooks/strapi',
      headers: {
        Authorization: `Bearer ${process.env.AACSEARCH_API_KEY}`,
        'X-Index-ID': process.env.AACSEARCH_INDEX_ID,
      },
      events: [
        'entry.create',
        'entry.update',
        'entry.delete',
        'entry.publish',
        'entry.unpublish',
      ],
      enabled: true,
    },
  });

  console.log('Webhook created:', webhook.id);
};
```

### Environment-Specific Webhooks

```javascript
// config/webhooks.js
module.exports = ({ env }) => {
  const webhooks = [];

  // Production webhook
  if (env('NODE_ENV') === 'production') {
    webhooks.push({
      name: 'AACSearch Production',
      url: 'https://api.aacsearch.com/v2/webhooks/strapi',
      headers: {
        Authorization: `Bearer ${env('AACSEARCH_API_KEY_PROD')}`,
        'X-Index-ID': env('AACSEARCH_INDEX_ID_PROD'),
      },
      events: ['entry.create', 'entry.update', 'entry.delete'],
    });
  }

  // Staging webhook
  if (env('NODE_ENV') === 'staging') {
    webhooks.push({
      name: 'AACSearch Staging',
      url: 'https://api-staging.aacsearch.com/v2/webhooks/strapi',
      headers: {
        Authorization: `Bearer ${env('AACSEARCH_API_KEY_STAGING')}`,
        'X-Index-ID': env('AACSEARCH_INDEX_ID_STAGING'),
      },
      events: ['entry.create', 'entry.update', 'entry.delete'],
    });
  }

  return webhooks;
};
```

## Event Handling

### Entry Create Events

```javascript
// src/api/article/content-types/article/lifecycles.js
module.exports = {
  async afterCreate(event) {
    const { result, params } = event;

    try {
      // Get search service
      const searchService = strapi.plugin('aacsearch').service('search');

      // Index new entry
      await searchService.indexEntry({
        contentType: 'api::article.article',
        id: result.id,
        data: result,
      });

      strapi.log.info(`Indexed new article: ${result.id}`);
    } catch (error) {
      strapi.log.error('Failed to index article:', error);
      // Continue execution - don't fail content creation
    }
  },
};
```

### Entry Update Events

```javascript
module.exports = {
  async afterUpdate(event) {
    const { result, params } = event;

    try {
      const searchService = strapi.plugin('aacsearch').service('search');

      // Check if entry should still be indexed
      const shouldIndex = result.publishedAt !== null && !result.private;

      if (shouldIndex) {
        // Update existing index entry
        await searchService.updateEntry({
          contentType: 'api::article.article',
          id: result.id,
          data: result,
        });

        strapi.log.info(`Updated article in index: ${result.id}`);
      } else {
        // Remove from index if no longer public
        await searchService.deleteEntry({
          contentType: 'api::article.article',
          id: result.id,
        });

        strapi.log.info(`Removed article from index: ${result.id}`);
      }
    } catch (error) {
      strapi.log.error('Failed to update article index:', error);
    }
  },
};
```

### Entry Delete Events

```javascript
module.exports = {
  async afterDelete(event) {
    const { result } = event;

    try {
      const searchService = strapi.plugin('aacsearch').service('search');

      // Remove from index
      await searchService.deleteEntry({
        contentType: 'api::article.article',
        id: result.id,
      });

      strapi.log.info(`Deleted article from index: ${result.id}`);
    } catch (error) {
      strapi.log.error('Failed to delete article from index:', error);
    }
  },
};
```

### Publish/Unpublish Events

```javascript
module.exports = {
  async afterUpdate(event) {
    const { result, params } = event;

    // Detect publish event
    const wasPublished = !params.data.publishedAt && result.publishedAt;
    const wasUnpublished = params.data.publishedAt && !result.publishedAt;

    const searchService = strapi.plugin('aacsearch').service('search');

    try {
      if (wasPublished) {
        // Content was just published
        await searchService.indexEntry({
          contentType: 'api::article.article',
          id: result.id,
          data: result,
        });

        strapi.log.info(`Published article indexed: ${result.id}`);
      } else if (wasUnpublished) {
        // Content was unpublished
        await searchService.deleteEntry({
          contentType: 'api::article.article',
          id: result.id,
        });

        strapi.log.info(`Unpublished article removed from index: ${result.id}`);
      } else if (result.publishedAt) {
        // Regular update of published content
        await searchService.updateEntry({
          contentType: 'api::article.article',
          id: result.id,
          data: result,
        });
      }
    } catch (error) {
      strapi.log.error('Failed to handle publish/unpublish:', error);
    }
  },
};
```

### Locale Events (i18n)

```javascript
module.exports = {
  async afterUpdate(event) {
    const { result } = event;

    // Handle localized content
    if (result.localizations && result.localizations.length > 0) {
      const searchService = strapi.plugin('aacsearch').service('search');

      try {
        // Index main entry
        await searchService.indexEntry({
          contentType: 'api::article.article',
          id: result.id,
          data: result,
          locale: result.locale,
        });

        // Index all localizations
        for (const localization of result.localizations) {
          if (localization.publishedAt) {
            await searchService.indexEntry({
              contentType: 'api::article.article',
              id: localization.id,
              data: localization,
              locale: localization.locale,
            });
          }
        }

        strapi.log.info(`Indexed article with ${result.localizations.length} localizations`);
      } catch (error) {
        strapi.log.error('Failed to index localizations:', error);
      }
    }
  },
};
```

## Custom Webhooks

### Batch Processing Webhook

Handle multiple entries efficiently:

```javascript
// src/api/article/controllers/article.js
module.exports = {
  async bulkPublish(ctx) {
    const { ids } = ctx.request.body;

    try {
      const searchService = strapi.plugin('aacsearch').service('search');
      const entries = [];

      // Update all entries
      for (const id of ids) {
        const entry = await strapi.entityService.update(
          'api::article.article',
          id,
          {
            data: { publishedAt: new Date() },
          }
        );
        entries.push(entry);
      }

      // Batch index all entries
      await searchService.batchIndex({
        contentType: 'api::article.article',
        entries: entries,
      });

      ctx.body = {
        success: true,
        indexed: entries.length,
      };
    } catch (error) {
      ctx.throw(500, error);
    }
  },
};
```

### Delayed Indexing

Debounce rapid updates:

```javascript
// src/api/article/content-types/article/lifecycles.js
const indexQueue = new Map();

module.exports = {
  async afterUpdate(event) {
    const { result } = event;

    // Clear existing timeout
    if (indexQueue.has(result.id)) {
      clearTimeout(indexQueue.get(result.id));
    }

    // Set new timeout (debounce 5 seconds)
    const timeoutId = setTimeout(async () => {
      try {
        const searchService = strapi.plugin('aacsearch').service('search');

        await searchService.updateEntry({
          contentType: 'api::article.article',
          id: result.id,
        });

        indexQueue.delete(result.id);
        strapi.log.info(`Debounced index update for article: ${result.id}`);
      } catch (error) {
        strapi.log.error('Failed to index article:', error);
      }
    }, 5000);

    indexQueue.set(result.id, timeoutId);
  },
};
```

### Conditional Webhooks

Only trigger webhooks for specific conditions:

```javascript
// src/api/article/content-types/article/lifecycles.js
module.exports = {
  async afterUpdate(event) {
    const { result, params } = event;

    // Only index if significant fields changed
    const significantFields = ['title', 'content', 'excerpt', 'category'];
    const hasSignificantChange = Object.keys(params.data).some(
      key => significantFields.includes(key)
    );

    if (!hasSignificantChange) {
      strapi.log.debug(`Skipping index update for article ${result.id} - no significant changes`);
      return;
    }

    // Only index if word count threshold met
    const wordCount = result.content?.split(/\s+/).length || 0;
    if (wordCount < 100) {
      strapi.log.debug(`Skipping index for article ${result.id} - insufficient content`);
      return;
    }

    // Proceed with indexing
    const searchService = strapi.plugin('aacsearch').service('search');
    await searchService.updateEntry({
      contentType: 'api::article.article',
      id: result.id,
      data: result,
    });
  },
};
```

## Monitoring & Debugging

### Webhook Logging

Enable detailed logging:

```javascript
// config/plugins.js
module.exports = ({ env }) => ({
  'aacsearch': {
    config: {
      // Enable webhook logging
      logging: {
        enabled: true,
        level: 'debug', // error, warn, info, debug
        logWebhooks: true,
        logIndexing: true,
      },
    },
  },
});
```

### Monitor Webhook Activity

```javascript
// src/api/article/content-types/article/lifecycles.js
module.exports = {
  async afterCreate(event) {
    const startTime = Date.now();
    const { result } = event;

    try {
      const searchService = strapi.plugin('aacsearch').service('search');

      await searchService.indexEntry({
        contentType: 'api::article.article',
        id: result.id,
        data: result,
      });

      const duration = Date.now() - startTime;

      // Log success
      strapi.log.info({
        event: 'article.indexed',
        articleId: result.id,
        duration: `${duration}ms`,
        success: true,
      });

      // Track metrics (if you have analytics)
      if (strapi.metrics) {
        strapi.metrics.increment('aacsearch.index.success');
        strapi.metrics.timing('aacsearch.index.duration', duration);
      }
    } catch (error) {
      const duration = Date.now() - startTime;

      // Log error
      strapi.log.error({
        event: 'article.index.failed',
        articleId: result.id,
        duration: `${duration}ms`,
        error: error.message,
        stack: error.stack,
      });

      // Track error
      if (strapi.metrics) {
        strapi.metrics.increment('aacsearch.index.error');
      }
    }
  },
};
```

### Webhook Health Check

Create an endpoint to monitor webhook status:

```javascript
// src/api/aacsearch/routes/aacsearch.js
module.exports = {
  routes: [
    {
      method: 'GET',
      path: '/aacsearch/health',
      handler: 'aacsearch.health',
      config: {
        policies: [],
        auth: false,
      },
    },
  ],
};

// src/api/aacsearch/controllers/aacsearch.js
module.exports = {
  async health(ctx) {
    const searchService = strapi.plugin('aacsearch').service('search');

    try {
      // Test API connection
      const status = await searchService.testConnection();

      // Get index stats
      const stats = await searchService.getStats();

      ctx.body = {
        status: 'healthy',
        connection: status,
        stats: stats,
        timestamp: new Date().toISOString(),
      };
    } catch (error) {
      ctx.status = 500;
      ctx.body = {
        status: 'unhealthy',
        error: error.message,
        timestamp: new Date().toISOString(),
      };
    }
  },
};
```

### Debug Webhook Payloads

Log webhook payloads for debugging:

```javascript
// src/api/article/content-types/article/lifecycles.js
module.exports = {
  async afterCreate(event) {
    const { result, params } = event;

    // Log full payload in development
    if (process.env.NODE_ENV === 'development') {
      console.log('Webhook Event:', {
        type: 'afterCreate',
        contentType: 'api::article.article',
        id: result.id,
        data: JSON.stringify(result, null, 2),
      });
    }

    // Continue with indexing...
  },
};
```

### Webhook Retry Logic

Implement retry mechanism for failed webhooks:

```javascript
// src/api/article/content-types/article/lifecycles.js
async function indexWithRetry(searchService, config, maxRetries = 3) {
  let lastError;

  for (let attempt = 1; attempt <= maxRetries; attempt++) {
    try {
      await searchService.indexEntry(config);
      return; // Success
    } catch (error) {
      lastError = error;

      strapi.log.warn(
        `Index attempt ${attempt}/${maxRetries} failed for ${config.contentType}:${config.id}`,
        error.message
      );

      // Wait before retry (exponential backoff)
      if (attempt < maxRetries) {
        await new Promise(resolve =>
          setTimeout(resolve, Math.pow(2, attempt) * 1000)
        );
      }
    }
  }

  // All retries failed
  strapi.log.error(
    `All ${maxRetries} index attempts failed for ${config.contentType}:${config.id}`,
    lastError
  );
}

module.exports = {
  async afterCreate(event) {
    const { result } = event;
    const searchService = strapi.plugin('aacsearch').service('search');

    await indexWithRetry(searchService, {
      contentType: 'api::article.article',
      id: result.id,
      data: result,
    });
  },
};
```

## Testing Webhooks

### Manual Trigger

Test webhooks manually:

```bash
# Create test entry
curl -X POST http://localhost:1337/api/articles \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -d '{
    "data": {
      "title": "Test Article",
      "content": "Test content"
    }
  }'

# Check if indexed
curl -X GET http://localhost:1337/api/aacsearch/search?q=test \
  -H "Authorization: Bearer YOUR_TOKEN"
```

### Automated Testing

```javascript
// tests/webhooks.test.js
const request = require('supertest');

describe('AACSearch Webhooks', () => {
  it('should index article on create', async () => {
    // Create article
    const article = await request(strapi.server.httpServer)
      .post('/api/articles')
      .send({
        data: {
          title: 'Test Article',
          content: 'Test content',
        },
      })
      .expect(200);

    // Wait for indexing
    await new Promise(resolve => setTimeout(resolve, 2000));

    // Search for article
    const searchResult = await request(strapi.server.httpServer)
      .get('/api/aacsearch/search?q=test')
      .expect(200);

    expect(searchResult.body.results).toContainEqual(
      expect.objectContaining({
        id: article.body.data.id,
        title: 'Test Article',
      })
    );
  });
});
```

## Best Practices

1. **Error Handling**
   - Never fail content operations due to indexing errors
   - Log errors for monitoring
   - Implement retry logic

2. **Performance**
   - Use batch operations for bulk changes
   - Debounce rapid updates
   - Index asynchronously

3. **Security**
   - Validate webhook signatures
   - Use HTTPS for webhook URLs
   - Secure API keys in environment variables

4. **Monitoring**
   - Log all webhook events
   - Track success/failure rates
   - Set up alerts for failures

5. **Testing**
   - Test webhooks in development
   - Use separate indexes for different environments
   - Validate indexed data

## Next Steps

- [API Usage Guide](./api-usage.md) - Implement search in your frontend
- [Content Types Configuration](./content-types.md) - Configure what to index
- [Performance Optimization](./setup.md#performance)

## Resources

- [Strapi Lifecycles](https://docs.strapi.io/developer-docs/latest/development/backend-customization/models.html#lifecycle-hooks)
- [Strapi Webhooks](https://docs.strapi.io/developer-docs/latest/development/backend-customization/webhooks.html)
- [AACSearch Webhooks API](../../api/rest/webhooks.md)
