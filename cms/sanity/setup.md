# Sanity Plugin Integration

Complete guide to integrating AACSearch with Sanity CMS using the official Sanity plugin.

## Table of Contents

- [Overview](#overview)
- [Requirements](#requirements)
- [Installation](#installation)
- [Configuration](#configuration)
- [Schema Integration](#schema-integration)
- [Frontend Implementation](#frontend-implementation)
- [Advanced Features](#advanced-features)

## Overview

The AACSearch Sanity plugin provides seamless integration between Sanity Studio and AACSearch, enabling powerful search capabilities for your Sanity-powered applications.

### Features

```
✓ Automatic document indexing
✓ Real-time sync with webhooks
✓ Custom schema mapping
✓ Portable Text support
✓ Multi-language indexing
✓ Studio plugin for testing
✓ TypeScript support
✓ GROQ integration
```

## Requirements

### System Requirements

```
- Sanity Studio v3
- Node.js 16.x or higher
- React 18.x
- AACSearch account with API key
- Sanity project with API access
```

### Dependencies

```json
{
  "dependencies": {
    "@sanity/client": "^6.0.0",
    "sanity": "^3.0.0",
    "react": "^18.0.0"
  }
}
```

## Installation

### Step 1: Install Plugin

```bash
# Navigate to your Sanity Studio directory
cd my-sanity-studio

# Install the AACSearch plugin
npm install sanity-plugin-aacsearch

# Or with yarn
yarn add sanity-plugin-aacsearch
```

### Step 2: Add Plugin to sanity.config.ts

```typescript
// sanity.config.ts
import { defineConfig } from 'sanity';
import { aacsearch } from 'sanity-plugin-aacsearch';

export default defineConfig({
  name: 'default',
  title: 'My Sanity Project',

  projectId: 'your-project-id',
  dataset: 'production',

  plugins: [
    aacsearch({
      apiKey: process.env.SANITY_STUDIO_AACSEARCH_API_KEY,
      indexId: process.env.SANITY_STUDIO_AACSEARCH_INDEX_ID,

      // Optional configuration
      autoIndex: true,
      documentTypes: ['post', 'page', 'product'],
    }),
  ],

  schema: {
    types: schemaTypes,
  },
});
```

### Step 3: Environment Variables

Create `.env` file:

```bash
# .env.development
SANITY_STUDIO_AACSEARCH_API_KEY=aac_test_xxxxxxxxxxxxx
SANITY_STUDIO_AACSEARCH_INDEX_ID=dev-index-id

# .env.production
SANITY_STUDIO_AACSEARCH_API_KEY=aac_live_xxxxxxxxxxxxx
SANITY_STUDIO_AACSEARCH_INDEX_ID=prod-index-id
```

Add to `.gitignore`:
```
.env*
!.env.template
```

## Configuration

### Basic Configuration

```typescript
// sanity.config.ts
import { aacsearch } from 'sanity-plugin-aacsearch';

export default defineConfig({
  plugins: [
    aacsearch({
      // Required
      apiKey: process.env.SANITY_STUDIO_AACSEARCH_API_KEY!,
      indexId: process.env.SANITY_STUDIO_AACSEARCH_INDEX_ID!,

      // Optional
      autoIndex: true,
      documentTypes: ['post', 'page', 'author', 'category'],

      // Field mapping
      fieldMappings: {
        post: {
          title: 'title',
          content: 'body',
          excerpt: 'excerpt',
          slug: 'slug.current',
          image: 'mainImage',
        },
      },

      // Transform documents before indexing
      transformDocument: (doc, type) => ({
        ...doc,
        _searchText: `${doc.title} ${doc.excerpt}`,
      }),

      // Filter which documents to index
      shouldIndex: (doc) => {
        return doc._type !== 'draft' && !doc.private;
      },
    }),
  ],
});
```

### Advanced Configuration

```typescript
// sanity.config.ts
import { aacsearch, type AACSearchConfig } from 'sanity-plugin-aacsearch';
import { portableTextToPlainText } from './utils/portableTextHelpers';

const aacsearchConfig: AACSearchConfig = {
  apiKey: process.env.SANITY_STUDIO_AACSEARCH_API_KEY!,
  indexId: process.env.SANITY_STUDIO_AACSEARCH_INDEX_ID!,

  // Document types to index
  documentTypes: ['post', 'page', 'product'],

  // Real-time indexing
  autoIndex: true,
  indexOnPublish: true,
  deleteOnUnpublish: true,

  // Field mappings per document type
  fieldMappings: {
    post: {
      title: 'title',
      content: (doc) => portableTextToPlainText(doc.body),
      excerpt: 'excerpt',
      slug: 'slug.current',
      image: (doc) => doc.mainImage?.asset?.url,
      tags: (doc) => doc.tags?.map(t => t.title) || [],
      category: 'category.title',
      author: 'author.name',
      publishedAt: 'publishedAt',
    },
    page: {
      title: 'title',
      content: (doc) => portableTextToPlainText(doc.content),
      slug: 'slug.current',
    },
    product: {
      title: 'name',
      content: 'description',
      slug: 'slug.current',
      price: 'price',
      sku: 'sku',
      category: 'category.name',
      image: (doc) => doc.images?.[0]?.asset?.url,
    },
  },

  // Transform before indexing
  transformDocument: (doc, type) => {
    const baseTransform = {
      id: doc._id,
      type: doc._type,
      updatedAt: doc._updatedAt,
    };

    // Type-specific transformations
    if (type === 'post') {
      return {
        ...baseTransform,
        url: `/blog/${doc.slug?.current}`,
        searchableText: `${doc.title} ${portableTextToPlainText(doc.body)}`,
      };
    }

    return baseTransform;
  },

  // Filter documents
  shouldIndex: (doc) => {
    // Don't index drafts
    if (doc._id.startsWith('drafts.')) return false;

    // Don't index private documents
    if (doc.private) return false;

    // Only index published posts
    if (doc._type === 'post' && !doc.publishedAt) return false;

    return true;
  },

  // Reference resolution
  resolveReferences: true,
  referenceDepth: 2,

  // Localization
  languages: ['en', 'es', 'fr'],
  indexPerLanguage: true,

  // Performance
  batchSize: 50,
  debounce: 1000,

  // Debug
  debug: process.env.NODE_ENV === 'development',
};

export default defineConfig({
  plugins: [aacsearch(aacsearchConfig)],
});
```

## Schema Integration

### Document Schema with Search

```typescript
// schemas/post.ts
import { defineType, defineField } from 'sanity';

export default defineType({
  name: 'post',
  title: 'Blog Post',
  type: 'document',
  fields: [
    defineField({
      name: 'title',
      title: 'Title',
      type: 'string',
      validation: Rule => Rule.required(),
    }),
    defineField({
      name: 'slug',
      title: 'Slug',
      type: 'slug',
      options: {
        source: 'title',
      },
      validation: Rule => Rule.required(),
    }),
    defineField({
      name: 'body',
      title: 'Body',
      type: 'blockContent',
    }),
    defineField({
      name: 'excerpt',
      title: 'Excerpt',
      type: 'text',
      rows: 3,
    }),
    defineField({
      name: 'mainImage',
      title: 'Main Image',
      type: 'image',
      options: {
        hotspot: true,
      },
    }),
    defineField({
      name: 'category',
      title: 'Category',
      type: 'reference',
      to: [{ type: 'category' }],
    }),
    defineField({
      name: 'tags',
      title: 'Tags',
      type: 'array',
      of: [{ type: 'reference', to: [{ type: 'tag' }] }],
    }),
    defineField({
      name: 'author',
      title: 'Author',
      type: 'reference',
      to: [{ type: 'author' }],
    }),
    defineField({
      name: 'publishedAt',
      title: 'Published at',
      type: 'datetime',
    }),
    // Search-specific fields
    defineField({
      name: 'searchKeywords',
      title: 'Search Keywords',
      type: 'array',
      of: [{ type: 'string' }],
      description: 'Additional keywords for search',
    }),
    defineField({
      name: 'excludeFromSearch',
      title: 'Exclude from Search',
      type: 'boolean',
      description: 'Prevent this post from appearing in search results',
    }),
  ],
});
```

### Portable Text Handling

```typescript
// utils/portableTextHelpers.ts
import { PortableTextBlock } from '@portabletext/types';

export function portableTextToPlainText(
  blocks: PortableTextBlock[] = []
): string {
  return blocks
    .map(block => {
      if (block._type !== 'block' || !block.children) {
        return '';
      }
      return block.children.map(child => child.text).join('');
    })
    .join('\n\n');
}

export function portableTextToSearchable(
  blocks: PortableTextBlock[] = []
): string {
  const plainText = portableTextToPlainText(blocks);

  // Extract additional text from special blocks
  const specialContent = blocks
    .filter(block => block._type !== 'block')
    .map(block => {
      if (block._type === 'code') {
        return block.code;
      }
      return '';
    })
    .filter(Boolean)
    .join(' ');

  return `${plainText} ${specialContent}`.trim();
}
```

## Frontend Implementation

### Next.js Example

```typescript
// lib/search.ts
import { AACSearch } from '@aacsearch/client';

export const searchClient = new AACSearch({
  apiKey: process.env.NEXT_PUBLIC_AACSEARCH_API_KEY!,
  indexId: process.env.NEXT_PUBLIC_AACSEARCH_INDEX_ID!,
});

export interface SearchResult {
  id: string;
  title: string;
  excerpt: string;
  slug: string;
  image?: string;
  category?: string;
  publishedAt: string;
}

export async function searchPosts(
  query: string,
  options: {
    limit?: number;
    offset?: number;
    filters?: Record<string, any>;
  } = {}
): Promise<{ results: SearchResult[]; total: number }> {
  const response = await searchClient.search({
    query,
    limit: options.limit || 10,
    offset: options.offset || 0,
    filters: options.filters,
  });

  return {
    results: response.hits,
    total: response.total,
  };
}
```

### Search Component

```typescript
// components/Search.tsx
'use client';

import { useState, useEffect } from 'react';
import { searchPosts, SearchResult } from '@/lib/search';

export function Search() {
  const [query, setQuery] = useState('');
  const [results, setResults] = useState<SearchResult[]>([]);
  const [loading, setLoading] = useState(false);

  useEffect(() => {
    const timer = setTimeout(async () => {
      if (query.length < 2) {
        setResults([]);
        return;
      }

      setLoading(true);
      try {
        const { results } = await searchPosts(query, { limit: 5 });
        setResults(results);
      } catch (error) {
        console.error('Search failed:', error);
      } finally {
        setLoading(false);
      }
    }, 300);

    return () => clearTimeout(timer);
  }, [query]);

  return (
    <div className="search-container">
      <input
        type="search"
        value={query}
        onChange={(e) => setQuery(e.target.value)}
        placeholder="Search posts..."
        className="search-input"
      />

      {loading && <div className="search-loading">Searching...</div>}

      {results.length > 0 && (
        <div className="search-results">
          {results.map((result) => (
            <a
              key={result.id}
              href={`/blog/${result.slug}`}
              className="search-result"
            >
              {result.image && (
                <img
                  src={result.image}
                  alt={result.title}
                  className="search-result-image"
                />
              )}
              <div className="search-result-content">
                <h3 className="search-result-title">{result.title}</h3>
                <p className="search-result-excerpt">{result.excerpt}</p>
                <span className="search-result-date">
                  {new Date(result.publishedAt).toLocaleDateString()}
                </span>
              </div>
            </a>
          ))}
        </div>
      )}
    </div>
  );
}
```

### API Route

```typescript
// app/api/search/route.ts
import { NextRequest, NextResponse } from 'next/server';
import { searchPosts } from '@/lib/search';

export async function GET(request: NextRequest) {
  const searchParams = request.nextUrl.searchParams;
  const query = searchParams.get('q') || '';
  const limit = parseInt(searchParams.get('limit') || '10');
  const offset = parseInt(searchParams.get('offset') || '0');

  try {
    const results = await searchPosts(query, { limit, offset });
    return NextResponse.json(results);
  } catch (error) {
    return NextResponse.json(
      { error: 'Search failed' },
      { status: 500 }
    );
  }
}
```

## Advanced Features

### Indexing with Webhooks

```typescript
// api/webhook/aacsearch.ts
import { NextApiRequest, NextApiResponse } from 'next';
import { createClient } from '@sanity/client';
import { AACSearch } from '@aacsearch/client';

const sanity = createClient({
  projectId: process.env.SANITY_PROJECT_ID!,
  dataset: process.env.SANITY_DATASET!,
  apiVersion: '2024-01-01',
  token: process.env.SANITY_API_TOKEN,
  useCdn: false,
});

const aacsearch = new AACSearch({
  apiKey: process.env.AACSEARCH_API_KEY!,
  indexId: process.env.AACSEARCH_INDEX_ID!,
});

export default async function handler(
  req: NextApiRequest,
  res: NextApiResponse
) {
  if (req.method !== 'POST') {
    return res.status(405).json({ error: 'Method not allowed' });
  }

  const { _id, _type } = req.body;

  try {
    // Fetch document from Sanity
    const doc = await sanity.getDocument(_id);

    if (!doc || doc.excludeFromSearch) {
      // Delete from index if doesn't exist or excluded
      await aacsearch.deleteDocument(_id);
      return res.json({ action: 'deleted', id: _id });
    }

    // Index document
    await aacsearch.indexDocument({
      id: doc._id,
      type: doc._type,
      title: doc.title,
      content: portableTextToPlainText(doc.body),
      slug: doc.slug?.current,
      // ... other fields
    });

    return res.json({ action: 'indexed', id: _id });
  } catch (error) {
    console.error('Webhook handler error:', error);
    return res.status(500).json({ error: 'Indexing failed' });
  }
}
```

### Batch Indexing Script

```typescript
// scripts/index-content.ts
import { createClient } from '@sanity/client';
import { AACSearch } from '@aacsearch/client';

const sanity = createClient({
  projectId: process.env.SANITY_PROJECT_ID!,
  dataset: process.env.SANITY_DATASET!,
  apiVersion: '2024-01-01',
  useCdn: false,
});

const aacsearch = new AACSearch({
  apiKey: process.env.AACSEARCH_API_KEY!,
  indexId: process.env.AACSEARCH_INDEX_ID!,
});

async function indexAllPosts() {
  const query = `*[_type == "post" && !(_id in path("drafts.**"))]`;
  const posts = await sanity.fetch(query);

  console.log(`Indexing ${posts.length} posts...`);

  for (const post of posts) {
    await aacsearch.indexDocument({
      id: post._id,
      type: post._type,
      title: post.title,
      slug: post.slug?.current,
      // ... other fields
    });

    console.log(`Indexed: ${post.title}`);
  }

  console.log('Indexing complete!');
}

indexAllPosts().catch(console.error);
```

## Best Practices

1. **Field Mapping**
   - Map only necessary fields
   - Use computed fields for complex data
   - Handle portable text properly

2. **Performance**
   - Enable batching for large datasets
   - Use debouncing for real-time updates
   - Implement caching

3. **Data Quality**
   - Validate before indexing
   - Handle missing fields gracefully
   - Exclude drafts and private content

4. **Security**
   - Use environment variables for keys
   - Implement proper access controls
   - Validate webhook signatures

## Resources

- [Sanity Documentation](https://www.sanity.io/docs)
- [Sanity Plugins](https://www.sanity.io/plugins)
- [AACSearch SDK](../../sdk/javascript/)
- [Example Project](https://github.com/aacsearch/sanity-example)

## Support

- [Sanity Community](https://www.sanity.io/exchange/community)
- [AACSearch Support](mailto:support@aacsearch.com)
- [Plugin Repository](https://github.com/aacsearch/sanity-plugin)
