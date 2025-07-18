# ⚡ Quick Start Guide

Get started with PyDoll MCP Server in 5 minutes and experience browser automation with Claude.

## 📋 Prerequisites

Before starting, make sure you have the following installed:

- **Python 3.8+** (Recommended: 3.9 or higher)
- **Chrome or Edge browser**
- **Claude Desktop** (Latest version)
- **Internet connection**

## 🚀 Step 1: Installation

### One-Click Installation (Recommended)
```bash
pip install pydoll-mcp
```

After installation is complete, setup options will be automatically displayed:
```
🤖 Setting up PyDoll MCP Server...

🎉 PyDoll MCP Server installation complete!
============================================================

🚀 Quick Start Options:
1. 🔧 Auto-configure Claude Desktop
2. 📋 Manually create configuration file
3. 🧪 Test installation
4. ⏭️  Configure later

🎯 Choose an option (1-4): 1
```

**Recommended**: Select option 1 to proceed with automatic setup.

## 🔧 Step 2: Auto Setup

### Run Auto Setup
```bash
python -m pydoll_mcp.cli auto-setup
```

Auto setup performs the following:
- ✅ Verify installation status
- ✅ Find Claude Desktop configuration file location
- ✅ Backup existing configuration
- ✅ Add PyDoll MCP Server configuration
- ✅ Verify configuration works

## 🧪 Step 3: Testing

### Installation Test
```bash
python -m pydoll_mcp.cli test-installation --verbose
```

Expected output:
```
✅ Python version check: 3.9.7
✅ Required packages installed
✅ Browser detected: Chrome 115.0.0.0
✅ MCP server can start
✅ All tests passed!
```

### Browser Test
```bash
python -m pydoll_mcp.cli test-browser --browser chrome
```

## 🎯 Step 4: Claude Desktop Integration

### Restart Claude Desktop
1. Completely close Claude Desktop
2. Restart Claude Desktop
3. Check if "🔌 MCP" indicator appears at the bottom

### Verify Integration
Send the following message in Claude Desktop to verify integration:

```
Start a browser and navigate to https://example.com
```

If successfully integrated, PyDoll will start the browser and navigate to the page.

## 📱 Step 5: First Automation

### Basic Navigation
```
Start a browser and go to Google
```

### Perform Search
```
Search for "PyDoll MCP Server" on Google
```

### Take Screenshot
```
Take a screenshot of the current page
```

### Extract Data
```
Extract the titles of search results from this page
```

## 🛠️ Frequently Used Commands

### Browser Management
- `Open a new browser window`
- `Close the current browser`
- `Open a new tab`

### Page Manipulation
- `Navigate to [URL]`
- `Refresh the page`
- `Go back`
- `Go forward`

### Finding Elements and Clicking
- `Find and click the login button`
- `Type "keyword" in the search box`
- `Click the submit button`

### Information Extraction
- `Tell me the page title`
- `Tell me the current URL`
- `Extract all links from the page`

## 🎨 Advanced Examples

### Auto-fill Forms
```
Go to the Naver login page and enter 'test@example.com' in the ID field and 'password123' in the password field
```

### Shopping Mall Product Search
```
Search for "wireless earphones" on Coupang and extract the product names and prices from the first page
```

### News Article Collection
```
Get 5 article titles and links related to "artificial intelligence" from Naver News
```

### Social Media Automation
```
Log in to Instagram and check the number of likes on the latest post
```

## 🔍 Troubleshooting

### Common Issues

#### 1. Browser Won't Start
```bash
# Check browser path
python -c "from pydoll.browser import Chrome; print('Browser check successful')"

# Check permissions (Linux/macOS)
ls -la /usr/bin/google-chrome
```

#### 2. MCP Connection Issues in Claude Desktop
```bash
# Check configuration file location
python -m pydoll_mcp.cli status --logs

# Regenerate configuration
python -m pydoll_mcp.cli auto-setup --force
```

#### 3. Korean Windows Encoding Issues
```bash
# Set encoding
set PYTHONIOENCODING=utf-8
python -m pydoll_mcp.server
```

### Debug Mode
```bash
# Enable debug logging
export PYDOLL_DEBUG=1
export PYDOLL_LOG_LEVEL=DEBUG

# Run server
python -m pydoll_mcp.server --debug
```

## 🌟 Next Steps

### Explore More Features
- [[🛠️ Tools Reference](https://github.com/JinsongRoh/pydoll-mcp/wiki/Tools-Reference)](Tools-Reference) - Detailed description of all tools
- [[🛡️ Security Bypass](https://github.com/JinsongRoh/pydoll-mcp/wiki/Security-Bypass)](Security-Bypass) - CAPTCHA and security bypass
- [[📊 Data Extraction](https://github.com/JinsongRoh/pydoll-mcp/wiki/Data-Extraction)](Data-Extraction) - Web data extraction methods
- [[🌐 Network Control](https://github.com/JinsongRoh/pydoll-mcp/wiki/Network-Control)](Network-Control) - Network monitoring

### Optimize Settings
- [[⚙️ Advanced Configuration](https://github.com/JinsongRoh/pydoll-mcp/wiki/Advanced-Configuration)](Advanced-Configuration) - Performance optimization
- [[🎨 Customization](https://github.com/JinsongRoh/pydoll-mcp/wiki/Customization)](Customization) - Custom settings

### Get Help
- [[🔍 Troubleshooting](https://github.com/JinsongRoh/pydoll-mcp/wiki/Troubleshooting)](Troubleshooting) - Detailed troubleshooting guide
- [[❓ FAQ](https://github.com/JinsongRoh/pydoll-mcp/wiki/FAQ)](FAQ) - Frequently asked questions
- [[📞 Support](https://github.com/JinsongRoh/pydoll-mcp/wiki/Support)](Support) - Community support

## 💡 Tips and Tricks

### Efficient Usage
1. **Use specific commands**: Instead of "click the button", use "click the login button"
2. **Step-by-step approach**: Break complex tasks into multiple steps
3. **Check for errors**: Verify results after each step
4. **Utilize screenshots**: Save screenshots at important steps

### Performance Optimization
- Use headless mode (no screen display)
- Disable image loading
- Enable ad blocking
- Set appropriate wait times

### Security Considerations
- Be careful when entering personal information
- Recommend using public accounts
- Comply with website terms of service
- Prevent excessive requests

---

<p align="center">
  <strong>Congratulations! 🎉</strong><br>
  PyDoll MCP Server has been successfully configured.<br>
  Now experience powerful browser automation with Claude!
</p>

<p align="center">
  <a href="Basic-Usage">Learn Basic Usage</a> |
  <a href="Tools-Reference">Tools Reference</a> |
  <a href="Troubleshooting">Troubleshooting</a>
</p>