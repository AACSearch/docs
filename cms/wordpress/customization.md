# WordPress Customization Guide

Complete guide to customizing the AACSearch plugin appearance, behavior, and functionality using theme integration, hooks, filters, and shortcodes.

## Table of Contents

- [Theme Integration](#theme-integration)
- [Styling & Appearance](#styling--appearance)
- [Hooks & Actions](#hooks--actions)
- [Filters](#filters)
- [Shortcodes](#shortcodes)
- [JavaScript API](#javascript-api)
- [Custom Templates](#custom-templates)

## Theme Integration

### Adding Search to Theme Templates

#### Header Integration

Add search to your theme's header:

```php
<!-- header.php -->
<header class="site-header">
  <div class="container">
    <div class="logo">
      <a href="<?php echo home_url(); ?>">
        <?php bloginfo('name'); ?>
      </a>
    </div>

    <!-- AACSearch Integration -->
    <div class="header-search">
      <?php
      if (function_exists('aacsearch_form')) {
        aacsearch_form(array(
          'placeholder' => __('Search...', 'your-theme'),
          'show_button' => true,
          'instant' => true,
          'style' => 'header'
        ));
      }
      ?>
    </div>

    <nav class="main-nav">
      <?php wp_nav_menu(); ?>
    </nav>
  </div>
</header>
```

#### Sidebar Widget Area

```php
<!-- sidebar.php -->
<aside class="sidebar">
  <?php if (is_active_sidebar('sidebar-1')) : ?>
    <?php dynamic_sidebar('sidebar-1'); ?>
  <?php endif; ?>

  <!-- Dedicated search widget -->
  <div class="sidebar-search">
    <?php
    aacsearch_form(array(
      'layout' => 'vertical',
      'show_filters' => true,
      'filters' => array('post_type', 'category', 'date')
    ));
    ?>
  </div>
</aside>
```

#### Search Results Template

Create custom search results page:

```php
<!-- searchform.php - Replace default WordPress search -->
<form role="search" method="get" class="search-form" action="<?php echo home_url('/'); ?>">
  <?php
  // Use AACSearch instead of default WordPress search
  if (function_exists('aacsearch_render_form')) {
    aacsearch_render_form();
  } else {
    // Fallback to default WordPress search
    ?>
    <input type="search" class="search-field" placeholder="<?php echo esc_attr_x('Search...', 'placeholder', 'your-theme'); ?>" value="<?php echo get_search_query(); ?>" name="s" />
    <button type="submit" class="search-submit"><?php echo esc_html_x('Search', 'submit button', 'your-theme'); ?></button>
    <?php
  }
  ?>
</form>
```

#### Modal Search Trigger

Add a modal search trigger button:

```php
<!-- header.php or navigation -->
<button id="search-modal-trigger" class="search-trigger">
  <svg class="icon-search"><!-- Search icon --></svg>
  <span><?php _e('Search', 'your-theme'); ?></span>
</button>

<?php
// Render modal search
add_action('wp_footer', function() {
  if (function_exists('aacsearch_modal')) {
    aacsearch_modal(array(
      'trigger' => '#search-modal-trigger',
      'overlay' => true,
      'animation' => 'fade'
    ));
  }
});
?>
```

## Styling & Appearance

### Custom CSS

Add custom styles to match your theme:

```css
/* Add to your theme's style.css or custom CSS */

/* Search Form Styling */
.aacsearch-form {
  position: relative;
  width: 100%;
  max-width: 600px;
}

.aacsearch-input {
  width: 100%;
  padding: 12px 48px 12px 16px;
  font-size: 16px;
  border: 2px solid #ddd;
  border-radius: 24px;
  transition: all 0.3s ease;
}

.aacsearch-input:focus {
  border-color: #0073aa;
  outline: none;
  box-shadow: 0 0 0 3px rgba(0, 115, 170, 0.1);
}

.aacsearch-button {
  position: absolute;
  right: 8px;
  top: 50%;
  transform: translateY(-50%);
  background: #0073aa;
  border: none;
  border-radius: 50%;
  width: 36px;
  height: 36px;
  cursor: pointer;
  transition: background 0.3s ease;
}

.aacsearch-button:hover {
  background: #005a87;
}

/* Autocomplete Dropdown */
.aacsearch-autocomplete {
  position: absolute;
  top: 100%;
  left: 0;
  right: 0;
  margin-top: 8px;
  background: white;
  border: 1px solid #ddd;
  border-radius: 8px;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.15);
  max-height: 400px;
  overflow-y: auto;
  z-index: 1000;
}

.aacsearch-suggestion {
  padding: 12px 16px;
  border-bottom: 1px solid #f0f0f0;
  cursor: pointer;
  transition: background 0.2s ease;
}

.aacsearch-suggestion:hover,
.aacsearch-suggestion.active {
  background: #f5f5f5;
}

.aacsearch-suggestion-title {
  font-weight: 600;
  color: #333;
  margin-bottom: 4px;
}

.aacsearch-suggestion-excerpt {
  font-size: 14px;
  color: #666;
  line-height: 1.4;
}

.aacsearch-suggestion-meta {
  font-size: 12px;
  color: #999;
  margin-top: 4px;
}

/* Search Results */
.aacsearch-results {
  margin: 20px 0;
}

.aacsearch-result-item {
  padding: 20px;
  border-bottom: 1px solid #eee;
  transition: background 0.2s ease;
}

.aacsearch-result-item:hover {
  background: #f9f9f9;
}

.aacsearch-result-title {
  font-size: 20px;
  font-weight: 600;
  margin-bottom: 8px;
}

.aacsearch-result-title a {
  color: #0073aa;
  text-decoration: none;
}

.aacsearch-result-title a:hover {
  text-decoration: underline;
}

.aacsearch-result-excerpt {
  color: #666;
  line-height: 1.6;
  margin-bottom: 8px;
}

.aacsearch-result-excerpt mark {
  background: #fffbcc;
  padding: 2px 4px;
  border-radius: 2px;
  font-weight: 600;
}

.aacsearch-result-meta {
  font-size: 14px;
  color: #999;
}

/* Filters Sidebar */
.aacsearch-filters {
  background: #f9f9f9;
  padding: 20px;
  border-radius: 8px;
}

.aacsearch-filter-group {
  margin-bottom: 20px;
}

.aacsearch-filter-title {
  font-weight: 600;
  margin-bottom: 12px;
  color: #333;
}

.aacsearch-filter-option {
  margin-bottom: 8px;
}

.aacsearch-filter-option label {
  display: flex;
  align-items: center;
  cursor: pointer;
}

.aacsearch-filter-option input[type="checkbox"] {
  margin-right: 8px;
}

/* Loading State */
.aacsearch-loading {
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 40px;
  color: #666;
}

.aacsearch-spinner {
  border: 3px solid #f3f3f3;
  border-top: 3px solid #0073aa;
  border-radius: 50%;
  width: 40px;
  height: 40px;
  animation: spin 1s linear infinite;
}

@keyframes spin {
  0% { transform: rotate(0deg); }
  100% { transform: rotate(360deg); }
}

/* Modal Styles */
.aacsearch-modal {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  z-index: 9999;
  display: none;
}

.aacsearch-modal.active {
  display: flex;
  align-items: flex-start;
  justify-content: center;
  padding-top: 10vh;
}

.aacsearch-modal-overlay {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(0, 0, 0, 0.7);
  backdrop-filter: blur(4px);
}

.aacsearch-modal-content {
  position: relative;
  width: 90%;
  max-width: 800px;
  background: white;
  border-radius: 12px;
  padding: 24px;
  box-shadow: 0 20px 60px rgba(0, 0, 0, 0.3);
}

.aacsearch-modal-close {
  position: absolute;
  top: 16px;
  right: 16px;
  background: none;
  border: none;
  font-size: 24px;
  cursor: pointer;
  color: #999;
  transition: color 0.2s ease;
}

.aacsearch-modal-close:hover {
  color: #333;
}

/* Responsive Design */
@media (max-width: 768px) {
  .aacsearch-form {
    max-width: 100%;
  }

  .aacsearch-input {
    font-size: 16px; /* Prevents zoom on iOS */
    padding: 10px 40px 10px 12px;
  }

  .aacsearch-button {
    width: 32px;
    height: 32px;
  }

  .aacsearch-modal-content {
    width: 95%;
    padding: 16px;
  }

  .aacsearch-filters {
    margin-top: 20px;
  }
}
```

### Enqueue Custom Styles

```php
// functions.php
function theme_aacsearch_styles() {
  // Dequeue default styles if you want full control
  wp_dequeue_style('aacsearch-frontend');

  // Enqueue your custom styles
  wp_enqueue_style(
    'theme-aacsearch-custom',
    get_stylesheet_directory_uri() . '/css/aacsearch-custom.css',
    array(),
    '1.0.0'
  );
}
add_action('wp_enqueue_scripts', 'theme_aacsearch_styles', 20);
```

### Color Scheme Customization

```php
// functions.php - Add customizer options
function aacsearch_customizer_settings($wp_customize) {
  // Add section
  $wp_customize->add_section('aacsearch_colors', array(
    'title' => __('AACSearch Colors', 'your-theme'),
    'priority' => 30,
  ));

  // Primary color
  $wp_customize->add_setting('aacsearch_primary_color', array(
    'default' => '#0073aa',
    'sanitize_callback' => 'sanitize_hex_color',
  ));

  $wp_customize->add_control(new WP_Customize_Color_Control($wp_customize, 'aacsearch_primary_color', array(
    'label' => __('Primary Color', 'your-theme'),
    'section' => 'aacsearch_colors',
    'settings' => 'aacsearch_primary_color',
  )));

  // Add more color controls...
}
add_action('customize_register', 'aacsearch_customizer_settings');

// Output custom CSS
function aacsearch_custom_colors() {
  $primary = get_theme_mod('aacsearch_primary_color', '#0073aa');
  ?>
  <style type="text/css">
    .aacsearch-button,
    .aacsearch-result-title a {
      color: <?php echo esc_attr($primary); ?>;
    }
    .aacsearch-button {
      background: <?php echo esc_attr($primary); ?>;
    }
  </style>
  <?php
}
add_action('wp_head', 'aacsearch_custom_colors');
```

## Hooks & Actions

### Available Action Hooks

```php
// Before search form renders
add_action('aacsearch_before_form', 'custom_before_search');
function custom_before_search() {
  echo '<div class="search-header">Find what you need</div>';
}

// After search form renders
add_action('aacsearch_after_form', 'custom_after_search');
function custom_after_search() {
  echo '<div class="search-footer">Popular: Products, Support, Blog</div>';
}

// Before indexing starts
add_action('aacsearch_before_index', 'custom_before_index', 10, 2);
function custom_before_index($post_type, $total_items) {
  error_log("Starting to index {$total_items} {$post_type} items");
}

// After indexing completes
add_action('aacsearch_after_index', 'custom_after_index', 10, 2);
function custom_after_index($post_type, $indexed_count) {
  // Send notification
  wp_mail(
    get_option('admin_email'),
    'Indexing Complete',
    "Successfully indexed {$indexed_count} {$post_type} items"
  );
}

// When a post is indexed
add_action('aacsearch_post_indexed', 'custom_post_indexed', 10, 2);
function custom_post_indexed($post_id, $index_data) {
  // Track indexing in analytics
  update_post_meta($post_id, '_last_indexed', current_time('timestamp'));
}

// Before search query executes
add_action('aacsearch_before_search', 'custom_before_search_query', 10, 1);
function custom_before_search_query($query_args) {
  // Log search queries
  error_log('Search query: ' . $query_args['query']);
}

// After search results returned
add_action('aacsearch_after_search', 'custom_after_search_results', 10, 2);
function custom_after_search_results($results, $query) {
  // Track search analytics
  if (function_exists('custom_track_search')) {
    custom_track_search($query, count($results));
  }
}

// When plugin is activated
add_action('aacsearch_activated', 'custom_plugin_activation');
function custom_plugin_activation() {
  // Custom activation logic
  update_option('aacsearch_activation_time', time());
}

// When settings are saved
add_action('aacsearch_settings_saved', 'custom_settings_updated', 10, 1);
function custom_settings_updated($settings) {
  // Clear custom caches when settings change
  wp_cache_flush();
}
```

### Indexing Hooks

```php
// Modify post before indexing
add_action('aacsearch_before_post_index', 'modify_post_before_index', 10, 2);
function modify_post_before_index($post_id, &$data) {
  // Add custom data
  $data['custom_field'] = get_post_meta($post_id, 'special_field', true);

  // Add calculated values
  $data['reading_time'] = calculate_reading_time($data['content']);

  // Add related posts
  $data['related'] = get_related_posts($post_id);
}

// Skip certain posts from indexing
add_action('aacsearch_should_index_post', 'filter_indexable_posts', 10, 2);
function filter_indexable_posts($should_index, $post_id) {
  // Don't index posts with specific meta
  if (get_post_meta($post_id, '_exclude_from_search', true)) {
    return false;
  }

  // Don't index posts in certain categories
  $exclude_cats = array(5, 12, 23); // Category IDs to exclude
  if (in_category($exclude_cats, $post_id)) {
    return false;
  }

  return $should_index;
}
```

## Filters

### Content Filters

```php
// Modify search query
add_filter('aacsearch_query', 'modify_search_query', 10, 1);
function modify_search_query($query) {
  // Add default filters
  if (!isset($query['filters'])) {
    $query['filters'] = array();
  }

  // Only show published posts
  $query['filters']['post_status'] = 'publish';

  // Exclude certain categories
  $query['filters']['exclude_categories'] = array(5, 12);

  return $query;
}

// Modify search results
add_filter('aacsearch_results', 'modify_search_results', 10, 2);
function modify_search_results($results, $query) {
  foreach ($results as &$result) {
    // Add custom data to each result
    $post_id = $result['id'];
    $result['custom_thumbnail'] = get_custom_thumbnail($post_id);
    $result['view_count'] = get_view_count($post_id);
    $result['rating'] = get_post_rating($post_id);
  }

  return $results;
}

// Modify result HTML
add_filter('aacsearch_result_html', 'custom_result_template', 10, 2);
function custom_result_template($html, $result) {
  $custom_html = '<div class="custom-search-result">';
  $custom_html .= '<h3><a href="' . esc_url($result['url']) . '">' . esc_html($result['title']) . '</a></h3>';
  $custom_html .= '<div class="meta">';
  $custom_html .= '<span class="date">' . date('M j, Y', strtotime($result['date'])) . '</span>';
  $custom_html .= '<span class="type">' . esc_html($result['type']) . '</span>';
  $custom_html .= '</div>';
  $custom_html .= '<p>' . esc_html($result['excerpt']) . '</p>';

  if (isset($result['rating'])) {
    $custom_html .= '<div class="rating">' . render_stars($result['rating']) . '</div>';
  }

  $custom_html .= '</div>';

  return $custom_html;
}

// Modify indexed data
add_filter('aacsearch_index_data', 'modify_index_data', 10, 2);
function modify_index_data($data, $post_id) {
  // Add custom fields
  $data['author_name'] = get_the_author_meta('display_name', $data['author_id']);
  $data['categories_names'] = array_map(function($cat) {
    return get_cat_name($cat);
  }, $data['categories']);

  // Add ACF fields
  if (function_exists('get_field')) {
    $data['acf_location'] = get_field('location', $post_id);
    $data['acf_price'] = get_field('price', $post_id);
  }

  // Add WooCommerce data
  if (class_exists('WooCommerce') && $data['post_type'] === 'product') {
    $product = wc_get_product($post_id);
    $data['price'] = $product->get_price();
    $data['sku'] = $product->get_sku();
    $data['stock_status'] = $product->get_stock_status();
  }

  return $data;
}

// Modify autocomplete suggestions
add_filter('aacsearch_autocomplete_suggestions', 'custom_suggestions', 10, 2);
function custom_suggestions($suggestions, $query) {
  // Add popular searches
  if (strlen($query) < 3) {
    $popular = get_option('aacsearch_popular_queries', array());
    return array_merge($popular, $suggestions);
  }

  // Limit suggestions
  return array_slice($suggestions, 0, 5);
}

// Modify form attributes
add_filter('aacsearch_form_attrs', 'custom_form_attributes', 10, 1);
function custom_form_attributes($attrs) {
  $attrs['data-analytics'] = 'true';
  $attrs['data-tracking-id'] = 'search-header';
  return $attrs;
}

// Modify search placeholder
add_filter('aacsearch_placeholder', 'custom_placeholder', 10, 1);
function custom_placeholder($placeholder) {
  // Different placeholder based on page
  if (is_page('shop') || is_post_type_archive('product')) {
    return __('Search products...', 'your-theme');
  } elseif (is_page('support')) {
    return __('Search documentation...', 'your-theme');
  }
  return $placeholder;
}
```

### Results Filtering

```php
// Filter results by user role
add_filter('aacsearch_results', 'filter_results_by_role', 10, 2);
function filter_results_by_role($results, $query) {
  $user = wp_get_current_user();

  // Remove premium content for non-subscribers
  if (!in_array('subscriber', $user->roles) && !in_array('administrator', $user->roles)) {
    $results = array_filter($results, function($result) {
      return !isset($result['is_premium']) || !$result['is_premium'];
    });
  }

  return $results;
}

// Boost certain content
add_filter('aacsearch_result_score', 'boost_popular_content', 10, 2);
function boost_popular_content($score, $post_id) {
  $views = get_post_meta($post_id, 'views', true);

  // Boost score based on views
  if ($views > 1000) {
    $score *= 1.5;
  } elseif ($views > 500) {
    $score *= 1.2;
  }

  return $score;
}
```

## Shortcodes

### Basic Shortcodes

```php
// [aacsearch] - Basic search form
[aacsearch]

// [aacsearch] with parameters
[aacsearch
  placeholder="Search our site..."
  button_text="Search"
  show_button="true"
  instant="true"
  filters="true"
  style="minimal"]

// [aacsearch_results] - Results page
[aacsearch_results
  per_page="10"
  show_filters="true"
  layout="grid"]

// [aacsearch_modal] - Modal search
[aacsearch_modal
  trigger_text="Open Search"
  trigger_icon="search"]

// [aacsearch_autocomplete] - Standalone autocomplete
[aacsearch_autocomplete
  max_suggestions="5"
  show_recent="true"]
```

### Advanced Shortcode Usage

```php
// Category-specific search
[aacsearch filter_category="products"]

// Post type filter
[aacsearch post_types="post,page,product"]

// Custom styling
[aacsearch
  class="custom-search-form"
  input_class="custom-input"
  button_class="custom-button"]

// With default query
[aacsearch default_query="best sellers"]

// Scoped search (only current category)
[aacsearch scope="current_category"]
```

### Creating Custom Shortcodes

```php
// Custom search shortcode with preset filters
function custom_product_search_shortcode($atts) {
  $atts = shortcode_atts(array(
    'category' => '',
    'price_range' => '',
  ), $atts);

  return aacsearch_form(array(
    'post_types' => array('product'),
    'filters' => array(
      'category' => $atts['category'],
      'meta' => array(
        'price' => array(
          'min' => 0,
          'max' => $atts['price_range']
        )
      )
    ),
    'placeholder' => 'Search products...'
  ), false); // false = return instead of echo
}
add_shortcode('product_search', 'custom_product_search_shortcode');

// Usage: [product_search category="electronics" price_range="500"]
```

## JavaScript API

### Client-Side Customization

```javascript
// Access AACSearch JavaScript API
jQuery(document).ready(function($) {
  var aacSearch = window.AACSearch;

  // Initialize with custom options
  aacSearch.init({
    apiKey: 'your-api-key',
    indexId: 'your-index-id',
    instant: true,
    debounce: 300,
    minChars: 3,
    maxResults: 10,
    highlightMatches: true
  });

  // Listen to search events
  aacSearch.on('search:start', function(query) {
    console.log('Search started:', query);
    // Show loading indicator
    $('.search-loading').show();
  });

  aacSearch.on('search:complete', function(results, query) {
    console.log('Search completed:', results.length, 'results');
    $('.search-loading').hide();
  });

  aacSearch.on('search:error', function(error) {
    console.error('Search error:', error);
    alert('Search failed. Please try again.');
  });

  // Programmatic search
  $('#custom-search-trigger').click(function() {
    var query = $('#custom-search-input').val();
    aacSearch.search(query, {
      filters: {
        post_type: 'product',
        category: 'electronics'
      },
      callback: function(results) {
        renderCustomResults(results);
      }
    });
  });

  // Get autocomplete suggestions
  aacSearch.autocomplete('laptop', function(suggestions) {
    console.log('Suggestions:', suggestions);
  });

  // Track analytics
  aacSearch.on('result:click', function(result) {
    if (typeof gtag !== 'undefined') {
      gtag('event', 'search_result_click', {
        'search_term': aacSearch.currentQuery,
        'result_id': result.id,
        'result_position': result.position
      });
    }
  });
});
```

### Custom Result Rendering

```javascript
// Custom result template
AACSearch.setResultTemplate(function(result) {
  return `
    <div class="custom-result" data-id="${result.id}">
      <div class="result-image">
        <img src="${result.thumbnail}" alt="${result.title}">
      </div>
      <div class="result-content">
        <h3 class="result-title">
          <a href="${result.url}">${result.title}</a>
        </h3>
        <p class="result-excerpt">${result.excerpt}</p>
        <div class="result-meta">
          <span class="date">${result.date}</span>
          <span class="type">${result.type}</span>
          ${result.price ? `<span class="price">$${result.price}</span>` : ''}
        </div>
      </div>
    </div>
  `;
});
```

## Custom Templates

### Override Plugin Templates

Create templates in your theme:

```
your-theme/
└── aacsearch/
    ├── search-form.php
    ├── search-results.php
    ├── result-item.php
    ├── autocomplete.php
    ├── filters.php
    └── no-results.php
```

### search-form.php

```php
<?php
/**
 * AACSearch Form Template
 * Override: aacsearch/search-form.php
 */
?>
<form class="custom-aacsearch-form" role="search" method="get">
  <div class="search-field-wrapper">
    <input
      type="search"
      class="search-field"
      name="s"
      placeholder="<?php echo esc_attr($placeholder); ?>"
      value="<?php echo esc_attr($query); ?>"
      autocomplete="off"
      data-aacsearch-input
    />
    <button type="submit" class="search-button">
      <svg class="icon-search"><!-- Icon --></svg>
      <?php _e('Search', 'your-theme'); ?>
    </button>
  </div>
  <div class="search-autocomplete" data-aacsearch-autocomplete></div>
</form>
```

### result-item.php

```php
<?php
/**
 * AACSearch Result Item Template
 * Override: aacsearch/result-item.php
 */
?>
<article class="search-result-item" data-id="<?php echo esc_attr($result['id']); ?>">
  <?php if (isset($result['thumbnail'])) : ?>
    <div class="result-thumbnail">
      <a href="<?php echo esc_url($result['url']); ?>">
        <img src="<?php echo esc_url($result['thumbnail']); ?>" alt="<?php echo esc_attr($result['title']); ?>">
      </a>
    </div>
  <?php endif; ?>

  <div class="result-content">
    <h3 class="result-title">
      <a href="<?php echo esc_url($result['url']); ?>">
        <?php echo esc_html($result['title']); ?>
      </a>
    </h3>

    <?php if (isset($result['excerpt'])) : ?>
      <p class="result-excerpt">
        <?php echo wp_kses_post($result['excerpt']); ?>
      </p>
    <?php endif; ?>

    <div class="result-meta">
      <span class="post-type"><?php echo esc_html($result['type']); ?></span>
      <span class="separator">•</span>
      <time class="post-date" datetime="<?php echo esc_attr($result['date']); ?>">
        <?php echo date_i18n(get_option('date_format'), strtotime($result['date'])); ?>
      </time>

      <?php if (isset($result['author'])) : ?>
        <span class="separator">•</span>
        <span class="post-author"><?php echo esc_html($result['author']); ?></span>
      <?php endif; ?>
    </div>
  </div>
</article>
```

## Analytics Integration

```php
// Track searches with Google Analytics
function track_aacsearch_analytics() {
  ?>
  <script>
  jQuery(document).ready(function($) {
    // Track search queries
    $(document).on('aacsearch:search', function(e, query, results) {
      if (typeof gtag !== 'undefined') {
        gtag('event', 'search', {
          'search_term': query,
          'results_count': results.length
        });
      }
    });

    // Track result clicks
    $(document).on('aacsearch:click', function(e, result, position) {
      if (typeof gtag !== 'undefined') {
        gtag('event', 'select_content', {
          'content_type': result.type,
          'content_id': result.id,
          'search_term': window.AACSearch.currentQuery,
          'position': position
        });
      }
    });
  });
  </script>
  <?php
}
add_action('wp_footer', 'track_aacsearch_analytics');
```

## Next Steps

- [Troubleshooting Common Issues](./troubleshooting.md)
- [Performance Optimization](./troubleshooting.md#performance)
- [Example Implementations](https://github.com/aacsearch/examples/wordpress)

## Resources

- [WordPress Plugin Handbook](https://developer.wordpress.org/plugins/)
- [Theme Development](https://developer.wordpress.org/themes/)
- [AACSearch API Reference](../../api/rest/search.md)
