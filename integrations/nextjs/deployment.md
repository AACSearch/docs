# Next.js Deployment Guide

Complete guide to deploying Next.js applications with AACSearch to production, including Vercel, Docker, environment configuration, and performance optimization.

## Table of Contents

- [Overview](#overview)
- [Vercel Deployment](#vercel-deployment)
- [Docker Deployment](#docker-deployment)
- [Environment Variables](#environment-variables)
- [Performance Optimization](#performance-optimization)
- [Caching Strategies](#caching-strategies)
- [Monitoring and Logging](#monitoring-and-logging)
- [Security Best Practices](#security-best-practices)
- [Troubleshooting](#troubleshooting)

---

## Overview

Deploying a Next.js application with AACSearch requires careful configuration of environment variables, optimization for performance, and proper caching strategies. This guide covers multiple deployment platforms and best practices.

### Deployment Checklist

- Configure environment variables
- Set up proper caching
- Enable production optimizations
- Configure monitoring and logging
- Implement security measures
- Test search functionality
- Set up CI/CD pipeline

---

## Vercel Deployment

Vercel is the recommended platform for Next.js applications, offering seamless integration and optimal performance.

### Prerequisites

```bash
# Install Vercel CLI
npm install -g vercel

# Login to Vercel
vercel login
```

### Quick Deploy

```bash
# From your project directory
vercel

# Deploy to production
vercel --prod
```

### Configuration File

Create `vercel.json`:

```json
{
  "version": 2,
  "buildCommand": "npm run build",
  "devCommand": "npm run dev",
  "installCommand": "npm install",
  "framework": "nextjs",
  "regions": ["iad1"],
  "env": {
    "AACSEARCH_API_KEY": "@aacsearch-api-key",
    "NEXT_PUBLIC_AACSEARCH_PUBLIC_KEY": "@aacsearch-public-key"
  },
  "build": {
    "env": {
      "AACSEARCH_API_KEY": "@aacsearch-api-key"
    }
  },
  "headers": [
    {
      "source": "/api/(.*)",
      "headers": [
        {
          "key": "Cache-Control",
          "value": "public, s-maxage=300, stale-while-revalidate=600"
        }
      ]
    }
  ]
}
```

### Environment Variables Setup

1. **Via Vercel Dashboard:**
   - Go to your project settings
   - Navigate to "Environment Variables"
   - Add your variables:
     - `AACSEARCH_API_KEY` (Production, Preview, Development)
     - `NEXT_PUBLIC_AACSEARCH_PUBLIC_KEY`

2. **Via Vercel CLI:**

```bash
# Add production environment variables
vercel env add AACSEARCH_API_KEY production
vercel env add NEXT_PUBLIC_AACSEARCH_PUBLIC_KEY production

# Add preview environment variables
vercel env add AACSEARCH_API_KEY preview
vercel env add NEXT_PUBLIC_AACSEARCH_PUBLIC_KEY preview
```

### Advanced Vercel Configuration

Create `next.config.js`:

```javascript
// next.config.js
/** @type {import('next').NextConfig} */
const nextConfig = {
  reactStrictMode: true,
  swcMinify: true,

  // Enable experimental features
  experimental: {
    // Enable React Server Components
    serverActions: true,
  },

  // Image optimization
  images: {
    domains: ['your-cdn-domain.com'],
    formats: ['image/avif', 'image/webp'],
  },

  // Headers for caching
  async headers() {
    return [
      {
        source: '/api/search/:path*',
        headers: [
          {
            key: 'Cache-Control',
            value: 'public, s-maxage=60, stale-while-revalidate=300',
          },
        ],
      },
    ];
  },

  // Redirects
  async redirects() {
    return [
      {
        source: '/search',
        destination: '/products/search',
        permanent: true,
      },
    ];
  },

  // Environment variables
  env: {
    NEXT_PUBLIC_APP_VERSION: process.env.npm_package_version,
  },

  // Webpack configuration
  webpack: (config, { isServer }) => {
    if (!isServer) {
      // Don't bundle server-only modules on client
      config.resolve.fallback = {
        ...config.resolve.fallback,
        fs: false,
        net: false,
        tls: false,
      };
    }
    return config;
  },
};

module.exports = nextConfig;
```

### Deploy Script

Add to `package.json`:

```json
{
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start",
    "lint": "next lint",
    "deploy": "vercel --prod",
    "deploy:preview": "vercel"
  }
}
```

### CI/CD with GitHub Actions

Create `.github/workflows/deploy.yml`:

```yaml
name: Deploy to Vercel

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

env:
  VERCEL_ORG_ID: ${{ secrets.VERCEL_ORG_ID }}
  VERCEL_PROJECT_ID: ${{ secrets.VERCEL_PROJECT_ID }}

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3

      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '18'
          cache: 'npm'

      - name: Install dependencies
        run: npm ci

      - name: Run tests
        run: npm test

      - name: Build
        run: npm run build
        env:
          AACSEARCH_API_KEY: ${{ secrets.AACSEARCH_API_KEY }}

      - name: Install Vercel CLI
        run: npm install -g vercel@latest

      - name: Pull Vercel Environment Information
        run: vercel pull --yes --environment=production --token=${{ secrets.VERCEL_TOKEN }}

      - name: Build Project Artifacts
        run: vercel build --prod --token=${{ secrets.VERCEL_TOKEN }}

      - name: Deploy to Vercel
        run: vercel deploy --prebuilt --prod --token=${{ secrets.VERCEL_TOKEN }}
```

---

## Docker Deployment

Deploy your Next.js app with Docker for more control over the environment.

### Dockerfile

Create `Dockerfile`:

```dockerfile
# Dockerfile
FROM node:18-alpine AS base

# Install dependencies only when needed
FROM base AS deps
RUN apk add --no-cache libc6-compat
WORKDIR /app

# Copy package files
COPY package.json package-lock.json* ./
RUN npm ci

# Rebuild the source code only when needed
FROM base AS builder
WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
COPY . .

# Set environment variables for build
ENV NEXT_TELEMETRY_DISABLED 1
ARG AACSEARCH_API_KEY
ENV AACSEARCH_API_KEY=$AACSEARCH_API_KEY

# Build application
RUN npm run build

# Production image, copy all the files and run next
FROM base AS runner
WORKDIR /app

ENV NODE_ENV production
ENV NEXT_TELEMETRY_DISABLED 1

RUN addgroup --system --gid 1001 nodejs
RUN adduser --system --uid 1001 nextjs

# Copy built files
COPY --from=builder /app/public ./public
COPY --from=builder --chown=nextjs:nodejs /app/.next/standalone ./
COPY --from=builder --chown=nextjs:nodejs /app/.next/static ./.next/static

USER nextjs

EXPOSE 3000

ENV PORT 3000
ENV HOSTNAME "0.0.0.0"

CMD ["node", "server.js"]
```

### Docker Compose

Create `docker-compose.yml`:

```yaml
version: '3.8'

services:
  nextjs:
    build:
      context: .
      dockerfile: Dockerfile
      args:
        AACSEARCH_API_KEY: ${AACSEARCH_API_KEY}
    ports:
      - "3000:3000"
    environment:
      - NODE_ENV=production
      - AACSEARCH_API_KEY=${AACSEARCH_API_KEY}
      - NEXT_PUBLIC_AACSEARCH_PUBLIC_KEY=${NEXT_PUBLIC_AACSEARCH_PUBLIC_KEY}
    restart: unless-stopped
    networks:
      - app-network

  nginx:
    image: nginx:alpine
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf:ro
      - ./ssl:/etc/nginx/ssl:ro
    depends_on:
      - nextjs
    restart: unless-stopped
    networks:
      - app-network

networks:
  app-network:
    driver: bridge
```

### Nginx Configuration

Create `nginx.conf`:

```nginx
events {
    worker_connections 1024;
}

http {
    upstream nextjs {
        server nextjs:3000;
    }

    # Cache configuration
    proxy_cache_path /var/cache/nginx levels=1:2 keys_zone=api_cache:10m max_size=1g inactive=60m use_temp_path=off;

    server {
        listen 80;
        server_name your-domain.com;

        # Redirect HTTP to HTTPS
        return 301 https://$server_name$request_uri;
    }

    server {
        listen 443 ssl http2;
        server_name your-domain.com;

        ssl_certificate /etc/nginx/ssl/cert.pem;
        ssl_certificate_key /etc/nginx/ssl/key.pem;

        # Security headers
        add_header X-Frame-Options "SAMEORIGIN" always;
        add_header X-Content-Type-Options "nosniff" always;
        add_header X-XSS-Protection "1; mode=block" always;
        add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;

        # Compression
        gzip on;
        gzip_types text/plain text/css application/json application/javascript text/xml application/xml application/xml+rss text/javascript;
        gzip_vary on;

        location / {
            proxy_pass http://nextjs;
            proxy_http_version 1.1;
            proxy_set_header Upgrade $http_upgrade;
            proxy_set_header Connection 'upgrade';
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
            proxy_cache_bypass $http_upgrade;
        }

        # Cache API responses
        location /api/search {
            proxy_pass http://nextjs;
            proxy_cache api_cache;
            proxy_cache_valid 200 5m;
            proxy_cache_key "$scheme$request_method$host$request_uri$is_args$args";
            add_header X-Cache-Status $upstream_cache_status;
        }

        # Static files
        location /_next/static/ {
            proxy_pass http://nextjs;
            proxy_cache api_cache;
            proxy_cache_valid 200 1y;
            add_header Cache-Control "public, immutable";
        }
    }
}
```

### Docker Build and Run

```bash
# Build the image
docker build -t nextjs-aacsearch --build-arg AACSEARCH_API_KEY=your_key .

# Run the container
docker run -p 3000:3000 \
  -e AACSEARCH_API_KEY=your_key \
  -e NEXT_PUBLIC_AACSEARCH_PUBLIC_KEY=your_public_key \
  nextjs-aacsearch

# Or use docker-compose
docker-compose up -d

# View logs
docker-compose logs -f nextjs
```

### Kubernetes Deployment

Create `k8s/deployment.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nextjs-app
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nextjs
  template:
    metadata:
      labels:
        app: nextjs
    spec:
      containers:
      - name: nextjs
        image: your-registry/nextjs-aacsearch:latest
        ports:
        - containerPort: 3000
        env:
        - name: NODE_ENV
          value: "production"
        - name: AACSEARCH_API_KEY
          valueFrom:
            secretKeyRef:
              name: aacsearch-secrets
              key: api-key
        - name: NEXT_PUBLIC_AACSEARCH_PUBLIC_KEY
          valueFrom:
            configMapKeyRef:
              name: aacsearch-config
              key: public-key
        resources:
          requests:
            memory: "256Mi"
            cpu: "250m"
          limits:
            memory: "512Mi"
            cpu: "500m"
        livenessProbe:
          httpGet:
            path: /api/health
            port: 3000
          initialDelaySeconds: 30
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /api/health
            port: 3000
          initialDelaySeconds: 5
          periodSeconds: 5
---
apiVersion: v1
kind: Service
metadata:
  name: nextjs-service
spec:
  selector:
    app: nextjs
  ports:
  - port: 80
    targetPort: 3000
  type: LoadBalancer
```

---

## Environment Variables

### Production Environment Setup

Create `.env.production`:

```bash
# .env.production
NODE_ENV=production

# AACSearch Configuration
AACSEARCH_API_KEY=aacs_sk_prod_your_production_key
NEXT_PUBLIC_AACSEARCH_PUBLIC_KEY=aacs_pk_prod_your_public_key

# Application Configuration
NEXT_PUBLIC_APP_URL=https://your-domain.com
NEXT_PUBLIC_API_URL=https://your-domain.com/api

# Analytics
NEXT_PUBLIC_GA_ID=G-XXXXXXXXXX
NEXT_PUBLIC_SENTRY_DSN=https://xxx@sentry.io/xxx

# Feature Flags
NEXT_PUBLIC_ENABLE_ANALYTICS=true
NEXT_PUBLIC_ENABLE_ADVANCED_SEARCH=true

# Performance
NEXT_PUBLIC_CACHE_TTL=300000
```

### Environment Variable Management

Create `lib/config/env.ts`:

```typescript
// lib/config/env.ts
export const env = {
  // Server-side only
  aacsearchApiKey: process.env.AACSEARCH_API_KEY!,
  jwtSecret: process.env.JWT_SECRET!,

  // Client-side safe
  publicKey: process.env.NEXT_PUBLIC_AACSEARCH_PUBLIC_KEY!,
  appUrl: process.env.NEXT_PUBLIC_APP_URL!,
  apiUrl: process.env.NEXT_PUBLIC_API_URL!,

  // Feature flags
  enableAnalytics: process.env.NEXT_PUBLIC_ENABLE_ANALYTICS === 'true',
  enableAdvancedSearch: process.env.NEXT_PUBLIC_ENABLE_ADVANCED_SEARCH === 'true',

  // Environment
  isDevelopment: process.env.NODE_ENV === 'development',
  isProduction: process.env.NODE_ENV === 'production',
};

// Validate required environment variables
export function validateEnv() {
  const required = [
    'AACSEARCH_API_KEY',
    'NEXT_PUBLIC_AACSEARCH_PUBLIC_KEY'
  ];

  const missing = required.filter(key => !process.env[key]);

  if (missing.length > 0) {
    throw new Error(
      `Missing required environment variables: ${missing.join(', ')}`
    );
  }
}
```

### Secrets Management

#### Using Vercel Secrets:

```bash
# Add secrets via CLI
vercel secrets add aacsearch-api-key "your_api_key"
vercel secrets add jwt-secret "your_jwt_secret"
```

#### Using AWS Secrets Manager:

```typescript
// lib/secrets/aws.ts
import { SecretsManagerClient, GetSecretValueCommand } from '@aws-sdk/client-secrets-manager';

const client = new SecretsManagerClient({ region: 'us-east-1' });

export async function getSecret(secretName: string): Promise<string> {
  try {
    const response = await client.send(
      new GetSecretValueCommand({ SecretId: secretName })
    );
    return response.SecretString || '';
  } catch (error) {
    console.error('Error fetching secret:', error);
    throw error;
  }
}
```

---

## Performance Optimization

### Next.js Configuration

Update `next.config.js`:

```javascript
// next.config.js
/** @type {import('next').NextConfig} */
const nextConfig = {
  // Enable SWC minification
  swcMinify: true,

  // Compiler optimizations
  compiler: {
    removeConsole: process.env.NODE_ENV === 'production',
  },

  // Image optimization
  images: {
    domains: ['cdn.example.com'],
    formats: ['image/avif', 'image/webp'],
    minimumCacheTTL: 60,
  },

  // Output standalone for Docker
  output: 'standalone',

  // Experimental features
  experimental: {
    // Enable React Server Components
    serverActions: true,
    // Optimize package imports
    optimizePackageImports: ['@aacsearch/sdk'],
  },

  // Headers for caching
  async headers() {
    return [
      {
        source: '/:path*',
        headers: [
          {
            key: 'X-DNS-Prefetch-Control',
            value: 'on',
          },
          {
            key: 'Strict-Transport-Security',
            value: 'max-age=63072000; includeSubDomains; preload',
          },
          {
            key: 'X-Frame-Options',
            value: 'SAMEORIGIN',
          },
          {
            key: 'X-Content-Type-Options',
            value: 'nosniff',
          },
          {
            key: 'X-XSS-Protection',
            value: '1; mode=block',
          },
        ],
      },
      {
        source: '/api/search/:path*',
        headers: [
          {
            key: 'Cache-Control',
            value: 'public, s-maxage=60, stale-while-revalidate=300',
          },
        ],
      },
    ];
  },

  // Webpack optimizations
  webpack: (config, { isServer }) => {
    // Optimize bundle size
    config.optimization.moduleIds = 'deterministic';

    if (!isServer) {
      config.resolve.fallback = {
        ...config.resolve.fallback,
        fs: false,
        net: false,
        tls: false,
      };
    }

    return config;
  },
};

module.exports = nextConfig;
```

### Search Client Optimization

Create `lib/search-client-optimized.ts`:

```typescript
// lib/search-client-optimized.ts
import { AACSearchClient } from '@aacsearch/sdk';
import { LRUCache } from 'lru-cache';

// Create singleton client with caching
let clientInstance: AACSearchClient | null = null;

// In-memory cache for search results
const searchCache = new LRUCache<string, any>({
  max: 500,
  ttl: 1000 * 60 * 5, // 5 minutes
  updateAgeOnGet: true,
});

export function getOptimizedSearchClient() {
  if (!clientInstance) {
    clientInstance = new AACSearchClient({
      apiKey: process.env.AACSEARCH_API_KEY!,
      timeout: 5000,
      retries: 2,
      retryDelay: 1000,
      cache: {
        enabled: true,
        ttl: 300000, // 5 minutes
        maxSize: 100,
      },
    });
  }
  return clientInstance;
}

export async function cachedSearch(
  collection: string,
  options: any
): Promise<any> {
  const cacheKey = `${collection}:${JSON.stringify(options)}`;

  // Check cache first
  const cached = searchCache.get(cacheKey);
  if (cached) {
    return cached;
  }

  // Perform search
  const client = getOptimizedSearchClient();
  const results = await client.search(collection, options);

  // Store in cache
  searchCache.set(cacheKey, results);

  return results;
}
```

### Database Query Optimization

```typescript
// lib/db/optimized-queries.ts
import { AACSearchClient } from '@aacsearch/sdk';

const client = new AACSearchClient({
  apiKey: process.env.AACSEARCH_API_KEY!
});

// Batch multiple searches
export async function batchSearch(queries: string[]) {
  const promises = queries.map(query =>
    client.search('products', { query, limit: 5 })
  );

  return await Promise.all(promises);
}

// Parallel data fetching
export async function getPageData(productId: string) {
  const [product, related, trending] = await Promise.all([
    client.getDocument('products', productId),
    client.search('products', {
      query: productId,
      limit: 4,
      filters: { id: { $ne: productId } }
    }),
    client.search('products', {
      query: '*',
      sort: { field: 'views', order: 'desc' },
      limit: 6
    })
  ]);

  return { product, related, trending };
}
```

---

## Caching Strategies

### Multi-Level Caching

```typescript
// lib/cache/multi-level.ts
import { LRUCache } from 'lru-cache';
import Redis from 'ioredis';

// Memory cache (L1)
const memoryCache = new LRUCache<string, any>({
  max: 100,
  ttl: 1000 * 60 // 1 minute
});

// Redis cache (L2)
const redis = new Redis(process.env.REDIS_URL!);

export async function getCached<T>(
  key: string,
  fetcher: () => Promise<T>,
  ttl: number = 300
): Promise<T> {
  // Check memory cache
  const memCached = memoryCache.get(key);
  if (memCached) {
    return memCached as T;
  }

  // Check Redis cache
  const redisCached = await redis.get(key);
  if (redisCached) {
    const parsed = JSON.parse(redisCached) as T;
    memoryCache.set(key, parsed);
    return parsed;
  }

  // Fetch fresh data
  const data = await fetcher();

  // Store in both caches
  memoryCache.set(key, data);
  await redis.setex(key, ttl, JSON.stringify(data));

  return data;
}

export async function invalidateCache(pattern: string) {
  // Clear from memory cache
  memoryCache.clear();

  // Clear from Redis
  const keys = await redis.keys(pattern);
  if (keys.length > 0) {
    await redis.del(...keys);
  }
}
```

### CDN Caching

Configure CDN headers in `next.config.js`:

```javascript
async headers() {
  return [
    {
      source: '/api/search/:path*',
      headers: [
        {
          key: 'Cache-Control',
          value: 'public, s-maxage=60, stale-while-revalidate=300',
        },
        {
          key: 'CDN-Cache-Control',
          value: 'max-age=60',
        },
        {
          key: 'Vercel-CDN-Cache-Control',
          value: 'max-age=3600',
        },
      ],
    },
  ];
}
```

---

## Monitoring and Logging

### Application Monitoring

Create `lib/monitoring/setup.ts`:

```typescript
// lib/monitoring/setup.ts
import * as Sentry from '@sentry/nextjs';

export function initMonitoring() {
  if (process.env.NODE_ENV === 'production') {
    Sentry.init({
      dsn: process.env.NEXT_PUBLIC_SENTRY_DSN,
      environment: process.env.NODE_ENV,
      tracesSampleRate: 0.1,
      beforeSend(event) {
        // Filter out sensitive data
        if (event.request?.headers) {
          delete event.request.headers['authorization'];
          delete event.request.headers['cookie'];
        }
        return event;
      },
    });
  }
}
```

### Custom Logger

Create `lib/logger/index.ts`:

```typescript
// lib/logger/index.ts
import winston from 'winston';

const logger = winston.createLogger({
  level: process.env.LOG_LEVEL || 'info',
  format: winston.format.combine(
    winston.format.timestamp(),
    winston.format.errors({ stack: true }),
    winston.format.json()
  ),
  defaultMeta: { service: 'nextjs-aacsearch' },
  transports: [
    new winston.transports.File({ filename: 'error.log', level: 'error' }),
    new winston.transports.File({ filename: 'combined.log' }),
  ],
});

if (process.env.NODE_ENV !== 'production') {
  logger.add(
    new winston.transports.Console({
      format: winston.format.simple(),
    })
  );
}

export default logger;

// Usage in API routes
export function logSearchRequest(query: string, duration: number, resultCount: number) {
  logger.info('Search request', {
    query,
    duration,
    resultCount,
    timestamp: new Date().toISOString(),
  });
}
```

### Performance Monitoring

Create `lib/monitoring/performance.ts`:

```typescript
// lib/monitoring/performance.ts
export class PerformanceMonitor {
  private startTime: number;

  constructor() {
    this.startTime = Date.now();
  }

  measure(name: string): number {
    const duration = Date.now() - this.startTime;

    // Log to analytics service
    if (typeof window !== 'undefined' && window.gtag) {
      window.gtag('event', 'timing_complete', {
        name,
        value: duration,
        event_category: 'Performance',
      });
    }

    return duration;
  }
}

// Usage
export async function monitoredSearch(query: string) {
  const monitor = new PerformanceMonitor();

  try {
    const results = await searchClient.search('products', { query });
    monitor.measure('search_query');
    return results;
  } catch (error) {
    monitor.measure('search_query_error');
    throw error;
  }
}
```

---

## Security Best Practices

### API Key Security

```typescript
// lib/security/api-key-rotation.ts
import { AACSearchClient } from '@aacsearch/sdk';

let currentClient: AACSearchClient;
let primaryKey = process.env.AACSEARCH_API_KEY!;
let secondaryKey = process.env.AACSEARCH_API_KEY_SECONDARY;

export function rotateApiKey() {
  if (secondaryKey) {
    // Swap keys
    [primaryKey, secondaryKey] = [secondaryKey, primaryKey];

    // Create new client with rotated key
    currentClient = new AACSearchClient({
      apiKey: primaryKey
    });

    console.log('API key rotated successfully');
  }
}

export function getSecureClient() {
  if (!currentClient) {
    currentClient = new AACSearchClient({
      apiKey: primaryKey
    });
  }
  return currentClient;
}
```

### Rate Limiting

Implement rate limiting at the edge with Vercel:

```typescript
// middleware.ts
import { NextResponse } from 'next/server';
import type { NextRequest } from 'next/server';
import { Ratelimit } from '@upstash/ratelimit';
import { Redis } from '@upstash/redis';

const ratelimit = new Ratelimit({
  redis: Redis.fromEnv(),
  limiter: Ratelimit.slidingWindow(10, '10 s'),
});

export async function middleware(request: NextRequest) {
  // Apply rate limiting to API routes
  if (request.nextUrl.pathname.startsWith('/api')) {
    const ip = request.ip ?? '127.0.0.1';
    const { success, limit, reset, remaining } = await ratelimit.limit(ip);

    if (!success) {
      return NextResponse.json(
        { error: 'Rate limit exceeded' },
        {
          status: 429,
          headers: {
            'X-RateLimit-Limit': limit.toString(),
            'X-RateLimit-Remaining': remaining.toString(),
            'X-RateLimit-Reset': reset.toString(),
          },
        }
      );
    }
  }

  return NextResponse.next();
}

export const config = {
  matcher: '/api/:path*',
};
```

---

## Troubleshooting

### Common Issues and Solutions

#### 1. API Key Not Found

**Problem**: `AACSEARCH_API_KEY is not defined`

**Solution**:
```bash
# Check environment variables
printenv | grep AACSEARCH

# Verify .env.local exists
cat .env.local

# Restart development server
npm run dev
```

#### 2. Slow Search Performance

**Problem**: Search requests taking too long

**Solutions**:
```typescript
// Enable caching
const client = new AACSearchClient({
  apiKey: process.env.AACSEARCH_API_KEY!,
  cache: {
    enabled: true,
    ttl: 300000
  }
});

// Reduce result limit
const results = await client.search('products', {
  query,
  limit: 10 // Instead of 100
});

// Use Edge Runtime
export const runtime = 'edge';
```

#### 3. Memory Leaks

**Problem**: Application memory usage growing over time

**Solutions**:
```typescript
// Implement proper cleanup
export function clearCaches() {
  searchCache.clear();
  redis.flushdb();
}

// Set max cache size
const cache = new LRUCache({
  max: 500, // Limit cache entries
  maxSize: 5000000, // 5MB limit
});
```

#### 4. Build Failures

**Problem**: Build fails on deployment

**Solutions**:
```bash
# Check Node.js version
node --version # Should be 18+

# Clear Next.js cache
rm -rf .next
npm run build

# Check for TypeScript errors
npm run type-check
```

### Health Check Endpoint

Create `app/api/health/route.ts`:

```typescript
// app/api/health/route.ts
import { NextResponse } from 'next/server';
import { getSearchClient } from '@/lib/search-client';

export async function GET() {
  const health = {
    status: 'ok',
    timestamp: new Date().toISOString(),
    services: {
      aacsearch: 'unknown',
    },
  };

  try {
    // Test AACSearch connectivity
    const client = getSearchClient();
    await client.search('products', { query: 'test', limit: 1 });
    health.services.aacsearch = 'healthy';
  } catch (error) {
    health.status = 'degraded';
    health.services.aacsearch = 'unhealthy';
  }

  const status = health.status === 'ok' ? 200 : 503;
  return NextResponse.json(health, { status });
}
```

---

## Next Steps

Now that you've deployed your application, explore:

1. **[App Router](./app-router.md)** - Advanced server components
2. **[API Routes](./api-routes.md)** - API endpoint patterns
3. **[Monitoring Best Practices](#)** - Advanced monitoring

---

**Related Documentation**:
- [Next.js Deployment](https://nextjs.org/docs/deployment)
- [Vercel Documentation](https://vercel.com/docs)
- [Docker Documentation](https://docs.docker.com/)
- [AACSearch SDK Reference](../../sdk/javascript/api-reference.md)

---

**Previous**: [API Routes](./api-routes.md) | **Back to**: [Integration Guides](../README.md)
