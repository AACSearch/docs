# Ghost Theme Integration

Complete guide to integrating AACSearch with Ghost CMS using theme customization and the Content API.

## Table of Contents

- [Overview](#overview)
- [Requirements](#requirements)
- [Installation](#installation)
- [Theme Integration](#theme-integration)
- [Search Implementation](#search-implementation)
- [Indexing Content](#indexing-content)
- [Advanced Features](#advanced-features)

## Overview

AACSearch integrates with Ghost through theme customization and the Ghost Content API, providing powerful search functionality for Ghost publications.

### Integration Methods

```
1. Frontend Integration
   - Add search UI to theme
   - Client-side search implementation
   - Real-time autocomplete

2. Backend Integration
   - Webhook-based indexing
   - Content API synchronization
   - Automated updates

3. Hybrid Approach
   - Theme + webhook integration
   - Best for production sites
```

## Requirements

### System Requirements

```
- Ghost 5.x or higher
- Node.js 18.x or higher
- Theme development access
- AACSearch account with API key
- Ghost Admin API access
```

### Ghost Setup

```
- Custom theme (or modified Casper theme)
- Content API key
- Admin API key (for indexing)
- Webhooks support
```

## Installation

### Step 1: Get API Keys

1. **AACSearch API Key**
   ```
   Visit: https://dashboard.aacsearch.com
   Create account or log in
   API Keys > Create New Key
   Copy: API Key and Index ID
   ```

2. **Ghost API Keys**
   ```
   Ghost Admin > Settings > Integrations
   Click "Add custom integration"
   Name: AACSearch
   Copy:
     - Content API Key
     - Admin API Key
     - API URL
   ```

### Step 2: Install Dependencies

In your Ghost theme:

```bash
# Navigate to theme directory
cd content/themes/your-theme

# Initialize package.json if needed
npm init -y

# Install AACSearch client
npm install @aacsearch/client

# Install Ghost helpers
npm install @tryghost/content-api
```

### Step 3: Theme Setup

```bash
# Clone your theme or start with Casper
git clone https://github.com/TryGhost/Casper.git my-theme
cd my-theme

# Install dependencies
npm install

# Install AACSearch
npm install @aacsearch/client
```

## Theme Integration

### Add Search Form to Header

```handlebars
{{!-- partials/site-nav.hbs --}}
<nav class="site-nav">
    <div class="site-nav-left">
        {{#if @site.logo}}
            <a class="site-nav-logo" href="{{@site.url}}">
                <img src="{{@site.logo}}" alt="{{@site.title}}" />
            </a>
        {{else}}
            <a class="site-nav-logo" href="{{@site.url}}">{{@site.title}}</a>
        {{/if}}
    </div>

    {{!-- Search Form --}}
    <div class="site-nav-center">
        <form class="search-form" id="aacsearch-form">
            <input
                type="search"
                class="search-input"
                id="search-input"
                placeholder="Search..."
                autocomplete="off"
            />
            <button type="submit" class="search-button">
                <svg><!-- Search icon --></svg>
            </button>
            <div id="search-results" class="search-results hidden"></div>
        </form>
    </div>

    <div class="site-nav-right">
        {{navigation}}
    </div>
</nav>
```

### Search Styles

```css
/* assets/css/search.css */

/* Search Form */
.search-form {
    position: relative;
    max-width: 400px;
    margin: 0 auto;
}

.search-input {
    width: 100%;
    padding: 10px 40px 10px 15px;
    border: 1px solid #ddd;
    border-radius: 24px;
    font-size: 14px;
    transition: all 0.3s ease;
}

.search-input:focus {
    outline: none;
    border-color: #3eb0ef;
    box-shadow: 0 0 0 3px rgba(62, 176, 239, 0.1);
}

.search-button {
    position: absolute;
    right: 8px;
    top: 50%;
    transform: translateY(-50%);
    background: none;
    border: none;
    cursor: pointer;
    padding: 8px;
}

/* Search Results Dropdown */
.search-results {
    position: absolute;
    top: calc(100% + 8px);
    left: 0;
    right: 0;
    background: white;
    border: 1px solid #ddd;
    border-radius: 8px;
    box-shadow: 0 4px 12px rgba(0, 0, 0, 0.15);
    max-height: 400px;
    overflow-y: auto;
    z-index: 1000;
}

.search-results.hidden {
    display: none;
}

.search-result-item {
    padding: 12px 16px;
    border-bottom: 1px solid #f0f0f0;
    cursor: pointer;
    transition: background 0.2s;
}

.search-result-item:hover {
    background: #f9f9f9;
}

.search-result-item:last-child {
    border-bottom: none;
}

.search-result-title {
    font-weight: 600;
    color: #15171a;
    margin-bottom: 4px;
}

.search-result-excerpt {
    font-size: 14px;
    color: #738a94;
    line-height: 1.4;
}

.search-result-meta {
    font-size: 12px;
    color: #738a94;
    margin-top: 4px;
}

.search-no-results {
    padding: 20px;
    text-align: center;
    color: #738a94;
}
```

### Search JavaScript

```javascript
// assets/js/search.js
import AACSearch from '@aacsearch/client';

class GhostSearch {
    constructor() {
        this.client = new AACSearch({
            apiKey: 'YOUR_AACSEARCH_API_KEY',
            indexId: 'YOUR_INDEX_ID',
        });

        this.searchInput = document.getElementById('search-input');
        this.searchResults = document.getElementById('search-results');
        this.debounceTimer = null;

        this.init();
    }

    init() {
        if (!this.searchInput) return;

        // Handle input
        this.searchInput.addEventListener('input', (e) => {
            this.handleSearch(e.target.value);
        });

        // Handle form submit
        document.getElementById('aacsearch-form')?.addEventListener('submit', (e) => {
            e.preventDefault();
            const query = this.searchInput.value;
            if (query) {
                window.location.href = `/search/?q=${encodeURIComponent(query)}`;
            }
        });

        // Close results when clicking outside
        document.addEventListener('click', (e) => {
            if (!e.target.closest('.search-form')) {
                this.hideResults();
            }
        });
    }

    handleSearch(query) {
        clearTimeout(this.debounceTimer);

        if (query.length < 2) {
            this.hideResults();
            return;
        }

        this.debounceTimer = setTimeout(() => {
            this.performSearch(query);
        }, 300);
    }

    async performSearch(query) {
        try {
            const results = await this.client.search({
                query,
                limit: 5,
                fields: ['title', 'excerpt', 'url', 'published_at', 'feature_image'],
            });

            this.displayResults(results.hits);
        } catch (error) {
            console.error('Search failed:', error);
        }
    }

    displayResults(results) {
        if (results.length === 0) {
            this.searchResults.innerHTML = `
                <div class="search-no-results">
                    No results found
                </div>
            `;
            this.showResults();
            return;
        }

        const html = results.map(result => `
            <a href="${result.url}" class="search-result-item">
                <div class="search-result-title">${result.title}</div>
                <div class="search-result-excerpt">${result.excerpt || ''}</div>
                <div class="search-result-meta">
                    ${new Date(result.published_at).toLocaleDateString()}
                </div>
            </a>
        `).join('');

        this.searchResults.innerHTML = html;
        this.showResults();
    }

    showResults() {
        this.searchResults.classList.remove('hidden');
    }

    hideResults() {
        this.searchResults.classList.add('hidden');
    }
}

// Initialize when DOM is ready
if (document.readyState === 'loading') {
    document.addEventListener('DOMContentLoaded', () => new GhostSearch());
} else {
    new GhostSearch();
}
```

### Include in Theme

```handlebars
{{!-- default.hbs --}}
<!DOCTYPE html>
<html lang="{{@site.locale}}">
<head>
    {{! Document Settings }}
    <meta charset="utf-8" />
    <meta http-equiv="X-UA-Compatible" content="IE=edge" />

    {{! Page Meta }}
    <title>{{meta_title}}</title>
    <meta name="description" content="{{meta_description}}" />

    {{! Styles }}
    <link rel="stylesheet" type="text/css" href="{{asset "built/screen.css"}}" />
    <link rel="stylesheet" type="text/css" href="{{asset "built/search.css"}}" />

    {{ghost_head}}
</head>
<body class="{{body_class}}">

    {{! Site Navigation }}
    {{> "site-nav"}}

    {{! Page Content }}
    {{{body}}}

    {{! Site Footer }}
    {{> "site-footer"}}

    {{! Scripts }}
    <script src="{{asset "built/search.js"}}"></script>

    {{ghost_foot}}
</body>
</html>
```

## Search Implementation

### Create Search Results Page

```handlebars
{{!-- page-search.hbs --}}
{{!< default}}

<main class="site-main search-page">
    <header class="search-header">
        <h1 class="search-title">Search Results</h1>
        <form class="search-form-page" id="search-form-page">
            <input
                type="search"
                class="search-input-large"
                id="search-query"
                placeholder="Search..."
                autocomplete="off"
            />
            <button type="submit" class="search-button-large">Search</button>
        </form>
    </header>

    <div class="search-results-page">
        <div id="search-results-container" class="search-results-container">
            {{! Results will be injected here }}
        </div>

        <div id="search-pagination" class="search-pagination">
            {{! Pagination will be injected here }}
        </div>
    </div>
</main>

<script>
// Get query from URL
const urlParams = new URLSearchParams(window.location.search);
const query = urlParams.get('q') || '';

document.getElementById('search-query').value = query;

if (query) {
    performPageSearch(query);
}

async function performPageSearch(query, page = 1) {
    const client = new AACSearch({
        apiKey: 'YOUR_API_KEY',
        indexId: 'YOUR_INDEX_ID',
    });

    try {
        const results = await client.search({
            query,
            limit: 10,
            offset: (page - 1) * 10,
        });

        displayPageResults(results);
    } catch (error) {
        console.error('Search failed:', error);
    }
}

function displayPageResults(results) {
    const container = document.getElementById('search-results-container');

    if (results.hits.length === 0) {
        container.innerHTML = '<p class="no-results">No results found</p>';
        return;
    }

    const html = results.hits.map(result => `
        <article class="post-card">
            ${result.feature_image ? `
                <a class="post-card-image-link" href="${result.url}">
                    <img class="post-card-image" src="${result.feature_image}" alt="${result.title}" />
                </a>
            ` : ''}
            <div class="post-card-content">
                <a class="post-card-content-link" href="${result.url}">
                    <header class="post-card-header">
                        <h2 class="post-card-title">${result.title}</h2>
                    </header>
                    <section class="post-card-excerpt">
                        <p>${result.excerpt || ''}</p>
                    </section>
                </a>
                <footer class="post-card-meta">
                    <time class="post-card-meta-date" datetime="${result.published_at}">
                        ${new Date(result.published_at).toLocaleDateString()}
                    </time>
                </footer>
            </div>
        </article>
    `).join('');

    container.innerHTML = html;

    // Display pagination
    displayPagination(results.total, results.offset, results.limit);
}

function displayPagination(total, offset, limit) {
    const pagination = document.getElementById('search-pagination');
    const currentPage = Math.floor(offset / limit) + 1;
    const totalPages = Math.ceil(total / limit);

    if (totalPages <= 1) {
        pagination.innerHTML = '';
        return;
    }

    let html = '<div class="pagination">';

    if (currentPage > 1) {
        html += `<a href="?q=${encodeURIComponent(query)}&page=${currentPage - 1}" class="pagination-prev">Previous</a>`;
    }

    html += `<span class="pagination-info">Page ${currentPage} of ${totalPages}</span>`;

    if (currentPage < totalPages) {
        html += `<a href="?q=${encodeURIComponent(query)}&page=${currentPage + 1}" class="pagination-next">Next</a>`;
    }

    html += '</div>';

    pagination.innerHTML = html;
}
</script>
```

## Indexing Content

### Webhook-Based Indexing

Set up a webhook handler to automatically index content:

```javascript
// index-webhook.js (deployed as serverless function or API endpoint)
const GhostContentAPI = require('@tryghost/content-api');
const AACSearch = require('@aacsearch/client');

const ghost = new GhostContentAPI({
    url: process.env.GHOST_URL,
    key: process.env.GHOST_CONTENT_API_KEY,
    version: 'v5.0'
});

const aacsearch = new AACSearch({
    apiKey: process.env.AACSEARCH_API_KEY,
    indexId: process.env.AACSEARCH_INDEX_ID,
});

exports.handler = async (event) => {
    const payload = JSON.parse(event.body);

    try {
        if (payload.post) {
            const post = payload.post.current;

            if (post.status === 'published') {
                // Index published post
                await aacsearch.indexDocument({
                    id: post.id,
                    title: post.title,
                    content: post.plaintext,
                    excerpt: post.excerpt,
                    url: post.url,
                    feature_image: post.feature_image,
                    published_at: post.published_at,
                    updated_at: post.updated_at,
                    tags: post.tags?.map(t => t.name) || [],
                    author: post.primary_author?.name || '',
                });
            } else {
                // Remove unpublished post
                await aacsearch.deleteDocument(post.id);
            }
        }

        return {
            statusCode: 200,
            body: JSON.stringify({ success: true }),
        };
    } catch (error) {
        console.error('Indexing failed:', error);
        return {
            statusCode: 500,
            body: JSON.stringify({ error: error.message }),
        };
    }
};
```

Configure webhook in Ghost:
```
Ghost Admin > Settings > Integrations > Custom Integration
Add webhook:
  Event: Post published
  Target URL: https://your-api.com/index-webhook
```

### Bulk Indexing Script

```javascript
// scripts/bulk-index.js
const GhostContentAPI = require('@tryghost/content-api');
const AACSearch = require('@aacsearch/client');

const ghost = new GhostContentAPI({
    url: process.env.GHOST_URL,
    key: process.env.GHOST_CONTENT_API_KEY,
    version: 'v5.0'
});

const aacsearch = new AACSearch({
    apiKey: process.env.AACSEARCH_API_KEY,
    indexId: process.env.AACSEARCH_INDEX_ID,
});

async function indexAllPosts() {
    let page = 1;
    let posts = [];

    do {
        // Fetch posts page by page
        const response = await ghost.posts.browse({
            limit: 50,
            page: page,
            include: 'tags,authors',
            filter: 'status:published',
        });

        posts = response;

        // Index posts
        for (const post of posts) {
            await aacsearch.indexDocument({
                id: post.id,
                title: post.title,
                content: post.plaintext,
                excerpt: post.excerpt,
                url: post.url,
                feature_image: post.feature_image,
                published_at: post.published_at,
                updated_at: post.updated_at,
                tags: post.tags?.map(t => t.name) || [],
                author: post.primary_author?.name || '',
            });

            console.log(`Indexed: ${post.title}`);
        }

        page++;
    } while (posts.length === 50);

    console.log('Indexing complete!');
}

indexAllPosts().catch(console.error);
```

Run the script:
```bash
node scripts/bulk-index.js
```

## Advanced Features

### Faceted Search

```javascript
// Add category/tag filters
const results = await client.search({
    query: 'tutorial',
    facets: {
        tags: {
            field: 'tags',
            size: 10,
        },
    },
});

// Display facets
console.log(results.facets.tags);
// [{ value: 'JavaScript', count: 42 }, ...]
```

### Similar Posts

```javascript
// Find similar posts
const similar = await client.findSimilar({
    id: currentPostId,
    limit: 3,
});
```

### Autocomplete

```javascript
const suggestions = await client.autocomplete({
    query: 'java',
    limit: 5,
});
```

## Best Practices

1. **Optimize Performance**
   - Implement debouncing for search input
   - Cache results client-side
   - Use CDN for search assets

2. **Security**
   - Use read-only API keys in frontend
   - Implement rate limiting
   - Validate webhook signatures

3. **User Experience**
   - Show loading states
   - Highlight search terms
   - Provide clear "no results" messaging

4. **SEO**
   - Ensure search page is crawlable
   - Use proper meta tags
   - Implement structured data

## Resources

- [Ghost Themes Documentation](https://ghost.org/docs/themes/)
- [Ghost Content API](https://ghost.org/docs/content-api/)
- [AACSearch Client Library](../../sdk/javascript/)
- [Example Ghost Theme](https://github.com/aacsearch/ghost-theme-example)

## Support

- [Ghost Forum](https://forum.ghost.org)
- [AACSearch Support](mailto:support@aacsearch.com)
- [Community Discord](https://discord.gg/aacsearch)
