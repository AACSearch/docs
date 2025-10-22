# Your First Search Implementation

A comprehensive tutorial to build a complete search feature from scratch, including frontend UI, backend integration, and advanced features.

## Table of Contents

- [Overview](#overview)
- [Prerequisites](#prerequisites)
- [Part 1: Backend Setup](#part-1-backend-setup)
- [Part 2: Data Indexing](#part-2-data-indexing)
- [Part 3: Search API](#part-3-search-api)
- [Part 4: Frontend Implementation](#part-4-frontend-implementation)
- [Part 5: Advanced Features](#part-5-advanced-features)
- [Part 6: Production Deployment](#part-6-production-deployment)
- [Complete Examples](#complete-examples)

---

## Overview

In this tutorial, you'll build a complete product search feature for an e-commerce site. By the end, you'll have:

- ✅ A searchable product catalog
- ✅ Real-time search suggestions
- ✅ Filters and faceted navigation
- ✅ Search analytics tracking
- ✅ Production-ready deployment

**Estimated time**: 45-60 minutes

---

## Prerequisites

Before starting, ensure you have:

- Node.js 18+ or Python 3.8+ installed
- An AACSearch account with API key ([sign up here](https://aacsearch.com/signup))
- Basic knowledge of React or Vue.js (for frontend)
- A code editor (VS Code recommended)

---

## Part 1: Backend Setup

### Step 1.1: Initialize Your Project

```bash
# Create project directory
mkdir my-search-app
cd my-search-app

# Initialize Node.js project
npm init -y

# Install dependencies
npm install @aacsearch/sdk express dotenv cors
npm install --save-dev nodemon
```

### Step 1.2: Configure Environment

Create a `.env` file:

```bash
# .env
AACSEARCH_API_KEY=your_api_key_here
AACSEARCH_PUBLIC_KEY=your_public_key_here
PORT=3001
```

Add to `.gitignore`:

```bash
# .gitignore
.env
node_modules/
.DS_Store
```

### Step 1.3: Create Basic Server

Create `server.js`:

```javascript
// server.js
require('dotenv').config();
const express = require('express');
const cors = require('cors');
const { AACSearchClient } = require('@aacsearch/sdk');

const app = express();
const port = process.env.PORT || 3001;

// Middleware
app.use(cors());
app.use(express.json());

// Initialize AACSearch client
const searchClient = new AACSearchClient({
  apiKey: process.env.AACSEARCH_API_KEY
});

// Health check
app.get('/health', (req, res) => {
  res.json({ status: 'ok' });
});

app.listen(port, () => {
  console.log(`Server running on port ${port}`);
});
```

Test it:

```bash
node server.js
# Visit http://localhost:3001/health
```

---

## Part 2: Data Indexing

### Step 2.1: Define Your Schema

Create `schema.js`:

```javascript
// schema.js
const productSchema = {
  name: 'products',
  fields: [
    { name: 'id', type: 'string', primaryKey: true },
    { name: 'title', type: 'string', searchable: true, weight: 10 },
    { name: 'description', type: 'string', searchable: true, weight: 5 },
    { name: 'category', type: 'string', facetable: true },
    { name: 'brand', type: 'string', facetable: true },
    { name: 'price', type: 'number', filterable: true, sortable: true },
    { name: 'rating', type: 'number', filterable: true, sortable: true },
    { name: 'inStock', type: 'boolean', filterable: true },
    { name: 'tags', type: 'string[]', searchable: true },
    { name: 'imageUrl', type: 'string' },
    { name: 'createdAt', type: 'timestamp', sortable: true }
  ]
};

module.exports = { productSchema };
```

### Step 2.2: Create Collection

Add to `server.js`:

```javascript
// server.js (add after searchClient initialization)
const { productSchema } = require('./schema');

async function initializeCollection() {
  try {
    // Check if collection exists
    const collections = await searchClient.listCollections();
    const exists = collections.some(c => c.name === 'products');

    if (!exists) {
      console.log('Creating products collection...');
      await searchClient.createCollection(productSchema);
      console.log('✓ Collection created successfully');
    } else {
      console.log('✓ Collection already exists');
    }
  } catch (error) {
    console.error('Error initializing collection:', error);
    process.exit(1);
  }
}

// Call on startup
initializeCollection();
```

### Step 2.3: Prepare Sample Data

Create `data/products.json`:

```json
[
  {
    "id": "1",
    "title": "Wireless Bluetooth Headphones",
    "description": "Premium noise-canceling over-ear headphones with 30-hour battery life",
    "category": "Electronics",
    "brand": "AudioTech",
    "price": 199.99,
    "rating": 4.5,
    "inStock": true,
    "tags": ["wireless", "bluetooth", "noise-canceling", "audio"],
    "imageUrl": "https://example.com/images/headphones.jpg",
    "createdAt": "2024-01-15T10:00:00Z"
  },
  {
    "id": "2",
    "title": "Running Shoes - Ultra Boost",
    "description": "Lightweight running shoes with responsive cushioning",
    "category": "Sports",
    "brand": "SportPro",
    "price": 129.99,
    "rating": 4.7,
    "inStock": true,
    "tags": ["running", "shoes", "athletic", "comfort"],
    "imageUrl": "https://example.com/images/shoes.jpg",
    "createdAt": "2024-01-16T11:00:00Z"
  },
  {
    "id": "3",
    "title": "Stainless Steel Water Bottle",
    "description": "Insulated water bottle keeps drinks cold for 24 hours",
    "category": "Home & Kitchen",
    "brand": "HydroMax",
    "price": 29.99,
    "rating": 4.3,
    "inStock": true,
    "tags": ["water bottle", "insulated", "stainless steel"],
    "imageUrl": "https://example.com/images/bottle.jpg",
    "createdAt": "2024-01-17T09:00:00Z"
  },
  {
    "id": "4",
    "title": "Smart Watch Series 5",
    "description": "Fitness tracking smartwatch with heart rate monitor",
    "category": "Electronics",
    "brand": "TechWear",
    "price": 299.99,
    "rating": 4.6,
    "inStock": false,
    "tags": ["smartwatch", "fitness", "wearable", "health"],
    "imageUrl": "https://example.com/images/smartwatch.jpg",
    "createdAt": "2024-01-18T14:00:00Z"
  },
  {
    "id": "5",
    "title": "Yoga Mat Pro",
    "description": "Extra-thick non-slip yoga mat with carrying strap",
    "category": "Sports",
    "brand": "FitLife",
    "price": 49.99,
    "rating": 4.4,
    "inStock": true,
    "tags": ["yoga", "exercise", "fitness", "mat"],
    "imageUrl": "https://example.com/images/yogamat.jpg",
    "createdAt": "2024-01-19T08:00:00Z"
  }
]
```

### Step 2.4: Index the Data

Create `scripts/index-data.js`:

```javascript
// scripts/index-data.js
require('dotenv').config();
const { AACSearchClient } = require('@aacsearch/sdk');
const products = require('../data/products.json');

async function indexProducts() {
  const client = new AACSearchClient({
    apiKey: process.env.AACSEARCH_API_KEY
  });

  try {
    console.log(`Indexing ${products.length} products...`);

    const result = await client.index('products', products);

    console.log('✓ Indexing complete!');
    console.log(`  - Indexed: ${result.indexed}`);
    console.log(`  - Failed: ${result.failed}`);
    console.log(`  - Duration: ${result.duration}ms`);
  } catch (error) {
    console.error('Error indexing products:', error);
    process.exit(1);
  }
}

indexProducts();
```

Run the indexing:

```bash
node scripts/index-data.js
```

---

## Part 3: Search API

### Step 3.1: Basic Search Endpoint

Add to `server.js`:

```javascript
// Search endpoint
app.get('/api/search', async (req, res) => {
  try {
    const { q, limit = 10, offset = 0 } = req.query;

    const results = await searchClient.search('products', {
      query: q,
      limit: parseInt(limit),
      offset: parseInt(offset)
    });

    res.json(results);
  } catch (error) {
    console.error('Search error:', error);
    res.status(500).json({ error: 'Search failed' });
  }
});
```

Test it:

```bash
curl "http://localhost:3001/api/search?q=headphones"
```

### Step 3.2: Advanced Search with Filters

```javascript
// Advanced search endpoint
app.post('/api/search', async (req, res) => {
  try {
    const {
      query,
      filters = {},
      sort = { field: 'relevance', order: 'desc' },
      facets = [],
      limit = 20,
      offset = 0
    } = req.body;

    const results = await searchClient.search('products', {
      query,
      filters,
      sort,
      facets,
      limit,
      offset,
      highlight: {
        fields: ['title', 'description'],
        preTag: '<mark>',
        postTag: '</mark>'
      }
    });

    res.json(results);
  } catch (error) {
    console.error('Search error:', error);
    res.status(500).json({ error: error.message });
  }
});
```

### Step 3.3: Autocomplete Endpoint

```javascript
// Autocomplete/suggestions endpoint
app.get('/api/suggest', async (req, res) => {
  try {
    const { q, limit = 5 } = req.query;

    const suggestions = await searchClient.suggest('products', {
      query: q,
      limit: parseInt(limit),
      fields: ['title', 'brand', 'category']
    });

    res.json(suggestions);
  } catch (error) {
    console.error('Suggest error:', error);
    res.status(500).json({ error: error.message });
  }
});
```

### Step 3.4: Facets Endpoint

```javascript
// Get available facets
app.get('/api/facets', async (req, res) => {
  try {
    const { q } = req.query;

    const facets = await searchClient.getFacets('products', {
      query: q,
      facets: ['category', 'brand', 'rating', 'price']
    });

    res.json(facets);
  } catch (error) {
    console.error('Facets error:', error);
    res.status(500).json({ error: error.message });
  }
});
```

---

## Part 4: Frontend Implementation

### Step 4.1: Setup React App

```bash
# Create React app
npx create-react-app client
cd client

# Install AACSearch React components
npm install @aacsearch/react axios
```

### Step 4.2: Create Search Component

Create `client/src/components/SearchBox.jsx`:

```jsx
// client/src/components/SearchBox.jsx
import React, { useState, useEffect } from 'react';
import axios from 'axios';
import './SearchBox.css';

function SearchBox() {
  const [query, setQuery] = useState('');
  const [results, setResults] = useState([]);
  const [suggestions, setSuggestions] = useState([]);
  const [loading, setLoading] = useState(false);
  const [showSuggestions, setShowSuggestions] = useState(false);

  // Debounced suggestions
  useEffect(() => {
    if (query.length < 2) {
      setSuggestions([]);
      return;
    }

    const timer = setTimeout(async () => {
      try {
        const response = await axios.get(
          `http://localhost:3001/api/suggest?q=${encodeURIComponent(query)}`
        );
        setSuggestions(response.data.suggestions);
      } catch (error) {
        console.error('Suggestions error:', error);
      }
    }, 300);

    return () => clearTimeout(timer);
  }, [query]);

  const handleSearch = async (e) => {
    e.preventDefault();
    setLoading(true);
    setShowSuggestions(false);

    try {
      const response = await axios.get(
        `http://localhost:3001/api/search?q=${encodeURIComponent(query)}`
      );
      setResults(response.data.hits);
    } catch (error) {
      console.error('Search error:', error);
    } finally {
      setLoading(false);
    }
  };

  return (
    <div className="search-container">
      <form onSubmit={handleSearch} className="search-form">
        <div className="search-input-wrapper">
          <input
            type="text"
            value={query}
            onChange={(e) => setQuery(e.target.value)}
            onFocus={() => setShowSuggestions(true)}
            placeholder="Search products..."
            className="search-input"
          />
          <button type="submit" className="search-button">
            Search
          </button>

          {showSuggestions && suggestions.length > 0 && (
            <div className="suggestions">
              {suggestions.map((suggestion, index) => (
                <div
                  key={index}
                  className="suggestion-item"
                  onClick={() => {
                    setQuery(suggestion.text);
                    setShowSuggestions(false);
                  }}
                >
                  {suggestion.text}
                </div>
              ))}
            </div>
          )}
        </div>
      </form>

      {loading && <div className="loading">Searching...</div>}

      <div className="search-results">
        {results.map((product) => (
          <div key={product.id} className="product-card">
            <img
              src={product.imageUrl}
              alt={product.title}
              className="product-image"
            />
            <div className="product-info">
              <h3 className="product-title">{product.title}</h3>
              <p className="product-description">{product.description}</p>
              <div className="product-meta">
                <span className="product-price">${product.price}</span>
                <span className="product-rating">★ {product.rating}</span>
                <span className={`product-stock ${product.inStock ? 'in-stock' : 'out-of-stock'}`}>
                  {product.inStock ? 'In Stock' : 'Out of Stock'}
                </span>
              </div>
              <div className="product-tags">
                {product.tags.map((tag, idx) => (
                  <span key={idx} className="tag">{tag}</span>
                ))}
              </div>
            </div>
          </div>
        ))}
      </div>
    </div>
  );
}

export default SearchBox;
```

### Step 4.3: Add Styling

Create `client/src/components/SearchBox.css`:

```css
/* client/src/components/SearchBox.css */
.search-container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 20px;
}

.search-form {
  margin-bottom: 30px;
}

.search-input-wrapper {
  position: relative;
  display: flex;
  gap: 10px;
}

.search-input {
  flex: 1;
  padding: 12px 16px;
  font-size: 16px;
  border: 2px solid #e0e0e0;
  border-radius: 8px;
  outline: none;
  transition: border-color 0.3s;
}

.search-input:focus {
  border-color: #007bff;
}

.search-button {
  padding: 12px 32px;
  background: #007bff;
  color: white;
  border: none;
  border-radius: 8px;
  font-size: 16px;
  cursor: pointer;
  transition: background 0.3s;
}

.search-button:hover {
  background: #0056b3;
}

.suggestions {
  position: absolute;
  top: 100%;
  left: 0;
  right: 80px;
  background: white;
  border: 1px solid #e0e0e0;
  border-radius: 8px;
  margin-top: 5px;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
  z-index: 1000;
}

.suggestion-item {
  padding: 10px 16px;
  cursor: pointer;
  transition: background 0.2s;
}

.suggestion-item:hover {
  background: #f5f5f5;
}

.loading {
  text-align: center;
  padding: 20px;
  color: #666;
}

.search-results {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
  gap: 20px;
}

.product-card {
  border: 1px solid #e0e0e0;
  border-radius: 12px;
  padding: 16px;
  transition: box-shadow 0.3s;
}

.product-card:hover {
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
}

.product-image {
  width: 100%;
  height: 200px;
  object-fit: cover;
  border-radius: 8px;
  margin-bottom: 12px;
}

.product-title {
  font-size: 18px;
  margin: 0 0 8px 0;
  color: #333;
}

.product-description {
  color: #666;
  font-size: 14px;
  margin: 0 0 12px 0;
  line-height: 1.5;
}

.product-meta {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 12px;
}

.product-price {
  font-size: 20px;
  font-weight: bold;
  color: #007bff;
}

.product-rating {
  color: #ffa500;
}

.product-stock {
  font-size: 12px;
  padding: 4px 8px;
  border-radius: 4px;
}

.product-stock.in-stock {
  background: #d4edda;
  color: #155724;
}

.product-stock.out-of-stock {
  background: #f8d7da;
  color: #721c24;
}

.product-tags {
  display: flex;
  flex-wrap: wrap;
  gap: 6px;
}

.tag {
  background: #f0f0f0;
  padding: 4px 10px;
  border-radius: 12px;
  font-size: 12px;
  color: #666;
}
```

### Step 4.4: Update App.js

```jsx
// client/src/App.js
import React from 'react';
import SearchBox from './components/SearchBox';
import './App.css';

function App() {
  return (
    <div className="App">
      <header className="App-header">
        <h1>Product Search</h1>
        <p>Search through our catalog of products</p>
      </header>
      <main>
        <SearchBox />
      </main>
    </div>
  );
}

export default App;
```

---

## Part 5: Advanced Features

### Step 5.1: Add Filters

Create `client/src/components/Filters.jsx`:

```jsx
// client/src/components/Filters.jsx
import React, { useState, useEffect } from 'react';
import axios from 'axios';

function Filters({ onFilterChange, query }) {
  const [facets, setFacets] = useState({});
  const [selectedFilters, setSelectedFilters] = useState({
    categories: [],
    brands: [],
    priceRange: { min: 0, max: 1000 },
    rating: 0,
    inStock: false
  });

  useEffect(() => {
    fetchFacets();
  }, [query]);

  const fetchFacets = async () => {
    try {
      const response = await axios.get(
        `http://localhost:3001/api/facets?q=${encodeURIComponent(query)}`
      );
      setFacets(response.data);
    } catch (error) {
      console.error('Error fetching facets:', error);
    }
  };

  const handleCategoryChange = (category) => {
    const newCategories = selectedFilters.categories.includes(category)
      ? selectedFilters.categories.filter(c => c !== category)
      : [...selectedFilters.categories, category];

    updateFilters({ categories: newCategories });
  };

  const updateFilters = (updates) => {
    const newFilters = { ...selectedFilters, ...updates };
    setSelectedFilters(newFilters);
    onFilterChange(newFilters);
  };

  return (
    <div className="filters">
      <h3>Filters</h3>

      {/* Categories */}
      <div className="filter-section">
        <h4>Category</h4>
        {facets.category?.map(facet => (
          <label key={facet.value}>
            <input
              type="checkbox"
              checked={selectedFilters.categories.includes(facet.value)}
              onChange={() => handleCategoryChange(facet.value)}
            />
            {facet.value} ({facet.count})
          </label>
        ))}
      </div>

      {/* Price Range */}
      <div className="filter-section">
        <h4>Price Range</h4>
        <input
          type="range"
          min="0"
          max="1000"
          value={selectedFilters.priceRange.max}
          onChange={(e) => updateFilters({
            priceRange: { ...selectedFilters.priceRange, max: e.target.value }
          })}
        />
        <span>${selectedFilters.priceRange.min} - ${selectedFilters.priceRange.max}</span>
      </div>

      {/* Rating */}
      <div className="filter-section">
        <h4>Minimum Rating</h4>
        <select
          value={selectedFilters.rating}
          onChange={(e) => updateFilters({ rating: parseFloat(e.target.value) })}
        >
          <option value="0">Any</option>
          <option value="3">3+ Stars</option>
          <option value="4">4+ Stars</option>
          <option value="4.5">4.5+ Stars</option>
        </select>
      </div>

      {/* In Stock */}
      <div className="filter-section">
        <label>
          <input
            type="checkbox"
            checked={selectedFilters.inStock}
            onChange={(e) => updateFilters({ inStock: e.target.checked })}
          />
          In Stock Only
        </label>
      </div>
    </div>
  );
}

export default Filters;
```

### Step 5.2: Add Analytics Tracking

```javascript
// client/src/utils/analytics.js
import axios from 'axios';

export const trackSearch = async (query, resultCount) => {
  try {
    await axios.post('http://localhost:3001/api/analytics/search', {
      query,
      resultCount,
      timestamp: new Date().toISOString()
    });
  } catch (error) {
    console.error('Analytics error:', error);
  }
};

export const trackClick = async (productId, query, position) => {
  try {
    await axios.post('http://localhost:3001/api/analytics/click', {
      productId,
      query,
      position,
      timestamp: new Date().toISOString()
    });
  } catch (error) {
    console.error('Analytics error:', error);
  }
};
```

Add to backend `server.js`:

```javascript
// Analytics endpoints
app.post('/api/analytics/search', async (req, res) => {
  try {
    const { query, resultCount, timestamp } = req.body;

    await searchClient.trackEvent({
      event: 'search',
      properties: {
        query,
        resultCount,
        timestamp
      }
    });

    res.json({ success: true });
  } catch (error) {
    console.error('Analytics error:', error);
    res.status(500).json({ error: error.message });
  }
});

app.post('/api/analytics/click', async (req, res) => {
  try {
    const { productId, query, position, timestamp } = req.body;

    await searchClient.trackEvent({
      event: 'click',
      properties: {
        productId,
        query,
        position,
        timestamp
      }
    });

    res.json({ success: true });
  } catch (error) {
    console.error('Analytics error:', error);
    res.status(500).json({ error: error.message });
  }
});
```

---

## Part 6: Production Deployment

### Step 6.1: Environment Configuration

Create production environment file:

```bash
# .env.production
AACSEARCH_API_KEY=aacs_sk_prod_your_production_key
NODE_ENV=production
PORT=3001
CORS_ORIGIN=https://yourapp.com
```

### Step 6.2: Add Error Handling

```javascript
// server.js - Add global error handler
app.use((error, req, res, next) => {
  console.error('Global error:', error);

  res.status(error.status || 500).json({
    error: process.env.NODE_ENV === 'production'
      ? 'Internal server error'
      : error.message
  });
});
```

### Step 6.3: Deploy to Vercel

```bash
# Install Vercel CLI
npm install -g vercel

# Deploy
vercel --prod
```

Create `vercel.json`:

```json
{
  "version": 2,
  "builds": [
    {
      "src": "server.js",
      "use": "@vercel/node"
    }
  ],
  "routes": [
    {
      "src": "/api/(.*)",
      "dest": "/server.js"
    }
  ],
  "env": {
    "AACSEARCH_API_KEY": "@aacsearch-api-key"
  }
}
```

---

## Complete Examples

Find complete working examples in our GitHub repositories:

- [JavaScript/Node.js Example](https://github.com/AACSearch/examples/javascript)
- [React Example](https://github.com/AACSearch/examples/react)
- [Next.js Example](https://github.com/AACSearch/examples/nextjs)
- [Python/Flask Example](https://github.com/AACSearch/examples/python-flask)

---

## Next Steps

Congratulations! You've built a complete search implementation. Now explore:

1. **[Advanced Features](./advanced/)** - Semantic search, faceted navigation, geosearch
2. **[Analytics Dashboard](./analytics/)** - Monitor search performance and user behavior
3. **[Performance Optimization](./advanced/query-optimization.md)** - Optimize search speed
4. **[CMS Integration](./cms/)** - Connect with WordPress, Strapi, or other CMS
5. **[Mobile Development](./mobile/)** - Build mobile search experiences

---

**Previous**: [Authentication](./authentication.md) | **Next**: [SDK Documentation](./sdk/)
