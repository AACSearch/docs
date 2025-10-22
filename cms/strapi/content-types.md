# Strapi Content Types & Field Mapping

Comprehensive guide to configuring content types for indexing and mapping fields with AACSearch.

## Table of Contents

- [Understanding Content Types](#understanding-content-types)
- [Enabling Content Types](#enabling-content-types)
- [Field Mapping](#field-mapping)
- [Custom Mappings](#custom-mappings)
- [Relations & Components](#relations--components)
- [Advanced Configuration](#advanced-configuration)

## Understanding Content Types

### What Gets Indexed

AACSearch can index any Strapi content type:

```
✓ Collection Types (Articles, Products, etc.)
✓ Single Types (Homepage, About, etc.)
✓ Components (within content types)
✓ Dynamic Zones
✓ Relations (referenced content)
✓ Media (optional)
✓ User-generated content
```

### Default Indexed Fields

By default, AACSearch indexes these fields:

```javascript
{
  id: 'unique-id',
  title: 'Content title',
  content: 'Main content/body',
  description: 'Short description',
  slug: 'url-slug',
  publishedAt: '2024-01-15T10:30:00Z',
  createdAt: '2024-01-15T10:00:00Z',
  updatedAt: '2024-01-20T14:30:00Z',
  locale: 'en',
  contentType: 'article'
}
```

## Enabling Content Types

### Method 1: Admin Panel Configuration

1. **Access Plugin Settings**
   ```
   Settings > AACSearch > Content Types
   ```

2. **Enable Content Types**
   ```
   Content Types to Index:

   ☑ Article
     Fields: title, content, description, category
     Auto-index: ✓
     Localized: ✓

   ☑ Product
     Fields: name, description, price, sku, category
     Auto-index: ✓
     Include images: ✓

   ☑ Page
     Fields: title, content, seo_description
     Auto-index: ✓

   ☐ User (typically excluded from public search)
   ```

3. **Save Configuration**

### Method 2: Programmatic Configuration

```javascript
// config/plugins.js
module.exports = ({ env }) => ({
  'aacsearch': {
    enabled: true,
    config: {
      apiKey: env('AACSEARCH_API_KEY'),
      indexId: env('AACSEARCH_INDEX_ID'),

      // Configure content types
      contentTypes: {
        // Article configuration
        'api::article.article': {
          enabled: true,
          fields: ['title', 'content', 'excerpt', 'category', 'tags'],
          populate: ['category', 'tags', 'author', 'cover'],
          transform: (entry) => ({
            ...entry,
            searchableText: `${entry.title} ${entry.content} ${entry.excerpt}`
          }),
        },

        // Product configuration
        'api::product.product': {
          enabled: true,
          fields: ['name', 'description', 'price', 'sku', 'category', 'brand'],
          populate: ['category', 'brand', 'images', 'variants'],
          filters: {
            publishedAt: { $notNull: true }, // Only published products
          },
        },

        // Page configuration
        'api::page.page': {
          enabled: true,
          fields: ['title', 'content', 'seo'],
          populate: ['sections'],
        },
      },
    },
  },
});
```

### Method 3: Per-Environment Configuration

```javascript
// config/env/production/plugins.js
module.exports = ({ env }) => ({
  'aacsearch': {
    config: {
      contentTypes: {
        'api::article.article': {
          enabled: true,
          fields: ['title', 'content', 'publishedAt'],
          // Only index published articles in production
          filters: {
            publishedAt: { $notNull: true },
            status: 'published',
          },
        },
      },
    },
  },
});

// config/env/development/plugins.js
module.exports = ({ env }) => ({
  'aacsearch': {
    config: {
      contentTypes: {
        'api::article.article': {
          enabled: true,
          fields: ['title', 'content', 'publishedAt'],
          // Index all articles in development (including drafts)
          filters: {},
        },
      },
    },
  },
});
```

## Field Mapping

### Automatic Field Detection

AACSearch automatically detects and maps common field types:

```javascript
// Strapi Content Type Schema
{
  "attributes": {
    "title": { "type": "string" },         // → indexed as text
    "content": { "type": "richtext" },     // → indexed as text (HTML stripped)
    "excerpt": { "type": "text" },         // → indexed as text
    "publishedAt": { "type": "datetime" }, // → indexed as date
    "views": { "type": "integer" },        // → indexed as number
    "featured": { "type": "boolean" },     // → indexed as boolean
    "price": { "type": "decimal" },        // → indexed as number
    "slug": { "type": "uid" },             // → indexed as keyword
    "tags": { "type": "json" }             // → indexed as structured data
  }
}
```

### Custom Field Mapping

Define custom field mappings:

```javascript
// config/plugins.js
module.exports = ({ env }) => ({
  'aacsearch': {
    config: {
      contentTypes: {
        'api::article.article': {
          enabled: true,

          // Map Strapi fields to search index fields
          fieldMapping: {
            // Simple mapping
            'title': 'searchTitle',
            'content': 'searchContent',

            // Nested field mapping
            'seo.metaTitle': 'seoTitle',
            'seo.metaDescription': 'seoDescription',

            // Array field
            'tags.name': 'tagNames',

            // Computed field
            'custom': (entry) => {
              return `${entry.title} - ${entry.category?.name || 'Uncategorized'}`;
            },

            // Multiple fields combined
            'searchableText': (entry) => {
              return [
                entry.title,
                entry.excerpt,
                entry.content,
                entry.tags?.map(t => t.name).join(' '),
              ].filter(Boolean).join(' ');
            },
          },
        },
      },
    },
  },
});
```

### Field Type Transformers

Transform field values before indexing:

```javascript
// config/plugins.js
module.exports = ({ env }) => ({
  'aacsearch': {
    config: {
      contentTypes: {
        'api::product.product': {
          enabled: true,
          fields: ['name', 'description', 'price', 'images'],

          // Transform specific fields
          transformers: {
            // Format price
            price: (value) => {
              return parseFloat(value).toFixed(2);
            },

            // Extract image URLs
            images: (value) => {
              return value?.map(img => ({
                url: img.url,
                alt: img.alternativeText,
                thumbnail: img.formats?.thumbnail?.url,
              })) || [];
            },

            // Clean HTML from description
            description: (value) => {
              return value?.replace(/<[^>]*>/g, '').trim();
            },

            // Parse and format date
            publishedAt: (value) => {
              return value ? new Date(value).toISOString() : null;
            },

            // Normalize tags
            tags: (value) => {
              return value?.map(tag =>
                typeof tag === 'string' ? tag : tag.name
              ).filter(Boolean);
            },
          },
        },
      },
    },
  },
});
```

## Relations & Components

### Indexing Relations

```javascript
// Content type with relations
{
  "attributes": {
    "title": { "type": "string" },
    "category": {
      "type": "relation",
      "relation": "manyToOne",
      "target": "api::category.category"
    },
    "tags": {
      "type": "relation",
      "relation": "manyToMany",
      "target": "api::tag.tag"
    },
    "author": {
      "type": "relation",
      "relation": "manyToOne",
      "target": "plugin::users-permissions.user"
    }
  }
}
```

Configure relation indexing:

```javascript
// config/plugins.js
module.exports = ({ env }) => ({
  'aacsearch': {
    config: {
      contentTypes: {
        'api::article.article': {
          enabled: true,
          fields: ['title', 'content'],

          // Populate relations for indexing
          populate: {
            category: {
              fields: ['name', 'slug'],
            },
            tags: {
              fields: ['name'],
            },
            author: {
              fields: ['username', 'email'],
            },
            cover: {
              fields: ['url', 'alternativeText', 'formats'],
            },
          },

          // Transform relations for search
          transform: (entry) => ({
            ...entry,
            categoryName: entry.category?.name,
            categorySlug: entry.category?.slug,
            tagNames: entry.tags?.map(t => t.name) || [],
            authorName: entry.author?.username,
            coverImage: entry.cover?.url,
            coverThumbnail: entry.cover?.formats?.thumbnail?.url,
          }),
        },
      },
    },
  },
});
```

### Deep Relation Population

```javascript
// config/plugins.js
module.exports = ({ env }) => ({
  'aacsearch': {
    config: {
      contentTypes: {
        'api::article.article': {
          enabled: true,

          // Deep populate with nested relations
          populate: {
            category: {
              fields: ['name', 'slug'],
              populate: {
                parent: {
                  fields: ['name', 'slug'],
                },
              },
            },
            author: {
              fields: ['username'],
              populate: {
                profile: {
                  fields: ['bio', 'avatar'],
                },
              },
            },
          },

          transform: (entry) => ({
            ...entry,
            categoryHierarchy: entry.category?.parent
              ? `${entry.category.parent.name} > ${entry.category.name}`
              : entry.category?.name,
            authorBio: entry.author?.profile?.bio,
          }),
        },
      },
    },
  },
});
```

### Indexing Components

```javascript
// Content type with components
{
  "attributes": {
    "title": { "type": "string" },
    "seo": {
      "type": "component",
      "repeatable": false,
      "component": "shared.seo"
    },
    "sections": {
      "type": "component",
      "repeatable": true,
      "component": "page.section"
    }
  }
}
```

Configure component indexing:

```javascript
// config/plugins.js
module.exports = ({ env }) => ({
  'aacsearch': {
    config: {
      contentTypes: {
        'api::page.page': {
          enabled: true,
          fields: ['title'],

          // Include components
          populate: {
            seo: true,
            sections: true,
          },

          // Extract data from components
          transform: (entry) => {
            const sectionsText = entry.sections
              ?.map(section => {
                return [
                  section.title,
                  section.content,
                  section.description,
                ].filter(Boolean).join(' ');
              })
              .join(' ') || '';

            return {
              ...entry,
              seoTitle: entry.seo?.metaTitle,
              seoDescription: entry.seo?.metaDescription,
              sectionsContent: sectionsText,
              searchableText: `${entry.title} ${sectionsText}`,
            };
          },
        },
      },
    },
  },
});
```

### Dynamic Zones

```javascript
// Content type with dynamic zone
{
  "attributes": {
    "title": { "type": "string" },
    "content": {
      "type": "dynamiczone",
      "components": [
        "blocks.text",
        "blocks.image",
        "blocks.quote",
        "blocks.code"
      ]
    }
  }
}
```

Index dynamic zone content:

```javascript
// config/plugins.js
module.exports = ({ env }) => ({
  'aacsearch': {
    config: {
      contentTypes: {
        'api::article.article': {
          enabled: true,
          populate: {
            content: true, // Populate dynamic zone
          },

          transform: (entry) => {
            // Extract text from all components in dynamic zone
            const dynamicContent = entry.content
              ?.map(component => {
                switch (component.__component) {
                  case 'blocks.text':
                    return component.text;
                  case 'blocks.quote':
                    return `${component.quote} - ${component.author}`;
                  case 'blocks.code':
                    return component.description;
                  default:
                    return '';
                }
              })
              .filter(Boolean)
              .join(' ') || '';

            return {
              ...entry,
              dynamicContent,
              searchableText: `${entry.title} ${dynamicContent}`,
            };
          },
        },
      },
    },
  },
});
```

## Advanced Configuration

### Conditional Indexing

Index only specific entries based on conditions:

```javascript
// config/plugins.js
module.exports = ({ env }) => ({
  'aacsearch': {
    config: {
      contentTypes: {
        'api::article.article': {
          enabled: true,

          // Filter which entries to index
          shouldIndex: (entry) => {
            // Only index published articles
            if (!entry.publishedAt) return false;

            // Don't index articles marked as private
            if (entry.private) return false;

            // Don't index articles with specific category
            if (entry.category?.slug === 'internal') return false;

            // Only index articles with minimum word count
            const wordCount = entry.content?.split(/\s+/).length || 0;
            if (wordCount < 100) return false;

            return true;
          },
        },
      },
    },
  },
});
```

### Localization Support

Index multi-language content:

```javascript
// config/plugins.js
module.exports = ({ env }) => ({
  'aacsearch': {
    config: {
      contentTypes: {
        'api::article.article': {
          enabled: true,
          fields: ['title', 'content'],

          // Index all locales
          locales: ['en', 'es', 'fr', 'de'],

          // Or index specific locales
          // locales: (entry) => {
          //   return entry.availableLocales || ['en'];
          // },

          // Add locale to indexed data
          transform: (entry) => ({
            ...entry,
            language: entry.locale || 'en',
            languageName: getLanguageName(entry.locale),
          }),
        },
      },

      // Create separate index per locale
      multiLocaleIndexes: true,
      indexPattern: 'strapi-{locale}', // Creates strapi-en, strapi-es, etc.
    },
  },
});
```

### Custom Sorting & Boosting

Configure how search results are ranked:

```javascript
// config/plugins.js
module.exports = ({ env }) => ({
  'aacsearch': {
    config: {
      contentTypes: {
        'api::article.article': {
          enabled: true,

          // Add fields for sorting/boosting
          transform: (entry) => ({
            ...entry,

            // Boost score based on views
            popularityScore: Math.log10((entry.views || 0) + 1),

            // Boost recent content
            recencyScore: calculateRecencyScore(entry.publishedAt),

            // Boost featured content
            featuredBoost: entry.featured ? 2.0 : 1.0,

            // Combined ranking score
            rankingScore:
              (entry.featured ? 2.0 : 1.0) *
              Math.log10((entry.views || 0) + 1) *
              calculateRecencyScore(entry.publishedAt),
          }),
        },
      },
    },
  },
});

function calculateRecencyScore(publishedAt) {
  if (!publishedAt) return 1.0;

  const now = new Date();
  const published = new Date(publishedAt);
  const daysSincePublished = (now - published) / (1000 * 60 * 60 * 24);

  // Decay over 365 days
  return Math.exp(-daysSincePublished / 365);
}
```

### Media Handling

Configure how media files are indexed:

```javascript
// config/plugins.js
module.exports = ({ env }) => ({
  'aacsearch': {
    config: {
      contentTypes: {
        'api::article.article': {
          enabled: true,
          populate: {
            cover: true,
            gallery: true,
          },

          // Extract media information
          transform: (entry) => {
            const images = [];

            // Add cover image
            if (entry.cover) {
              images.push({
                url: entry.cover.url,
                alt: entry.cover.alternativeText,
                thumbnail: entry.cover.formats?.thumbnail?.url,
                caption: entry.cover.caption,
              });
            }

            // Add gallery images
            if (entry.gallery) {
              entry.gallery.forEach(img => {
                images.push({
                  url: img.url,
                  alt: img.alternativeText,
                  thumbnail: img.formats?.thumbnail?.url,
                  caption: img.caption,
                });
              });
            }

            return {
              ...entry,
              images,
              imageTexts: images
                .map(img => [img.alt, img.caption])
                .flat()
                .filter(Boolean)
                .join(' '),
            };
          },
        },
      },

      // Global media settings
      media: {
        indexAltText: true,
        indexCaptions: true,
        indexFilenames: false,
        includeUrls: true,
        generateThumbnails: true,
      },
    },
  },
});
```

### Validation & Error Handling

```javascript
// config/plugins.js
module.exports = ({ env }) => ({
  'aacsearch': {
    config: {
      contentTypes: {
        'api::article.article': {
          enabled: true,

          // Validate data before indexing
          validate: (entry) => {
            const errors = [];

            if (!entry.title || entry.title.length < 3) {
              errors.push('Title must be at least 3 characters');
            }

            if (!entry.content || entry.content.length < 50) {
              errors.push('Content must be at least 50 characters');
            }

            if (errors.length > 0) {
              throw new Error(`Validation failed: ${errors.join(', ')}`);
            }

            return true;
          },

          // Handle indexing errors
          onError: (error, entry) => {
            strapi.log.error(`Failed to index article ${entry.id}:`, error);

            // Optionally retry
            if (error.code === 'NETWORK_ERROR') {
              return { retry: true, delay: 5000 };
            }

            // Or skip
            return { retry: false };
          },
        },
      },
    },
  },
});
```

## Testing Content Type Configuration

### Verify Configuration

```javascript
// scripts/test-content-types.js
const strapi = require('@strapi/strapi');

async function test() {
  const app = await strapi().load();
  const searchService = app.plugin('aacsearch').service('search');

  // Get content type config
  const config = searchService.getContentTypeConfig('api::article.article');
  console.log('Article config:', config);

  // Test transform function
  const article = await strapi.db.query('api::article.article').findOne({
    where: { id: 1 },
    populate: config.populate,
  });

  const transformed = config.transform ? config.transform(article) : article;
  console.log('Transformed article:', transformed);

  await app.destroy();
}

test();
```

### Manual Indexing Test

```bash
# Index specific content type
npm run strapi aacsearch:index -- --content-type article

# Index single entry
npm run strapi aacsearch:index -- --content-type article --id 1

# Dry run (show what would be indexed)
npm run strapi aacsearch:index -- --content-type article --dry-run
```

## Best Practices

1. **Index Only What You Need**
   - Select specific fields instead of indexing everything
   - Exclude large binary fields
   - Don't index sensitive data

2. **Optimize Transformers**
   - Keep transform functions lightweight
   - Avoid heavy computations
   - Cache expensive operations

3. **Use Appropriate Field Types**
   - Text fields for searchable content
   - Keywords for exact matches (slugs, IDs)
   - Numbers for sorting/filtering
   - Dates for time-based queries

4. **Handle Relations Carefully**
   - Only populate needed relations
   - Avoid circular references
   - Limit deep nesting

5. **Test Configuration Changes**
   - Use development environment first
   - Validate with sample data
   - Monitor indexing performance

## Next Steps

- [Set Up Webhooks](./webhooks.md) for real-time synchronization
- [API Usage Guide](./api-usage.md) for implementing search
- [Performance Optimization](./setup.md#performance) tips

## Resources

- [Strapi Relations](https://docs.strapi.io/developer-docs/latest/development/backend-customization/models.html#relations)
- [Strapi Components](https://docs.strapi.io/developer-docs/latest/development/backend-customization/models.html#components)
- [AACSearch Field Types](../../api/rest/indexing.md#field-types)
