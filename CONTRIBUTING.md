# Contributing to AACSearch Documentation

Thank you for your interest in contributing to the AACSearch documentation! This guide will help you understand our documentation standards and contribution process.

## Table of Contents

- [Writing Guidelines](#writing-guidelines)
- [Documentation Structure](#documentation-structure)
- [Content Standards](#content-standards)
- [Contribution Process](#contribution-process)
- [Style Guide](#style-guide)
- [Code of Conduct](#code-of-conduct)
- [Getting Help](#getting-help)

## Writing Guidelines

### General Principles

#### 1. Use Clear, Concise Language

- Write in active voice whenever possible
- Use short sentences and paragraphs
- Avoid jargon unless necessary (and explain it when used)
- Be direct and specific
- Write for a global audience (avoid idioms and cultural references)

**Good Example:**
```markdown
Configure your API key to authenticate requests.
```

**Avoid:**
```markdown
You might want to think about potentially configuring your API key, which would be necessary for the authentication of requests.
```

#### 2. Include Code Examples for All Concepts

Every technical concept should have at least one code example. Examples help users understand how to implement features in practice.

**Required Elements:**
- Show complete, runnable code
- Include necessary imports and dependencies
- Demonstrate real-world usage
- Add comments to explain complex parts
- Show expected output when relevant

**Example:**
````markdown
### Performing a Basic Search

```javascript
import { AACSearchClient } from '@aacsearch/sdk';

// Initialize the client with your API key
const client = new AACSearchClient({
  apiKey: process.env.AACSEARCH_API_KEY
});

// Perform a search query
const results = await client.search({
  query: 'machine learning',
  limit: 10
});

console.log(`Found ${results.total} results`);
// Output: Found 42 results
```
````

#### 3. Provide Both Basic and Advanced Examples

Structure your documentation to serve users at different skill levels:

**Basic Example** - Shows the simplest way to accomplish a task:
```javascript
// Basic: Simple search
const results = await client.search('laptop');
```

**Advanced Example** - Demonstrates more complex features:
```javascript
// Advanced: Search with filters, facets, and custom scoring
const results = await client.search({
  query: 'laptop',
  filters: {
    price: { $gte: 500, $lte: 1500 },
    brand: { $in: ['Dell', 'HP', 'Apple'] }
  },
  facets: ['brand', 'price_range', 'rating'],
  boost: {
    rating: 2.0,
    popularity: 1.5
  },
  sortBy: [
    { field: 'relevance', order: 'desc' },
    { field: 'price', order: 'asc' }
  ]
});
```

#### 4. Keep Documentation Up-to-Date

- Include version numbers when introducing new features
- Mark deprecated features clearly
- Update examples when APIs change
- Maintain compatibility notes
- Link to migration guides for breaking changes

**Example:**
```markdown
## Semantic Search

> Added in v2.0.0

The semantic search feature uses AI-powered embeddings to understand query intent.

**Note:** This feature requires the Premium or Enterprise plan.

**Deprecated in v3.0.0:** The `semanticSearch()` method has been replaced with the unified `search()` method with `semantic: true` option. See the [v3.0 Migration Guide](./migration/v3.md).
```

## Documentation Structure

### Standard Documentation Template

Each major topic should follow this structure:

```markdown
# [Feature/Topic Name]

## Overview

Brief introduction (2-3 paragraphs) explaining:
- What this feature/topic is
- Why it's useful
- When to use it

## Prerequisites

- Required version: AACSearch SDK v2.0+
- Dependencies: Node.js 16+
- Required knowledge: Basic JavaScript

## Quick Start

Minimal working example to get started quickly.

## Basic Usage

Step-by-step guide with complete code examples.

## Advanced Features

More complex use cases and configurations.

## API Reference

Detailed parameter descriptions, types, and return values.

## Examples

### Example 1: [Descriptive Title]

Code example with explanation.

### Example 2: [Descriptive Title]

Another example showing different use case.

## Best Practices

- Recommended patterns
- Performance tips
- Security considerations

## Troubleshooting

Common issues and solutions.

## Related Documentation

- [Link to related topic 1](./related-topic-1.md)
- [Link to related topic 2](./related-topic-2.md)

## Additional Resources

- External links
- Video tutorials
- Blog posts
```

### Directory Organization

Follow this structure for organizing documentation:

```
docs/
├── README.md                    # Main documentation index
├── CONTRIBUTING.md              # This file
├── quickstart.md                # Quick start guide
├── installation.md              # Installation instructions
├── authentication.md            # Authentication setup
│
├── sdk/                         # SDK-specific documentation
│   ├── javascript/
│   │   ├── README.md           # JavaScript SDK overview
│   │   ├── getting-started.md
│   │   ├── api-reference.md
│   │   └── examples/
│   │       ├── basic.md
│   │       └── advanced.md
│   └── python/
│       ├── README.md
│       └── ...
│
├── integrations/                # Framework integrations
│   ├── react/
│   ├── nextjs/
│   └── vue/
│
├── api/                         # API documentation
│   ├── rest/
│   └── graphql/
│
└── examples/                    # Cross-cutting examples
    ├── use-cases/
    └── tutorials/
```

### Navigation Structure

#### Main README

The main README.md should:
- Provide a comprehensive table of contents
- Group related documentation logically
- Include quick navigation for different user types
- Link to all major documentation sections
- Highlight new or important features

#### Section READMEs

Each major section should have a README.md that:
- Introduces the section topic
- Lists all documents in that section
- Provides navigation to related sections
- Includes getting started information

### Code Examples Organization

Organize code examples by:

1. **Complexity** - Basic examples first, advanced examples later
2. **Use Case** - Group examples by what users want to accomplish
3. **Language/Framework** - Separate examples by technology when needed

**Example Directory:**
```
examples/
├── basic/
│   ├── simple-search.md
│   ├── filtering.md
│   └── pagination.md
├── advanced/
│   ├── custom-scoring.md
│   ├── faceted-search.md
│   └── geosearch.md
└── use-cases/
    ├── ecommerce-product-search.md
    ├── documentation-search.md
    └── autocomplete.md
```

### Troubleshooting Sections

Include troubleshooting sections that address:

1. **Common Errors** - Frequent issues users encounter
2. **Error Messages** - Specific error codes and their solutions
3. **Configuration Problems** - Setup and configuration issues
4. **Performance Issues** - Slow queries or high latency
5. **Integration Problems** - Framework-specific issues

**Template:**
```markdown
## Troubleshooting

### Common Issues

#### Issue: "Invalid API Key" Error

**Symptoms:**
- Error message: `AuthenticationError: Invalid API key`
- HTTP Status: 401

**Causes:**
- API key not set in environment variables
- Incorrect API key format
- API key expired or revoked

**Solutions:**

1. Verify your API key in the dashboard:
   ```bash
   # Check if API key is set
   echo $AACSEARCH_API_KEY
   ```

2. Ensure correct format:
   ```javascript
   // Correct format: aacsearch_live_...
   const client = new AACSearchClient({
     apiKey: 'aacsearch_live_1234567890abcdef'
   });
   ```

3. Generate a new API key if needed: [Dashboard](https://dashboard.aacsearch.com/keys)

**See Also:**
- [Authentication Guide](./authentication.md)
- [API Key Management](./security/api-keys.md)
```

## Content Standards

### Complete, Runnable Code Examples

All code examples must be:

#### 1. Complete

Include all necessary code to run the example:

**Good:**
```javascript
// Import required dependencies
import { AACSearchClient } from '@aacsearch/sdk';
import dotenv from 'dotenv';

// Load environment variables
dotenv.config();

// Initialize client
const client = new AACSearchClient({
  apiKey: process.env.AACSEARCH_API_KEY
});

// Execute search
async function performSearch() {
  try {
    const results = await client.search({
      query: 'laptop',
      limit: 10
    });

    console.log(`Found ${results.total} results`);
    return results;
  } catch (error) {
    console.error('Search failed:', error.message);
  }
}

performSearch();
```

**Avoid:**
```javascript
// Incomplete example - missing imports, initialization
const results = await client.search('laptop');
```

#### 2. Runnable

Examples should work without modification (except for API keys):

- Use realistic data
- Include error handling
- Show actual output
- Test all examples before publishing

#### 3. Well-Commented

Add comments to explain:
- What each section does
- Why certain approaches are used
- Important parameters
- Expected output

```javascript
// Initialize the client with optional configuration
const client = new AACSearchClient({
  apiKey: process.env.AACSEARCH_API_KEY,
  // Increase timeout for large datasets
  timeout: 30000,
  // Enable request logging for debugging
  debug: process.env.NODE_ENV === 'development'
});
```

#### 4. Language-Specific

Show examples in the appropriate language for the context:

**JavaScript/TypeScript:**
```typescript
interface SearchOptions {
  query: string;
  limit?: number;
  offset?: number;
}

async function search(options: SearchOptions): Promise<SearchResults> {
  return await client.search(options);
}
```

**Python:**
```python
from typing import Optional
from aacsearch import AACSearchClient, SearchResults

def search(query: str, limit: Optional[int] = 10) -> SearchResults:
    """Perform a search query with optional limit."""
    return client.search(query=query, limit=limit)
```

**cURL (REST API):**
```bash
curl -X POST https://api.aacsearch.com/v1/search \
  -H "Authorization: Bearer $AACSEARCH_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "query": "laptop",
    "limit": 10
  }'
```

### High-Quality Images

When including images, screenshots, or diagrams:

#### 1. Image Requirements

- **Format:** PNG for screenshots, SVG for diagrams when possible
- **Resolution:** Minimum 1200px width for full-width images
- **File Size:** Optimize images (use tools like ImageOptim, TinyPNG)
- **Naming:** Use descriptive filenames (`search-results-page.png`, not `img1.png`)

#### 2. Consistent Styling

Maintain visual consistency:
- Use the same browser/theme for all screenshots
- Crop images to relevant content
- Add borders or shadows for context when needed
- Use annotations sparingly and consistently

#### 3. Dark Mode Considerations

- Provide both light and dark mode screenshots when relevant
- Use neutral backgrounds for diagrams
- Ensure text is readable in both themes

#### 4. Image Organization

```
docs/
├── images/
│   ├── setup/
│   │   ├── api-key-generation.png
│   │   └── dashboard-overview.png
│   ├── features/
│   │   ├── search-interface.png
│   │   └── faceted-search.png
│   └── diagrams/
│       ├── architecture.svg
│       └── data-flow.svg
```

#### 5. Image Inclusion

```markdown
![API Key Generation in Dashboard](./images/setup/api-key-generation.png)

*Figure 1: Generate a new API key in the AACSearch dashboard*
```

### Relative Links for Internal Documentation

Always use relative links for internal documentation:

**Good:**
```markdown
- See the [Authentication Guide](./authentication.md)
- Learn about [React Integration](./integrations/react/components.md)
- Check the [REST API docs](./api/rest/search.md)
```

**Avoid:**
```markdown
- See the [Authentication Guide](https://github.com/AACSearch/docs/blob/main/authentication.md)
- Learn about [React Integration](/docs/integrations/react/components.md)
```

#### Link Types

1. **Same Directory:**
   ```markdown
   [Installation Guide](./installation.md)
   ```

2. **Parent Directory:**
   ```markdown
   [Back to SDK Overview](../README.md)
   ```

3. **Subdirectory:**
   ```markdown
   [React Components](./integrations/react/components.md)
   ```

4. **Anchor Links:**
   ```markdown
   [See Troubleshooting](#troubleshooting)
   [API Reference](./api-reference.md#search-method)
   ```

### Version Specification for Features

Clearly indicate version requirements and feature availability:

#### 1. Version Badges

```markdown
# Semantic Search

> Added in: v2.0.0 | SDK Support: JavaScript v2.0+, Python v1.5+
```

#### 2. Version Tables

For complex features spanning multiple versions:

```markdown
## Feature Availability

| Feature | Version | SDK Support | Plan Required |
|---------|---------|-------------|---------------|
| Basic Search | v1.0+ | All | All Plans |
| Semantic Search | v2.0+ | JS v2.0+, Python v1.5+ | Premium+ |
| Vector Search | v2.5+ | JS v2.5+, Python v2.0+ | Enterprise |
| Geosearch | v3.0+ | All v3.0+ | Premium+ |
```

#### 3. Deprecation Warnings

```markdown
## Legacy Authentication Method

> **Deprecated:** This authentication method is deprecated as of v3.0.0 and will be removed in v4.0.0. Please migrate to the new [OAuth 2.0 authentication](./authentication.md).

For migration instructions, see the [v3.0 Migration Guide](./migration/v3.md).
```

#### 4. Breaking Changes

```markdown
## Breaking Changes in v3.0

### Search Method Signature

**Before (v2.x):**
```javascript
client.search('query', { limit: 10 });
```

**After (v3.x):**
```javascript
client.search({ query: 'query', limit: 10 });
```

**Migration:** Update all search calls to use the new object-based parameter format.
```

## Contribution Process

### How to Submit Changes

#### 1. Fork and Clone

```bash
# Fork the repository on GitHub, then clone your fork
git clone https://github.com/YOUR_USERNAME/docs.git
cd docs

# Add upstream remote
git remote add upstream https://github.com/AACSearch/docs.git
```

#### 2. Create a Branch

Use descriptive branch names:

```bash
# For new documentation
git checkout -b docs/add-websocket-api-guide

# For fixes
git checkout -b fix/correct-authentication-example

# For updates
git checkout -b update/nextjs-app-router-guide
```

**Branch Naming Convention:**
- `docs/` - New documentation
- `fix/` - Corrections or fixes
- `update/` - Updates to existing docs
- `examples/` - New code examples

#### 3. Make Your Changes

- Follow the [Writing Guidelines](#writing-guidelines)
- Adhere to the [Style Guide](#style-guide)
- Test all code examples
- Run spell check
- Verify all links work

#### 4. Commit Your Changes

Write clear, descriptive commit messages:

```bash
# Good commit messages
git commit -m "docs: add WebSocket API streaming guide"
git commit -m "fix: correct Python async example in quickstart"
git commit -m "update: add React 18 support to hooks documentation"

# Commit message format
# type: brief description (50 chars or less)
#
# Longer explanation if needed (wrap at 72 characters)
# - Bullet points for multiple changes
# - Why the change was made
# - What impact it has
```

**Commit Types:**
- `docs:` - New documentation
- `fix:` - Fix errors in existing docs
- `update:` - Update existing documentation
- `examples:` - Add or update code examples
- `style:` - Formatting, typos, etc.
- `refactor:` - Reorganize documentation structure

#### 5. Push and Create Pull Request

```bash
# Push your branch
git push origin docs/add-websocket-api-guide

# Create pull request on GitHub
```

### Pull Request Guidelines

#### PR Title Format

```
docs: Add WebSocket API streaming guide
fix: Correct authentication example in Python quickstart
update: Migrate Next.js guide to App Router
```

#### PR Description Template

```markdown
## Description

Brief description of what this PR does.

## Type of Change

- [ ] New documentation
- [ ] Documentation fix
- [ ] Documentation update
- [ ] Code example improvement
- [ ] Broken link fix
- [ ] Typo/grammar fix

## Changes Made

- Added WebSocket API streaming guide
- Included JavaScript and Python examples
- Added troubleshooting section for common connection issues

## Related Issues

Closes #123
Relates to #456

## Checklist

- [ ] I have followed the [Writing Guidelines](#writing-guidelines)
- [ ] All code examples are complete and runnable
- [ ] I have tested all code examples
- [ ] I have verified all links work
- [ ] I have run a spell check
- [ ] I have added screenshots where appropriate
- [ ] I have updated the table of contents if needed
- [ ] Documentation follows the [Style Guide](#style-guide)

## Screenshots (if applicable)

[Add screenshots here]

## Additional Notes

Any additional context or information for reviewers.
```

#### PR Best Practices

1. **Keep PRs Focused** - One topic or issue per PR
2. **Small Changes** - Break large updates into multiple PRs
3. **Clear Description** - Explain what, why, and how
4. **Link Issues** - Reference related issues or discussions
5. **Request Reviews** - Tag relevant reviewers
6. **Respond Promptly** - Address feedback quickly

### Review Process

#### What to Expect

1. **Automated Checks** - CI will run:
   - Markdown linting
   - Link validation
   - Spell checking
   - Build tests

2. **Technical Review** - A maintainer will review:
   - Technical accuracy
   - Code example correctness
   - Completeness of documentation

3. **Editorial Review** - Documentation team will review:
   - Writing quality
   - Style consistency
   - Clarity and readability

#### Review Timeline

- **Small fixes** (typos, broken links): 1-2 days
- **Minor updates** (example improvements): 3-5 days
- **New documentation** (new guides): 1-2 weeks

#### Addressing Feedback

```bash
# Make requested changes
git add .
git commit -m "Address review feedback: improve error handling example"
git push origin docs/add-websocket-api-guide
```

The PR will automatically update with your new commits.

### Getting Your PR Merged

Your PR is ready to merge when:

1. All CI checks pass
2. All reviewer feedback is addressed
3. At least one maintainer approves
4. No merge conflicts exist

Once approved, a maintainer will merge your PR. Thank you for your contribution!

## Style Guide

### Markdown Formatting

#### Headings

Use ATX-style headings with proper hierarchy:

```markdown
# H1 - Document Title (only one per document)

## H2 - Major Sections

### H3 - Subsections

#### H4 - Sub-subsections

##### H5 - Use sparingly

###### H6 - Avoid if possible
```

#### Code Blocks

Always specify the language:

````markdown
```javascript
const client = new AACSearchClient();
```

```python
client = AACSearchClient()
```

```bash
npm install @aacsearch/sdk
```
````

#### Lists

**Unordered Lists:**
```markdown
- First item
- Second item
  - Nested item
  - Another nested item
- Third item
```

**Ordered Lists:**
```markdown
1. First step
2. Second step
   1. Sub-step
   2. Another sub-step
3. Third step
```

#### Emphasis

```markdown
*italic* or _italic_
**bold** or __bold__
***bold italic*** or ___bold italic___
`inline code`
```

#### Links

```markdown
[Link text](./path/to/file.md)
[Link with title](./path/to/file.md "This is a title")
[Reference link][reference]

[reference]: ./path/to/file.md
```

#### Tables

```markdown
| Column 1 | Column 2 | Column 3 |
|----------|----------|----------|
| Cell 1   | Cell 2   | Cell 3   |
| Cell 4   | Cell 5   | Cell 6   |
```

#### Blockquotes

```markdown
> Single line quote

> Multi-line quote
> continues here
> and here
```

#### Callouts

Use blockquotes with emoji or labels for callouts:

```markdown
> **Note:** Important information readers should notice.

> **Warning:** Critical information about potential issues.

> **Tip:** Helpful advice for better implementation.

> **Deprecated:** Feature or method that is deprecated.
```

### Code Style

#### Variable Naming

```javascript
// Use descriptive names
const searchResults = await client.search(query);
const totalDocuments = results.total;

// Avoid abbreviations
const res = await client.search(q); // ❌ Avoid
```

#### Async/Await

Use async/await for asynchronous code:

```javascript
// Good
async function performSearch() {
  const results = await client.search({ query: 'laptop' });
  return results;
}

// Avoid (unless demonstrating promises specifically)
function performSearch() {
  return client.search({ query: 'laptop' })
    .then(results => results);
}
```

#### Error Handling

Always show error handling in examples:

```javascript
try {
  const results = await client.search({ query: 'laptop' });
  console.log(results);
} catch (error) {
  if (error instanceof AuthenticationError) {
    console.error('Invalid API key:', error.message);
  } else {
    console.error('Search failed:', error.message);
  }
}
```

### Language and Tone

#### Voice

- **Use Second Person** - Address the reader as "you"
  ```markdown
  You can configure the client with custom options.
  ```

- **Active Voice** - Make the subject perform the action
  ```markdown
  The API returns search results in JSON format. ✓
  Search results are returned in JSON format. ✗
  ```

#### Tense

- **Use Present Tense** - Write in present tense
  ```markdown
  The search method returns a Promise. ✓
  The search method will return a Promise. ✗
  ```

#### Inclusive Language

- Use gender-neutral language
- Avoid ableist language
- Be culturally sensitive
- Use "they" as a singular pronoun

```markdown
When a user submits a query, they receive results immediately. ✓
When a user submits a query, he receives results immediately. ✗
```

### Capitalization

- **Product Names** - AACSearch (capital AAC, capital S)
- **Features** - Semantic Search, Vector Search (title case)
- **Methods/Functions** - `search()`, `index()` (code formatting)
- **HTTP Methods** - GET, POST, PUT, DELETE (all caps)
- **File Names** - lowercase with hyphens (authentication.md)

### Common Abbreviations

| Abbreviation | Full Term | Usage |
|--------------|-----------|-------|
| API | Application Programming Interface | Common, no need to spell out |
| SDK | Software Development Kit | Common, no need to spell out |
| REST | Representational State Transfer | Spell out on first use |
| JWT | JSON Web Token | Spell out on first use |
| CRUD | Create, Read, Update, Delete | Spell out on first use |
| SSO | Single Sign-On | Spell out on first use |

## Code of Conduct

### Our Pledge

We are committed to providing a welcoming and inspiring community for all. We pledge to make participation in our project and community a harassment-free experience for everyone, regardless of:

- Age
- Body size
- Disability
- Ethnicity
- Gender identity and expression
- Level of experience
- Nationality
- Personal appearance
- Race
- Religion
- Sexual identity and orientation

### Our Standards

#### Positive Behavior

Examples of behavior that contributes to a positive environment:

- Using welcoming and inclusive language
- Being respectful of differing viewpoints and experiences
- Gracefully accepting constructive criticism
- Focusing on what is best for the community
- Showing empathy towards other community members
- Helping others learn and grow

#### Unacceptable Behavior

Examples of unacceptable behavior:

- The use of sexualized language or imagery
- Trolling, insulting/derogatory comments, and personal attacks
- Public or private harassment
- Publishing others' private information without permission
- Other conduct which could reasonably be considered inappropriate

### Our Responsibilities

Project maintainers are responsible for:

- Clarifying standards of acceptable behavior
- Taking appropriate and fair corrective action
- Removing, editing, or rejecting contributions that do not align with this Code of Conduct
- Temporarily or permanently banning contributors for inappropriate behavior

### Scope

This Code of Conduct applies to:

- Project spaces (GitHub, documentation, etc.)
- Public spaces when representing the project
- Community events and discussions

### Enforcement

Instances of abusive, harassing, or otherwise unacceptable behavior may be reported by contacting the project team at conduct@aacsearch.com. All complaints will be:

- Reviewed and investigated promptly and fairly
- Kept confidential
- Addressed with appropriate action

### Attribution

This Code of Conduct is adapted from the [Contributor Covenant](https://www.contributor-covenant.org/), version 2.0.

## Getting Help

### Documentation Questions

If you have questions about the documentation:

1. **Search Existing Issues** - Check if your question has been asked
2. **Create an Issue** - [Open a new issue](https://github.com/AACSearch/docs/issues/new) with the `question` label
3. **Join Discord** - Ask in our [Community Discord](https://discord.gg/aacsearch)

### Technical Support

For technical questions about using AACSearch:

- **Documentation** - [docs.aacsearch.com](https://docs.aacsearch.com)
- **API Status** - [status.aacsearch.com](https://status.aacsearch.com)
- **Support** - support@aacsearch.com
- **Community** - [Discord](https://discord.gg/aacsearch)

### Reporting Issues

#### Bug Reports

Use the bug report template and include:

- Clear description of the issue
- Steps to reproduce
- Expected vs actual behavior
- Screenshots if applicable
- Environment details (browser, OS, SDK version)

#### Feature Requests

Use the feature request template and include:

- Problem you're trying to solve
- Proposed solution
- Alternative solutions considered
- Additional context

### Community Resources

- **Discord** - [discord.gg/aacsearch](https://discord.gg/aacsearch)
- **GitHub Discussions** - [github.com/AACSearch/docs/discussions](https://github.com/AACSearch/docs/discussions)
- **Stack Overflow** - Tag questions with `aacsearch`
- **Twitter** - [@AACSearch](https://twitter.com/aacsearch)
- **YouTube** - [Video Tutorials](https://youtube.com/c/aacsearch)

## Recognition

We value all contributions to our documentation! Contributors are:

- Listed in our [Contributors](https://github.com/AACSearch/docs/graphs/contributors) page
- Recognized in our monthly community newsletter
- Eligible for contributor badges and swag for significant contributions

Thank you for helping make AACSearch documentation better!

---

**Questions about this guide?** [Open an issue](https://github.com/AACSearch/docs/issues/new) or reach out in [Discord](https://discord.gg/aacsearch).

**Ready to contribute?** Check out our [good first issues](https://github.com/AACSearch/docs/labels/good%20first%20issue)!
