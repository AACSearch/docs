# Scripting and Automation Guide

Learn how to use the AAC Search CLI in scripts, automate workflows, and integrate with CI/CD pipelines.

## Basic Scripting

### Simple Bash Scripts

Create reusable scripts for common tasks.

#### Example: Daily Search Report

```bash
#!/bin/bash
# daily-search-report.sh - Generate daily search analytics report

# Configuration
OUTPUT_DIR="./reports"
DATE=$(date +%Y-%m-%d)
REPORT_FILE="${OUTPUT_DIR}/search-report-${DATE}.json"

# Create output directory
mkdir -p "$OUTPUT_DIR"

# Generate report
echo "Generating search report for $DATE..."

aacsearch analytics search-stats \
  --from "$DATE" \
  --to "$DATE" \
  --output json > "$REPORT_FILE"

aacsearch analytics popular-queries \
  --from "$DATE" \
  --to "$DATE" \
  --limit 20 \
  --output json >> "$REPORT_FILE"

echo "Report saved to: $REPORT_FILE"
```

Make it executable and run:

```bash
chmod +x daily-search-report.sh
./daily-search-report.sh
```

#### Example: Bulk Search Script

```bash
#!/bin/bash
# bulk-search.sh - Search multiple queries from a file

# Usage: ./bulk-search.sh queries.txt

if [ -z "$1" ]; then
  echo "Usage: $0 <queries-file>"
  exit 1
fi

QUERIES_FILE="$1"
OUTPUT_DIR="./search-results"
TIMESTAMP=$(date +%Y%m%d-%H%M%S)

mkdir -p "$OUTPUT_DIR"

# Read queries line by line
while IFS= read -r query; do
  # Skip empty lines and comments
  [[ -z "$query" || "$query" =~ ^# ]] && continue

  # Sanitize query for filename
  filename=$(echo "$query" | tr ' ' '_' | tr -cd '[:alnum:]_-')
  output_file="${OUTPUT_DIR}/${filename}-${TIMESTAMP}.json"

  echo "Searching: $query"

  aacsearch search "$query" \
    --limit 10 \
    --output json > "$output_file"

  # Rate limiting - wait 1 second between requests
  sleep 1
done < "$QUERIES_FILE"

echo "All searches complete. Results in: $OUTPUT_DIR"
```

Example `queries.txt`:
```
machine learning
artificial intelligence
deep learning
neural networks
# This is a comment
natural language processing
```

#### Example: Index Automation

```bash
#!/bin/bash
# auto-index.sh - Automatically index new documents

SOURCE_DIR="/path/to/documents"
COLLECTION="my-collection"
LOG_FILE="./indexing.log"
LOCK_FILE="/tmp/auto-index.lock"

# Prevent concurrent runs
if [ -f "$LOCK_FILE" ]; then
  echo "Indexing already in progress. Exiting."
  exit 0
fi

touch "$LOCK_FILE"

# Function to clean up on exit
cleanup() {
  rm -f "$LOCK_FILE"
}
trap cleanup EXIT

# Log function
log() {
  echo "[$(date +'%Y-%m-%d %H:%M:%S')] $1" | tee -a "$LOG_FILE"
}

log "Starting indexing job"

# Index documents
aacsearch index "$SOURCE_DIR" \
  --collection "$COLLECTION" \
  --recursive \
  --pattern "*.{md,pdf,txt}" \
  --update-existing \
  --batch-size 100 \
  --parallel 4 2>&1 | tee -a "$LOG_FILE"

EXIT_CODE=${PIPESTATUS[0]}

if [ $EXIT_CODE -eq 0 ]; then
  log "Indexing completed successfully"
else
  log "Indexing failed with exit code: $EXIT_CODE"
  exit $EXIT_CODE
fi

# Get collection stats
aacsearch collections stats "$COLLECTION" >> "$LOG_FILE"

log "Indexing job finished"
```

### Error Handling

Robust scripts should handle errors appropriately:

```bash
#!/bin/bash
# robust-search.sh - Search with error handling

set -e  # Exit on error
set -u  # Exit on undefined variable
set -o pipefail  # Exit on pipe failure

# Configuration
QUERY="$1"
COLLECTION="${2:-default}"
MAX_RETRIES=3
RETRY_DELAY=5

# Function to retry commands
retry() {
  local retries=$1
  shift
  local command="$@"
  local count=0

  until $command; do
    exit_code=$?
    count=$((count + 1))

    if [ $count -lt $retries ]; then
      echo "Command failed with exit code $exit_code. Retry $count/$retries..."
      sleep $RETRY_DELAY
    else
      echo "Command failed after $retries attempts"
      return $exit_code
    fi
  done
}

# Function to check if CLI is installed
check_cli() {
  if ! command -v aacsearch &> /dev/null; then
    echo "Error: aacsearch CLI not found"
    echo "Install with: npm install -g @aacsearch/cli"
    exit 1
  fi
}

# Function to validate configuration
check_config() {
  if ! aacsearch config get apiKey &> /dev/null; then
    echo "Error: API key not configured"
    echo "Set with: aacsearch config set apiKey YOUR_KEY"
    exit 1
  fi
}

# Main script
main() {
  check_cli
  check_config

  echo "Searching for: $QUERY"
  echo "Collection: $COLLECTION"

  # Search with retry
  if retry $MAX_RETRIES aacsearch search "$QUERY" \
    --collection "$COLLECTION" \
    --limit 10 \
    --output json > results.json; then

    echo "Search successful"

    # Process results with jq
    if command -v jq &> /dev/null; then
      result_count=$(jq '.total' results.json)
      echo "Found $result_count results"
    fi
  else
    echo "Search failed after retries"
    exit 1
  fi
}

# Run main function
main "$@"
```

### Working with JSON Output

Use `jq` to process JSON output:

```bash
#!/bin/bash
# process-results.sh - Process search results with jq

QUERY="$1"

# Search and get JSON output
aacsearch search "$QUERY" --output json > raw-results.json

# Extract just titles
jq -r '.results[].title' raw-results.json

# Filter by score
jq '.results[] | select(.score > 0.8)' raw-results.json

# Extract specific fields
jq '.results[] | {title: .title, score: .score, url: .url}' raw-results.json

# Count results
total=$(jq '.total' raw-results.json)
echo "Total results: $total"

# Get top result
jq '.results[0]' raw-results.json

# Create summary
jq '{
  query: .query,
  total: .total,
  top_results: [.results[0:3] | .[] | {title: .title, score: .score}]
}' raw-results.json > summary.json

echo "Summary saved to summary.json"
```

## Scheduled Automation

### Cron Jobs

Automate tasks with cron:

```bash
# Edit crontab
crontab -e
```

#### Example: Index Documents Every Hour

```cron
# Index documents every hour
0 * * * * /home/user/scripts/auto-index.sh >> /var/log/aacsearch-index.log 2>&1
```

#### Example: Generate Daily Reports

```cron
# Generate analytics report daily at 6 AM
0 6 * * * /home/user/scripts/daily-search-report.sh >> /var/log/aacsearch-reports.log 2>&1
```

#### Example: Weekly Collection Cleanup

```cron
# Clean up old documents every Sunday at 2 AM
0 2 * * 0 /home/user/scripts/cleanup-collections.sh >> /var/log/aacsearch-cleanup.log 2>&1
```

Example `cleanup-collections.sh`:

```bash
#!/bin/bash
# cleanup-collections.sh - Remove old indexed documents

COLLECTION="archive"
CUTOFF_DATE=$(date -d "90 days ago" +%Y-%m-%d)

echo "Removing documents older than $CUTOFF_DATE from $COLLECTION"

# This would typically use a custom script or API call
# to filter and remove old documents based on date
aacsearch search "date:<$CUTOFF_DATE" \
  --collection "$COLLECTION" \
  --output json | \
  jq -r '.results[].id' | \
  while read -r doc_id; do
    echo "Would delete document: $doc_id"
    # aacsearch delete --id "$doc_id" --collection "$COLLECTION"
  done

echo "Cleanup complete"
```

### Systemd Timers (Linux)

Alternative to cron using systemd:

**Create service file:** `/etc/systemd/system/aacsearch-index.service`

```ini
[Unit]
Description=AAC Search Indexing Service
After=network.target

[Service]
Type=oneshot
User=your-user
ExecStart=/home/user/scripts/auto-index.sh
StandardOutput=journal
StandardError=journal
```

**Create timer file:** `/etc/systemd/system/aacsearch-index.timer`

```ini
[Unit]
Description=Run AAC Search Indexing Hourly
Requires=aacsearch-index.service

[Timer]
OnCalendar=hourly
Persistent=true

[Install]
WantedBy=timers.target
```

**Enable and start:**

```bash
sudo systemctl enable aacsearch-index.timer
sudo systemctl start aacsearch-index.timer
sudo systemctl status aacsearch-index.timer
```

## CI/CD Integration

### GitHub Actions

Integrate AAC Search into your GitHub workflows.

#### Example: Index Documentation on Push

`.github/workflows/index-docs.yml`:

```yaml
name: Index Documentation

on:
  push:
    branches: [main]
    paths:
      - 'docs/**'
      - '**.md'
  workflow_dispatch:

jobs:
  index:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v3

      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '18'

      - name: Install AAC Search CLI
        run: npm install -g @aacsearch/cli

      - name: Configure CLI
        env:
          AACSEARCH_API_KEY: ${{ secrets.AACSEARCH_API_KEY }}
        run: |
          aacsearch config set apiKey "$AACSEARCH_API_KEY"
          aacsearch config set endpoint "https://api.aacsearch.com/v1"

      - name: Index documentation
        run: |
          aacsearch index ./docs \
            --collection documentation \
            --recursive \
            --pattern "*.md" \
            --update-existing \
            --batch-size 100

      - name: Verify indexing
        run: |
          aacsearch collections stats documentation
```

#### Example: Search Quality Check

`.github/workflows/search-quality.yml`:

```yaml
name: Search Quality Check

on:
  schedule:
    - cron: '0 9 * * 1'  # Every Monday at 9 AM
  workflow_dispatch:

jobs:
  quality-check:
    runs-on: ubuntu-latest

    steps:
      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '18'

      - name: Install dependencies
        run: |
          npm install -g @aacsearch/cli
          sudo apt-get install -y jq

      - name: Configure CLI
        env:
          AACSEARCH_API_KEY: ${{ secrets.AACSEARCH_API_KEY }}
        run: |
          aacsearch config set apiKey "$AACSEARCH_API_KEY"

      - name: Check failed queries
        id: failed_queries
        run: |
          aacsearch analytics failed-queries \
            --from $(date -d '7 days ago' +%Y-%m-%d) \
            --limit 50 \
            --output json > failed-queries.json

          count=$(jq length failed-queries.json)
          echo "failed_count=$count" >> $GITHUB_OUTPUT

      - name: Generate report
        run: |
          aacsearch analytics popular-queries \
            --from $(date -d '7 days ago' +%Y-%m-%d) \
            --limit 20 \
            --output json > popular-queries.json

          aacsearch analytics search-stats \
            --from $(date -d '7 days ago' +%Y-%m-%d) \
            --output json > search-stats.json

      - name: Upload reports
        uses: actions/upload-artifact@v3
        with:
          name: search-quality-reports
          path: |
            failed-queries.json
            popular-queries.json
            search-stats.json

      - name: Alert on high failure rate
        if: steps.failed_queries.outputs.failed_count > 100
        uses: actions/github-script@v6
        with:
          script: |
            github.rest.issues.create({
              owner: context.repo.owner,
              repo: context.repo.repo,
              title: 'High Search Failure Rate Detected',
              body: 'Failed queries count: ${{ steps.failed_queries.outputs.failed_count }}'
            })
```

### GitLab CI

`.gitlab-ci.yml`:

```yaml
stages:
  - index
  - verify

variables:
  AACSEARCH_ENDPOINT: "https://api.aacsearch.com/v1"

before_script:
  - npm install -g @aacsearch/cli
  - aacsearch config set apiKey "$AACSEARCH_API_KEY"
  - aacsearch config set endpoint "$AACSEARCH_ENDPOINT"

index_docs:
  stage: index
  script:
    - |
      aacsearch index ./docs \
        --collection "$CI_PROJECT_NAME" \
        --recursive \
        --pattern "*.md" \
        --update-existing \
        --metadata "{\"branch\": \"$CI_COMMIT_BRANCH\", \"commit\": \"$CI_COMMIT_SHA\"}"
  only:
    - main
    - develop

verify_search:
  stage: verify
  script:
    - aacsearch search "test query" --collection "$CI_PROJECT_NAME" --limit 5
    - aacsearch collections stats "$CI_PROJECT_NAME"
  only:
    - main
```

### Jenkins Pipeline

`Jenkinsfile`:

```groovy
pipeline {
    agent any

    environment {
        AACSEARCH_API_KEY = credentials('aacsearch-api-key')
        COLLECTION_NAME = 'jenkins-docs'
    }

    stages {
        stage('Install CLI') {
            steps {
                sh 'npm install -g @aacsearch/cli'
            }
        }

        stage('Configure') {
            steps {
                sh '''
                    aacsearch config set apiKey "$AACSEARCH_API_KEY"
                    aacsearch config set endpoint "https://api.aacsearch.com/v1"
                '''
            }
        }

        stage('Index Documentation') {
            steps {
                sh '''
                    aacsearch index ./docs \
                        --collection "$COLLECTION_NAME" \
                        --recursive \
                        --pattern "*.md" \
                        --update-existing \
                        --batch-size 100
                '''
            }
        }

        stage('Verify') {
            steps {
                sh 'aacsearch collections stats "$COLLECTION_NAME"'
            }
        }
    }

    post {
        success {
            echo 'Indexing completed successfully'
        }
        failure {
            echo 'Indexing failed'
            mail to: 'team@example.com',
                 subject: "Failed Pipeline: ${currentBuild.fullDisplayName}",
                 body: "Indexing failed for ${env.BUILD_URL}"
        }
    }
}
```

### CircleCI

`.circleci/config.yml`:

```yaml
version: 2.1

jobs:
  index-docs:
    docker:
      - image: cimg/node:18.0

    steps:
      - checkout

      - run:
          name: Install AAC Search CLI
          command: npm install -g @aacsearch/cli

      - run:
          name: Configure CLI
          command: |
            aacsearch config set apiKey "$AACSEARCH_API_KEY"
            aacsearch config set endpoint "https://api.aacsearch.com/v1"

      - run:
          name: Index documents
          command: |
            aacsearch index ./docs \
              --collection documentation \
              --recursive \
              --update-existing

      - run:
          name: Verify indexing
          command: aacsearch collections stats documentation

workflows:
  version: 2
  index-on-push:
    jobs:
      - index-docs:
          filters:
            branches:
              only: main
```

## Batch Operations

### Processing Multiple Collections

```bash
#!/bin/bash
# batch-collections.sh - Process multiple collections

COLLECTIONS=("docs" "blog" "knowledge-base" "tutorials")

for collection in "${COLLECTIONS[@]}"; do
  echo "Processing collection: $collection"

  # Get stats
  echo "Stats for $collection:"
  aacsearch collections stats "$collection"

  # Run test search
  echo "Testing search in $collection:"
  aacsearch search "test" --collection "$collection" --limit 3

  echo "---"
done
```

### Parallel Processing

Process multiple tasks in parallel:

```bash
#!/bin/bash
# parallel-index.sh - Index multiple directories in parallel

# Array of directories to index
DIRS=(
  "/path/to/docs1:collection1"
  "/path/to/docs2:collection2"
  "/path/to/docs3:collection3"
)

# Function to index a directory
index_dir() {
  local dir_collection="$1"
  local dir="${dir_collection%%:*}"
  local collection="${dir_collection##*:}"

  echo "Indexing $dir into $collection"

  aacsearch index "$dir" \
    --collection "$collection" \
    --recursive \
    --update-existing \
    --batch-size 100

  echo "Completed indexing $collection"
}

export -f index_dir

# Index in parallel (4 jobs at a time)
printf '%s\n' "${DIRS[@]}" | xargs -P 4 -I {} bash -c 'index_dir "$@"' _ {}

echo "All indexing jobs complete"
```

Using GNU Parallel:

```bash
# Install GNU Parallel
# Ubuntu/Debian: apt-get install parallel
# macOS: brew install parallel

# Index multiple directories in parallel
parallel -j 4 \
  aacsearch index {} --collection {/} --recursive ::: \
  /path/to/dir1 /path/to/dir2 /path/to/dir3

# Process queries in parallel
cat queries.txt | parallel -j 8 \
  aacsearch search {} --limit 5 --output json '>' {}.json
```

### Bulk Data Import

```bash
#!/bin/bash
# bulk-import.sh - Import data from multiple JSON files

DATA_DIR="./import-data"
COLLECTION="bulk-import"
TEMP_DIR="/tmp/aacsearch-import"

mkdir -p "$TEMP_DIR"

# Combine all JSON files
echo "[" > "$TEMP_DIR/combined.json"

first=true
for file in "$DATA_DIR"/*.json; do
  if [ "$first" = true ]; then
    first=false
  else
    echo "," >> "$TEMP_DIR/combined.json"
  fi

  cat "$file" >> "$TEMP_DIR/combined.json"
done

echo "]" >> "$TEMP_DIR/combined.json"

# Index combined file
echo "Importing data to collection: $COLLECTION"

aacsearch index "$TEMP_DIR/combined.json" \
  --collection "$COLLECTION" \
  --type json \
  --batch-size 500 \
  --parallel 4

# Cleanup
rm -rf "$TEMP_DIR"

echo "Import complete"
aacsearch collections stats "$COLLECTION"
```

## Monitoring and Alerting

### Health Check Script

```bash
#!/bin/bash
# health-check.sh - Monitor CLI and API health

set -e

ALERT_EMAIL="admin@example.com"
LOG_FILE="/var/log/aacsearch-health.log"

log() {
  echo "[$(date +'%Y-%m-%d %H:%M:%S')] $1" | tee -a "$LOG_FILE"
}

send_alert() {
  local subject="$1"
  local message="$2"

  echo "$message" | mail -s "$subject" "$ALERT_EMAIL"
  log "ALERT: $subject"
}

# Check if CLI is installed
if ! command -v aacsearch &> /dev/null; then
  send_alert "AAC Search CLI Missing" "CLI not found on system"
  exit 1
fi

# Check API connectivity
if ! aacsearch collections list &> /dev/null; then
  send_alert "AAC Search API Unreachable" "Cannot connect to API"
  exit 1
fi

# Check response time
start_time=$(date +%s)
aacsearch search "test" --limit 1 &> /dev/null
end_time=$(date +%s)
duration=$((end_time - start_time))

if [ $duration -gt 5 ]; then
  send_alert "AAC Search Slow Response" "Search took ${duration} seconds"
fi

# Check error rate
errors=$(aacsearch analytics failed-queries --from $(date -d '1 hour ago' +%Y-%m-%d) --output json | jq length)

if [ "$errors" -gt 50 ]; then
  send_alert "High Error Rate" "Failed queries: $errors in last hour"
fi

log "Health check passed"
```

### Performance Monitoring

```bash
#!/bin/bash
# monitor-performance.sh - Track search performance

OUTPUT_DIR="./performance-logs"
mkdir -p "$OUTPUT_DIR"

# Sample queries
QUERIES=(
  "machine learning"
  "artificial intelligence"
  "data science"
)

for query in "${QUERIES[@]}"; do
  echo "Testing: $query"

  # Measure response time
  start=$(date +%s%N)

  aacsearch search "$query" \
    --limit 10 \
    --output json > /dev/null

  end=$(date +%s%N)

  # Calculate duration in milliseconds
  duration=$(( (end - start) / 1000000 ))

  # Log result
  echo "$(date +'%Y-%m-%d %H:%M:%S'),$query,$duration" >> \
    "$OUTPUT_DIR/performance-$(date +%Y-%m-%d).csv"

  echo "Duration: ${duration}ms"
done
```

## Best Practices

### 1. Use Configuration Profiles

```bash
# Create environment-specific profiles
aacsearch config create-profile production
aacsearch config create-profile staging

# Use in scripts
aacsearch --profile production search "query"
```

### 2. Implement Proper Error Handling

```bash
if ! aacsearch search "query" > results.json 2>&1; then
  echo "Search failed" >&2
  exit 1
fi
```

### 3. Add Logging

```bash
LOG_FILE="./aacsearch.log"

# Log all operations
aacsearch index ./docs --collection docs 2>&1 | tee -a "$LOG_FILE"
```

### 4. Use Environment Variables for Secrets

```bash
# Don't hardcode API keys
export AACSEARCH_API_KEY="$SECURE_KEY_FROM_VAULT"
aacsearch search "query"
```

### 5. Implement Rate Limiting

```bash
# Add delays between requests
for query in "${queries[@]}"; do
  aacsearch search "$query"
  sleep 1  # Wait 1 second between requests
done
```

### 6. Validate Input

```bash
# Validate arguments
if [ -z "$1" ]; then
  echo "Usage: $0 <query>" >&2
  exit 1
fi

# Sanitize input
query=$(echo "$1" | tr -d '\n\r')
```

### 7. Use Atomic Operations

```bash
# Write to temp file first, then move
aacsearch search "query" --output json > results.tmp
mv results.tmp results.json
```

### 8. Implement Retry Logic

```bash
retry_count=0
max_retries=3

while [ $retry_count -lt $max_retries ]; do
  if aacsearch search "query"; then
    break
  fi

  retry_count=$((retry_count + 1))
  sleep 2
done
```

## Next Steps

- [Commands Reference](commands.md) - All CLI commands
- [Configuration Guide](configuration.md) - Advanced configuration
- [API Documentation](../api/overview.md) - Direct API usage
