# CLI Commands Reference

Complete reference for all AAC Search CLI commands, options, and examples.

## Command Overview

```bash
aacsearch <command> [options]
```

Available commands:
- `search` - Perform searches across your indexed content
- `index` - Index documents and content
- `collections` - Manage document collections
- `analytics` - View search and usage analytics
- `config` - Manage CLI configuration

## Global Options

These options work with all commands:

| Option | Description |
|--------|-------------|
| `--help, -h` | Show help information |
| `--version, -v` | Show version number |
| `--profile <name>` | Use a specific configuration profile |
| `--output <format>` | Output format: `json`, `table`, `csv` (default: `table`) |
| `--verbose` | Enable verbose logging |
| `--quiet, -q` | Suppress non-essential output |
| `--no-color` | Disable colored output |

### Examples

```bash
# Show help for any command
aacsearch search --help

# Use a specific profile
aacsearch --profile production search "query"

# Get JSON output
aacsearch --output json collections list

# Verbose mode for debugging
aacsearch --verbose index ./documents
```

---

## aacsearch search

Perform searches across your indexed documents.

### Syntax

```bash
aacsearch search <query> [options]
```

### Options

| Option | Alias | Type | Description |
|--------|-------|------|-------------|
| `--collection <name>` | `-c` | string | Search within specific collection |
| `--limit <number>` | `-l` | number | Maximum results to return (default: 10) |
| `--offset <number>` | `-o` | number | Number of results to skip |
| `--filter <json>` | `-f` | string | JSON filter criteria |
| `--sort <field>` | `-s` | string | Sort by field (relevance, date, title) |
| `--order <direction>` | | string | Sort order (asc, desc) |
| `--fields <list>` | | string | Comma-separated fields to return |
| `--highlight` | | boolean | Highlight matching terms |
| `--fuzzy` | | boolean | Enable fuzzy matching |
| `--facets <fields>` | | string | Comma-separated facet fields |
| `--min-score <number>` | | number | Minimum relevance score (0-1) |

### Basic Examples

**Simple text search:**
```bash
aacsearch search "machine learning"
```

**Search in specific collection:**
```bash
aacsearch search "neural networks" --collection research-papers
```

**Limit results:**
```bash
aacsearch search "artificial intelligence" --limit 5
```

**Pagination:**
```bash
# First page (results 1-10)
aacsearch search "deep learning" --limit 10 --offset 0

# Second page (results 11-20)
aacsearch search "deep learning" --limit 10 --offset 10
```

### Advanced Examples

**Search with filters:**
```bash
# Filter by date range
aacsearch search "climate change" \
  --filter '{"date": {"gte": "2023-01-01", "lte": "2023-12-31"}}'

# Filter by multiple fields
aacsearch search "quantum computing" \
  --filter '{"author": "John Smith", "status": "published"}'

# Filter by category
aacsearch search "blockchain" \
  --filter '{"category": ["technology", "finance"]}'
```

**Sorting results:**
```bash
# Sort by date (newest first)
aacsearch search "covid vaccine" --sort date --order desc

# Sort by relevance score
aacsearch search "renewable energy" --sort relevance --order desc

# Sort by title alphabetically
aacsearch search "shakespeare" --sort title --order asc
```

**Field selection:**
```bash
# Return only specific fields
aacsearch search "python programming" --fields "title,url,snippet"

# Minimal output
aacsearch search "javascript" --fields "id,title"
```

**Highlighting:**
```bash
# Highlight matching terms in results
aacsearch search "data science" --highlight
```

**Fuzzy search:**
```bash
# Find similar matches (typo-tolerant)
aacsearch search "machne learing" --fuzzy
```

**Faceted search:**
```bash
# Get facet counts for categories
aacsearch search "smartphones" --facets "brand,price_range,rating"
```

**Minimum score threshold:**
```bash
# Only return highly relevant results
aacsearch search "kubernetes" --min-score 0.7
```

### Complex Query Examples

**Boolean search:**
```bash
# AND operator
aacsearch search "machine learning AND python"

# OR operator
aacsearch search "react OR vue OR angular"

# NOT operator
aacsearch search "databases NOT mongodb"

# Combined
aacsearch search "(python OR javascript) AND tutorial NOT beginner"
```

**Phrase search:**
```bash
# Exact phrase match
aacsearch search '"natural language processing"'
```

**Wildcard search:**
```bash
# Prefix wildcard
aacsearch search "dev*"  # matches developer, development, etc.

# Suffix wildcard
aacsearch search "*script"  # matches javascript, typescript, etc.
```

**Field-specific search:**
```bash
# Search in specific field
aacsearch search "title:kubernetes"

# Multiple fields
aacsearch search "title:docker OR content:container"
```

### Output Formats

**Table output (default):**
```bash
aacsearch search "nodejs"
```

**JSON output:**
```bash
aacsearch search "golang" --output json > results.json
```

**CSV output:**
```bash
aacsearch search "rust programming" --output csv > results.csv
```

---

## aacsearch index

Index documents and content for searching.

### Syntax

```bash
aacsearch index <path> [options]
```

### Options

| Option | Alias | Type | Description |
|--------|-------|------|-------------|
| `--collection <name>` | `-c` | string | Collection to index into (required) |
| `--type <format>` | `-t` | string | Document type (auto, json, csv, txt, pdf, md) |
| `--recursive` | `-r` | boolean | Index directories recursively |
| `--pattern <glob>` | `-p` | string | File pattern to match (e.g., "*.md") |
| `--exclude <pattern>` | | string | Pattern to exclude |
| `--batch-size <number>` | `-b` | number | Documents per batch (default: 100) |
| `--mapping <file>` | `-m` | string | Field mapping configuration file |
| `--metadata <json>` | | string | Additional metadata to add |
| `--update-existing` | | boolean | Update documents if they exist |
| `--delete-missing` | | boolean | Delete documents not in source |
| `--dry-run` | | boolean | Preview what would be indexed |
| `--parallel <number>` | | number | Parallel processing threads |

### Basic Examples

**Index a single file:**
```bash
aacsearch index document.pdf --collection my-docs
```

**Index a directory:**
```bash
aacsearch index ./documents --collection knowledge-base --recursive
```

**Index specific file types:**
```bash
aacsearch index ./content --collection blog \
  --pattern "*.md" --recursive
```

**Dry run (preview):**
```bash
aacsearch index ./data --collection test --dry-run
```

### Advanced Examples

**Index with exclusions:**
```bash
# Exclude specific patterns
aacsearch index ./project --collection codebase \
  --recursive \
  --exclude "node_modules" \
  --exclude "*.log" \
  --exclude ".git"
```

**Index with custom metadata:**
```bash
aacsearch index report.pdf --collection reports \
  --metadata '{"department": "sales", "year": 2023, "confidential": false}'
```

**Batch processing:**
```bash
# Process 50 documents at a time
aacsearch index ./large-dataset --collection big-data \
  --batch-size 50 --recursive
```

**Parallel processing:**
```bash
# Use 4 parallel threads for faster indexing
aacsearch index ./documents --collection docs \
  --recursive --parallel 4
```

**Update existing documents:**
```bash
aacsearch index ./updated-docs --collection docs \
  --update-existing --recursive
```

**Sync operation (update and delete):**
```bash
# Update existing docs and delete ones not in source
aacsearch index ./source --collection synced \
  --update-existing --delete-missing --recursive
```

**Custom field mapping:**
```bash
# Use mapping file to customize field indexing
aacsearch index ./data.json --collection products \
  --mapping mapping.json
```

Example `mapping.json`:
```json
{
  "fields": {
    "title": {"type": "text", "boost": 2.0},
    "description": {"type": "text"},
    "price": {"type": "number"},
    "category": {"type": "keyword"},
    "tags": {"type": "keyword", "array": true},
    "created_at": {"type": "date"}
  }
}
```

### Format-Specific Examples

**JSON indexing:**
```bash
# Index JSON array file
aacsearch index data.json --collection products --type json
```

**CSV indexing:**
```bash
# Index CSV with header row
aacsearch index customers.csv --collection customers --type csv
```

**Markdown indexing:**
```bash
# Index markdown documentation
aacsearch index ./docs --collection documentation \
  --pattern "*.md" --recursive
```

**PDF indexing:**
```bash
# Index PDF documents
aacsearch index ./contracts --collection legal \
  --pattern "*.pdf" --recursive
```

### Real-World Examples

**Index a blog:**
```bash
aacsearch index ./blog/posts \
  --collection blog \
  --pattern "*.md" \
  --recursive \
  --metadata '{"site": "myblog.com"}' \
  --update-existing
```

**Index product catalog:**
```bash
aacsearch index products.json \
  --collection catalog \
  --mapping product-mapping.json \
  --batch-size 200 \
  --update-existing
```

**Index code repository:**
```bash
aacsearch index ./src \
  --collection codebase \
  --pattern "*.{js,ts,py,go}" \
  --exclude "node_modules" \
  --exclude "dist" \
  --exclude "__pycache__" \
  --recursive \
  --parallel 4
```

---

## aacsearch collections

Manage document collections.

### Subcommands

- `list` - List all collections
- `create` - Create a new collection
- `delete` - Delete a collection
- `show` - Show collection details
- `update` - Update collection settings
- `stats` - Show collection statistics
- `clear` - Remove all documents from collection

### aacsearch collections list

List all collections.

```bash
aacsearch collections list [options]
```

**Options:**
- `--verbose` - Show detailed information

**Example:**
```bash
aacsearch collections list

# With details
aacsearch collections list --verbose --output json
```

### aacsearch collections create

Create a new collection.

```bash
aacsearch collections create <name> [options]
```

**Options:**
- `--description <text>` - Collection description
- `--schema <file>` - Schema definition file
- `--settings <json>` - Collection settings

**Examples:**
```bash
# Basic creation
aacsearch collections create my-collection

# With description
aacsearch collections create products \
  --description "Product catalog and inventory"

# With custom schema
aacsearch collections create articles \
  --schema schema.json \
  --description "News articles and blog posts"
```

Example `schema.json`:
```json
{
  "fields": {
    "title": {"type": "text", "required": true},
    "content": {"type": "text"},
    "author": {"type": "keyword"},
    "published_date": {"type": "date"},
    "tags": {"type": "keyword", "array": true},
    "views": {"type": "number"}
  },
  "settings": {
    "searchable_fields": ["title", "content", "tags"],
    "facet_fields": ["author", "tags"],
    "sortable_fields": ["published_date", "views"]
  }
}
```

### aacsearch collections delete

Delete a collection and all its documents.

```bash
aacsearch collections delete <name> [options]
```

**Options:**
- `--force, -f` - Skip confirmation prompt

**Examples:**
```bash
# With confirmation
aacsearch collections delete old-collection

# Force delete (no confirmation)
aacsearch collections delete temp-collection --force
```

### aacsearch collections show

Show collection details and schema.

```bash
aacsearch collections show <name> [options]
```

**Example:**
```bash
aacsearch collections show products

# JSON output
aacsearch collections show products --output json
```

### aacsearch collections update

Update collection settings.

```bash
aacsearch collections update <name> [options]
```

**Options:**
- `--description <text>` - Update description
- `--settings <json>` - Update settings

**Example:**
```bash
aacsearch collections update products \
  --description "Updated product catalog" \
  --settings '{"enable_typo_tolerance": true}'
```

### aacsearch collections stats

Show collection statistics.

```bash
aacsearch collections stats <name>
```

**Example:**
```bash
aacsearch collections stats products
```

Output:
```
Collection: products
Documents: 1,247
Total Size: 45.2 MB
Last Updated: 2023-10-15 14:32:21
Avg Document Size: 37 KB
Fields: 12
Indexed Fields: 8
```

### aacsearch collections clear

Remove all documents from a collection (keeps collection structure).

```bash
aacsearch collections clear <name> [options]
```

**Options:**
- `--force, -f` - Skip confirmation

**Example:**
```bash
aacsearch collections clear test-data --force
```

---

## aacsearch analytics

View search and usage analytics.

### Subcommands

- `search-stats` - Search query statistics
- `popular-queries` - Most popular search queries
- `failed-queries` - Queries with no results
- `usage` - API usage statistics
- `performance` - Search performance metrics

### aacsearch analytics search-stats

View search query statistics.

```bash
aacsearch analytics search-stats [options]
```

**Options:**
- `--collection <name>` - Filter by collection
- `--from <date>` - Start date (YYYY-MM-DD)
- `--to <date>` - End date (YYYY-MM-DD)
- `--interval <unit>` - Group by: hour, day, week, month

**Examples:**
```bash
# Overall statistics
aacsearch analytics search-stats

# Specific date range
aacsearch analytics search-stats \
  --from 2023-10-01 \
  --to 2023-10-31

# Daily breakdown
aacsearch analytics search-stats \
  --from 2023-10-01 \
  --to 2023-10-31 \
  --interval day

# Specific collection
aacsearch analytics search-stats \
  --collection products \
  --from 2023-10-01
```

### aacsearch analytics popular-queries

Show most popular search queries.

```bash
aacsearch analytics popular-queries [options]
```

**Options:**
- `--collection <name>` - Filter by collection
- `--limit <number>` - Number of queries to show (default: 20)
- `--from <date>` - Start date
- `--to <date>` - End date

**Example:**
```bash
# Top 20 queries
aacsearch analytics popular-queries

# Top 50 queries this month
aacsearch analytics popular-queries \
  --limit 50 \
  --from 2023-10-01 \
  --to 2023-10-31

# Top queries for specific collection
aacsearch analytics popular-queries \
  --collection blog \
  --limit 10
```

### aacsearch analytics failed-queries

Show queries that returned no results.

```bash
aacsearch analytics failed-queries [options]
```

**Options:**
- `--collection <name>` - Filter by collection
- `--limit <number>` - Number of queries to show (default: 20)
- `--from <date>` - Start date
- `--to <date>` - End date

**Example:**
```bash
aacsearch analytics failed-queries --limit 30
```

### aacsearch analytics usage

View API usage statistics.

```bash
aacsearch analytics usage [options]
```

**Options:**
- `--from <date>` - Start date
- `--to <date>` - End date
- `--breakdown` - Show breakdown by operation type

**Example:**
```bash
# Monthly usage
aacsearch analytics usage \
  --from 2023-10-01 \
  --to 2023-10-31

# With breakdown
aacsearch analytics usage --breakdown
```

### aacsearch analytics performance

View search performance metrics.

```bash
aacsearch analytics performance [options]
```

**Options:**
- `--collection <name>` - Filter by collection
- `--from <date>` - Start date
- `--to <date>` - End date

**Example:**
```bash
aacsearch analytics performance --from 2023-10-01
```

Output shows:
- Average response time
- P50, P95, P99 latencies
- Slowest queries
- Cache hit rate

---

## aacsearch config

Manage CLI configuration.

### Subcommands

- `show` - Display current configuration
- `set` - Set configuration value
- `get` - Get configuration value
- `unset` - Remove configuration value
- `list-profiles` - List all profiles
- `create-profile` - Create new profile
- `switch-profile` - Switch to different profile
- `delete-profile` - Delete a profile

### aacsearch config show

Display current configuration.

```bash
aacsearch config show [options]
```

**Options:**
- `--profile <name>` - Show specific profile

**Examples:**
```bash
# Show current config
aacsearch config show

# Show specific profile
aacsearch config show --profile production
```

### aacsearch config set

Set a configuration value.

```bash
aacsearch config set <key> <value> [options]
```

**Options:**
- `--profile <name>` - Set in specific profile
- `--global` - Set in global config

**Examples:**
```bash
# Set API key
aacsearch config set apiKey aac_sk_your_key_here

# Set endpoint
aacsearch config set endpoint https://api.aacsearch.com/v1

# Set default collection
aacsearch config set defaultCollection products

# Set in specific profile
aacsearch config set apiKey aac_sk_prod_key --profile production

# Set output format preference
aacsearch config set outputFormat json

# Set timeout
aacsearch config set timeout 30000
```

### aacsearch config get

Get a configuration value.

```bash
aacsearch config get <key> [options]
```

**Example:**
```bash
aacsearch config get apiKey
aacsearch config get endpoint --profile production
```

### aacsearch config unset

Remove a configuration value.

```bash
aacsearch config unset <key> [options]
```

**Example:**
```bash
aacsearch config unset defaultCollection
```

### aacsearch config list-profiles

List all configuration profiles.

```bash
aacsearch config list-profiles
```

### aacsearch config create-profile

Create a new configuration profile.

```bash
aacsearch config create-profile <name> [options]
```

**Options:**
- `--copy-from <profile>` - Copy settings from existing profile

**Examples:**
```bash
# Create empty profile
aacsearch config create-profile staging

# Copy from existing
aacsearch config create-profile production --copy-from default
```

### aacsearch config switch-profile

Switch to a different profile.

```bash
aacsearch config switch-profile <name>
```

**Example:**
```bash
aacsearch config switch-profile production
```

### aacsearch config delete-profile

Delete a configuration profile.

```bash
aacsearch config delete-profile <name> [options]
```

**Options:**
- `--force, -f` - Skip confirmation

**Example:**
```bash
aacsearch config delete-profile old-profile --force
```

---

## Shell Completion

Enable tab completion for your shell.

### Bash

```bash
aacsearch completion bash >> ~/.bashrc
source ~/.bashrc
```

### Zsh

```bash
aacsearch completion zsh >> ~/.zshrc
source ~/.zshrc
```

### Fish

```bash
aacsearch completion fish > ~/.config/fish/completions/aacsearch.fish
```

---

## Tips and Tricks

### Command Aliases

Create shell aliases for common commands:

```bash
# Add to ~/.bashrc or ~/.zshrc
alias aacs='aacsearch'
alias aacs-search='aacsearch search'
alias aacs-index='aacsearch index'
```

### JSON Processing with jq

Combine with `jq` for powerful JSON manipulation:

```bash
# Extract just titles from search results
aacsearch search "query" --output json | jq '.results[].title'

# Get total result count
aacsearch search "query" --output json | jq '.total'

# Filter results with jq
aacsearch search "query" --output json | \
  jq '.results[] | select(.score > 0.8)'
```

### Watch Mode

Monitor search results in real-time:

```bash
watch -n 5 'aacsearch search "trending topic" --limit 5'
```

### Piping Results

```bash
# Save search results
aacsearch search "query" --output json > results.json

# Chain with other tools
aacsearch search "articles" --output csv | column -t -s,

# Count results
aacsearch search "query" --output json | jq '.total'
```

---

## Exit Codes

The CLI uses standard exit codes:

- `0` - Success
- `1` - General error
- `2` - Invalid arguments
- `3` - API error
- `4` - Authentication error
- `5` - Network error
- `130` - Interrupted by user (Ctrl+C)

Use in scripts:

```bash
if aacsearch search "query" > /dev/null 2>&1; then
  echo "Results found"
else
  echo "No results or error occurred"
fi
```

---

## Next Steps

- [Configuration Guide](configuration.md) - Advanced configuration options
- [Scripting Guide](scripting.md) - Automate with bash scripts and CI/CD
- [API Documentation](../api/overview.md) - Direct API usage
