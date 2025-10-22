# WordPress Configuration Guide

Complete guide to configuring the AACSearch plugin for WordPress, including API setup, indexing settings, and widget configuration.

## Table of Contents

- [Initial Setup](#initial-setup)
- [API Configuration](#api-configuration)
- [Indexing Settings](#indexing-settings)
- [Search Settings](#search-settings)
- [Widget Configuration](#widget-configuration)
- [Advanced Settings](#advanced-settings)

## Initial Setup

### Accessing Settings

Navigate to the AACSearch settings:

```
WordPress Admin > Settings > AACSearch
or
WordPress Admin > AACSearch > Settings
```

### Configuration Dashboard

The main settings page is organized into tabs:

```
├── API Settings
├── Content Indexing
├── Search Configuration
├── Widget & UI
├── Performance
└── Advanced
```

## API Configuration

### Step 1: Get Your API Key

1. **Sign up for AACSearch**
   - Visit [https://dashboard.aacsearch.com](https://dashboard.aacsearch.com)
   - Create an account or log in
   - Navigate to **API Keys** section

2. **Generate New API Key**
   ```
   Click "Create New API Key"
   Name: WordPress - YourSite.com
   Permissions:
     ✓ Read
     ✓ Write
     ✓ Index
   Environment: Production
   ```

3. **Copy API Key**
   ```
   Save your API key securely
   Format: aac_live_xxxxxxxxxxxxxxxxxxxxxxxxxx
   ```

### Step 2: Configure API Settings

1. **Navigate to API Settings Tab**
   ```
   Settings > AACSearch > API Settings
   ```

2. **Enter API Credentials**
   ```
   API Key: [paste your key]
   Index ID: [auto-generated or custom]
   Region: us-east-1 (or your preferred region)
   Environment: Production
   ```

3. **Validate Connection**
   ```
   Click "Test Connection"

   Expected Response:
   ✓ Connection Successful
   ✓ API Key Valid
   ✓ Index Accessible
   ✓ Rate Limit: 1000/hour
   ```

### API Configuration Options

```php
// Basic Configuration
[API Key]             Required
[Index ID]            Auto-generated or custom
[Region]              us-east-1, eu-west-1, ap-south-1
[Timeout]             30 seconds (default)
[Retry Attempts]      3 (default)

// Security
[Enable SSL]          ✓ Always enabled
[API Version]         v2 (latest)
[Authentication]      Bearer token (automatic)
```

### Environment-Specific Configuration

For staging/development sites:

```php
// Add to wp-config.php for environment-specific keys
define('AACSEARCH_API_KEY', getenv('AACSEARCH_API_KEY'));
define('AACSEARCH_ENV', 'development'); // or 'staging', 'production'

// Different keys per environment
if (WP_ENV === 'production') {
    define('AACSEARCH_API_KEY', 'aac_live_prod_xxxxx');
} else {
    define('AACSEARCH_API_KEY', 'aac_test_dev_xxxxx');
}
```

## Indexing Settings

### Content Types to Index

Select which WordPress content types to include in search:

```
Content Types:
☑ Posts
☑ Pages
☑ Custom Post Types
  ☑ Products (WooCommerce)
  ☑ Portfolio Items
  ☐ Private Pages
☑ Media (Attachments)
☐ Comments
☑ Authors
☑ Tags & Categories
```

### Post Type Configuration

Configure each post type individually:

```
Posts:
  Status: ☑ Enabled
  Sync: Real-time
  Fields:
    ☑ Title
    ☑ Content
    ☑ Excerpt
    ☑ Categories
    ☑ Tags
    ☑ Author
    ☑ Featured Image
    ☑ Custom Fields
  Filters:
    Post Status: Published, Future
    Exclude: IDs: 1,2,3
```

### Custom Post Type Setup

Example for WooCommerce products:

```
Product (WooCommerce):
  Status: ☑ Enabled
  Priority: High

  Fields to Index:
    ☑ Product Name
    ☑ Description
    ☑ Short Description
    ☑ SKU
    ☑ Price
    ☑ Categories
    ☑ Tags
    ☑ Attributes
    ☑ Product Images

  Custom Fields:
    ☑ _price
    ☑ _stock_status
    ☑ _product_attributes

  Taxonomy:
    ☑ product_cat
    ☑ product_tag
    ☑ product_brand
```

### Indexing Schedule

Configure when and how content is indexed:

```
Sync Method:
○ Real-time (Recommended)
  - Index immediately on save/publish
  - Ideal for: Frequently updated sites

○ Scheduled Batches
  - Index in bulk at intervals
  - Schedule: Every 1 hour
  - Ideal for: Large sites

○ Manual Only
  - Index on demand
  - No automatic syncing

Queue Settings:
  Batch Size: 50 items
  Processing Interval: 1 minute
  Max Retries: 3
  Error Handling: Log and continue
```

### Initial Index

Perform the first complete indexing:

```
1. Navigate to: AACSearch > Indexing

2. Click "Start Full Index"

3. Monitor Progress:
   ┌─────────────────────────────────┐
   │ Indexing Progress               │
   │                                 │
   │ Posts:      523/523  ✓          │
   │ Pages:       42/42   ✓          │
   │ Products:   156/156  ✓          │
   │ Media:      892/892  ✓          │
   │                                 │
   │ Total: 1,613 items indexed      │
   │ Time: 2m 34s                    │
   │ Status: Completed               │
   └─────────────────────────────────┘

4. Verify in Dashboard:
   - Check index count in AACSearch dashboard
   - Test search functionality
```

### Indexing Options

```
Performance Options:
☑ Use background processing
☑ Index during low traffic hours
☐ Limit indexing rate (items/min): 100
☑ Skip unchanged content
☑ Compress data before sending

Content Options:
☑ Strip HTML tags
☑ Remove shortcodes
☐ Include HTML in content
☑ Index custom fields
☑ Index ACF fields
☑ Index metadata

Media Options:
☑ Index image alt text
☑ Index image captions
☑ Extract text from PDFs
☐ Index video transcripts
Max file size: 10 MB
```

## Search Settings

### Search Behavior

Configure how search works:

```
Search Type:
☑ Instant Search (as-you-type)
☐ Traditional Search (submit button)

Minimum Query Length: 3 characters
Search Delay: 300ms (debounce)

Results:
  Results per page: 10
  Max results: 100
  Show excerpts: ✓
  Excerpt length: 200 characters
  Highlight matches: ✓
```

### Search Filters

```
Filters:
☑ Post Type Filter
  ☑ Posts
  ☑ Pages
  ☑ Products

☑ Date Range Filter
  Presets:
    - Last 24 hours
    - Last week
    - Last month
    - Last year
    - Custom range

☑ Category Filter
  Display as: Dropdown / Checkboxes

☑ Tag Filter
  Display as: Tag cloud / List

☑ Author Filter
☑ Custom Taxonomy Filters
```

### Ranking & Relevance

```
Relevance Settings:
  Title Weight: 10
  Content Weight: 5
  Excerpt Weight: 3
  Tags Weight: 2
  Categories Weight: 2

Boosting:
☑ Boost recent content
  Decay: Linear / Exponential
  Period: 30 days

☑ Boost popular content
  Metric: Views / Comments
  Weight: 1.5x

☑ Boost specific post types
  Products: 2x
  Pages: 1x
  Posts: 1x

Penalties:
☐ Penalize old content
☐ Penalize low-quality content
```

### Search Synonyms

```
Synonym Groups:
  buy, purchase, order
  phone, mobile, cell, smartphone
  fast, quick, rapid, speedy

Add Synonym Group:
  Term 1: [input]
  Term 2: [input]
  Term 3: [input]
  [+ Add more]
```

## Widget Configuration

### Search Bar Widget

Add search functionality anywhere:

```
Location Options:
1. Header
2. Sidebar
3. Footer
4. Shortcode
5. Gutenberg Block
```

### Method 1: WordPress Widget

```
1. Go to: Appearance > Widgets

2. Add "AACSearch Widget"

3. Configure:
   Title: Search Our Site
   Placeholder: Search products...
   Show button: ✓
   Button text: Search
   Show filters: ✓
   Show results count: ✓
   Style: Default / Custom

4. Assign to widget area:
   - Header
   - Sidebar
   - Footer
```

### Method 2: Gutenberg Block

```
1. Edit page/post

2. Add block: /aacsearch

3. Block settings:
   Layout: Inline / Overlay / Modal
   Width: Full / Auto
   Alignment: Left / Center / Right

4. Appearance:
   Show icon: ✓
   Show label: Search
   Border radius: 4px
   Primary color: #0073aa
```

### Method 3: Shortcode

Place search anywhere with shortcodes:

```html
<!-- Basic search -->
[aacsearch]

<!-- With custom parameters -->
[aacsearch
  placeholder="Search our documentation..."
  button="Search"
  filters="true"
  results_count="10"
  style="minimal"]

<!-- Inline search -->
[aacsearch layout="inline" width="400px"]

<!-- Modal search (trigger button) -->
[aacsearch layout="modal" trigger_text="Open Search"]

<!-- Search results page -->
[aacsearch_results]
```

### Method 4: Theme Integration

Add directly to theme files:

```php
<!-- In header.php or any template file -->
<?php if (function_exists('aacsearch_form')) : ?>
  <?php aacsearch_form(array(
    'placeholder' => 'Search...',
    'show_button' => true,
    'filters' => true,
    'instant' => true
  )); ?>
<?php endif; ?>
```

### Search Results Page

Create a dedicated search results page:

```
1. Create new page: "Search Results"

2. Add shortcode:
   [aacsearch_results]

3. Set as search results page:
   Settings > AACSearch > Search Settings
   Results Page: [dropdown: Search Results]

4. Customize results template:
   - Edit results per page
   - Configure result layout
   - Add/remove result elements
```

### Autocomplete Configuration

```
Autocomplete Settings:
☑ Enable suggestions
  Max suggestions: 5

Suggestion Types:
  ☑ Recent searches
  ☑ Popular searches
  ☑ Content suggestions
  ☑ Category suggestions

Suggestion Format:
  [Icon] Title
         Excerpt...
         Category • Date

Group by:
  ○ Relevance
  ○ Content type
  ○ Category
```

## Advanced Settings

### Caching

```
Cache Settings:
☑ Enable search cache
  Duration: 1 hour
  Cache method: Database / Redis / Memcached

☑ Cache search results
☑ Cache facets
☑ Cache autocomplete
☐ Cache API responses

Clear cache:
  [Clear All Cache] [Clear Expired]
```

### Custom Fields & Meta

```
Custom Fields to Index:
  Field Name          Index    Search   Display
  _price              ☑        ☑        ☑
  _stock_status       ☑        ☑        ☐
  custom_rating       ☑        ☑        ☑
  location            ☑        ☑        ☑

[+ Add Custom Field]

ACF Integration:
☑ Auto-detect ACF fields
☑ Index all ACF fields
☐ Index specific ACF field groups:
  - Product Details
  - Location Info
```

### Multilingual Support

```
Language Settings:
Plugin: WPML / Polylang / TranslatePress

☑ Enable multilingual search
☑ Index all languages
☑ Separate index per language
☑ Search current language only
☐ Search all languages

Language-specific settings:
  English:  Index ID: aac_en_xxxxx
  Spanish:  Index ID: aac_es_xxxxx
  French:   Index ID: aac_fr_xxxxx
```

### Webhooks & Events

```
Webhook Configuration:
☑ Send webhooks on content change

Events:
  ☑ Post published
  ☑ Post updated
  ☑ Post deleted
  ☑ Post status changed
  ☑ Taxonomy updated

Webhook URL: https://api.aacsearch.com/webhook
Secret: [auto-generated]

Logging:
☑ Log webhook events
☑ Log failed requests
  Retention: 7 days
```

### Performance Optimization

```
Optimization Options:
☑ Lazy load results
☑ Infinite scroll
☑ Prefetch popular queries
☑ Compress API requests
☑ Use CDN for assets

Database:
☑ Optimize tables weekly
☑ Clean old logs (30 days)
☐ Store results locally

Resource Limits:
  Max memory: 256M
  Max execution time: 300s
  Max concurrent requests: 5
```

### Debugging & Logging

```
Debug Settings:
☑ Enable debug mode
☑ Log API requests
☑ Log indexing operations
☑ Log search queries
☐ Verbose logging

Log Level:
  ○ Error only
  ○ Warning
  ● Info
  ○ Debug

Log Storage:
  Location: /wp-content/uploads/aacsearch/logs/
  Max size: 50 MB
  Rotation: Daily

View Logs: [Open Log Viewer]
```

## Configuration Best Practices

### For Small Sites (< 1,000 pages)

```
- Real-time indexing
- Index all content types
- Enable all features
- No caching needed
- Instant search enabled
```

### For Medium Sites (1,000 - 10,000 pages)

```
- Real-time indexing
- Selective content types
- Enable caching (1 hour)
- Batch size: 50
- Optimize database monthly
```

### For Large Sites (> 10,000 pages)

```
- Scheduled batch indexing
- Essential content types only
- Aggressive caching (6 hours)
- Batch size: 100
- Background processing
- Consider CDN
```

## Configuration Validation

After configuration, validate your setup:

```
Settings > AACSearch > System Check

Configuration Status:
✓ API Key: Valid
✓ Connection: Stable
✓ Index: Accessible
✓ Webhooks: Configured
✓ Content Types: 4 active
✓ Indexed Items: 1,523
✓ Last Sync: 2 minutes ago
✓ Cache: Working
✓ Debug: Disabled (production)

[Run Full Diagnostic]
```

## Next Steps

After configuration:

1. [Customize appearance and behavior](./customization.md)
2. [Test search functionality](./troubleshooting.md#testing)
3. [Monitor performance](./troubleshooting.md#performance)
4. [Set up analytics tracking](./customization.md#analytics)

## Support

Need help with configuration?

- [Troubleshooting Guide](./troubleshooting.md)
- [Video Tutorials](https://youtube.com/c/aacsearch)
- [Community Forum](https://community.aacsearch.com)
- [Contact Support](mailto:support@aacsearch.com)
