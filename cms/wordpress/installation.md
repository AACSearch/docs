# WordPress Plugin Installation

Complete guide to installing and activating the AACSearch WordPress plugin.

## Prerequisites

Before installing the AACSearch plugin, ensure you have:

- WordPress 5.8 or higher
- PHP 7.4 or higher
- MySQL 5.7+ or MariaDB 10.3+
- An active AACSearch account with API key
- WordPress admin access

## Installation Methods

### Method 1: WordPress Plugin Repository (Recommended)

1. **Access Plugin Menu**
   - Log in to your WordPress admin dashboard
   - Navigate to **Plugins > Add New**

2. **Search for AACSearch**
   - In the search bar, type "AACSearch"
   - Find "AACSearch - AI-Powered Site Search" in the results

3. **Install the Plugin**
   ```
   Click "Install Now" button
   Wait for installation to complete
   ```

4. **Activate the Plugin**
   - Click the "Activate" button once installation finishes
   - You'll be redirected to the AACSearch welcome screen

### Method 2: Manual Upload via WordPress Dashboard

1. **Download the Plugin**
   - Visit [AACSearch WordPress Plugin](https://aacsearch.com/integrations/wordpress)
   - Click "Download Plugin" to get the `.zip` file
   - Save `aacsearch-wordpress.zip` to your computer

2. **Upload via Dashboard**
   - Go to **Plugins > Add New**
   - Click "Upload Plugin" button at the top
   - Click "Choose File" and select the downloaded `.zip` file
   - Click "Install Now"

3. **Activate**
   - After installation completes, click "Activate Plugin"

### Method 3: FTP/SFTP Upload

1. **Download and Extract**
   - Download the plugin from AACSearch website
   - Extract the `.zip` file on your computer
   - You should see a folder named `aacsearch-wordpress`

2. **Connect via FTP**
   ```
   Host: your-site.com
   Username: your-ftp-username
   Password: your-ftp-password
   Port: 21 (or 22 for SFTP)
   ```

3. **Upload Plugin Files**
   - Navigate to `/wp-content/plugins/` on your server
   - Upload the entire `aacsearch-wordpress` folder
   - Ensure all files are uploaded successfully

4. **Activate via Dashboard**
   - Log in to WordPress admin
   - Go to **Plugins > Installed Plugins**
   - Find "AACSearch" and click "Activate"

### Method 4: WP-CLI Installation

For developers comfortable with command line:

```bash
# Install from WordPress.org repository
wp plugin install aacsearch-wordpress --activate

# Or install from local zip file
wp plugin install /path/to/aacsearch-wordpress.zip --activate

# Verify installation
wp plugin list | grep aacsearch
```

## Post-Installation Steps

### 1. Verify Installation

Check that the plugin is properly installed:

```
✓ Go to Plugins > Installed Plugins
✓ Find "AACSearch - AI-Powered Site Search"
✓ Status should show "Active"
✓ Version number should be displayed
```

### 2. Check System Requirements

The plugin will automatically check your system:

```
Dashboard > AACSearch > System Status

Requirements Check:
✓ WordPress Version: 6.3.1
✓ PHP Version: 8.1.0
✓ MySQL Version: 8.0.34
✓ cURL Extension: Enabled
✓ JSON Extension: Enabled
✓ Memory Limit: 256M
✓ Max Execution Time: 300s
```

### 3. Initial Configuration Wizard

After activation, you'll be prompted with the setup wizard:

```
Step 1: Enter API Key
Step 2: Select Content Types to Index
Step 3: Configure Search Settings
Step 4: Customize Search UI
Step 5: Run Initial Indexing
```

**Skip Wizard**: You can skip and configure manually later via **Settings > AACSearch**

### 4. Connect Your API Key

```
1. Navigate to Settings > AACSearch
2. Click "API Settings" tab
3. Enter your API Key
4. Click "Validate & Connect"
5. Wait for success message
```

Get your API key from: [https://dashboard.aacsearch.com/api-keys](https://dashboard.aacsearch.com/api-keys)

## Multisite Installation

For WordPress Multisite networks:

### Network Activation

1. **Upload Plugin**
   - Upload via FTP to `/wp-content/plugins/`

2. **Network Activate**
   ```
   Go to Network Admin > Plugins
   Find "AACSearch"
   Click "Network Activate"
   ```

3. **Configure Per Site**
   - Each site needs its own API key configuration
   - Go to individual site dashboards
   - Navigate to Settings > AACSearch
   - Configure independently

### Shared Configuration (Optional)

To share configuration across network:

```php
// Add to wp-config.php
define('AACSEARCH_NETWORK_MODE', true);
define('AACSEARCH_API_KEY', 'your-network-api-key');
define('AACSEARCH_INDEX_ID', 'your-network-index-id');
```

## Updating the Plugin

### Automatic Updates

1. **Enable Auto-Updates**
   - Go to Plugins > Installed Plugins
   - Find AACSearch plugin
   - Click "Enable auto-updates"

2. **Manual Update Check**
   ```
   Dashboard > Updates
   Check for plugin updates
   Select AACSearch if update available
   Click "Update Plugins"
   ```

### Manual Update via Upload

1. **Deactivate** (optional but recommended)
   - Go to Plugins > Installed Plugins
   - Deactivate AACSearch

2. **Delete Old Version**
   - Click "Delete" (settings are preserved)

3. **Install New Version**
   - Follow installation method above
   - Your settings will be retained

4. **Reactivate**

### Update via WP-CLI

```bash
# Check for updates
wp plugin update --all --dry-run

# Update AACSearch specifically
wp plugin update aacsearch-wordpress

# Force update to specific version
wp plugin install aacsearch-wordpress --version=2.1.0 --force
```

## Uninstalling the Plugin

### Method 1: Via Dashboard

1. **Deactivate First**
   ```
   Plugins > Installed Plugins
   Find AACSearch
   Click "Deactivate"
   ```

2. **Delete Plugin**
   ```
   Click "Delete"
   Confirm deletion
   ```

3. **Cleanup Options**
   - Before deletion, you can choose:
     - ☐ Keep search data
     - ☑ Remove all plugin data
     - ☐ Keep API settings

### Method 2: Manual Removal

1. **Deactivate via Dashboard**

2. **Remove Files via FTP**
   ```
   Delete: /wp-content/plugins/aacsearch-wordpress/
   ```

3. **Clean Database (Optional)**
   ```sql
   -- Remove plugin tables
   DROP TABLE IF EXISTS wp_aacsearch_index;
   DROP TABLE IF EXISTS wp_aacsearch_queue;
   DROP TABLE IF EXISTS wp_aacsearch_logs;

   -- Remove options
   DELETE FROM wp_options WHERE option_name LIKE 'aacsearch_%';

   -- Remove user meta
   DELETE FROM wp_usermeta WHERE meta_key LIKE 'aacsearch_%';
   ```

### Method 3: WP-CLI

```bash
# Deactivate and uninstall
wp plugin deactivate aacsearch-wordpress
wp plugin uninstall aacsearch-wordpress --deactivate

# Force removal with data cleanup
wp plugin delete aacsearch-wordpress --deactivate
```

## Troubleshooting Installation

### Plugin Not Appearing After Upload

**Check permissions:**
```bash
# Via SSH
cd /path/to/wordpress/wp-content/plugins/
chmod 755 aacsearch-wordpress
chmod 644 aacsearch-wordpress/*
```

**Verify folder structure:**
```
wp-content/
└── plugins/
    └── aacsearch-wordpress/
        ├── aacsearch-wordpress.php  # Main file
        ├── readme.txt
        ├── includes/
        ├── assets/
        └── languages/
```

### "Plugin Does Not Have a Valid Header"

Ensure main plugin file exists:
```
File: aacsearch-wordpress/aacsearch-wordpress.php
Must contain proper plugin headers
```

### PHP Version Error

```
Error: This plugin requires PHP 7.4 or higher

Solution:
1. Contact your host to upgrade PHP
2. Or use WordPress PHP compatibility checker
3. Recommended: PHP 8.1+
```

### Memory Limit Errors

Increase PHP memory limit:

```php
// Add to wp-config.php
define('WP_MEMORY_LIMIT', '256M');
define('WP_MAX_MEMORY_LIMIT', '512M');
```

### Database Connection Errors

```
Check database credentials in wp-config.php
Ensure MySQL service is running
Test connection manually
```

## Verification Checklist

After installation, verify:

- [ ] Plugin shows as "Active" in plugins list
- [ ] No PHP errors in debug log
- [ ] AACSearch menu appears in admin sidebar
- [ ] System status shows all green checks
- [ ] Can access Settings > AACSearch
- [ ] API key field is available
- [ ] Plugin version matches latest release

## Next Steps

Once installed and activated:

1. [Configure API Settings](./configuration.md)
2. [Set up content indexing](./configuration.md#indexing-settings)
3. [Add search widgets](./configuration.md#widget-configuration)
4. [Customize appearance](./customization.md)

## Support

If you encounter issues:

- Check [Troubleshooting Guide](./troubleshooting.md)
- Visit [Support Forum](https://community.aacsearch.com/wordpress)
- Contact [support@aacsearch.com](mailto:support@aacsearch.com)
- Review [Plugin Changelog](https://wordpress.org/plugins/aacsearch-wordpress/#developers)

## Related Resources

- [Configuration Guide](./configuration.md)
- [Customization Options](./customization.md)
- [WordPress Codex: Managing Plugins](https://wordpress.org/support/article/managing-plugins/)
- [AACSearch Dashboard](https://dashboard.aacsearch.com)
