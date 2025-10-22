# Python SDK - Installation Guide

Complete guide to installing the AACSearch Python SDK across different environments and configurations.

## Table of Contents

- [Requirements](#requirements)
- [Installation Methods](#installation-methods)
- [Virtual Environment Setup](#virtual-environment-setup)
- [Verification](#verification)
- [Troubleshooting](#troubleshooting)

---

## Requirements

Before installing the AACSearch Python SDK, ensure your system meets these requirements:

### Python Version

- **Python 3.8 or higher** (3.9+ recommended)
- Python 3.12 is fully supported

Check your Python version:

```bash
python --version
# or
python3 --version
```

### Operating System

The SDK is compatible with:

- **Linux** (Ubuntu 20.04+, Debian 10+, RHEL 8+, etc.)
- **macOS** (10.15+)
- **Windows** (10+)

### Dependencies

The SDK automatically installs the following dependencies:

- `httpx>=0.24.0` - Modern HTTP client with async support
- `pydantic>=2.0.0` - Data validation and settings management
- `python-dotenv>=1.0.0` - Environment variable management
- `typing-extensions>=4.5.0` - Backport of typing features

---

## Installation Methods

### pip (Recommended)

The easiest way to install the SDK is using pip:

```bash
pip install aacsearch
```

To install a specific version:

```bash
pip install aacsearch==1.2.3
```

To upgrade to the latest version:

```bash
pip install --upgrade aacsearch
```

To install with async extras (includes additional async utilities):

```bash
pip install aacsearch[async]
```

### poetry

If you're using Poetry for dependency management:

```bash
poetry add aacsearch
```

To add to your `pyproject.toml` file:

```toml
[tool.poetry.dependencies]
aacsearch = "^1.2.3"
```

Then install:

```bash
poetry install
```

### conda

For Anaconda or Miniconda users:

```bash
conda install -c conda-forge aacsearch
```

### pipenv

If you're using Pipenv:

```bash
pipenv install aacsearch
```

### Development Installation

To install from source for development:

```bash
# Clone the repository
git clone https://github.com/AACSearch/python-sdk.git
cd python-sdk

# Install in editable mode with development dependencies
pip install -e ".[dev]"
```

---

## Virtual Environment Setup

It's strongly recommended to use a virtual environment to isolate your project dependencies.

### venv (Built-in)

Using Python's built-in `venv` module:

```bash
# Create a virtual environment
python -m venv aacsearch-env

# Activate on Linux/macOS
source aacsearch-env/bin/activate

# Activate on Windows (Command Prompt)
aacsearch-env\Scripts\activate.bat

# Activate on Windows (PowerShell)
aacsearch-env\Scripts\Activate.ps1

# Install the SDK
pip install aacsearch
```

### virtualenv

Using the `virtualenv` package:

```bash
# Install virtualenv if not already installed
pip install virtualenv

# Create a virtual environment
virtualenv aacsearch-env

# Activate (same as venv above)
source aacsearch-env/bin/activate  # Linux/macOS
aacsearch-env\Scripts\activate.bat  # Windows

# Install the SDK
pip install aacsearch
```

### conda

Using Conda environments:

```bash
# Create a new conda environment
conda create -n aacsearch python=3.11

# Activate the environment
conda activate aacsearch

# Install the SDK
conda install -c conda-forge aacsearch
# or
pip install aacsearch
```

### poetry

Poetry automatically manages virtual environments:

```bash
# Create a new project with poetry
poetry new my-aacsearch-project
cd my-aacsearch-project

# Add the SDK
poetry add aacsearch

# Activate the poetry shell
poetry shell
```

---

## Verification

After installation, verify that the SDK is installed correctly:

### Check Installation

```bash
# Verify installation
pip show aacsearch
```

Expected output:

```
Name: aacsearch
Version: 1.2.3
Summary: Official Python SDK for AACSearch
Home-page: https://github.com/AACSearch/python-sdk
Author: AACSearch Team
Author-email: support@aacsearch.com
License: MIT
Location: /path/to/site-packages
Requires: httpx, pydantic, python-dotenv, typing-extensions
Required-by:
```

### Test Import

Create a simple test script:

```python
# test_installation.py
try:
    from aacsearch import AACSearchClient, AsyncAACSearchClient
    print("✓ AACSearch SDK imported successfully!")
    print(f"✓ Version: {aacsearch.__version__}")
except ImportError as e:
    print(f"✗ Import failed: {e}")
```

Run the test:

```bash
python test_installation.py
```

### Quick Functionality Test

Test basic client initialization:

```python
# test_client.py
from aacsearch import AACSearchClient

try:
    # Initialize client (will validate API key format)
    client = AACSearchClient(api_key="test_key_12345")
    print("✓ Client initialized successfully!")
except Exception as e:
    print(f"✗ Client initialization failed: {e}")
```

### Verify Dependencies

Check that all required dependencies are installed:

```bash
pip list | grep -E "(httpx|pydantic|python-dotenv|typing-extensions)"
```

### Version Check

Check the installed version programmatically:

```python
import aacsearch
print(f"AACSearch SDK version: {aacsearch.__version__}")
```

---

## Troubleshooting

### Common Installation Issues

#### SSL Certificate Errors

If you encounter SSL certificate errors:

```bash
# Update certificates
pip install --upgrade certifi

# Or install with trusted host (use with caution)
pip install --trusted-host pypi.org --trusted-host files.pythonhosted.org aacsearch
```

#### Permission Denied

On Linux/macOS, if you get permission errors:

```bash
# Use --user flag to install for current user only
pip install --user aacsearch

# Or use sudo (not recommended)
sudo pip install aacsearch
```

#### Conflicting Dependencies

If you have dependency conflicts:

```bash
# Create a fresh virtual environment
python -m venv fresh-env
source fresh-env/bin/activate
pip install aacsearch
```

#### Python Version Issues

If you have multiple Python versions:

```bash
# Explicitly use Python 3.8+
python3.11 -m pip install aacsearch

# Or create environment with specific version
python3.11 -m venv aacsearch-env
source aacsearch-env/bin/activate
pip install aacsearch
```

#### macOS Specific Issues

On newer macOS versions with Apple Silicon:

```bash
# Install with architecture specified
arch -arm64 pip install aacsearch

# Or use conda for better compatibility
conda install -c conda-forge aacsearch
```

#### Windows Specific Issues

On Windows, if you encounter path issues:

```powershell
# Add Python to PATH, then reinstall
pip uninstall aacsearch
pip install aacsearch

# Or use full path to pip
C:\Python311\Scripts\pip.exe install aacsearch
```

### Upgrading from Older Versions

If upgrading from version 0.x to 1.x:

```bash
# Uninstall old version
pip uninstall aacsearch

# Install new version
pip install aacsearch

# Check for breaking changes
# See CHANGELOG.md for migration guide
```

### Network/Proxy Issues

If you're behind a corporate proxy:

```bash
# Set proxy environment variables
export HTTP_PROXY="http://proxy.example.com:8080"
export HTTPS_PROXY="http://proxy.example.com:8080"

# Then install
pip install aacsearch
```

Or specify proxy directly:

```bash
pip install --proxy http://proxy.example.com:8080 aacsearch
```

### Verifying Installation Integrity

Verify the package hasn't been tampered with:

```bash
# Check package hash
pip hash aacsearch

# Verify with pip check
pip check aacsearch
```

---

## Next Steps

Now that you have the SDK installed:

1. **[Quick Start Guide](./quickstart.md)** - Get started with your first search
2. **[Authentication Setup](../../authentication.md)** - Configure your API keys
3. **[API Reference](./api-reference.md)** - Explore all available methods
4. **[Async Usage](./async-usage.md)** - Learn about async/await patterns

---

## Additional Resources

### Package Information

- **PyPI Package**: [https://pypi.org/project/aacsearch/](https://pypi.org/project/aacsearch/)
- **Source Code**: [https://github.com/AACSearch/python-sdk](https://github.com/AACSearch/python-sdk)
- **Changelog**: [https://github.com/AACSearch/python-sdk/blob/main/CHANGELOG.md](https://github.com/AACSearch/python-sdk/blob/main/CHANGELOG.md)

### Getting Help

- **Documentation**: [https://docs.aacsearch.com](https://docs.aacsearch.com)
- **GitHub Issues**: [https://github.com/AACSearch/python-sdk/issues](https://github.com/AACSearch/python-sdk/issues)
- **Community Discord**: [https://discord.gg/aacsearch](https://discord.gg/aacsearch)
- **Email Support**: support@aacsearch.com

---

**Previous**: [SDK Overview](../../README.md) | **Next**: [Quick Start Guide](./quickstart.md)
