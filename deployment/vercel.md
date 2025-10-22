# Vercel Deployment Guide

Complete guide for deploying applications on Vercel with Edge Functions, serverless functions, and modern web frameworks.

## Table of Contents

- [Getting Started](#getting-started)
- [Project Configuration](#project-configuration)
- [Deployment Methods](#deployment-methods)
- [Next.js Deployment](#nextjs-deployment)
- [Static Sites](#static-sites)
- [Serverless Functions](#serverless-functions)
- [Edge Functions](#edge-functions)
- [Edge Middleware](#edge-middleware)
- [Environment Variables](#environment-variables)
- [Custom Domains](#custom-domains)
- [Build Settings](#build-settings)
- [Best Practices](#best-practices)

## Getting Started

### Install Vercel CLI

```bash
# Install globally
npm install -g vercel

# Or use with npx
npx vercel

# Login
vercel login

# Link project
vercel link
```

### Vercel Configuration

```json
{
  "version": 2,
  "name": "my-app",
  "builds": [
    {
      "src": "package.json",
      "use": "@vercel/node"
    }
  ],
  "routes": [
    {
      "src": "/api/(.*)",
      "dest": "/api/$1"
    },
    {
      "src": "/(.*)",
      "dest": "/$1"
    }
  ],
  "env": {
    "NODE_ENV": "production"
  },
  "build": {
    "env": {
      "NEXT_PUBLIC_API_URL": "@api-url"
    }
  },
  "headers": [
    {
      "source": "/api/(.*)",
      "headers": [
        {
          "key": "Cache-Control",
          "value": "s-maxage=1, stale-while-revalidate"
        }
      ]
    }
  ],
  "redirects": [
    {
      "source": "/old-route",
      "destination": "/new-route",
      "permanent": true
    }
  ],
  "rewrites": [
    {
      "source": "/api/:path*",
      "destination": "https://api.example.com/:path*"
    }
  ]
}
```

## Project Configuration

### vercel.json

```json
{
  "version": 2,
  "framework": "nextjs",
  "buildCommand": "npm run build",
  "devCommand": "npm run dev",
  "installCommand": "npm install",
  "outputDirectory": ".next",
  "regions": ["iad1", "sfo1"],
  "functions": {
    "api/**/*.js": {
      "memory": 1024,
      "maxDuration": 10
    }
  },
  "crons": [
    {
      "path": "/api/cron",
      "schedule": "0 0 * * *"
    }
  ]
}
```

### Project Settings via CLI

```bash
# Set project settings
vercel env add API_KEY production
vercel env add DATABASE_URL production

# Pull environment variables
vercel env pull

# Set regions
vercel --regions sfo1,iad1

# Set build command
vercel --build-command "npm run build"

# Set output directory
vercel --output-directory dist
```

## Deployment Methods

### CLI Deployment

```bash
# Deploy to preview
vercel

# Deploy to production
vercel --prod

# Deploy with custom name
vercel --name my-app

# Deploy specific directory
vercel ./dist

# Deploy with environment
vercel --env NODE_ENV=production

# Deploy with build env
vercel --build-env NEXT_PUBLIC_API_URL=https://api.example.com

# Skip build
vercel --no-build

# Force new deployment
vercel --force

# Get deployment URL
vercel --json
```

### Git Integration

Vercel automatically deploys when you push to Git:

```bash
# Push to preview branch
git checkout -b feature/new-feature
git add .
git commit -m "Add new feature"
git push origin feature/new-feature

# Push to production (main branch)
git checkout main
git merge feature/new-feature
git push origin main
```

### GitHub Actions Deployment

```yaml
# .github/workflows/deploy.yml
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
      - uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '18'
          cache: 'npm'

      - name: Install Vercel CLI
        run: npm install -g vercel

      - name: Pull Vercel Environment
        run: vercel pull --yes --environment=production --token=${{ secrets.VERCEL_TOKEN }}

      - name: Build Project
        run: vercel build --prod --token=${{ secrets.VERCEL_TOKEN }}

      - name: Deploy to Vercel
        run: vercel deploy --prebuilt --prod --token=${{ secrets.VERCEL_TOKEN }}
```

## Next.js Deployment

### Basic Next.js App

```javascript
// pages/index.js
export default function Home({ data }) {
  return (
    <div>
      <h1>Welcome to Next.js on Vercel</h1>
      <p>Data: {JSON.stringify(data)}</p>
    </div>
  );
}

export async function getStaticProps() {
  // Fetch data at build time
  const res = await fetch('https://api.example.com/data');
  const data = await res.json();

  return {
    props: { data },
    revalidate: 60 // ISR: Revalidate every 60 seconds
  };
}
```

### API Routes

```javascript
// pages/api/hello.js
export default function handler(req, res) {
  res.status(200).json({
    message: 'Hello from Next.js API',
    timestamp: new Date().toISOString()
  });
}

// pages/api/users/[id].js
export default async function handler(req, res) {
  const { id } = req.query;

  if (req.method === 'GET') {
    // Fetch user
    const user = await fetchUser(id);
    return res.status(200).json(user);
  }

  if (req.method === 'PUT') {
    // Update user
    const user = await updateUser(id, req.body);
    return res.status(200).json(user);
  }

  res.status(405).json({ error: 'Method not allowed' });
}
```

### Next.js Config

```javascript
// next.config.js
module.exports = {
  reactStrictMode: true,
  images: {
    domains: ['example.com', 'cdn.example.com'],
    formats: ['image/avif', 'image/webp']
  },
  env: {
    CUSTOM_KEY: process.env.CUSTOM_KEY
  },
  async redirects() {
    return [
      {
        source: '/old-route',
        destination: '/new-route',
        permanent: true
      }
    ];
  },
  async rewrites() {
    return [
      {
        source: '/api/:path*',
        destination: 'https://api.example.com/:path*'
      }
    ];
  },
  async headers() {
    return [
      {
        source: '/api/:path*',
        headers: [
          {
            key: 'Cache-Control',
            value: 's-maxage=1, stale-while-revalidate'
          }
        ]
      }
    ];
  }
};
```

## Static Sites

### React/Vite Deployment

```json
{
  "name": "vite-app",
  "version": "1.0.0",
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "preview": "vite preview"
  },
  "devDependencies": {
    "vite": "^5.0.0",
    "@vitejs/plugin-react": "^4.0.0"
  }
}
```

```json
// vercel.json
{
  "buildCommand": "npm run build",
  "outputDirectory": "dist",
  "framework": "vite",
  "rewrites": [
    {
      "source": "/(.*)",
      "destination": "/index.html"
    }
  ]
}
```

### Vue.js Deployment

```javascript
// vite.config.js
import { defineConfig } from 'vite';
import vue from '@vitejs/plugin-vue';

export default defineConfig({
  plugins: [vue()],
  build: {
    outDir: 'dist'
  }
});
```

### Svelte Deployment

```javascript
// svelte.config.js
import adapter from '@sveltejs/adapter-vercel';

export default {
  kit: {
    adapter: adapter()
  }
};
```

## Serverless Functions

### Node.js Function

```javascript
// api/hello.js
export default function handler(req, res) {
  const { name = 'World' } = req.query;

  res.status(200).json({
    message: `Hello ${name}!`,
    timestamp: new Date().toISOString(),
    method: req.method,
    headers: req.headers
  });
}
```

### TypeScript Function

```typescript
// api/users.ts
import { VercelRequest, VercelResponse } from '@vercel/node';

interface User {
  id: number;
  name: string;
  email: string;
}

export default async function handler(
  req: VercelRequest,
  res: VercelResponse
) {
  try {
    const users: User[] = await fetchUsers();

    res.status(200).json({
      success: true,
      data: users
    });
  } catch (error) {
    res.status(500).json({
      success: false,
      error: error instanceof Error ? error.message : 'Unknown error'
    });
  }
}

async function fetchUsers(): Promise<User[]> {
  // Fetch from database
  return [];
}
```

### Function with CORS

```javascript
// api/cors-example.js
const allowCors = fn => async (req, res) => {
  res.setHeader('Access-Control-Allow-Credentials', true);
  res.setHeader('Access-Control-Allow-Origin', '*');
  res.setHeader('Access-Control-Allow-Methods', 'GET,OPTIONS,PATCH,DELETE,POST,PUT');
  res.setHeader(
    'Access-Control-Allow-Headers',
    'X-CSRF-Token, X-Requested-With, Accept, Accept-Version, Content-Length, Content-MD5, Content-Type, Date, X-Api-Version'
  );

  if (req.method === 'OPTIONS') {
    res.status(200).end();
    return;
  }

  return await fn(req, res);
};

const handler = (req, res) => {
  res.json({ message: 'CORS enabled!' });
};

module.exports = allowCors(handler);
```

### Function Configuration

```json
// vercel.json
{
  "functions": {
    "api/heavy-task.js": {
      "memory": 3008,
      "maxDuration": 60
    },
    "api/fast-response.js": {
      "memory": 1024,
      "maxDuration": 10
    }
  }
}
```

## Edge Functions

Edge Functions run at the edge, closer to users for lower latency.

### Basic Edge Function

```javascript
// api/edge-hello.js
export const config = {
  runtime: 'edge'
};

export default function handler(req) {
  return new Response(
    JSON.stringify({
      message: 'Hello from the Edge!',
      location: req.geo?.city || 'unknown',
      country: req.geo?.country || 'unknown'
    }),
    {
      status: 200,
      headers: {
        'content-type': 'application/json'
      }
    }
  );
}
```

### Edge Function with Request Handling

```javascript
// api/edge-api.js
export const config = {
  runtime: 'edge'
};

export default async function handler(req) {
  const url = new URL(req.url);
  const path = url.pathname;

  // Get geo information
  const { city, country, region } = req.geo || {};

  // Handle different methods
  if (req.method === 'POST') {
    const body = await req.json();

    return new Response(
      JSON.stringify({
        message: 'Data received',
        data: body,
        location: { city, country, region }
      }),
      {
        status: 200,
        headers: {
          'content-type': 'application/json',
          'cache-control': 's-maxage=0'
        }
      }
    );
  }

  return new Response(
    JSON.stringify({
      message: 'Edge function',
      path,
      method: req.method,
      location: { city, country, region }
    }),
    {
      status: 200,
      headers: {
        'content-type': 'application/json'
      }
    }
  );
}
```

### Edge Function with External API

```javascript
// api/edge-proxy.js
export const config = {
  runtime: 'edge'
};

export default async function handler(req) {
  try {
    const url = new URL(req.url);
    const apiPath = url.searchParams.get('path') || '';

    // Call external API
    const response = await fetch(`https://api.example.com/${apiPath}`, {
      method: req.method,
      headers: {
        'Content-Type': 'application/json',
        'Authorization': `Bearer ${process.env.API_TOKEN}`
      }
    });

    const data = await response.json();

    return new Response(JSON.stringify(data), {
      status: response.status,
      headers: {
        'content-type': 'application/json',
        'cache-control': 'public, s-maxage=60, stale-while-revalidate=120'
      }
    });
  } catch (error) {
    return new Response(
      JSON.stringify({
        error: 'Failed to fetch data',
        message: error.message
      }),
      {
        status: 500,
        headers: {
          'content-type': 'application/json'
        }
      }
    );
  }
}
```

### Edge Function with Caching

```javascript
// api/edge-cache.js
export const config = {
  runtime: 'edge'
};

export default async function handler(req) {
  const url = new URL(req.url);
  const cacheKey = url.pathname + url.search;

  // Check cache
  const cache = caches.default;
  let response = await cache.match(cacheKey);

  if (!response) {
    // Fetch fresh data
    const data = await fetchData();

    response = new Response(JSON.stringify(data), {
      status: 200,
      headers: {
        'content-type': 'application/json',
        'cache-control': 'public, s-maxage=3600, stale-while-revalidate=86400'
      }
    });

    // Store in cache
    await cache.put(cacheKey, response.clone());
  }

  return response;
}

async function fetchData() {
  const response = await fetch('https://api.example.com/data');
  return response.json();
}
```

## Edge Middleware

Edge Middleware runs before requests are processed.

### Basic Middleware

```typescript
// middleware.ts
import { NextResponse } from 'next/server';
import type { NextRequest } from 'next/server';

export function middleware(request: NextRequest) {
  // Add custom header
  const response = NextResponse.next();
  response.headers.set('x-custom-header', 'my-value');

  return response;
}

export const config = {
  matcher: '/api/:path*'
};
```

### Authentication Middleware

```typescript
// middleware.ts
import { NextResponse } from 'next/server';
import type { NextRequest } from 'next/server';

export function middleware(request: NextRequest) {
  const token = request.cookies.get('auth-token');

  // Check authentication
  if (!token) {
    return NextResponse.redirect(new URL('/login', request.url));
  }

  // Verify token
  const isValid = verifyToken(token.value);

  if (!isValid) {
    return NextResponse.redirect(new URL('/login', request.url));
  }

  return NextResponse.next();
}

export const config = {
  matcher: ['/dashboard/:path*', '/api/protected/:path*']
};

function verifyToken(token: string): boolean {
  // Implement token verification
  return true;
}
```

### Geolocation Middleware

```typescript
// middleware.ts
import { NextResponse } from 'next/server';
import type { NextRequest } from 'next/server';

export function middleware(request: NextRequest) {
  const country = request.geo?.country || 'US';
  const city = request.geo?.city || 'Unknown';

  // Redirect based on country
  if (country === 'CN' && !request.url.includes('/cn')) {
    return NextResponse.redirect(new URL('/cn', request.url));
  }

  // Add geo headers
  const response = NextResponse.next();
  response.headers.set('x-geo-country', country);
  response.headers.set('x-geo-city', city);

  return response;
}
```

### A/B Testing Middleware

```typescript
// middleware.ts
import { NextResponse } from 'next/server';
import type { NextRequest } from 'next/server';

const COOKIE_NAME = 'ab-test-variant';

export function middleware(request: NextRequest) {
  const pathname = request.nextUrl.pathname;

  // Skip for non-page routes
  if (pathname.startsWith('/api') || pathname.startsWith('/_next')) {
    return NextResponse.next();
  }

  // Get or set variant
  let variant = request.cookies.get(COOKIE_NAME)?.value;

  if (!variant) {
    variant = Math.random() > 0.5 ? 'a' : 'b';
  }

  const response = pathname === '/' && variant === 'b'
    ? NextResponse.rewrite(new URL('/variant-b', request.url))
    : NextResponse.next();

  // Set cookie
  if (!request.cookies.has(COOKIE_NAME)) {
    response.cookies.set(COOKIE_NAME, variant, {
      maxAge: 60 * 60 * 24 * 30, // 30 days
      path: '/'
    });
  }

  response.headers.set('x-variant', variant);

  return response;
}
```

## Environment Variables

### Setting Environment Variables

```bash
# Add production environment variable
vercel env add API_KEY production

# Add preview environment variable
vercel env add API_KEY preview

# Add development environment variable
vercel env add API_KEY development

# Add to all environments
vercel env add DATABASE_URL

# Pull environment variables
vercel env pull .env.local

# List environment variables
vercel env ls
```

### Using in Code

```javascript
// Serverless Function
export default function handler(req, res) {
  const apiKey = process.env.API_KEY;
  const dbUrl = process.env.DATABASE_URL;

  res.json({ apiKey, dbUrl });
}

// Next.js (client-side)
// Prefix with NEXT_PUBLIC_ for browser access
const publicApiUrl = process.env.NEXT_PUBLIC_API_URL;
```

### Environment Variables File

```bash
# .env.local
DATABASE_URL=postgresql://user:pass@host:5432/db
API_KEY=secret-key-here
NEXT_PUBLIC_API_URL=https://api.example.com
```

## Custom Domains

### Add Custom Domain

```bash
# Add domain
vercel domains add example.com

# List domains
vercel domains ls

# Remove domain
vercel domains rm example.com

# Verify domain
vercel domains inspect example.com
```

### DNS Configuration

Add these records to your DNS provider:

```
Type: A
Name: @
Value: 76.76.21.21

Type: CNAME
Name: www
Value: cname.vercel-dns.com
```

### SSL Configuration

Vercel automatically provisions SSL certificates for custom domains.

## Build Settings

### Custom Build Command

```json
{
  "buildCommand": "npm run build",
  "devCommand": "npm run dev",
  "installCommand": "npm install",
  "framework": "nextjs"
}
```

### Build Cache

```bash
# Clear build cache
vercel --force

# Skip cache
vercel --no-cache
```

### Build Environment Variables

```json
{
  "build": {
    "env": {
      "NEXT_PUBLIC_API_URL": "https://api.example.com",
      "NEXT_PUBLIC_GA_ID": "UA-XXXXXXXX-X"
    }
  }
}
```

## Best Practices

### Performance

1. **Edge Functions**: Use Edge Functions for latency-sensitive operations
2. **ISR**: Implement Incremental Static Regeneration for dynamic content
3. **Image Optimization**: Use Next.js Image component for automatic optimization
4. **Caching**: Configure appropriate cache headers
5. **Code Splitting**: Leverage automatic code splitting

### Security

1. **Environment Variables**: Never expose secrets in client-side code
2. **CORS**: Configure CORS properly for API routes
3. **Rate Limiting**: Implement rate limiting for API endpoints
4. **Authentication**: Use middleware for authentication
5. **Headers**: Set security headers in vercel.json

### Deployment Strategy

1. **Preview Deployments**: Review changes in preview deployments
2. **Production Branch**: Keep main/master branch stable
3. **Environment Separation**: Use different environments for dev/staging/prod
4. **Rollback**: Use Vercel dashboard to rollback deployments
5. **Monitoring**: Monitor deployment status and logs

### Cost Optimization

1. **Function Memory**: Right-size serverless function memory
2. **Execution Time**: Optimize function execution time
3. **Bandwidth**: Optimize assets and enable compression
4. **Caching**: Cache responses appropriately
5. **Build Minutes**: Optimize build process

### Monitoring

```javascript
// Log in serverless function
console.log('Request received', { method: req.method, url: req.url });

// Track errors
try {
  // Your code
} catch (error) {
  console.error('Error occurred', error);
  // Send to error tracking service
}
```

### Example Production Setup

```json
{
  "version": 2,
  "framework": "nextjs",
  "regions": ["iad1"],
  "functions": {
    "api/**/*.js": {
      "memory": 1024,
      "maxDuration": 10
    }
  },
  "headers": [
    {
      "source": "/(.*)",
      "headers": [
        {
          "key": "X-Content-Type-Options",
          "value": "nosniff"
        },
        {
          "key": "X-Frame-Options",
          "value": "DENY"
        },
        {
          "key": "X-XSS-Protection",
          "value": "1; mode=block"
        }
      ]
    },
    {
      "source": "/api/(.*)",
      "headers": [
        {
          "key": "Cache-Control",
          "value": "s-maxage=1, stale-while-revalidate=59"
        }
      ]
    }
  ],
  "redirects": [
    {
      "source": "/old-path/:path*",
      "destination": "/new-path/:path*",
      "permanent": true
    }
  ]
}
```

## Related Documentation

- [Next.js Documentation](https://nextjs.org/docs)
- [Vercel Platform Documentation](https://vercel.com/docs)
- [Docker Guide](docker.md)
- [GitHub Actions CI/CD](../cicd/github-actions.md)
