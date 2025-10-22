# AACSearch User Guide

Complete guide for users to get started with AACSearch platform.

## Table of Contents

- [Introduction](#introduction)
- [Getting Started](#getting-started)
- [Dashboard Overview](#dashboard-overview)
- [Managing Collections](#managing-collections)
- [Indexing Your Data](#indexing-your-data)
- [Search Configuration](#search-configuration)
- [Analytics & Insights](#analytics--insights)
- [API Keys Management](#api-keys-management)
- [Account Settings](#account-settings)
- [Troubleshooting](#troubleshooting)

---

## Introduction

Welcome to AACSearch! This guide will help you get up and running with our powerful search platform.

### What is AACSearch?

AACSearch is a modern search platform that helps you add fast, relevant search to your website or application. Whether you're building an e-commerce store, knowledge base, or any application that needs search, AACSearch makes it easy.

### Key Features

✅ **Lightning Fast Search** - Results in milliseconds
✅ **Smart Filters** - Help users find exactly what they need
✅ **AI-Powered** - Semantic search understands meaning, not just keywords
✅ **Real-Time Analytics** - See what users are searching for
✅ **Easy Integration** - Simple APIs and SDKs

---

## Getting Started

### Step 1: Create Your Account

1. Visit [aacsearch.com/signup](https://aacsearch.com/signup)
2. Enter your email and create a password
3. Verify your email address
4. You'll be redirected to your dashboard

### Step 2: Complete Your Profile

1. Go to **Settings** → **Profile**
2. Fill in your:
   - Full Name
   - Company Name (optional)
   - Phone Number (optional)
3. Click **Save Changes**

### Step 3: Choose Your Plan

1. Go to **Settings** → **Billing**
2. Choose a plan that fits your needs:
   - **Free**: 1,000 searches/month, 1,000 documents
   - **Starter**: 10,000 searches/month, 10,000 documents ($29/month)
   - **Professional**: 100,000 searches/month, 100,000 documents ($99/month)
   - **Enterprise**: Custom pricing for large-scale needs
3. Click **Subscribe**

---

## Dashboard Overview

When you log in, you'll see your main dashboard with:

### Overview Section

```
┌─────────────────────────────────────────────────────────┐
│                    Dashboard                             │
├─────────────────────────────────────────────────────────┤
│                                                          │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐ │
│  │   Searches   │  │  Documents   │  │ Avg Latency  │ │
│  │              │  │              │  │              │ │
│  │   12,543     │  │    5,234     │  │    45ms      │ │
│  │   +15.2%     │  │    +5.3%     │  │    -8.1%     │ │
│  └──────────────┘  └──────────────┘  └──────────────┘ │
│                                                          │
│  ┌──────────────────────────────────────────────────┐  │
│  │            Search Volume (Last 7 Days)            │  │
│  │                                                   │  │
│  │  [Chart showing search volume over time]         │  │
│  │                                                   │  │
│  └──────────────────────────────────────────────────┘  │
│                                                          │
│  ┌──────────────────────────────────────────────────┐  │
│  │               Top Search Queries                  │  │
│  │                                                   │  │
│  │  1. "laptop"          2,345 searches             │  │
│  │  2. "headphones"      1,234 searches             │  │
│  │  3. "mouse"             987 searches             │  │
│  │                                                   │  │
│  └──────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────┘
```

### Quick Actions

- **Create Collection** - Set up a new search index
- **Index Documents** - Upload your data
- **View Analytics** - See search insights
- **Manage API Keys** - Create or revoke keys

---

## Managing Collections

Collections are containers for your searchable documents. Think of them like database tables.

### Creating a Collection

**Step 1**: Click **"Create Collection"** button

**Step 2**: Enter collection details:
- **Name**: e.g., "products", "articles", "docs"
- **Description**: Brief description of what this collection contains

**Step 3**: Define your schema (fields):

Example for an e-commerce product collection:

| Field Name | Type | Searchable | Filterable | Sortable |
|------------|------|------------|------------|----------|
| title | String | ✅ | ❌ | ✅ |
| description | String | ✅ | ❌ | ❌ |
| price | Number | ❌ | ✅ | ✅ |
| category | String | ❌ | ✅ | ❌ |
| brand | String | ❌ | ✅ | ❌ |
| inStock | Boolean | ❌ | ✅ | ❌ |
| rating | Number | ❌ | ✅ | ✅ |

**Field Properties Explained**:

- **Searchable**: Can users search by this field? (e.g., title, description)
- **Filterable**: Can users filter by this field? (e.g., category, price range)
- **Sortable**: Can results be sorted by this field? (e.g., price, rating)

**Step 4**: Click **"Create Collection"**

### Viewing Collections

1. Go to **Collections** in the sidebar
2. You'll see all your collections with:
   - Name
   - Number of documents
   - Size
   - Last updated date

### Editing a Collection

1. Click on a collection name
2. Go to **Settings** tab
3. Update fields (⚠️ be careful, this may require reindexing)
4. Click **"Save Changes"**

### Deleting a Collection

1. Click on a collection name
2. Go to **Settings** tab
3. Scroll to bottom and click **"Delete Collection"**
4. Confirm deletion (⚠️ **Warning**: This cannot be undone!)

---

## Indexing Your Data

There are several ways to add documents to your collection:

### Method 1: Upload CSV/JSON File

**Step 1**: Prepare your data file

Example CSV:
```csv
id,title,description,price,category
1,Laptop,High-performance laptop,999.99,Electronics
2,Mouse,Wireless mouse,29.99,Electronics
3,Keyboard,Mechanical keyboard,89.99,Electronics
```

Example JSON:
```json
[
  {
    "id": "1",
    "title": "Laptop",
    "description": "High-performance laptop",
    "price": 999.99,
    "category": "Electronics"
  }
]
```

**Step 2**: Go to your collection → **Import** tab

**Step 3**: Click **"Upload File"**

**Step 4**: Select your CSV or JSON file

**Step 5**: Map fields (if needed) and click **"Start Import"**

**Step 6**: Wait for import to complete (you'll see progress bar)

### Method 2: Manual Entry

**Step 1**: Go to your collection → **Documents** tab

**Step 2**: Click **"Add Document"** button

**Step 3**: Fill in the form:
```
Title: Dell XPS 13 Laptop
Description: High-performance 13-inch laptop
Price: 999.99
Category: Electronics
Brand: Dell
In Stock: ✅ Yes
```

**Step 4**: Click **"Save Document"**

### Method 3: Using API

For developers - see [API Documentation](./API.md)

### Batch Import Status

After uploading, you can track import progress:

```
Import Status: Processing...
Progress: 523 / 1,000 documents (52%)
Successful: 520
Failed: 3
Estimated time: 2 minutes remaining
```

If any documents fail, you can download an error report to see why.

---

## Search Configuration

Customize how search works for your collection.

### Basic Search Settings

Go to Collection → **Search Settings**

#### 1. Search Behavior

**Typo Tolerance**:
- Off - Exact matches only
- Strict - 1 typo allowed
- Moderate - 2 typos allowed (recommended)
- Lenient - 3+ typos allowed

Example: With "Moderate", "laptp" will find "laptop"

**Minimum Characters**:
- Set minimum query length (default: 2)
- Prevents too-generic searches

**Results Per Page**:
- Default: 10
- Maximum: 100

#### 2. Relevance Tuning

**Field Weights**: Control how important each field is

Example:
```
Title: 10 (most important)
Description: 5
Category: 2
Brand: 3
```

This means matches in "Title" are 2x more important than "Description".

**Boost Fresh Content**:
- Enable to prioritize newer documents
- Choose decay rate (e.g., 0.5% per day)

**Boost Popular Items**:
- Boost by clicks
- Boost by conversions
- Boost by custom field (e.g., "rating")

#### 3. Filters Configuration

**Available Filters**: Choose which filters to show users

Example for e-commerce:
- ☑ Category (checkboxes)
- ☑ Price Range (slider)
- ☑ Brand (checkboxes)
- ☑ Rating (stars)
- ☑ In Stock (toggle)

**Filter Display**:
- Checkboxes - For multiple selections
- Radio Buttons - For single selection
- Slider - For ranges (price, rating)
- Toggle - For yes/no (in stock)

#### 4. Sorting Options

Enable sorting by:
- ☑ Relevance (default)
- ☑ Price: Low to High
- ☑ Price: High to Low
- ☑ Rating: High to Low
- ☑ Newest First
- ☑ Name: A to Z

### Advanced Search Features

#### Semantic Search (AI-Powered)

Enable to understand meaning, not just keywords.

Example:
- Query: "affordable laptop for students"
- Keyword search: Looks for exact words "affordable", "laptop", "students"
- Semantic search: Understands intent and finds budget-friendly laptops

**How to enable**:
1. Go to Search Settings → Advanced
2. Toggle **"Enable Semantic Search"**
3. Choose mode:
   - **Keyword Only** - Traditional search
   - **Semantic Only** - AI-powered only
   - **Hybrid** - Best of both (recommended)

#### Autocomplete

Show suggestions as users type.

**Configuration**:
- Enable/Disable autocomplete
- Number of suggestions (default: 5)
- Minimum characters to trigger (default: 2)

#### Synonyms

Add synonyms so different words return same results.

Example:
```
laptop → notebook, portable computer
mobile → smartphone, cell phone, cellphone
tv → television, telly
```

**How to add**:
1. Go to Search Settings → Synonyms
2. Click **"Add Synonym Group"**
3. Enter words separated by commas
4. Click **"Save"**

---

## Analytics & Insights

Understand how users are searching.

### Search Analytics

Go to **Analytics** → **Search**

You'll see:

#### Overview Metrics

```
┌────────────────────────────────────────────────┐
│  Total Searches:    12,543 (+15.2%)           │
│  Unique Users:       3,421 (+8.5%)            │
│  Avg Results:         15.2 (-2.1%)            │
│  Zero Results:          234 (1.9%)            │
│  Avg Latency:         45ms (-8.1%)            │
└────────────────────────────────────────────────┘
```

#### Top Queries

See what users search for most:

| Query | Searches | Avg CTR | Conversions |
|-------|----------|---------|-------------|
| laptop | 2,345 | 68% | 234 |
| headphones | 1,234 | 72% | 145 |
| mouse | 987 | 65% | 98 |

**CTR (Click-Through Rate)**: % of searches where user clicked a result

#### Failed Searches

Queries with zero results - opportunities for improvement:

| Query | Count | Suggested Action |
|-------|-------|------------------|
| "chep laptop" | 45 | Add synonym: "chep" → "cheap" |
| "gaming pc" | 32 | Add more gaming products |
| "iphone case" | 28 | Create new product category |

#### Search Trends

Graph showing search volume over time:
- Daily, Weekly, or Monthly view
- Identify peak search times
- Spot trending queries

### User Behavior

Go to **Analytics** → **Users**

#### Click Patterns

See which results users click:

```
Position 1: 45% of clicks
Position 2: 25% of clicks
Position 3: 15% of clicks
Position 4-10: 15% of clicks
```

#### Conversion Tracking

If you've set up conversion tracking:

| Query | Searches | Conversions | Rate |
|-------|----------|-------------|------|
| laptop | 2,345 | 234 | 10.0% |
| headphones | 1,234 | 145 | 11.7% |

### Performance Analytics

Go to **Analytics** → **Performance**

#### Response Times

```
P50 (Median):  32ms
P95:           89ms
P99:          156ms
```

**What this means**:
- 50% of searches are faster than 32ms
- 95% of searches are faster than 89ms

#### System Health

```
Uptime:         99.99%
Error Rate:      0.02%
Cache Hit Rate:    72%
```

### Export Reports

**Step 1**: Choose date range

**Step 2**: Select metrics to include:
- ☑ Search volume
- ☑ Top queries
- ☑ Failed searches
- ☑ Performance metrics

**Step 3**: Choose format:
- CSV (Excel-friendly)
- JSON (for developers)
- PDF (for presentations)

**Step 4**: Click **"Export Report"**

---

## API Keys Management

API keys allow your applications to connect to AACSearch.

### Creating an API Key

**Step 1**: Go to **Settings** → **API Keys**

**Step 2**: Click **"Create New API Key"**

**Step 3**: Configure the key:

```
Name: Production Website
Description: API key for main website
Environment: Production

Permissions:
☑ Search (read)
☑ Suggest (read)
☐ Index documents (write)
☐ Delete documents (write)
☐ Manage collections (admin)

Rate Limits:
Max requests per hour: 10,000
Burst limit: 200/minute
```

**Step 4**: Click **"Create Key"**

**Step 5**: Copy the key immediately!

```
aacs_sk_prod_1234567890abcdef1234567890abcdef
```

⚠️ **Important**: You won't be able to see this key again!

### Key Types

#### Production Keys (Secret)

- Prefix: `aacs_sk_prod_`
- Full access to your data
- **Never expose in frontend code!**
- Use only in backend/server code

#### Development Keys

- Prefix: `aacs_sk_dev_`
- For testing and development
- Separate data from production

#### Public Keys (Search Only)

- Prefix: `aacs_pk_`
- Read-only search access
- **Safe to use in frontend code**
- Users can see these in browser

### Managing Keys

#### View All Keys

```
┌─────────────────────────────────────────────────────────┐
│ Name                Environment    Created      Actions  │
├─────────────────────────────────────────────────────────┤
│ Production Website  Production    Jan 20      Revoke    │
│ Mobile App          Production    Jan 18      Revoke    │
│ Development Server  Development   Jan 15      Revoke    │
│ Public Search Key   Production    Jan 10      Revoke    │
└─────────────────────────────────────────────────────────┘
```

#### Revoking a Key

1. Click **"Revoke"** next to the key
2. Confirm revocation
3. Update your applications with new key

⚠️ **Warning**: Applications using this key will stop working immediately!

### Best Practices

✅ **Do**:
- Create separate keys for each application
- Use descriptive names
- Rotate keys regularly (every 90 days)
- Use environment variables to store keys
- Revoke unused keys

❌ **Don't**:
- Share keys publicly
- Commit keys to Git repositories
- Use production keys in development
- Give more permissions than needed

---

## Account Settings

### Profile Settings

Go to **Settings** → **Profile**

Update:
- Full Name
- Email Address
- Company Name
- Phone Number
- Time Zone
- Language

### Team Management

(Available on Professional and Enterprise plans)

**Add Team Member**:

**Step 1**: Go to **Settings** → **Team**

**Step 2**: Click **"Invite Member"**

**Step 3**: Enter email and choose role:

| Role | Permissions |
|------|-------------|
| **Admin** | Full access |
| **Developer** | Manage collections, API keys |
| **Analyst** | View analytics only |
| **Viewer** | Read-only access |

**Step 4**: Click **"Send Invitation"**

### Billing & Subscription

Go to **Settings** → **Billing**

#### Current Plan

```
Plan: Professional
Price: $99/month
Billing: Annual (save 20%)

Usage this month:
Searches:     45,234 / 100,000 (45%)
Documents:    12,456 / 100,000 (12%)
```

#### Upgrade Plan

1. Click **"Change Plan"**
2. Select new plan
3. Review changes
4. Click **"Confirm Upgrade"**

Changes take effect immediately.

#### Payment Method

- Add or update credit card
- View invoices
- Download receipts

#### Usage Alerts

Set alerts to avoid overages:

```
☑ Email me at 80% usage
☑ Email me at 90% usage
☑ Email me at 100% usage
```

### Notifications

Go to **Settings** → **Notifications**

Choose what you want to be notified about:

**Email Notifications**:
- ☑ System updates
- ☑ Usage alerts
- ☑ Failed imports
- ☐ Weekly analytics summary
- ☐ Marketing emails

**Slack Notifications** (if configured):
- ☑ System errors
- ☑ High error rates
- ☐ Daily summary

---

## Troubleshooting

### Common Issues

#### Issue: Search is Slow

**Symptoms**: Queries take > 500ms

**Solutions**:
1. Check your data size - too many documents?
2. Review field weights - too many searchable fields?
3. Enable caching in Search Settings
4. Contact support if issue persists

#### Issue: No Results Found

**Symptoms**: Query returns 0 results but documents exist

**Solutions**:
1. Check spelling - enable typo tolerance
2. Verify documents are indexed (go to Documents tab)
3. Check filter settings - filters may be too restrictive
4. Try broader search terms

#### Issue: Wrong Results

**Symptoms**: Irrelevant results appearing first

**Solutions**:
1. Adjust field weights (increase weight on important fields)
2. Review relevance tuning settings
3. Add synonyms for common terms
4. Enable semantic search for better understanding

#### Issue: Import Failed

**Symptoms**: Document import shows errors

**Solutions**:
1. Download error report to see specific errors
2. Common issues:
   - **Invalid field type**: Check data matches schema
   - **Missing required field**: Add missing fields
   - **Duplicate ID**: Ensure unique IDs
3. Fix data and retry import

#### Issue: API Key Not Working

**Symptoms**: "401 Unauthorized" error

**Solutions**:
1. Verify key is correct (no extra spaces)
2. Check if key was revoked
3. Ensure you're using the right environment
4. Generate new key if needed

### Getting Help

#### Documentation

- [Full Documentation](./README.md)
- [API Reference](./API.md)
- [Architecture Overview](./ARCHITECTURE.md)

#### Support Channels

**Email Support**:
- Email: support@aacsearch.com
- Response time: 24 hours (Priority support for Enterprise)

**Community Discord**:
- Join: [discord.gg/aacsearch](https://discord.gg/aacsearch)
- Get help from community and team

**Live Chat**:
- Available in dashboard (bottom right)
- Monday-Friday, 9 AM - 5 PM EST

**Status Page**:
- Check system status: [status.aacsearch.com](https://status.aacsearch.com)
- Subscribe to incident notifications

#### Reporting Bugs

1. Go to dashboard
2. Click **"Report Bug"** (bottom left)
3. Fill in:
   - What were you trying to do?
   - What happened?
   - What did you expect?
   - Screenshots (if applicable)
4. Click **"Submit"**

---

## Keyboard Shortcuts

Speed up your workflow with shortcuts:

| Shortcut | Action |
|----------|--------|
| `Ctrl + K` | Open search |
| `Ctrl + N` | Create new collection |
| `Ctrl + I` | Import documents |
| `Ctrl + ,` | Open settings |
| `?` | Show all shortcuts |

---

## Video Tutorials

Watch our video guides:

1. **Getting Started** (5 min) - [Watch](https://youtube.com/aacsearch/getting-started)
2. **Creating Collections** (3 min) - [Watch](https://youtube.com/aacsearch/collections)
3. **Importing Data** (4 min) - [Watch](https://youtube.com/aacsearch/importing)
4. **Search Configuration** (6 min) - [Watch](https://youtube.com/aacsearch/search-config)
5. **Analytics Deep Dive** (8 min) - [Watch](https://youtube.com/aacsearch/analytics)

---

## Best Practices

### Data Preparation

✅ **Clean your data before importing**
- Remove duplicates
- Fix typos
- Standardize formats

✅ **Use meaningful IDs**
- Unique and consistent
- Easy to reference

✅ **Include rich metadata**
- More fields = better filtering
- Add tags for categorization

### Search Optimization

✅ **Start simple, then optimize**
- Begin with default settings
- Adjust based on analytics
- Test changes with real queries

✅ **Monitor failed searches**
- Add synonyms for common misspellings
- Identify missing products/content
- Improve content based on intent

✅ **Use semantic search wisely**
- Great for complex queries
- Higher cost than keyword search
- Best in hybrid mode

### Performance

✅ **Batch operations**
- Import documents in batches (1,000 at a time)
- Don't index one by one

✅ **Use caching**
- Enables faster repeat queries
- Reduces API usage

✅ **Monitor usage**
- Set up alerts
- Plan upgrades before limits

---

## Next Steps

Now that you know the basics:

1. ✅ Create your first collection
2. ✅ Import some sample data
3. ✅ Try a few searches
4. ✅ Integrate with your application using our [API](./API.md)
5. ✅ Monitor analytics and optimize

**Need help?** Our support team is here for you at support@aacsearch.com

---

**Welcome to AACSearch! Happy searching! 🔍**
