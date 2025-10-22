# Drupal Module Integration

Complete guide to integrating AACSearch with Drupal CMS using the official Drupal module.

## Table of Contents

- [Overview](#overview)
- [Requirements](#requirements)
- [Installation](#installation)
- [Configuration](#configuration)
- [Content Indexing](#content-indexing)
- [Search Integration](#search-integration)
- [Customization](#customization)

## Overview

The AACSearch Drupal module provides seamless integration between Drupal and AACSearch, enabling powerful search capabilities for your Drupal site.

### Features

```
✓ Automatic content indexing
✓ Real-time updates via hooks
✓ Multi-language support (i18n)
✓ Views integration
✓ Custom entity support
✓ Faceted search
✓ Search blocks and pages
✓ REST API endpoints
✓ Drush commands
```

## Requirements

### System Requirements

```
- Drupal 9.x or 10.x
- PHP 8.0 or higher
- Composer
- AACSearch account with API key
- Drupal admin access
```

### Dependencies

The module will automatically install these dependencies via Composer:

```json
{
  "require": {
    "guzzlehttp/guzzle": "^7.0",
    "symfony/http-client": "^5.0 || ^6.0"
  }
}
```

## Installation

### Method 1: Composer (Recommended)

```bash
# Navigate to Drupal root
cd /path/to/drupal

# Require the AACSearch module
composer require drupal/aacsearch

# Enable the module
drush en aacsearch -y

# Clear cache
drush cr
```

### Method 2: Manual Installation

1. **Download Module**
   ```bash
   cd modules/contrib
   wget https://ftp.drupal.org/files/projects/aacsearch-2.0.0.tar.gz
   tar -xzf aacsearch-2.0.0.tar.gz
   ```

2. **Enable Module**
   ```
   Admin > Extend > Search
   ✓ AACSearch
   [Install]
   ```

3. **Clear Cache**
   ```bash
   drush cr
   ```

### Method 3: Drush

```bash
# Download and enable in one command
drush dl aacsearch
drush en aacsearch -y
drush cr
```

## Configuration

### Step 1: API Configuration

1. **Navigate to Settings**
   ```
   Admin > Configuration > Search and metadata > AACSearch Settings
   /admin/config/search/aacsearch
   ```

2. **Enter API Credentials**
   ```
   API Key: [your-api-key]
   Index ID: [your-index-id]
   Region: US East (or your region)
   Environment: Production
   ```

3. **Test Connection**
   ```
   Click "Test Connection"

   Expected: ✓ Connection successful
   ```

4. **Save Configuration**

### Step 2: Content Type Configuration

1. **Select Content Types to Index**
   ```
   Content Types:
   ☑ Article
   ☑ Page
   ☑ Product (if Commerce installed)
   ☐ User (usually excluded)
   ```

2. **Configure Field Mapping**
   ```
   Article:
     Title field: title
     Body field: body
     Summary field: field_summary
     Tags: field_tags
     Category: field_category
   ```

3. **Save Configuration**

### Step 3: Initial Indexing

```bash
# Via Drush
drush aacsearch:index --all

# Or specific content type
drush aacsearch:index --type=article

# Check status
drush aacsearch:status
```

## Content Indexing

### Automatic Indexing

Content is automatically indexed when:

```
✓ Node is created
✓ Node is updated
✓ Node is published/unpublished
✓ Node is deleted
✓ Translation is added/updated
```

### Manual Indexing

Via Admin UI:
```
Admin > Content > AACSearch
Click "Reindex All Content"
```

Via Drush:
```bash
# Reindex all content
drush aacsearch:reindex

# Reindex specific content type
drush aacsearch:reindex --type=article

# Reindex single node
drush aacsearch:index-node 123

# Clear index
drush aacsearch:clear-index
```

### Batch Indexing

For large sites, use batch processing:

```php
// sites/default/settings.php
$config['aacsearch.settings']['batch_size'] = 50;
$config['aacsearch.settings']['batch_interval'] = 1000; // ms
```

```bash
# Run batch indexing
drush aacsearch:batch-index --batch-size=50
```

## Search Integration

### Search Block

1. **Enable Search Block**
   ```
   Admin > Structure > Block layout
   Place block: AACSearch Search Form
   Region: Header (or your preference)
   ```

2. **Configure Block**
   ```
   Title: Search
   Placeholder: Search our site...
   Show submit button: Yes
   Enable autocomplete: Yes
   Results per page: 10
   ```

### Search Page

1. **Create Search Page**
   ```
   Admin > Structure > Pages
   Add page: Search Results
   Path: /search
   ```

2. **Add Search Results Block**
   ```
   Place block: AACSearch Results
   Configure display options
   ```

### Views Integration

Create custom search Views:

```yaml
# config/views.view.aacsearch_results.yml
id: aacsearch_results
label: 'AACSearch Results'
module: views
description: 'Display AACSearch results'
display:
  default:
    display_plugin: default
    display_options:
      query:
        type: aacsearch_query
      filters:
        search_api_fulltext:
          id: search_api_fulltext
          field: search_api_fulltext
          plugin_id: search_api_fulltext
```

## Customization

### Custom Templates

Override default templates:

```php
// themes/custom_theme/templates/aacsearch-result.html.twig
<article class="search-result">
  <h3 class="result-title">
    <a href="{{ url }}">{{ title }}</a>
  </h3>

  {% if image %}
    <div class="result-image">
      <img src="{{ image }}" alt="{{ title }}" />
    </div>
  {% endif %}

  <div class="result-body">
    {{ summary|raw }}
  </div>

  <div class="result-meta">
    <span class="type">{{ type }}</span>
    <span class="date">{{ date|date('F j, Y') }}</span>
  </div>
</article>
```

### Hook Implementation

```php
// modules/custom/mymodule/mymodule.module

/**
 * Implements hook_aacsearch_index_alter().
 */
function mymodule_aacsearch_index_alter(&$data, $entity) {
  // Add custom fields to index
  if ($entity->getEntityTypeId() === 'node') {
    $data['custom_field'] = $entity->get('field_custom')->value;
    $data['author_name'] = $entity->getOwner()->getDisplayName();
  }
}

/**
 * Implements hook_aacsearch_query_alter().
 */
function mymodule_aacsearch_query_alter(&$query, $params) {
  // Modify search query
  if (isset($params['boost_recent'])) {
    $query->addBoost('publishedDate', 2.0);
  }
}

/**
 * Implements hook_aacsearch_results_alter().
 */
function mymodule_aacsearch_results_alter(&$results, $query) {
  // Modify results
  foreach ($results as &$result) {
    $result['custom_label'] = t('Featured');
  }
}
```

### Custom Search Form

```php
// modules/custom/mymodule/src/Form/CustomSearchForm.php
namespace Drupal\mymodule\Form;

use Drupal\Core\Form\FormBase;
use Drupal\Core\Form\FormStateInterface;

class CustomSearchForm extends FormBase {

  public function getFormId() {
    return 'mymodule_custom_search_form';
  }

  public function buildForm(array $form, FormStateInterface $form_state) {
    $form['keywords'] = [
      '#type' => 'search',
      '#title' => $this->t('Search'),
      '#placeholder' => $this->t('Enter keywords...'),
    ];

    $form['category'] = [
      '#type' => 'select',
      '#title' => $this->t('Category'),
      '#options' => $this->getCategories(),
      '#empty_option' => $this->t('- All -'),
    ];

    $form['submit'] = [
      '#type' => 'submit',
      '#value' => $this->t('Search'),
    ];

    return $form;
  }

  public function submitForm(array &$form, FormStateInterface $form_state) {
    $keywords = $form_state->getValue('keywords');
    $category = $form_state->getValue('category');

    $form_state->setRedirect('mymodule.search_results', [
      'keywords' => $keywords,
      'category' => $category,
    ]);
  }

  private function getCategories() {
    $terms = \Drupal::entityTypeManager()
      ->getStorage('taxonomy_term')
      ->loadTree('category');

    $options = [];
    foreach ($terms as $term) {
      $options[$term->tid] = $term->name;
    }

    return $options;
  }
}
```

### REST API Endpoint

```php
// modules/custom/mymodule/src/Plugin/rest/resource/SearchResource.php
namespace Drupal\mymodule\Plugin\rest\resource;

use Drupal\rest\Plugin\ResourceBase;
use Drupal\rest\ResourceResponse;

/**
 * Provides a Search Resource
 *
 * @RestResource(
 *   id = "aacsearch_api",
 *   label = @Translation("AACSearch API"),
 *   uri_paths = {
 *     "canonical" = "/api/search"
 *   }
 * )
 */
class SearchResource extends ResourceBase {

  public function get() {
    $query = \Drupal::request()->query->get('q');

    $searchService = \Drupal::service('aacsearch.search');
    $results = $searchService->search($query);

    return new ResourceResponse($results);
  }
}
```

## Advanced Configuration

### Multi-Language Setup

```php
// sites/default/settings.php
$config['aacsearch.settings']['multilingual'] = TRUE;
$config['aacsearch.settings']['index_per_language'] = TRUE;
$config['aacsearch.settings']['languages'] = ['en', 'es', 'fr'];
```

### Performance Optimization

```php
// sites/default/settings.php

// Enable caching
$config['aacsearch.settings']['cache_enabled'] = TRUE;
$config['aacsearch.settings']['cache_lifetime'] = 3600; // 1 hour

// Batch settings
$config['aacsearch.settings']['batch_size'] = 100;
$config['aacsearch.settings']['use_queue'] = TRUE;

// Memory limits
$config['aacsearch.settings']['memory_limit'] = '512M';
```

### Custom Scoring

```php
// modules/custom/mymodule/mymodule.module
function mymodule_aacsearch_boost_alter(&$boosts, $entity) {
  // Boost newer content
  $created = $entity->getCreatedTime();
  $age_days = (time() - $created) / 86400;
  $boosts['recency'] = max(1, 2 - ($age_days / 365));

  // Boost promoted content
  if ($entity->isPromoted()) {
    $boosts['promoted'] = 2.0;
  }

  // Boost by view count
  $views = \Drupal::service('statistics.storage.node')
    ->fetchView($entity->id());
  $boosts['popularity'] = 1 + log10($views->getTotalCount() + 1);
}
```

## Troubleshooting

### Module Not Appearing

```bash
# Clear cache
drush cr

# Verify module exists
ls -la modules/contrib/aacsearch

# Check module status
drush pm:list | grep aacsearch
```

### Indexing Not Working

```bash
# Check cron
drush cron

# Check queue
drush queue:list
drush queue:run aacsearch_indexing

# Check logs
drush watchdog:show --type=aacsearch
```

### Connection Issues

```php
// Test connection
drush aacsearch:test-connection

// Check error logs
tail -f sites/default/files/logs/aacsearch.log
```

## Drush Commands Reference

```bash
# Index operations
drush aacsearch:index              # Index all content
drush aacsearch:index --type=TYPE  # Index specific type
drush aacsearch:reindex            # Reindex everything
drush aacsearch:clear              # Clear index

# Status and info
drush aacsearch:status             # Show index status
drush aacsearch:info               # Show configuration
drush aacsearch:test               # Test API connection

# Queue management
drush aacsearch:process-queue      # Process indexing queue
drush aacsearch:clear-queue        # Clear indexing queue

# Maintenance
drush aacsearch:optimize           # Optimize index
drush aacsearch:validate           # Validate configuration
```

## Best Practices

1. **Use Drush for Large Sites**
   - Run indexing via command line
   - Use batch processing
   - Schedule with cron

2. **Enable Caching**
   - Cache search results
   - Use Drupal's cache API
   - Configure cache lifetimes

3. **Optimize Index**
   - Index only published content
   - Exclude unnecessary fields
   - Use appropriate field types

4. **Monitor Performance**
   - Check indexing queue regularly
   - Monitor API usage
   - Review error logs

5. **Security**
   - Protect API keys
   - Use environment variables
   - Implement access controls

## Resources

- [Drupal.org Module Page](https://drupal.org/project/aacsearch)
- [Module Documentation](https://drupal.org/docs/aacsearch)
- [AACSearch API Reference](../../api/rest/)
- [Drupal Search API](https://drupal.org/docs/search-api)
- [Community Support](https://community.aacsearch.com/drupal)

## Support

- [Issue Queue](https://drupal.org/project/issues/aacsearch)
- [Email Support](mailto:support@aacsearch.com)
- [Drupal Slack](https://drupal.slack.com) #aacsearch channel
