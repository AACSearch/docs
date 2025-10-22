# Strapi Setup Guide

Complete guide to installing and configuring the AACSearch plugin for Strapi CMS.

## Table of Contents

- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Initial Configuration](#initial-configuration)
- [Plugin Options](#plugin-options)
- [Environment Setup](#environment-setup)
- [Verification](#verification)

## Prerequisites

Before installing AACSearch for Strapi, ensure you have:

### System Requirements

```
- Strapi v4.0.0 or higher
- Node.js 16.x or 18.x
- npm 7.x or higher (or yarn 1.x)
- AACSearch account with API key
- Admin access to Strapi panel
```

### Supported Strapi Versions

```
✓ Strapi v4.x (recommended)
✓ Strapi v3.6.x (legacy support)
⚠ Strapi v3.0-3.5 (limited support)
```

## Installation

### Method 1: NPM Installation (Recommended)

1. **Navigate to Your Strapi Project**
   ```bash
   cd /path/to/your/strapi/project
   ```

2. **Install the Plugin**
   ```bash
   # Using npm
   npm install @aacsearch/strapi-plugin-search

   # Using yarn
   yarn add @aacsearch/strapi-plugin-search
   ```

3. **Enable the Plugin**
   ```javascript
   // config/plugins.js (or config/plugins.ts for TypeScript)
   module.exports = ({ env }) => ({
     // ... other plugins
     'aacsearch': {
       enabled: true,
       config: {
         apiKey: env('AACSEARCH_API_KEY'),
         indexId: env('AACSEARCH_INDEX_ID'),
       },
     },
   });
   ```

4. **Rebuild Strapi Admin**
   ```bash
   npm run build
   # or
   yarn build
   ```

5. **Restart Strapi**
   ```bash
   npm run develop
   # or
   yarn develop
   ```

### Method 2: Local Plugin Installation

For development or custom modifications:

1. **Create Plugin Directory**
   ```bash
   mkdir -p src/plugins/aacsearch
   cd src/plugins/aacsearch
   ```

2. **Initialize Plugin**
   ```bash
   npm init -y
   ```

3. **Install Dependencies**
   ```bash
   npm install @aacsearch/client axios
   ```

4. **Create Plugin Structure**
   ```
   src/plugins/aacsearch/
   ├── admin/
   │   ├── src/
   │   │   ├── components/
   │   │   ├── pages/
   │   │   └── index.js
   │   └── package.json
   ├── server/
   │   ├── controllers/
   │   ├── services/
   │   ├── routes/
   │   └── index.js
   ├── strapi-admin.js
   ├── strapi-server.js
   └── package.json
   ```

5. **Enable in Configuration**
   ```javascript
   // config/plugins.js
   module.exports = {
     'aacsearch': {
       enabled: true,
       resolve: './src/plugins/aacsearch'
     }
   };
   ```

### Method 3: Git Installation

For latest development version:

```bash
# Navigate to plugins directory
cd src/plugins

# Clone repository
git clone https://github.com/aacsearch/strapi-plugin-search.git aacsearch

# Install dependencies
cd aacsearch
npm install

# Return to project root and rebuild
cd ../../..
npm run build
```

## Initial Configuration

### Step 1: Get Your API Credentials

1. **Sign Up for AACSearch**
   - Visit [https://dashboard.aacsearch.com](https://dashboard.aacsearch.com)
   - Create account or log in

2. **Create API Key**
   ```
   Dashboard > API Keys > Create New Key

   Name: Strapi - Your Project Name
   Permissions:
     ✓ Search
     ✓ Index
     ✓ Write
   Environment: Production

   Copy the generated API key
   ```

3. **Create Index**
   ```
   Dashboard > Indexes > Create New Index

   Name: strapi-content
   Description: Strapi CMS content
   Language: English (or your preference)

   Copy the Index ID
   ```

### Step 2: Configure Environment Variables

Create or update your `.env` file:

```bash
# AACSearch Configuration
AACSEARCH_API_KEY=aac_live_your_api_key_here
AACSEARCH_INDEX_ID=your_index_id_here
AACSEARCH_REGION=us-east-1
AACSEARCH_ENVIRONMENT=production
```

**Security Best Practice**: Never commit `.env` file to version control

```bash
# Add to .gitignore
echo ".env" >> .gitignore
```

### Step 3: Configure Plugin Settings

Create or update plugin configuration:

```javascript
// config/plugins.js
module.exports = ({ env }) => ({
  'aacsearch': {
    enabled: true,
    config: {
      // Required
      apiKey: env('AACSEARCH_API_KEY'),
      indexId: env('AACSEARCH_INDEX_ID'),

      // Optional
      region: env('AACSEARCH_REGION', 'us-east-1'),
      timeout: 30000, // 30 seconds
      retries: 3,

      // Indexing options
      autoIndex: true, // Auto-index on create/update
      batchSize: 50,
      indexOnPublish: true,
      deleteOnUnpublish: true,

      // Search options
      searchLimit: 10,
      fuzzySearch: true,
      highlightResults: true,

      // Debug
      debug: env('NODE_ENV') === 'development',
      logLevel: env('AACSEARCH_LOG_LEVEL', 'info'), // error, warn, info, debug
    },
  },
});
```

### Step 4: TypeScript Configuration (Optional)

If using TypeScript:

```typescript
// config/plugins.ts
export default ({ env }) => ({
  'aacsearch': {
    enabled: true,
    config: {
      apiKey: env('AACSEARCH_API_KEY'),
      indexId: env('AACSEARCH_INDEX_ID'),
      autoIndex: true,
      batchSize: 50,
    } as AACSearchConfig,
  },
});

// Type definitions
interface AACSearchConfig {
  apiKey: string;
  indexId: string;
  region?: string;
  timeout?: number;
  retries?: number;
  autoIndex?: boolean;
  batchSize?: number;
  indexOnPublish?: boolean;
  deleteOnUnpublish?: boolean;
  searchLimit?: number;
  fuzzySearch?: boolean;
  highlightResults?: boolean;
  debug?: boolean;
  logLevel?: 'error' | 'warn' | 'info' | 'debug';
}
```

## Plugin Options

### Core Configuration Options

```javascript
{
  // Authentication
  apiKey: string,           // Required: Your AACSearch API key
  indexId: string,          // Required: Your index ID

  // Connection
  region: string,           // Optional: API region (default: 'us-east-1')
  baseUrl: string,          // Optional: Custom API endpoint
  timeout: number,          // Optional: Request timeout in ms (default: 30000)
  retries: number,          // Optional: Max retry attempts (default: 3)

  // Indexing Behavior
  autoIndex: boolean,       // Optional: Auto-index on save (default: true)
  indexOnPublish: boolean,  // Optional: Only index published content (default: true)
  deleteOnUnpublish: boolean, // Optional: Remove from index on unpublish (default: true)
  batchSize: number,        // Optional: Items per batch (default: 50)
  throttle: number,         // Optional: Delay between batches in ms (default: 0)

  // Content Processing
  stripHtml: boolean,       // Optional: Remove HTML tags (default: true)
  contentLimit: number,     // Optional: Max content length (default: 10000)
  excerptLength: number,    // Optional: Excerpt length (default: 200)

  // Search Behavior
  searchLimit: number,      // Optional: Max results (default: 10)
  fuzzySearch: boolean,     // Optional: Enable fuzzy matching (default: true)
  highlightResults: boolean,// Optional: Highlight matches (default: true)
  minQueryLength: number,   // Optional: Min search query length (default: 2)

  // Advanced
  customFields: string[],   // Optional: Additional fields to index
  excludeFields: string[],  // Optional: Fields to exclude
  transformers: object,     // Optional: Custom field transformers
  webhookUrl: string,       // Optional: Webhook endpoint for events

  // Debugging
  debug: boolean,           // Optional: Enable debug mode (default: false)
  logLevel: string,         // Optional: Logging level (default: 'info')
  verbose: boolean,         // Optional: Verbose logging (default: false)
}
```

### Environment-Specific Configuration

```javascript
// config/plugins.js
module.exports = ({ env }) => ({
  'aacsearch': {
    enabled: true,
    config: {
      // Use different settings per environment
      apiKey: env('NODE_ENV') === 'production'
        ? env('AACSEARCH_API_KEY_PROD')
        : env('AACSEARCH_API_KEY_DEV'),

      indexId: env('NODE_ENV') === 'production'
        ? env('AACSEARCH_INDEX_ID_PROD')
        : env('AACSEARCH_INDEX_ID_DEV'),

      debug: env('NODE_ENV') !== 'production',
      autoIndex: env('NODE_ENV') === 'production',

      // More aggressive caching in production
      cacheTTL: env('NODE_ENV') === 'production' ? 3600 : 60,
    },
  },
});
```

### Multi-Region Setup

```javascript
// config/plugins.js
module.exports = ({ env }) => ({
  'aacsearch': {
    enabled: true,
    config: {
      apiKey: env('AACSEARCH_API_KEY'),
      indexId: env('AACSEARCH_INDEX_ID'),

      // Region based on deployment
      region: env('DEPLOYMENT_REGION', 'us-east-1'),

      // Fallback regions
      fallbackRegions: ['eu-west-1', 'ap-south-1'],

      // Auto-select closest region
      autoSelectRegion: true,
    },
  },
});
```

## Environment Setup

### Development Environment

```bash
# .env.development
NODE_ENV=development
AACSEARCH_API_KEY=aac_test_dev_xxxxxxxxxxxxx
AACSEARCH_INDEX_ID=dev-index-id
AACSEARCH_ENVIRONMENT=development
AACSEARCH_LOG_LEVEL=debug
```

```javascript
// config/env/development/plugins.js
module.exports = ({ env }) => ({
  'aacsearch': {
    enabled: true,
    config: {
      apiKey: env('AACSEARCH_API_KEY'),
      indexId: env('AACSEARCH_INDEX_ID'),
      debug: true,
      logLevel: 'debug',
      autoIndex: true, // Useful for development
    },
  },
});
```

### Staging Environment

```bash
# .env.staging
NODE_ENV=staging
AACSEARCH_API_KEY=aac_test_staging_xxxxxxxxxxxxx
AACSEARCH_INDEX_ID=staging-index-id
AACSEARCH_ENVIRONMENT=staging
AACSEARCH_LOG_LEVEL=info
```

```javascript
// config/env/staging/plugins.js
module.exports = ({ env }) => ({
  'aacsearch': {
    enabled: true,
    config: {
      apiKey: env('AACSEARCH_API_KEY'),
      indexId: env('AACSEARCH_INDEX_ID'),
      debug: false,
      logLevel: 'info',
      autoIndex: true,
      // Test with production-like settings
      batchSize: 50,
      throttle: 100,
    },
  },
});
```

### Production Environment

```bash
# .env.production
NODE_ENV=production
AACSEARCH_API_KEY=aac_live_prod_xxxxxxxxxxxxx
AACSEARCH_INDEX_ID=prod-index-id
AACSEARCH_ENVIRONMENT=production
AACSEARCH_LOG_LEVEL=warn
```

```javascript
// config/env/production/plugins.js
module.exports = ({ env }) => ({
  'aacsearch': {
    enabled: true,
    config: {
      apiKey: env('AACSEARCH_API_KEY'),
      indexId: env('AACSEARCH_INDEX_ID'),
      debug: false,
      logLevel: 'warn',
      autoIndex: true,
      batchSize: 100,
      throttle: 0,
      // Production optimizations
      cacheTTL: 3600,
      compressionEnabled: true,
    },
  },
});
```

## Verification

### Step 1: Check Plugin Installation

```bash
# List installed plugins
npm list @aacsearch/strapi-plugin-search

# Should output:
# your-project@1.0.0 /path/to/project
# └── @aacsearch/strapi-plugin-search@2.1.0
```

### Step 2: Verify Admin Panel

1. **Start Strapi**
   ```bash
   npm run develop
   ```

2. **Access Admin Panel**
   ```
   URL: http://localhost:1337/admin
   ```

3. **Check Plugin Appears**
   ```
   Sidebar should show:
   🔍 AACSearch
   ```

### Step 3: Test API Connection

1. **Navigate to Plugin Settings**
   ```
   Settings > AACSearch > Configuration
   ```

2. **Test Connection**
   ```
   Click "Test Connection" button

   Expected Response:
   ✓ API Key Valid
   ✓ Index Accessible
   ✓ Connection Successful
   ```

### Step 4: Verify Configuration

Access the configuration endpoint:

```bash
# Using curl
curl http://localhost:1337/api/aacsearch/config \
  -H "Authorization: Bearer YOUR_STRAPI_API_TOKEN"

# Expected response
{
  "status": "configured",
  "indexId": "your-index-id",
  "region": "us-east-1",
  "autoIndex": true
}
```

### Step 5: Test Programmatically

Create a test script:

```javascript
// scripts/test-aacsearch.js
const strapi = require('@strapi/strapi');

async function test() {
  const app = await strapi().load();

  // Check plugin loaded
  const plugin = app.plugin('aacsearch');
  console.log('Plugin loaded:', !!plugin);

  // Test service
  const searchService = app.plugin('aacsearch').service('search');
  console.log('Search service available:', !!searchService);

  // Test connection
  try {
    const status = await searchService.testConnection();
    console.log('Connection test:', status);
  } catch (error) {
    console.error('Connection test failed:', error.message);
  }

  await app.destroy();
}

test();
```

Run the test:

```bash
node scripts/test-aacsearch.js
```

## Troubleshooting Installation

### Plugin Not Appearing in Admin

**Solutions**:

1. **Rebuild Admin Panel**
   ```bash
   npm run build
   npm run develop
   ```

2. **Clear Cache**
   ```bash
   rm -rf .cache
   rm -rf build
   npm run build
   ```

3. **Check Plugin Configuration**
   ```javascript
   // Ensure enabled: true
   // config/plugins.js
   module.exports = {
     'aacsearch': {
       enabled: true,
       // ...
     }
   };
   ```

### API Connection Failed

**Solutions**:

1. **Verify Environment Variables**
   ```bash
   # Check .env file exists and has correct values
   cat .env | grep AACSEARCH
   ```

2. **Test API Key Manually**
   ```bash
   curl -X GET https://api.aacsearch.com/v2/status \
     -H "Authorization: Bearer YOUR_API_KEY"
   ```

3. **Check Firewall Settings**
   ```
   - Ensure outbound HTTPS allowed
   - Whitelist api.aacsearch.com
   - Check proxy settings if behind corporate firewall
   ```

### Build Errors

**Solutions**:

1. **Clear Node Modules**
   ```bash
   rm -rf node_modules
   rm package-lock.json
   npm install
   ```

2. **Check Node Version**
   ```bash
   node -v  # Should be 16.x or 18.x
   npm -v   # Should be 7.x or higher
   ```

3. **Update Dependencies**
   ```bash
   npm update @aacsearch/strapi-plugin-search
   ```

## Next Steps

After successful installation:

1. [Configure Content Types](./content-types.md) - Set up which content to index
2. [Set Up Webhooks](./webhooks.md) - Enable real-time sync
3. [API Usage Guide](./api-usage.md) - Implement search in your frontend

## Additional Resources

- [Strapi Plugin Development](https://docs.strapi.io/developer-docs/latest/development/plugins-development.html)
- [AACSearch Dashboard](https://dashboard.aacsearch.com)
- [Plugin GitHub Repository](https://github.com/aacsearch/strapi-plugin-search)
- [Video Tutorial: Strapi Setup](https://youtube.com/watch?v=aacsearch-strapi)

## Support

Need help with installation?

- [Documentation](https://docs.aacsearch.com)
- [Community Forum](https://community.aacsearch.com/strapi)
- [Email Support](mailto:support@aacsearch.com)
- [Discord Channel](https://discord.gg/aacsearch)
