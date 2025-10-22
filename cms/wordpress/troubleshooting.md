# WordPress Troubleshooting Guide

Comprehensive guide to diagnosing and fixing common issues with the AACSearch WordPress plugin.

## Table of Contents

- [Installation Issues](#installation-issues)
- [Configuration Problems](#configuration-problems)
- [Indexing Issues](#indexing-issues)
- [Search Not Working](#search-not-working)
- [Performance Issues](#performance-issues)
- [Styling Problems](#styling-problems)
- [Debugging](#debugging)
- [Common Error Messages](#common-error-messages)

## Installation Issues

### Plugin Won't Activate

**Symptom**: "Plugin does not have a valid header" or activation fails

**Solutions**:

1. **Check PHP Version**
   ```bash
   # Via SSH
   php -v

   # Required: PHP 7.4 or higher
   ```

   Fix: Contact your host to upgrade PHP

2. **Verify File Integrity**
   ```bash
   # Check main plugin file exists
   ls -la /path/to/wordpress/wp-content/plugins/aacsearch-wordpress/

   # Should see:
   # aacsearch-wordpress.php
   ```

3. **Check File Permissions**
   ```bash
   # Set correct permissions
   chmod 755 wp-content/plugins/aacsearch-wordpress
   chmod 644 wp-content/plugins/aacsearch-wordpress/*.php
   ```

4. **Review Error Logs**
   ```php
   // Enable WordPress debugging
   // Add to wp-config.php
   define('WP_DEBUG', true);
   define('WP_DEBUG_LOG', true);
   define('WP_DEBUG_DISPLAY', false);

   // Check: wp-content/debug.log
   ```

### White Screen After Activation

**Symptom**: Site shows blank page after activating plugin

**Solutions**:

1. **Deactivate via Database**
   ```sql
   -- Connect to MySQL
   mysql -u username -p database_name

   -- Find active plugins
   SELECT * FROM wp_options WHERE option_name = 'active_plugins';

   -- Remove aacsearch from active plugins array
   UPDATE wp_options
   SET option_value = 'serialized_array_without_aacsearch'
   WHERE option_name = 'active_plugins';
   ```

2. **Increase Memory Limit**
   ```php
   // Add to wp-config.php
   define('WP_MEMORY_LIMIT', '256M');
   define('WP_MAX_MEMORY_LIMIT', '512M');
   ```

3. **Disable Conflicting Plugins**
   ```bash
   # Via WP-CLI
   wp plugin deactivate --all
   wp plugin activate aacsearch-wordpress
   wp plugin activate other-plugin # One at a time
   ```

### Plugin Update Failed

**Symptom**: Update process stalls or fails

**Solutions**:

1. **Manual Update**
   ```
   1. Deactivate plugin
   2. Download latest version
   3. Delete old plugin folder via FTP
   4. Upload new version
   5. Reactivate plugin
   ```

2. **Clear Update Cache**
   ```bash
   # Via WP-CLI
   wp transient delete --all
   wp cache flush
   ```

## Configuration Problems

### API Key Not Validating

**Symptom**: "Invalid API Key" or "Connection Failed" message

**Solutions**:

1. **Verify API Key Format**
   ```
   Correct format: aac_live_xxxxxxxxxxxxxxxxxxxxxxxxxx
   or: aac_test_xxxxxxxxxxxxxxxxxxxxxxxxxx

   Common issues:
   - Extra spaces before/after key
   - Missing prefix (aac_)
   - Wrong environment (test vs live)
   ```

2. **Test API Connection Manually**
   ```php
   // Add to functions.php temporarily
   add_action('init', function() {
     $api_key = 'your-api-key';
     $response = wp_remote_get('https://api.aacsearch.com/v2/status', array(
       'headers' => array(
         'Authorization' => 'Bearer ' . $api_key
       )
     ));

     echo '<pre>';
     print_r($response);
     echo '</pre>';
     die();
   });
   ```

3. **Check Firewall/Security**
   ```
   - Disable ModSecurity temporarily
   - Check if IP is blocked
   - Whitelist api.aacsearch.com
   - Allow outbound HTTPS connections
   ```

4. **SSL Certificate Issues**
   ```php
   // Temporary: Disable SSL verification (NOT for production!)
   add_filter('https_ssl_verify', '__return_false');

   // Better: Update CA certificates
   // Contact hosting provider
   ```

### Settings Not Saving

**Symptom**: Changes revert after saving

**Solutions**:

1. **Check User Permissions**
   ```php
   // Verify current user can manage options
   if (current_user_can('manage_options')) {
     echo 'User has permission';
   } else {
     echo 'Permission denied';
   }
   ```

2. **Database Issues**
   ```sql
   -- Check if options table is writable
   SELECT * FROM wp_options WHERE option_name LIKE 'aacsearch_%';

   -- Try manual update
   UPDATE wp_options
   SET option_value = 'test'
   WHERE option_name = 'aacsearch_test';
   ```

3. **Clear Caching**
   ```bash
   # Clear all caches
   wp cache flush
   wp transient delete --all

   # If using Redis/Memcached
   redis-cli FLUSHALL
   ```

## Indexing Issues

### Content Not Indexing

**Symptom**: New posts don't appear in search results

**Solutions**:

1. **Check Indexing Queue**
   ```
   WordPress Admin > AACSearch > Indexing

   Look for:
   - Queue status
   - Failed items
   - Error messages
   ```

2. **Verify Content Type Settings**
   ```
   Settings > AACSearch > Content Indexing

   Ensure:
   ☑ Post type is enabled
   ☑ Post status includes "published"
   ☑ Not excluded by filters
   ```

3. **Manual Reindex**
   ```
   AACSearch > Indexing > Full Reindex

   Or via WP-CLI:
   wp aacsearch reindex --post-type=post
   ```

4. **Check Indexing Hooks**
   ```php
   // Verify hooks are firing
   add_action('aacsearch_post_indexed', function($post_id) {
     error_log('Post indexed: ' . $post_id);
   });

   add_action('aacsearch_index_error', function($post_id, $error) {
     error_log('Index error for ' . $post_id . ': ' . $error);
   }, 10, 2);
   ```

### Indexing Queue Stuck

**Symptom**: Items remain in queue, never process

**Solutions**:

1. **Check Cron Jobs**
   ```bash
   # Via WP-CLI
   wp cron event list

   # Look for: aacsearch_process_queue

   # Run manually
   wp cron event run aacsearch_process_queue
   ```

2. **Verify Background Processing**
   ```php
   // Check if background processing is working
   add_action('init', function() {
     if (class_exists('AACSearch_Queue')) {
       $queue = AACSearch_Queue::get_instance();
       $status = $queue->get_status();
       var_dump($status);
     }
   });
   ```

3. **Clear and Restart Queue**
   ```bash
   # Via WP-CLI
   wp aacsearch queue clear
   wp aacsearch queue process --force
   ```

4. **Increase Timeout Limits**
   ```php
   // Add to wp-config.php
   define('WP_CRON_LOCK_TIMEOUT', 300);
   set_time_limit(300);
   ```

### Large Site Indexing Timeout

**Symptom**: Indexing fails on sites with many posts

**Solutions**:

1. **Batch Indexing**
   ```bash
   # Index in smaller batches
   wp aacsearch index --batch-size=50 --post-type=post
   wp aacsearch index --batch-size=50 --post-type=page
   ```

2. **Use WP-CLI with Cron**
   ```bash
   # Create cron job for background indexing
   */5 * * * * wp aacsearch queue process --url=https://yoursite.com
   ```

3. **Adjust Settings**
   ```
   Settings > AACSearch > Performance

   Batch Size: 25 (reduce for large sites)
   Processing Interval: 2 minutes
   Max Execution Time: 300 seconds
   ```

4. **Index Offline**
   ```bash
   # Put site in maintenance mode
   wp maintenance-mode activate

   # Run full index
   wp aacsearch reindex --all

   # Deactivate maintenance mode
   wp maintenance-mode deactivate
   ```

## Search Not Working

### Search Returns No Results

**Symptom**: Search always shows "No results found"

**Solutions**:

1. **Verify Content is Indexed**
   ```
   AACSearch Dashboard > Index Status

   Check:
   - Total indexed items > 0
   - Last sync time is recent
   - No indexing errors
   ```

2. **Test API Directly**
   ```bash
   curl -X POST https://api.aacsearch.com/v2/search \
     -H "Authorization: Bearer YOUR_API_KEY" \
     -H "Content-Type: application/json" \
     -d '{"query":"test","index_id":"YOUR_INDEX_ID"}'
   ```

3. **Check Search Settings**
   ```
   Settings > AACSearch > Search Configuration

   Verify:
   - Minimum query length (should be low, e.g., 2-3)
   - Content types selected
   - No overly restrictive filters
   ```

4. **Review Console for Errors**
   ```javascript
   // Open browser console (F12)
   // Look for JavaScript errors
   // Check network tab for failed requests
   ```

### Autocomplete Not Showing

**Symptom**: Suggestions don't appear while typing

**Solutions**:

1. **Enable Autocomplete**
   ```
   Settings > AACSearch > Search Settings
   ☑ Enable autocomplete suggestions
   ```

2. **Check JavaScript Loaded**
   ```javascript
   // In browser console
   console.log(window.AACSearch);
   // Should show object, not undefined
   ```

3. **Verify Minimum Characters**
   ```
   Settings > AACSearch > Search Settings
   Minimum query length: 2 (reduce if set too high)
   ```

4. **Clear JavaScript Cache**
   ```
   - Hard refresh: Ctrl+Shift+R (Cmd+Shift+R on Mac)
   - Clear browser cache
   - Purge CDN cache if using one
   ```

### Search Widget Not Appearing

**Symptom**: Widget doesn't show on frontend

**Solutions**:

1. **Verify Widget Placement**
   ```
   Appearance > Widgets

   Confirm:
   - Widget is in active sidebar
   - Widget area is displayed in theme
   - Widget settings are saved
   ```

2. **Check Theme Compatibility**
   ```php
   // Verify theme has widget areas
   if (is_active_sidebar('sidebar-1')) {
     dynamic_sidebar('sidebar-1');
   }
   ```

3. **Use Shortcode Alternative**
   ```
   If widget doesn't work, use shortcode instead:
   [aacsearch]
   ```

## Performance Issues

### Slow Search Response

**Symptom**: Search takes long to return results

**Solutions**:

1. **Enable Caching**
   ```
   Settings > AACSearch > Performance
   ☑ Enable search results caching
   Cache duration: 1 hour
   ```

2. **Optimize Index**
   ```
   - Reduce indexed fields
   - Exclude unnecessary content types
   - Limit excerpt length
   - Don't index custom fields unless needed
   ```

3. **Use CDN for Assets**
   ```php
   // Load assets from CDN
   add_filter('aacsearch_asset_url', function($url) {
     return str_replace(
       get_site_url(),
       'https://cdn.yoursite.com',
       $url
     );
   });
   ```

4. **Database Optimization**
   ```sql
   -- Optimize AACSearch tables
   OPTIMIZE TABLE wp_aacsearch_index;
   OPTIMIZE TABLE wp_aacsearch_queue;
   OPTIMIZE TABLE wp_aacsearch_logs;
   ```

### High CPU Usage During Indexing

**Symptom**: Server slows down during index operations

**Solutions**:

1. **Reduce Batch Size**
   ```
   Settings > AACSearch > Indexing
   Batch size: 25 (reduce from 50 or 100)
   Processing interval: 2 minutes (increase)
   ```

2. **Schedule During Off-Peak Hours**
   ```php
   // Index during low traffic
   add_filter('aacsearch_processing_schedule', function($schedule) {
     return array(
       'hour' => 3, // 3 AM
       'minute' => 0
     );
   });
   ```

3. **Disable Real-Time Indexing**
   ```
   Settings > AACSearch > Indexing
   Sync method: Scheduled batches (not Real-time)
   ```

### Memory Limit Exceeded

**Symptom**: "Allowed memory size exhausted" errors

**Solutions**:

1. **Increase PHP Memory Limit**
   ```php
   // wp-config.php
   define('WP_MEMORY_LIMIT', '512M');
   define('WP_MAX_MEMORY_LIMIT', '512M');
   ```

2. **Reduce Indexed Content**
   ```
   - Limit content length
   - Exclude large custom fields
   - Don't index media files
   - Reduce batch size
   ```

## Styling Problems

### Search Form Looks Broken

**Symptom**: Styling issues, layout problems

**Solutions**:

1. **Check CSS Loading**
   ```html
   <!-- View page source, look for: -->
   <link rel="stylesheet" href=".../aacsearch-frontend.css">
   ```

2. **Theme CSS Conflicts**
   ```css
   /* Add to theme CSS to fix conflicts */
   .aacsearch-form input {
     all: initial;
     /* Then reapply needed styles */
   }
   ```

3. **Force Load Styles**
   ```php
   // functions.php
   add_action('wp_enqueue_scripts', function() {
     wp_enqueue_style('aacsearch-frontend');
   }, 999);
   ```

### Results Not Styled Correctly

**Symptom**: Search results have no styling or wrong styling

**Solutions**:

1. **Use Custom Template**
   ```
   Create: your-theme/aacsearch/result-item.php
   Copy from: plugin/templates/result-item.php
   Customize as needed
   ```

2. **Add Custom CSS**
   ```css
   .aacsearch-result-item {
     padding: 20px;
     border-bottom: 1px solid #eee;
   }

   .aacsearch-result-title {
     font-size: 18px;
     margin-bottom: 10px;
   }
   ```

## Debugging

### Enable Debug Mode

```php
// wp-config.php
define('AACSEARCH_DEBUG', true);
define('WP_DEBUG', true);
define('WP_DEBUG_LOG', true);
define('WP_DEBUG_DISPLAY', false);
```

### View Debug Logs

```bash
# WordPress debug log
tail -f wp-content/debug.log

# AACSearch specific log
tail -f wp-content/uploads/aacsearch/logs/debug.log

# Via WP-CLI
wp aacsearch log view --lines=50
```

### Test Indexing Manually

```php
// Add to functions.php temporarily
add_action('init', function() {
  if (isset($_GET['test_index']) && current_user_can('manage_options')) {
    $post_id = 1; // Test with specific post

    if (function_exists('aacsearch_index_post')) {
      $result = aacsearch_index_post($post_id);
      echo '<pre>';
      print_r($result);
      echo '</pre>';
      die();
    }
  }
});

// Visit: yoursite.com/?test_index=1
```

### Test Search Manually

```php
// Test search functionality
add_action('init', function() {
  if (isset($_GET['test_search']) && current_user_can('manage_options')) {
    $query = isset($_GET['q']) ? $_GET['q'] : 'test';

    if (function_exists('aacsearch_search')) {
      $results = aacsearch_search($query);
      echo '<pre>';
      print_r($results);
      echo '</pre>';
      die();
    }
  }
});

// Visit: yoursite.com/?test_search=1&q=yourquery
```

## Common Error Messages

### "API rate limit exceeded"

**Solution**:
```
- Wait for rate limit to reset (usually 1 hour)
- Upgrade API plan for higher limits
- Reduce indexing frequency
- Enable caching to reduce API calls
```

### "Index not found"

**Solution**:
```
1. Verify Index ID in settings
2. Check API key has access to index
3. Recreate index in AACSearch dashboard
4. Update Index ID in plugin settings
```

### "Connection timeout"

**Solution**:
```
1. Increase timeout setting:
   Settings > AACSearch > API Settings
   Timeout: 60 seconds

2. Check server firewall
3. Verify DNS resolution
4. Test with different region
```

### "Invalid JSON response"

**Solution**:
```
1. Disable conflicting plugins
2. Check for PHP warnings/errors
3. Verify API endpoint is accessible
4. Clear all caches
```

### "Insufficient permissions"

**Solution**:
```
1. Check API key permissions in dashboard
2. Regenerate API key if needed
3. Verify key includes write/index permissions
4. Check WordPress user role capabilities
```

## System Diagnostics

### Run System Check

```
WordPress Admin > AACSearch > System Info

Review:
✓ PHP Version
✓ WordPress Version
✓ Plugin Version
✓ API Connection
✓ Index Status
✓ Queue Status
✓ Memory Limit
✓ Max Execution Time
✓ cURL Available
✓ JSON Extension
```

### Export Debug Info

```
AACSearch > System Info > Export Debug Info

Share this with support team when requesting help.
Includes:
- System information
- Plugin settings (API key masked)
- Error logs
- Index statistics
```

## Getting Additional Help

If you're still experiencing issues:

1. **Check Documentation**
   - [Installation Guide](./installation.md)
   - [Configuration Guide](./configuration.md)
   - [Customization Guide](./customization.md)

2. **Search Community Forum**
   - [community.aacsearch.com](https://community.aacsearch.com)

3. **Contact Support**
   - Email: support@aacsearch.com
   - Include: System info export, error logs, steps to reproduce

4. **Report Bugs**
   - GitHub: [github.com/aacsearch/wordpress-plugin](https://github.com/aacsearch/wordpress-plugin/issues)

5. **Live Chat**
   - Available in AACSearch Dashboard
   - Mon-Fri, 9am-5pm EST

## Preventive Maintenance

### Regular Maintenance Tasks

```
Weekly:
☐ Check indexing queue
☐ Review error logs
☐ Test search functionality

Monthly:
☐ Update plugin
☐ Optimize database tables
☐ Clear old logs
☐ Review performance metrics

Quarterly:
☐ Full reindex
☐ Review and update settings
☐ Check API usage statistics
☐ Update documentation
```

### Backup Strategy

```php
// Backup AACSearch settings
wp aacsearch export-settings > aacsearch-settings-backup.json

// Restore settings
wp aacsearch import-settings aacsearch-settings-backup.json
```

## Resources

- [WordPress Debugging](https://wordpress.org/support/article/debugging-in-wordpress/)
- [AACSearch Status Page](https://status.aacsearch.com)
- [Video Tutorials](https://youtube.com/c/aacsearch/tutorials)
- [Developer Documentation](../../api/rest/)
