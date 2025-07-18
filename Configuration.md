# 🔧 Configuration - Claude Desktop Integration Setup

This guide explains how to configure PyDoll MCP Server integration with Claude Desktop so that AI assistants can use browser automation features.

## 🚀 Automatic Setup (Recommended)

### v1.1.0+ - One-Click Auto Setup

Starting from PyDoll MCP Server v1.1.0, automatic Claude Desktop configuration is provided after installation.

```bash
# Run auto setup after pip installation
pip install pydoll-mcp
python -m pydoll_mcp.cli auto-setup
```

After installation, the following options are provided:

```
🤖 Setting up PyDoll MCP Server...

🎉 PyDoll MCP Server installed successfully!
============================================================

🚀 Quick Start Options:
1. 🔧 Auto-configure Claude Desktop
2. 📋 Generate config manually
3. 🧪 Test installation
4. ⏭️  Skip setup (configure later)

🎯 Choose an option (1-4): 1
```

### What Auto Setup Does

- ✅ Test installation
- ✅ Auto-detect Claude Desktop configuration file location
- ✅ Backup existing configuration file
- ✅ Add PyDoll MCP Server configuration
- ✅ Verify all operations

## 🛠️ Manual Configuration Method

### 1. Verify Configuration File Location

Claude Desktop configuration file locations by operating system:

#### Windows
```
%APPDATA%\Claude\claude_desktop_config.json
```

#### macOS
```
~/Library/Application Support/Claude/claude_desktop_config.json
```

#### Linux
```
~/.config/Claude/claude_desktop_config.json
```

### 2. Add Basic Configuration

Add the following content to your Claude Desktop configuration file (`claude_desktop_config.json`):

```json
{
  "mcpServers": {
    "pydoll": {
      "command": "python",
      "args": ["-m", "pydoll_mcp.server"],
      "env": {
        "PYDOLL_LOG_LEVEL": "INFO"
      }
    }
  }
}
```

### 3. Advanced Configuration Options

#### Enable Debug Mode
```json
{
  "mcpServers": {
    "pydoll": {
      "command": "python",
      "args": ["-m", "pydoll_mcp.server"],
      "env": {
        "PYDOLL_LOG_LEVEL": "DEBUG",
        "PYDOLL_DEBUG": "1"
      }
    }
  }
}
```

#### Encoding Configuration for Korean Windows Systems
```json
{
  "mcpServers": {
    "pydoll": {
      "command": "python",
      "args": ["-m", "pydoll_mcp.server"],
      "env": {
        "PYTHONIOENCODING": "utf-8",
        "PYDOLL_LOG_LEVEL": "INFO"
      }
    }
  }
}
```

## 🔧 Configuration via Automation Scripts

### Windows Auto Setup Script

```batch
# Download and run setup script
curl -o setup_claude.bat https://raw.githubusercontent.com/JinsongRoh/pydoll-mcp/main/setup/setup_claude_windows.bat
setup_claude.bat
```

### Linux/macOS Auto Setup Script

```bash
# Download and run setup script
curl -o setup_claude.sh https://raw.githubusercontent.com/JinsongRoh/pydoll-mcp/main/setup/setup_claude_unix.sh
chmod +x setup_claude.sh
./setup_claude.sh
```

## 📋 Configuration File Generation Tools

### Configuration File Generation via CLI

```bash
# Generate basic configuration file
python -m pydoll_mcp.cli generate-config

# Generate with auto setup
python -m pydoll_mcp.cli generate-config --auto-setup

# Generate in various formats
python -m pydoll_mcp.cli generate-config --format yaml
python -m pydoll_mcp.cli generate-config --format env
```

### Interactive Quick Start Guide

```bash
# Run interactive setup guide
python -m pydoll_mcp.cli quick-start
```

## 🧪 Configuration Verification and Testing

### Check Installation Status

```bash
# Installation test (with detailed information)
python -m pydoll_mcp.cli test-installation --verbose

# Browser automation test
python -m pydoll_mcp.cli test-browser --browser chrome --headless

# Check server status and logs
python -m pydoll_mcp.cli status --logs --stats
```

### MCP Server Connection Test

```bash
# MCP server connection test
python -m pydoll_mcp.server --test

# Check server status
python -m pydoll_mcp.cli status
```

## 🐛 Troubleshooting

### Common Issues and Solutions

#### 1. Installation Issues
```bash
# Check Python version (3.8+ required)
python --version

# Upgrade pip
python -m pip install --upgrade pip

# Install with verbose output
pip install pydoll-mcp -v
```

#### 2. Browser Issues
```bash
# Check browser installation
python -c "from pydoll.browser import Chrome; print('Browser check passed')"

# Test basic functionality
python -m pydoll_mcp.cli test-browser

# Check browser permissions on Linux
ls -la /usr/bin/google-chrome
```

#### 3. Connection Issues
```bash
# MCP server connection test
python -m pydoll_mcp.server --test

# Check logs
python -m pydoll_mcp.cli status --logs

# Verify Claude Desktop configuration
python -m pydoll_mcp.cli generate-config
```

#### 4. JSON Parsing Errors (Fixed in v1.1.3)
```bash
# Upgrade to v1.1.3
pip install --upgrade pydoll-mcp

# Verify fixes
python -m pydoll_mcp.server --test

# Check server output (should be clean JSON)
python -m pydoll_mcp.cli status
```

#### 5. Korean Windows Encoding Issues
```bash
# Temporary solution
set PYTHONIOENCODING=utf-8
python -m pydoll_mcp.server

# Use UTF-8 command prompt
chcp 65001
python -m pydoll_mcp.server
```

### Configuration Reset

```bash
# Force reset
python -m pydoll_mcp.cli auto-setup --force

# Check configuration status
python -m pydoll_mcp.cli status

# Generate manual configuration file
python -m pydoll_mcp.cli generate-config --auto-setup
```

### Debug Mode

```bash
# Enable debug logging
export PYDOLL_DEBUG=1
export PYDOLL_LOG_LEVEL=DEBUG

# Run with verbose output
python -m pydoll_mcp.server --debug
```

## 🔧 Advanced Configuration

### Performance Optimization Settings

```json
{
  "mcpServers": {
    "pydoll": {
      "command": "python",
      "args": ["-m", "pydoll_mcp.server"],
      "env": {
        "PYDOLL_LOG_LEVEL": "INFO",
        "PYDOLL_BROWSER_CONFIG": "{\"headless\": true, \"disable_images\": true, \"block_ads\": true}",
        "PYDOLL_NETWORK_TIMEOUT": "30",
        "PYDOLL_MAX_CONCURRENT_TABS": "5"
      }
    }
  }
}
```

### Stealth Mode Configuration

```json
{
  "mcpServers": {
    "pydoll": {
      "command": "python",
      "args": ["-m", "pydoll_mcp.server"],
      "env": {
        "PYDOLL_LOG_LEVEL": "INFO",
        "PYDOLL_STEALTH_MODE": "true",
        "PYDOLL_RANDOMIZE_FINGERPRINT": "true",
        "PYDOLL_HUMANIZE_TIMING": "true"
      }
    }
  }
}
```

### CAPTCHA Bypass Configuration

```json
{
  "mcpServers": {
    "pydoll": {
      "command": "python",
      "args": ["-m", "pydoll_mcp.server"],
      "env": {
        "PYDOLL_LOG_LEVEL": "INFO",
        "PYDOLL_AUTO_SOLVE_CLOUDFLARE": "true",
        "PYDOLL_AUTO_SOLVE_RECAPTCHA": "true",
        "PYDOLL_CAPTCHA_TIMEOUT": "30"
      }
    }
  }
}
```

## 🚀 Restart Claude Desktop

After completing configuration, restart Claude Desktop to apply changes:

1. Completely close Claude Desktop
2. Verify configuration file is saved
3. Restart Claude Desktop
4. Test PyDoll MCP Server functionality in a new conversation

## ✅ Verify Configuration Completion

You can verify that PyDoll MCP Server is properly integrated with Claude Desktop using commands like:

```
"Start a browser and navigate to example.com"
"Take a screenshot of the current page"
"Check PyDoll MCP Server status"
```

Once configuration is complete, you can use powerful browser automation features through Claude! 🎉