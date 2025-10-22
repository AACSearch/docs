# CLI Installation Guide

This guide walks you through installing the AAC Search CLI tool on your system.

## System Requirements

Before installing the AAC Search CLI, ensure your system meets these requirements:

- **Node.js**: Version 14.0 or higher
- **npm**: Version 6.0 or higher (comes with Node.js)
- **Operating System**:
  - macOS 10.15 or higher
  - Ubuntu 18.04 or higher
  - Windows 10 or higher (with WSL recommended)
- **Memory**: Minimum 512 MB RAM
- **Disk Space**: 100 MB free space

### Checking Node.js and npm

Verify your Node.js and npm versions:

```bash
node --version
# Expected output: v14.0.0 or higher

npm --version
# Expected output: 6.0.0 or higher
```

If you need to install or update Node.js, visit [nodejs.org](https://nodejs.org) or use a version manager like [nvm](https://github.com/nvm-sh/nvm).

## Installation Methods

### Installing with npm (Recommended)

Install the AAC Search CLI globally using npm:

```bash
npm install -g @aacsearch/cli
```

This installs the `aacsearch` command globally on your system.

#### Updating with npm

To update to the latest version:

```bash
npm update -g @aacsearch/cli
```

#### Uninstalling with npm

To remove the CLI:

```bash
npm uninstall -g @aacsearch/cli
```

### Installing with Yarn

If you prefer yarn:

```bash
yarn global add @aacsearch/cli
```

#### Updating with Yarn

```bash
yarn global upgrade @aacsearch/cli
```

#### Uninstalling with Yarn

```bash
yarn global remove @aacsearch/cli
```

### Installing from Source

For development or testing the latest features:

```bash
# Clone the repository
git clone https://github.com/aacsearch/cli.git
cd cli

# Install dependencies
npm install

# Link globally
npm link
```

## Verification Steps

After installation, verify the CLI is working correctly:

### 1. Check Installation

Verify the `aacsearch` command is available:

```bash
aacsearch --version
```

Expected output:
```
aacsearch version 2.1.0
```

### 2. Display Help

Check that commands are available:

```bash
aacsearch --help
```

Expected output:
```
AAC Search CLI - Advanced search and indexing tool

Usage: aacsearch <command> [options]

Commands:
  aacsearch search <query>       Perform a search
  aacsearch index <path>         Index documents
  aacsearch collections          Manage collections
  aacsearch analytics            View analytics
  aacsearch config               Manage configuration

Options:
  --version   Show version number
  --help      Show help
```

### 3. Test Basic Command

Run a simple command to ensure everything works:

```bash
aacsearch config show
```

This displays your current configuration (or prompts you to set it up).

## Initial Setup

After installation, you need to configure the CLI with your API credentials:

### 1. Set Your API Key

```bash
aacsearch config set apiKey YOUR_API_KEY_HERE
```

Replace `YOUR_API_KEY_HERE` with your actual API key from the [AAC Search dashboard](https://dashboard.aacsearch.com).

### 2. Set Your API Endpoint (Optional)

```bash
aacsearch config set endpoint https://api.aacsearch.com/v1
```

The default endpoint is usually sufficient. Only change this if you're using a custom deployment.

### 3. Verify Configuration

```bash
aacsearch config show
```

Expected output:
```json
{
  "apiKey": "aac_sk_*********************",
  "endpoint": "https://api.aacsearch.com/v1",
  "profile": "default"
}
```

### 4. Test API Connection

Verify your credentials work:

```bash
aacsearch collections list
```

This should display your collections (or an empty list if you haven't created any yet).

## Troubleshooting

### Command Not Found

If you get `command not found: aacsearch`:

**On macOS/Linux:**
1. Check your npm global bin directory:
   ```bash
   npm config get prefix
   ```
2. Ensure this directory is in your PATH. Add to `~/.bashrc` or `~/.zshrc`:
   ```bash
   export PATH="$PATH:$(npm config get prefix)/bin"
   ```
3. Reload your shell:
   ```bash
   source ~/.bashrc  # or source ~/.zshrc
   ```

**On Windows:**
1. Check npm global directory:
   ```cmd
   npm config get prefix
   ```
2. Add this path to your System Environment Variables PATH

### Permission Errors

If you encounter `EACCES` permission errors during installation:

**On macOS/Linux:**

Option 1 - Use a node version manager (recommended):
```bash
# Install nvm
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.0/install.sh | bash

# Install Node.js via nvm
nvm install 18
nvm use 18

# Reinstall CLI
npm install -g @aacsearch/cli
```

Option 2 - Fix npm permissions:
```bash
mkdir ~/.npm-global
npm config set prefix '~/.npm-global'
echo 'export PATH=~/.npm-global/bin:$PATH' >> ~/.bashrc
source ~/.bashrc
npm install -g @aacsearch/cli
```

**On Windows:**
- Run your terminal as Administrator
- Or use nvm-windows

### SSL Certificate Errors

If you encounter SSL certificate errors:

```bash
# Temporarily disable SSL verification (not recommended for production)
npm config set strict-ssl false

# Or install with legacy peer deps
npm install -g @aacsearch/cli --legacy-peer-deps
```

### Version Conflicts

If you have multiple versions installed:

```bash
# Check all installed versions
npm list -g @aacsearch/cli

# Uninstall all versions
npm uninstall -g @aacsearch/cli

# Clear npm cache
npm cache clean --force

# Reinstall
npm install -g @aacsearch/cli
```

### Proxy Configuration

If you're behind a corporate proxy:

```bash
# Set npm proxy
npm config set proxy http://proxy.company.com:8080
npm config set https-proxy http://proxy.company.com:8080

# Install CLI
npm install -g @aacsearch/cli
```

## Platform-Specific Notes

### macOS

Using Homebrew (coming soon):
```bash
brew tap aacsearch/tap
brew install aacsearch-cli
```

### Linux

For Debian/Ubuntu, we provide a `.deb` package:
```bash
wget https://github.com/aacsearch/cli/releases/download/v2.1.0/aacsearch-cli_2.1.0_amd64.deb
sudo dpkg -i aacsearch-cli_2.1.0_amd64.deb
```

For Red Hat/CentOS, we provide a `.rpm` package:
```bash
wget https://github.com/aacsearch/cli/releases/download/v2.1.0/aacsearch-cli-2.1.0.x86_64.rpm
sudo rpm -i aacsearch-cli-2.1.0.x86_64.rpm
```

### Windows

Using Chocolatey (coming soon):
```powershell
choco install aacsearch-cli
```

Using Scoop:
```powershell
scoop bucket add aacsearch https://github.com/aacsearch/scoop-bucket
scoop install aacsearch-cli
```

## Docker Installation

Run the CLI in a Docker container:

```bash
# Pull the image
docker pull aacsearch/cli:latest

# Run a command
docker run -v ~/.aacsearch:/root/.aacsearch aacsearch/cli search "your query"

# Create an alias for convenience
echo 'alias aacsearch="docker run -v ~/.aacsearch:/root/.aacsearch aacsearch/cli"' >> ~/.bashrc
source ~/.bashrc
```

## Next Steps

Now that you have the CLI installed:

1. [Configure your CLI](configuration.md) - Set up profiles and preferences
2. [Learn CLI commands](commands.md) - Explore all available commands
3. [Automation and scripting](scripting.md) - Use the CLI in scripts and CI/CD

## Getting Help

- **Documentation**: [docs.aacsearch.com](https://docs.aacsearch.com)
- **GitHub Issues**: [github.com/aacsearch/cli/issues](https://github.com/aacsearch/cli/issues)
- **Community Forum**: [community.aacsearch.com](https://community.aacsearch.com)
- **Email Support**: support@aacsearch.com
