# CLI Configuration Guide

Learn how to configure the AAC Search CLI for different environments, manage profiles, and customize behavior.

## Configuration Overview

The CLI stores configuration in:
- **Config file**: `~/.aacsearch/config.json`
- **Environment variables**: `AACSEARCH_*` prefixed variables
- **Command-line flags**: Passed with each command

Configuration precedence (highest to lowest):
1. Command-line flags
2. Environment variables
3. Profile-specific configuration
4. Global configuration
5. Default values

## Configuration File

### Location

**Default location:**
- **Linux/macOS**: `~/.aacsearch/config.json`
- **Windows**: `%USERPROFILE%\.aacsearch\config.json`

**Custom location:**
Set the `AACSEARCH_CONFIG_PATH` environment variable:
```bash
export AACSEARCH_CONFIG_PATH=/custom/path/config.json
```

### Basic Configuration

The configuration file is a JSON file with the following structure:

```json
{
  "apiKey": "aac_sk_your_api_key_here",
  "endpoint": "https://api.aacsearch.com/v1",
  "defaultCollection": "my-collection",
  "outputFormat": "table",
  "timeout": 30000,
  "retries": 3,
  "profile": "default",
  "profiles": {
    "default": {
      "apiKey": "aac_sk_dev_key",
      "endpoint": "https://api.aacsearch.com/v1"
    },
    "production": {
      "apiKey": "aac_sk_prod_key",
      "endpoint": "https://api.aacsearch.com/v1"
    },
    "staging": {
      "apiKey": "aac_sk_staging_key",
      "endpoint": "https://staging-api.aacsearch.com/v1"
    }
  }
}
```

## Configuration Options

### Core Settings

| Option | Type | Description | Default |
|--------|------|-------------|---------|
| `apiKey` | string | Your API authentication key | Required |
| `endpoint` | string | API endpoint URL | `https://api.aacsearch.com/v1` |
| `profile` | string | Active profile name | `default` |
| `defaultCollection` | string | Default collection for operations | `null` |

### Output Settings

| Option | Type | Description | Default |
|--------|------|-------------|---------|
| `outputFormat` | string | Default output format: `table`, `json`, `csv` | `table` |
| `colorOutput` | boolean | Enable colored output | `true` |
| `prettyPrint` | boolean | Pretty-print JSON output | `true` |
| `maxWidth` | number | Maximum table column width | `80` |

### Request Settings

| Option | Type | Description | Default |
|--------|------|-------------|---------|
| `timeout` | number | Request timeout in milliseconds | `30000` |
| `retries` | number | Number of retry attempts | `3` |
| `retryDelay` | number | Delay between retries (ms) | `1000` |
| `maxRetryDelay` | number | Maximum retry delay (ms) | `10000` |
| `userAgent` | string | Custom User-Agent header | Auto-generated |

### Index Settings

| Option | Type | Description | Default |
|--------|------|-------------|---------|
| `batchSize` | number | Default batch size for indexing | `100` |
| `parallelProcessing` | number | Number of parallel threads | `1` |
| `maxFileSize` | number | Maximum file size to index (bytes) | `104857600` (100MB) |

### Search Settings

| Option | Type | Description | Default |
|--------|------|-------------|---------|
| `defaultLimit` | number | Default search result limit | `10` |
| `enableHighlight` | boolean | Enable highlighting by default | `false` |
| `enableFuzzy` | boolean | Enable fuzzy search by default | `false` |
| `minScore` | number | Default minimum score threshold | `0` |

### Advanced Settings

| Option | Type | Description | Default |
|--------|------|-------------|---------|
| `proxy` | string | HTTP proxy URL | `null` |
| `sslVerify` | boolean | Verify SSL certificates | `true` |
| `cacheEnabled` | boolean | Enable response caching | `true` |
| `cacheTTL` | number | Cache time-to-live (seconds) | `300` |
| `logLevel` | string | Logging level: `error`, `warn`, `info`, `debug` | `info` |
| `logFile` | string | Path to log file | `null` |

## Setting Configuration

### Using CLI Commands

The easiest way to configure the CLI:

```bash
# Set API key
aacsearch config set apiKey aac_sk_your_key

# Set endpoint
aacsearch config set endpoint https://api.aacsearch.com/v1

# Set default collection
aacsearch config set defaultCollection products

# Set output format
aacsearch config set outputFormat json

# Set timeout (in milliseconds)
aacsearch config set timeout 60000

# Enable fuzzy search by default
aacsearch config set enableFuzzy true

# Set batch size for indexing
aacsearch config set batchSize 200
```

### Editing Config File Directly

```bash
# Open config file in editor
nano ~/.aacsearch/config.json

# Or use your preferred editor
code ~/.aacsearch/config.json
vim ~/.aacsearch/config.json
```

Example complete configuration:

```json
{
  "apiKey": "aac_sk_your_api_key_here",
  "endpoint": "https://api.aacsearch.com/v1",
  "defaultCollection": "main",
  "outputFormat": "json",
  "colorOutput": true,
  "prettyPrint": true,
  "timeout": 30000,
  "retries": 3,
  "retryDelay": 1000,
  "batchSize": 150,
  "parallelProcessing": 4,
  "defaultLimit": 20,
  "enableHighlight": true,
  "enableFuzzy": false,
  "minScore": 0.3,
  "cacheEnabled": true,
  "cacheTTL": 600,
  "logLevel": "info"
}
```

## Environment Variables

Environment variables override config file settings and are useful for CI/CD and containerized environments.

### Available Environment Variables

| Variable | Description | Example |
|----------|-------------|---------|
| `AACSEARCH_API_KEY` | API authentication key | `aac_sk_...` |
| `AACSEARCH_ENDPOINT` | API endpoint URL | `https://api.aacsearch.com/v1` |
| `AACSEARCH_PROFILE` | Profile to use | `production` |
| `AACSEARCH_CONFIG_PATH` | Custom config file path | `/etc/aacsearch/config.json` |
| `AACSEARCH_DEFAULT_COLLECTION` | Default collection | `products` |
| `AACSEARCH_OUTPUT_FORMAT` | Output format | `json` |
| `AACSEARCH_TIMEOUT` | Request timeout (ms) | `60000` |
| `AACSEARCH_RETRIES` | Number of retries | `5` |
| `AACSEARCH_BATCH_SIZE` | Indexing batch size | `200` |
| `AACSEARCH_LOG_LEVEL` | Logging level | `debug` |
| `AACSEARCH_PROXY` | HTTP proxy URL | `http://proxy:8080` |
| `AACSEARCH_NO_COLOR` | Disable colored output | `1` or `true` |
| `AACSEARCH_SSL_VERIFY` | Verify SSL certificates | `false` |

### Setting Environment Variables

**Linux/macOS (Bash/Zsh):**

```bash
# Temporary (current session)
export AACSEARCH_API_KEY="aac_sk_your_key"
export AACSEARCH_ENDPOINT="https://api.aacsearch.com/v1"

# Permanent (add to ~/.bashrc or ~/.zshrc)
echo 'export AACSEARCH_API_KEY="aac_sk_your_key"' >> ~/.bashrc
source ~/.bashrc
```

**Windows (PowerShell):**

```powershell
# Temporary (current session)
$env:AACSEARCH_API_KEY="aac_sk_your_key"

# Permanent (user level)
[Environment]::SetEnvironmentVariable("AACSEARCH_API_KEY", "aac_sk_your_key", "User")

# Permanent (system level, requires admin)
[Environment]::SetEnvironmentVariable("AACSEARCH_API_KEY", "aac_sk_your_key", "Machine")
```

**Windows (Command Prompt):**

```cmd
# Temporary
set AACSEARCH_API_KEY=aac_sk_your_key

# Permanent
setx AACSEARCH_API_KEY "aac_sk_your_key"
```

### Using .env Files

Create a `.env` file for your project:

```bash
# .env
AACSEARCH_API_KEY=aac_sk_your_key
AACSEARCH_ENDPOINT=https://api.aacsearch.com/v1
AACSEARCH_DEFAULT_COLLECTION=my-collection
AACSEARCH_OUTPUT_FORMAT=json
```

Load with your shell or tools like `dotenv`:

```bash
# Using export (Bash)
export $(cat .env | xargs)

# Using source
set -a
source .env
set +a

# Using dotenv tool
npm install -g dotenv-cli
dotenv aacsearch search "query"
```

## Multiple Profiles

Profiles allow you to manage different configurations for various environments (development, staging, production).

### Creating Profiles

**Via CLI:**

```bash
# Create a new profile
aacsearch config create-profile production

# Create by copying existing profile
aacsearch config create-profile staging --copy-from default
```

**Via config file:**

Edit `~/.aacsearch/config.json`:

```json
{
  "profile": "default",
  "profiles": {
    "default": {
      "apiKey": "aac_sk_dev_key",
      "endpoint": "https://api.aacsearch.com/v1",
      "defaultCollection": "dev-collection"
    },
    "staging": {
      "apiKey": "aac_sk_staging_key",
      "endpoint": "https://staging-api.aacsearch.com/v1",
      "defaultCollection": "staging-collection",
      "timeout": 45000
    },
    "production": {
      "apiKey": "aac_sk_prod_key",
      "endpoint": "https://api.aacsearch.com/v1",
      "defaultCollection": "prod-collection",
      "timeout": 60000,
      "retries": 5
    }
  }
}
```

### Using Profiles

**Set default profile:**

```bash
aacsearch config switch-profile production
```

**Use profile for single command:**

```bash
aacsearch --profile production search "query"
aacsearch --profile staging index ./docs --collection test
```

**List all profiles:**

```bash
aacsearch config list-profiles
```

### Profile Best Practices

**Development profile:**
```json
{
  "development": {
    "apiKey": "aac_sk_dev_key",
    "endpoint": "http://localhost:8080/v1",
    "logLevel": "debug",
    "timeout": 10000,
    "sslVerify": false
  }
}
```

**Production profile:**
```json
{
  "production": {
    "apiKey": "aac_sk_prod_key",
    "endpoint": "https://api.aacsearch.com/v1",
    "logLevel": "error",
    "timeout": 60000,
    "retries": 5,
    "sslVerify": true,
    "cacheEnabled": true
  }
}
```

**CI/CD profile:**
```json
{
  "ci": {
    "apiKey": "aac_sk_ci_key",
    "endpoint": "https://api.aacsearch.com/v1",
    "outputFormat": "json",
    "colorOutput": false,
    "timeout": 120000,
    "retries": 3
  }
}
```

## Configuration Examples

### Example 1: Developer Setup

For local development with verbose logging:

```json
{
  "profile": "development",
  "profiles": {
    "development": {
      "apiKey": "aac_sk_dev_abc123",
      "endpoint": "http://localhost:8080/v1",
      "defaultCollection": "dev-docs",
      "outputFormat": "json",
      "prettyPrint": true,
      "colorOutput": true,
      "logLevel": "debug",
      "timeout": 10000,
      "sslVerify": false,
      "enableHighlight": true,
      "defaultLimit": 5
    }
  }
}
```

### Example 2: Production Setup

For production use with reliability features:

```json
{
  "profile": "production",
  "profiles": {
    "production": {
      "apiKey": "aac_sk_prod_xyz789",
      "endpoint": "https://api.aacsearch.com/v1",
      "defaultCollection": "main",
      "outputFormat": "json",
      "timeout": 60000,
      "retries": 5,
      "retryDelay": 2000,
      "maxRetryDelay": 30000,
      "logLevel": "error",
      "logFile": "/var/log/aacsearch/cli.log",
      "cacheEnabled": true,
      "cacheTTL": 600,
      "batchSize": 200,
      "parallelProcessing": 4
    }
  }
}
```

### Example 3: Multi-Environment Setup

Managing multiple environments:

```json
{
  "profile": "development",
  "profiles": {
    "development": {
      "apiKey": "aac_sk_dev_key",
      "endpoint": "https://dev-api.aacsearch.com/v1",
      "defaultCollection": "dev",
      "logLevel": "debug",
      "timeout": 15000
    },
    "staging": {
      "apiKey": "aac_sk_staging_key",
      "endpoint": "https://staging-api.aacsearch.com/v1",
      "defaultCollection": "staging",
      "logLevel": "info",
      "timeout": 30000,
      "retries": 3
    },
    "production": {
      "apiKey": "aac_sk_prod_key",
      "endpoint": "https://api.aacsearch.com/v1",
      "defaultCollection": "prod",
      "logLevel": "error",
      "timeout": 60000,
      "retries": 5,
      "batchSize": 200
    },
    "ci": {
      "apiKey": "aac_sk_ci_key",
      "endpoint": "https://api.aacsearch.com/v1",
      "outputFormat": "json",
      "colorOutput": false,
      "logLevel": "warn",
      "timeout": 120000
    }
  }
}
```

Switch between environments:

```bash
# Development
aacsearch config switch-profile development
aacsearch search "test query"

# Staging
aacsearch config switch-profile staging
aacsearch index ./docs --collection staging-docs

# Production
aacsearch config switch-profile production
aacsearch search "important query"

# Or use inline
aacsearch --profile production search "query"
```

### Example 4: Corporate Proxy Setup

For environments behind a corporate proxy:

```json
{
  "apiKey": "aac_sk_your_key",
  "endpoint": "https://api.aacsearch.com/v1",
  "proxy": "http://proxy.company.com:8080",
  "timeout": 60000,
  "retries": 5,
  "sslVerify": true
}
```

Or via environment:

```bash
export AACSEARCH_API_KEY="aac_sk_your_key"
export AACSEARCH_PROXY="http://proxy.company.com:8080"
export HTTP_PROXY="http://proxy.company.com:8080"
export HTTPS_PROXY="http://proxy.company.com:8080"
```

### Example 5: High-Performance Indexing

Optimized for bulk indexing operations:

```json
{
  "apiKey": "aac_sk_your_key",
  "endpoint": "https://api.aacsearch.com/v1",
  "batchSize": 500,
  "parallelProcessing": 8,
  "timeout": 120000,
  "retries": 3,
  "maxFileSize": 209715200,
  "cacheEnabled": false,
  "logLevel": "warn"
}
```

## Security Best Practices

### 1. Protect Your API Key

**Never commit API keys to version control:**

```bash
# Add to .gitignore
echo ".aacsearch/config.json" >> .gitignore
echo ".env" >> .gitignore
```

**Use environment variables in scripts:**

```bash
# Good - uses environment variable
export AACSEARCH_API_KEY="aac_sk_your_key"
aacsearch search "query"

# Bad - hardcoded in script
aacsearch config set apiKey aac_sk_your_key  # Don't do this in committed scripts
```

### 2. Restrict File Permissions

```bash
# Ensure config file is only readable by you
chmod 600 ~/.aacsearch/config.json

# Check permissions
ls -la ~/.aacsearch/config.json
# Should show: -rw------- (600)
```

### 3. Use Different Keys for Different Environments

```json
{
  "profiles": {
    "development": {
      "apiKey": "aac_sk_dev_key_with_limited_permissions"
    },
    "production": {
      "apiKey": "aac_sk_prod_key_with_full_permissions"
    }
  }
}
```

### 4. Rotate Keys Regularly

```bash
# Update API key
aacsearch config set apiKey aac_sk_new_key

# Or update in specific profile
aacsearch config set apiKey aac_sk_new_prod_key --profile production
```

### 5. Use Secrets Management in CI/CD

**GitHub Actions:**
```yaml
- name: Search documents
  env:
    AACSEARCH_API_KEY: ${{ secrets.AACSEARCH_API_KEY }}
  run: aacsearch search "query"
```

**GitLab CI:**
```yaml
search:
  script:
    - aacsearch search "query"
  variables:
    AACSEARCH_API_KEY: $AACSEARCH_API_KEY
```

## Troubleshooting Configuration

### Check Current Configuration

```bash
# Show all settings
aacsearch config show

# Show specific setting
aacsearch config get apiKey
aacsearch config get endpoint

# Show with verbose output
aacsearch --verbose config show
```

### Configuration Not Loading

```bash
# Check if config file exists
ls -la ~/.aacsearch/config.json

# Check file permissions
stat ~/.aacsearch/config.json

# Validate JSON syntax
cat ~/.aacsearch/config.json | jq .
```

### Environment Variable Issues

```bash
# Check if environment variables are set
env | grep AACSEARCH

# Print specific variable
echo $AACSEARCH_API_KEY

# Test with explicit environment
AACSEARCH_LOG_LEVEL=debug aacsearch search "test"
```

### Profile Issues

```bash
# List all profiles
aacsearch config list-profiles

# Show specific profile
aacsearch config show --profile production

# Verify active profile
aacsearch config get profile
```

### Reset Configuration

```bash
# Backup current config
cp ~/.aacsearch/config.json ~/.aacsearch/config.json.backup

# Remove config
rm ~/.aacsearch/config.json

# Reconfigure
aacsearch config set apiKey aac_sk_your_key
aacsearch config set endpoint https://api.aacsearch.com/v1
```

## Advanced Configuration

### Custom Config Location

```bash
# Set custom config path
export AACSEARCH_CONFIG_PATH=/etc/aacsearch/custom-config.json

# Verify it's being used
aacsearch config show
```

### Per-Project Configuration

Create `.aacsearch.json` in your project directory:

```json
{
  "defaultCollection": "project-docs",
  "batchSize": 150,
  "outputFormat": "json"
}
```

The CLI will automatically use this when run from the project directory.

### Configuration Inheritance

Settings are merged in this order:
1. Command-line flags (highest priority)
2. Environment variables
3. Project config (`.aacsearch.json`)
4. Profile config
5. Global config
6. Default values (lowest priority)

Example:
```bash
# Global config has: timeout=30000
# Profile config has: timeout=45000
# Environment has: AACSEARCH_TIMEOUT=60000
# Command flag: --timeout 90000

# Result: 90000 (command flag wins)
```

## Next Steps

- [Commands Reference](commands.md) - Learn all CLI commands
- [Scripting Guide](scripting.md) - Automate workflows
- [Installation Guide](installation.md) - Installation help
