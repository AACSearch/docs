# Installation Guide

Complete installation guides for all supported platforms and package managers.

## Table of Contents

- [JavaScript/TypeScript](#javascripttypescript)
- [Python](#python)
- [React](#react)
- [Vue.js](#vuejs)
- [CLI](#cli)
- [CDN (Browser)](#cdn-browser)
- [Troubleshooting](#troubleshooting)

---

## JavaScript/TypeScript

### npm

```bash
npm install @aacsearch/sdk
```

### yarn

```bash
yarn add @aacsearch/sdk
```

### pnpm

```bash
pnpm add @aacsearch/sdk
```

### Requirements

- Node.js 18.0.0 or higher
- npm 9.0.0 or higher (or equivalent yarn/pnpm version)

### TypeScript Support

The SDK includes full TypeScript definitions out of the box. No additional `@types` packages needed!

```typescript
import { AACSearchClient, SearchOptions, SearchResult } from '@aacsearch/sdk';

const client = new AACSearchClient({
  apiKey: process.env.AACSEARCH_API_KEY!
});
```

---

## Python

### pip

```bash
pip install aacsearch
```

### conda

```bash
conda install -c conda-forge aacsearch
```

### poetry

```bash
poetry add aacsearch
```

### Requirements

- Python 3.8 or higher
- pip 21.0 or higher

### Virtual Environment (Recommended)

```bash
# Create virtual environment
python -m venv venv

# Activate (Linux/Mac)
source venv/bin/activate

# Activate (Windows)
venv\Scripts\activate

# Install AACSearch
pip install aacsearch
```

### Async Support

The Python SDK includes full async/await support:

```python
import asyncio
from aacsearch import AsyncAACSearchClient

async def main():
    client = AsyncAACSearchClient(api_key='your_api_key')
    results = await client.search('products', query='laptop')
    print(results)

asyncio.run(main())
```

---

## React

### npm

```bash
npm install @aacsearch/react
```

### yarn

```bash
yarn add @aacsearch/react
```

### Requirements

- React 18.0.0 or higher
- Node.js 18.0.0 or higher

### Setup

Wrap your app with the `AACSearchProvider`:

```jsx
import { AACSearchProvider } from '@aacsearch/react';

function App() {
  return (
    <AACSearchProvider
      apiKey={process.env.REACT_APP_AACSEARCH_API_KEY}
      config={{
        environment: 'production'
      }}
    >
      {/* Your app components */}
    </AACSearchProvider>
  );
}
```

---

## Vue.js

### npm

```bash
npm install @aacsearch/vue
```

### yarn

```bash
yarn add @aacsearch/vue
```

### Requirements

- Vue 3.0.0 or higher
- Node.js 18.0.0 or higher

### Setup (Vue 3)

```javascript
// main.js
import { createApp } from 'vue';
import AACSearchPlugin from '@aacsearch/vue';
import App from './App.vue';

const app = createApp(App);

app.use(AACSearchPlugin, {
  apiKey: import.meta.env.VITE_AACSEARCH_API_KEY,
  environment: 'production'
});

app.mount('#app');
```

### Nuxt 3 Setup

```javascript
// nuxt.config.ts
export default defineNuxtConfig({
  modules: ['@aacsearch/nuxt'],
  aacsearch: {
    apiKey: process.env.AACSEARCH_API_KEY,
    environment: 'production'
  }
});
```

---

## CLI

### npm (Global)

```bash
npm install -g @aacsearch/cli
```

### yarn (Global)

```bash
yarn global add @aacsearch/cli
```

### Verify Installation

```bash
aacsearch --version
```

### Initial Configuration

```bash
aacsearch config init
```

This will prompt you for your API key and default settings.

### Requirements

- Node.js 18.0.0 or higher

---

## CDN (Browser)

For quick prototyping or simple projects, you can use the CDN version:

### Using unpkg

```html
<!DOCTYPE html>
<html>
<head>
  <script src="https://unpkg.com/@aacsearch/sdk@latest/dist/aacsearch.min.js"></script>
</head>
<body>
  <script>
    const client = new AACSearch.Client({
      apiKey: 'your_api_key_here'
    });

    client.search('products', { query: 'laptop' })
      .then(results => console.log(results))
      .catch(error => console.error(error));
  </script>
</body>
</html>
```

### Using jsDelivr

```html
<script src="https://cdn.jsdelivr.net/npm/@aacsearch/sdk@latest/dist/aacsearch.min.js"></script>
```

### Specific Version (Recommended)

```html
<script src="https://unpkg.com/@aacsearch/sdk@1.2.3/dist/aacsearch.min.js"></script>
```

### ES Modules

```html
<script type="module">
  import { AACSearchClient } from 'https://unpkg.com/@aacsearch/sdk@latest/dist/aacsearch.esm.js';

  const client = new AACSearchClient({
    apiKey: 'your_api_key_here'
  });
</script>
```

---

## Framework-Specific Installations

### Next.js

```bash
npm install @aacsearch/sdk @aacsearch/react
```

See the [Next.js integration guide](./integrations/nextjs/) for detailed setup.

### Angular

```bash
npm install @aacsearch/angular
```

See the [Angular integration guide](./integrations/angular/) for detailed setup.

### Svelte

```bash
npm install @aacsearch/sdk
```

The JavaScript SDK works seamlessly with Svelte. See [examples](./integrations/svelte/).

### Gatsby

```bash
npm install @aacsearch/sdk gatsby-plugin-aacsearch
```

Add to your `gatsby-config.js`:

```javascript
module.exports = {
  plugins: [
    {
      resolve: 'gatsby-plugin-aacsearch',
      options: {
        apiKey: process.env.AACSEARCH_API_KEY
      }
    }
  ]
};
```

---

## Verifying Installation

### JavaScript/TypeScript

```javascript
// test.js
const { AACSearchClient } = require('@aacsearch/sdk');

console.log('AACSearch SDK installed successfully!');
console.log('Version:', AACSearchClient.version);
```

Run:
```bash
node test.js
```

### Python

```python
# test.py
import aacsearch

print('AACSearch SDK installed successfully!')
print(f'Version: {aacsearch.__version__}')
```

Run:
```bash
python test.py
```

---

## Updating

### JavaScript/TypeScript

```bash
npm update @aacsearch/sdk
# or
yarn upgrade @aacsearch/sdk
# or
pnpm update @aacsearch/sdk
```

### Python

```bash
pip install --upgrade aacsearch
# or
poetry update aacsearch
```

### CLI

```bash
npm update -g @aacsearch/cli
```

### Check for Updates

```bash
# npm
npm outdated @aacsearch/sdk

# Python
pip list --outdated | grep aacsearch
```

---

## Troubleshooting

### Permission Errors (npm/pip)

**Problem**: Permission denied during installation

**Solution**:

For npm:
```bash
# Use npm without sudo by configuring npm prefix
mkdir ~/.npm-global
npm config set prefix '~/.npm-global'
export PATH=~/.npm-global/bin:$PATH
```

For pip:
```bash
# Use --user flag
pip install --user aacsearch
```

### Version Conflicts

**Problem**: Multiple versions installed causing conflicts

**Solution**:

For npm:
```bash
# Remove node_modules and reinstall
rm -rf node_modules package-lock.json
npm install
```

For Python:
```bash
# Uninstall and reinstall
pip uninstall aacsearch
pip install aacsearch
```

### SSL Certificate Errors

**Problem**: SSL certificate verification failed

**Solution**:

For npm:
```bash
npm config set strict-ssl false
```

For pip:
```bash
pip install --trusted-host pypi.org --trusted-host files.pythonhosted.org aacsearch
```

### Proxy Issues

**Problem**: Installation fails behind corporate proxy

**Solution**:

For npm:
```bash
npm config set proxy http://proxy.company.com:8080
npm config set https-proxy http://proxy.company.com:8080
```

For pip:
```bash
pip install --proxy http://proxy.company.com:8080 aacsearch
```

### TypeScript Errors

**Problem**: TypeScript can't find type definitions

**Solution**:

Ensure you have the latest version:
```bash
npm install @aacsearch/sdk@latest
```

Check your `tsconfig.json`:
```json
{
  "compilerOptions": {
    "moduleResolution": "node",
    "esModuleInterop": true
  }
}
```

### Import Errors

**Problem**: Module not found errors

**Solution**:

For CommonJS:
```javascript
const { AACSearchClient } = require('@aacsearch/sdk');
```

For ES Modules:
```javascript
import { AACSearchClient } from '@aacsearch/sdk';
```

Make sure your `package.json` has the correct type:
```json
{
  "type": "module"  // For ES modules
}
```

---

## Platform-Specific Notes

### Windows

- Use PowerShell or Command Prompt as administrator
- Path separators use backslash `\`
- Some npm packages may require Windows Build Tools:
  ```bash
  npm install --global windows-build-tools
  ```

### macOS

- No special requirements
- Xcode Command Line Tools may be needed for some dependencies:
  ```bash
  xcode-select --install
  ```

### Linux

- Most distributions work out of the box
- Some may require build essentials:
  ```bash
  sudo apt-get install build-essential  # Debian/Ubuntu
  sudo yum install gcc gcc-c++ make     # RedHat/CentOS
  ```

---

## Next Steps

After installation:

1. **[Authentication Setup](./authentication.md)** - Configure your API keys
2. **[Quickstart Guide](./quickstart.md)** - Build your first search in 5 minutes
3. **[SDK Documentation](./sdk/)** - Explore all SDK features
4. **[Framework Integration](./integrations/)** - Integrate with your framework

---

## Getting Help

- **Documentation**: [Full documentation](./README.md)
- **Discord**: [Join our community](https://discord.gg/aacsearch)
- **GitHub Issues**: [Report problems](https://github.com/AACSearch/sdk/issues)
- **Email**: support@aacsearch.com

---

**Previous**: [Quickstart](./quickstart.md) | **Next**: [Authentication](./authentication.md)
