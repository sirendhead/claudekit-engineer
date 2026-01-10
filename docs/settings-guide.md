# ClaudeKit Engineer - Settings & Configuration Guide

## Table of Contents

- [Overview](#overview)
- [Environment Variables](#environment-variables)
- [Claude Code Settings](#claude-code-settings)
- [MCP Server Configuration](#mcp-server-configuration)
- [Gemini API Configuration](#gemini-api-configuration)
- [Notification Hooks](#notification-hooks)
- [Priority & Loading Order](#priority--loading-order)
- [Quick Setup](#quick-setup)
- [Troubleshooting](#troubleshooting)

---

## Overview

ClaudeKit Engineer uses a flexible configuration system that supports multiple environment files and configuration formats. This guide covers all configuration options and best practices for setting up your development environment.

### Configuration Files

```
project-root/
├── .env                          # Project root environment variables (highest priority)
├── .claude/
│   ├── .env.example             # Claude-level environment template
│   ├── .env                     # Claude-level environment (git-ignored)
│   ├── settings.json            # Claude Code settings
│   ├── .mcp.json.example        # MCP server configuration template
│   ├── .mcp.json                # MCP server configuration (git-ignored)
│   ├── hooks/
│   │   ├── .env.example         # Hook-level environment template
│   │   └── .env                 # Hook-level environment (git-ignored)
│   └── skills/
│       └── .env.example         # Skills-level environment template
```

---

## Environment Variables

### Setup Options

You can configure environment variables in multiple locations with different priorities:

1. **Project Root `.env`** (Recommended - Highest Priority)
   ```bash
   # /project-root/.env
   DISCORD_WEBHOOK_URL=https://discord.com/api/webhooks/YOUR_ID/YOUR_TOKEN
   TELEGRAM_BOT_TOKEN=123456789:ABCdefGHIjklMNOpqrsTUVwxyz
   TELEGRAM_CHAT_ID=987654321
   GEMINI_API_KEY=your-gemini-api-key-here
   ```

2. **Claude Level `.claude/.env`** (Project-specific overrides)
   ```bash
   # .claude/.env
   GEMINI_API_KEY=your-gemini-api-key-here
   DISCORD_WEBHOOK_URL=https://discord.com/api/webhooks/YOUR_ID/YOUR_TOKEN
   ```

3. **Hooks Level `.claude/hooks/.env`** (Hook-specific configuration)
   ```bash
   # .claude/hooks/.env
   DISCORD_WEBHOOK_URL=https://discord.com/api/webhooks/YOUR_ID/YOUR_TOKEN
   TELEGRAM_BOT_TOKEN=123456789:ABCdefGHIjklMNOpqrsTUVwxyz
   ```

4. **Skills Level `.claude/skills/.env`** (Shared skills configuration)
   ```bash
   # .claude/skills/.env
   GEMINI_API_KEY=your-gemini-api-key-here
   ```

5. **Individual Skill `.claude/skills/<skill-name>/.env`** (Skill-specific)
   ```bash
   # .claude/skills/gemini-audio/.env
   GEMINI_API_KEY=your-gemini-api-key-here
   ```

### Quick Setup

```bash
# Copy example files and edit with your values
cp .env.example .env
cp .claude/.env.example .claude/.env
cp .claude/.mcp.json.example .claude/.mcp.json

# Edit the files with your API keys and configuration
nano .env  # or use your preferred editor
```

### Security Best Practices

⚠️ **Important Security Notes:**

- **NEVER commit `.env` files** to version control
- All `.env` files are already listed in `.gitignore`
- Only commit `.env.example` files as templates
- Use different API keys for development and production
- Rotate keys regularly for production environments
- Use environment-specific keys when possible

---

## Claude Code Settings

The `.claude/settings.json` file controls Claude Code behavior and integrations.

### Location
```
.claude/settings.json
```

### Default Configuration

```json
{
  "includeCoAuthoredBy": false,
  "statusLine": {
    "type": "command",
    "command": "node .claude/statusline.js",
    "padding": 0
  },
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "node \"$CLAUDE_PROJECT_DIR\"/.claude/hooks/scout-block.js"
          }
        ]
      }
    ],
    "PostToolUse": [
      {
        "matcher": "Write|Edit",
        "hooks": [
          {
            "type": "command",
            "command": "node \"$CLAUDE_PROJECT_DIR\"/.claude/hooks/modularization-hook.js"
          }
        ]
      }
    ]
  }
}
```

### Configuration Options

#### `includeCoAuthoredBy`
- **Type:** `boolean`
- **Default:** `false`
- **Description:** Include "Co-authored-by" attribution in git commits

#### `statusLine`
- **Type:** `object`
- **Description:** Configure the status line display
- **Options:**
  - `type`: Command execution type (`"command"`)
  - `command`: Command to execute for status line rendering
  - `padding`: Padding around status line (number)

#### `hooks`
- **Type:** `object`
- **Description:** Define pre/post tool use hooks
- **Hook Types:**
  - `PreToolUse`: Execute before tool usage
  - `PostToolUse`: Execute after tool usage
- **Matcher:** Regex pattern for tool names
- **Command:** Script to execute

### Customization Examples

#### Disable Status Line
```json
{
  "statusLine": null
}
```

#### Custom Hook
```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Write",
        "hooks": [
          {
            "type": "command",
            "command": "node .claude/hooks/my-custom-hook.js"
          }
        ]
      }
    ]
  }
}
```

---

## MCP Server Configuration

Model Context Protocol (MCP) servers extend Claude Code with additional capabilities.

### Location
```
.claude/.mcp.json
```

### Setup

```bash
# Copy example configuration
cp .claude/.mcp.json.example .claude/.mcp.json

# Edit with your configuration
nano .claude/.mcp.json
```

### Example Configuration

```json
{
  "mcpServers": {
    "context7": {
      "command": "npx",
      "args": ["-y", "@upstash/context7-mcp", "--api-key", "YOUR_API_KEY"]
    },
    "human-mcp": {
      "command": "npx",
      "args": ["@goonnguyen/human-mcp"],
      "env": {
        "GOOGLE_GEMINI_API_KEY": "your_gemini_api_key_here"
      }
    },
    "chrome-devtools": {
      "command": "npx",
      "args": ["-y", "chrome-devtools-mcp@latest"]
    },
    "sequential-thinking": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-sequential-thinking"]
    }
  }
}
```

### Available MCP Servers

#### Context7
- **Purpose:** Enhanced documentation search and retrieval
- **Requirements:** API key from Upstash
- **Setup:** Get API key at [Upstash Console](https://console.upstash.com/)

```json
{
  "context7": {
    "command": "npx",
    "args": ["-y", "@upstash/context7-mcp", "--api-key", "YOUR_API_KEY"]
  }
}
```

#### Human MCP
- **Purpose:** Human-in-the-loop interactions with AI assistance
- **Requirements:** Google Gemini API key
- **Setup:** Set `GOOGLE_GEMINI_API_KEY` in environment or server config

```json
{
  "human-mcp": {
    "command": "npx",
    "args": ["@goonnguyen/human-mcp"],
    "env": {
      "GOOGLE_GEMINI_API_KEY": "your_gemini_api_key_here"
    }
  }
}
```

#### Chrome DevTools
- **Purpose:** Browser automation and debugging
- **Requirements:** None
- **Setup:** No additional configuration needed

```json
{
  "chrome-devtools": {
    "command": "npx",
    "args": ["-y", "chrome-devtools-mcp@latest"]
  }
}
```

#### Sequential Thinking
- **Purpose:** Enhanced reasoning and step-by-step problem solving
- **Requirements:** None
- **Setup:** No additional configuration needed

```json
{
  "sequential-thinking": {
    "command": "npx",
    "args": ["-y", "@modelcontextprotocol/server-sequential-thinking"]
  }
}
```

### Adding Custom MCP Servers

```json
{
  "mcpServers": {
    "your-custom-server": {
      "command": "npx",
      "args": ["-y", "your-package-name"],
      "env": {
        "CUSTOM_API_KEY": "your-api-key"
      }
    }
  }
}
```

---

## Gemini API Configuration

ClaudeKit includes several Gemini-powered skills for multimedia processing.

### Gemini Skills

- **gemini-audio** - Audio analysis and speech generation
- **gemini-video-understanding** - Video analysis
- **gemini-document-processing** - PDF processing
- **gemini-image-gen** - AI image generation
- **gemini-vision** - Image analysis

### Getting API Key

1. Visit [Google AI Studio](https://aistudio.google.com/apikey)
2. Sign in with your Google account
3. Click "Get API key" or "Create API key"
4. Copy the generated key

### Configuration Methods

#### 1. Environment Variable (Recommended for Development)
```bash
export GEMINI_API_KEY='your-api-key-here'
```

#### 2. Project Root `.env` (Recommended for Projects)
```bash
# .env
GEMINI_API_KEY=your-api-key-here
```

#### 3. Claude-level `.env`
```bash
# .claude/.env
GEMINI_API_KEY=your-api-key-here
```

#### 4. Skills-level `.env`
```bash
# .claude/skills/.env
GEMINI_API_KEY=your-api-key-here
```

#### 5. Individual Skill `.env`
```bash
# .claude/skills/gemini-audio/.env
GEMINI_API_KEY=your-api-key-here
```

### Vertex AI Support

To use Vertex AI instead of Google AI Studio:

```bash
# Enable Vertex AI
GEMINI_USE_VERTEX=true
VERTEX_PROJECT_ID=your-gcp-project-id
VERTEX_LOCATION=us-central1  # Optional, defaults to us-central1
```

Or in `.env` file:
```
GEMINI_USE_VERTEX=true
VERTEX_PROJECT_ID=your-gcp-project-id
VERTEX_LOCATION=us-central1
```

### Usage Examples

```bash
# Audio analysis
claude "Analyze this audio file: audio.mp3"

# Video understanding
claude "Describe what happens in this video: video.mp4"

# Document processing
claude "Extract tables from this PDF: document.pdf"

# Image generation
claude "Generate an image of a mountain landscape"

# Image analysis
claude "What objects are in this image: photo.jpg"
```

---

## Notification Hooks

ClaudeKit supports Discord and Telegram notifications for development events.

### Discord Notifications

#### Setup Steps

1. **Create Discord Webhook**
   - Open Discord server
   - Navigate to: Server Settings → Integrations → Webhooks
   - Click "New Webhook"
   - Configure name and channel
   - Copy webhook URL

2. **Configure Environment Variable**
   ```bash
   # .env
   DISCORD_WEBHOOK_URL=https://discord.com/api/webhooks/WEBHOOK_ID/WEBHOOK_TOKEN
   ```

3. **Test Notification**
   ```bash
   # Run a hook to test
   ./.claude/hooks/send-discord.sh "Test message"
   ```

#### Features
- Rich embedded messages
- Session timestamp tracking
- Project name and location display
- Custom message content
- Automatic .env file loading

#### Documentation
See `.claude/hooks/discord-hook-setup.md` for detailed setup instructions.

### Telegram Notifications

#### Setup Steps

1. **Create Telegram Bot**
   - Open Telegram and search for `@BotFather`
   - Send `/newbot` command
   - Follow prompts to create your bot
   - Copy the bot token (format: `123456789:ABCdefGHI...`)

2. **Get Chat ID**
   
   **For Direct Messages:**
   - Start conversation with your bot
   - Visit: `https://api.telegram.org/bot<BOT_TOKEN>/getUpdates`
   - Find `"chat": {"id": 987654321}` in response
   
   **For Groups:**
   - Add bot to group
   - Send a message in the group
   - Visit same URL
   - Find chat ID (negative number for groups: `-100123456789`)

3. **Configure Environment Variables**
   ```bash
   # .env
   TELEGRAM_BOT_TOKEN=123456789:ABCdefGHIjklMNOpqrsTUVwxyz
   TELEGRAM_CHAT_ID=987654321
   ```

4. **Test Notification**
   ```bash
   # Run a hook to test
   ./.claude/hooks/telegram_notify.sh "Test message"
   ```

#### Features
- Automatic notifications on session completion
- Subagent completion tracking
- Tool usage statistics
- File modification tracking
- Rich Markdown formatting
- Real-time session monitoring

#### Documentation
See `.claude/hooks/telegram-hook-setup.md` for detailed setup instructions.

---

## Priority & Loading Order

Understanding the configuration priority is crucial for debugging issues.

### Environment Variable Priority

**From Highest to Lowest:**

1. **System/Shell Environment Variables** (`process.env`)
   ```bash
   export GEMINI_API_KEY='key-from-shell'
   ```

2. **Project Root `.env`**
   ```bash
   # /project-root/.env
   GEMINI_API_KEY=key-from-root
   ```

3. **Claude Level `.claude/.env`**
   ```bash
   # .claude/.env
   GEMINI_API_KEY=key-from-claude
   ```

4. **Hooks Level `.claude/hooks/.env`**
   ```bash
   # .claude/hooks/.env
   GEMINI_API_KEY=key-from-hooks
   ```

5. **Skills Level `.claude/skills/.env`**
   ```bash
   # .claude/skills/.env
   GEMINI_API_KEY=key-from-skills
   ```

6. **Individual Skill `.claude/skills/<skill>/.env`** (Lowest Priority)
   ```bash
   # .claude/skills/gemini-audio/.env
   GEMINI_API_KEY=key-from-skill
   ```

### Configuration File Priority

1. **Runtime flags** (highest)
2. **`.claude/settings.json`** - Claude Code settings
3. **`.claude/.mcp.json`** - MCP server configuration
4. **Environment variables** (as listed above)

---

## Quick Setup

### Complete Setup Script

```bash
#!/bin/bash

# 1. Copy example files
echo "Setting up configuration files..."
cp .env.example .env
cp .claude/.env.example .claude/.env
cp .claude/.mcp.json.example .claude/.mcp.json

# 2. Set Gemini API Key (replace with your actual key)
echo "Enter your Gemini API key:"
read GEMINI_KEY
echo "GEMINI_API_KEY=$GEMINI_KEY" >> .env

# 3. Optional: Discord Webhook
echo "Enter Discord Webhook URL (or press Enter to skip):"
read DISCORD_URL
if [ ! -z "$DISCORD_URL" ]; then
  echo "DISCORD_WEBHOOK_URL=$DISCORD_URL" >> .env
fi

# 4. Optional: Telegram Bot
echo "Enter Telegram Bot Token (or press Enter to skip):"
read TG_TOKEN
if [ ! -z "$TG_TOKEN" ]; then
  echo "TELEGRAM_BOT_TOKEN=$TG_TOKEN" >> .env
  echo "Enter Telegram Chat ID:"
  read TG_CHAT
  echo "TELEGRAM_CHAT_ID=$TG_CHAT" >> .env
fi

echo "Setup complete! Review .env file and adjust as needed."
```

### Manual Quick Setup

```bash
# 1. Copy templates
cp .env.example .env
cp .claude/.mcp.json.example .claude/.mcp.json

# 2. Edit configuration files
nano .env  # Add your API keys

# 3. Start using Claude Code
claude
```

---

## Troubleshooting

### Common Issues

#### 1. Gemini API Key Not Working

**Symptoms:** Skills fail with authentication errors

**Solutions:**
```bash
# Check if key is loaded
echo $GEMINI_API_KEY

# Verify .env file location and content
cat .env | grep GEMINI

# Try setting it directly
export GEMINI_API_KEY='your-key-here'

# Restart Claude Code session
```

#### 2. Discord/Telegram Hooks Not Sending

**Symptoms:** Notifications not appearing

**Solutions:**
```bash
# Verify webhook URL format
cat .env | grep DISCORD_WEBHOOK_URL

# Test webhook manually
curl -X POST "$DISCORD_WEBHOOK_URL" \
  -H "Content-Type: application/json" \
  -d '{"content":"Test message"}'

# Check .env file is not in .gitignore
ls -la .env

# Verify environment variable is loaded
echo $DISCORD_WEBHOOK_URL
```

#### 3. MCP Servers Not Loading

**Symptoms:** MCP functionality unavailable

**Solutions:**
```bash
# Verify .mcp.json exists
ls -la .claude/.mcp.json

# Check JSON syntax
cat .claude/.mcp.json | jq .

# Verify npx is available
which npx

# Check MCP server installation
npx -y @upstash/context7-mcp --version
```

#### 4. Wrong Configuration Being Used

**Symptoms:** Changes not taking effect

**Solutions:**
```bash
# Check all .env files in priority order
cat .env
cat .claude/.env
cat .claude/hooks/.env

# Remove lower priority configs
rm .claude/hooks/.env  # If not needed

# Restart Claude Code completely
# Exit and start fresh session
```

#### 5. Sensitive Data Committed to Git

**Symptoms:** API keys in git history

**Solutions:**
```bash
# Check what's staged
git status

# Remove from staging
git reset .env

# Verify .gitignore
cat .gitignore | grep .env

# If already committed:
# Use git filter-branch or BFG Repo-Cleaner
# Rotate all exposed API keys immediately
```

### Debug Commands

```bash
# List all environment variables
env | grep -E 'GEMINI|DISCORD|TELEGRAM'

# Verify Claude settings
cat .claude/settings.json | jq .

# Check MCP configuration
cat .claude/.mcp.json | jq .

# Test notification hooks
bash .claude/hooks/send-discord.sh "Test"
bash .claude/hooks/telegram_notify.sh "Test"
```

### Getting Help

If you encounter issues not covered here:

1. Check [ClaudeKit Docs](https://docs.claudekit.cc)
2. Review [Claude Code Documentation](https://docs.claude.com/en/docs/claude-code/overview)
3. Open an issue on [GitHub](https://github.com/sirendhead/claudekit-engineer/issues)
4. Join the [Discord Community](https://discord.gg/claude-code)

---

## Additional Resources

### Documentation
- [Project Overview & PDR](./project-overview-pdr.md)
- [Code Standards](./code-standards.md)
- [System Architecture](./system-architecture.md)
- [Project Roadmap](./project-roadmap.md)

### External Links
- [Claude Code Docs](https://docs.claude.com/en/docs/claude-code/overview)
- [Open Code CLI](https://opencode.ai/)
- [ClaudeKit Website](https://claudekit.cc)
- [ClaudeKit Docs](https://docs.claudekit.cc)

### Configuration Examples
- `.env.example` - Root environment template
- `.claude/.env.example` - Claude environment template
- `.claude/.mcp.json.example` - MCP configuration template
- `.claude/hooks/.env.example` - Hooks environment template

---

**Last Updated:** January 2026  
**Version:** 1.0.0
