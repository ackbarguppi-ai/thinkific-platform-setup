# Thinkific Tools Setup Guide

Platform-specific configuration for using Thinkific MCP, CLI, and Skill with different LLM providers.

## Quick Reference

| Platform | MCP Support | CLI Integration | Skill Format |
|----------|-------------|-----------------|--------------|
| **Claude** | ✅ Native (Claude Desktop) | ✅ CLI commands | ✅ Markdown |
| **ChatGPT** | ⚠️ Via GPTs Actions | ✅ Code Interpreter | ✅ Custom GPT |
| **Gemini** | ⚠️ Via Function Calling | ✅ API + CLI | ✅ Google AI Studio |
| **Grok** | ⚠️ Via xAI API | ✅ API + CLI | ⚠️ Limited |

---

## 1. Claude (Anthropic)

### MCP Server Setup

**Claude Desktop Config** (`~/Library/Application Support/Claude/claude_desktop_config.json`):

```json
{
  "mcpServers": {
    "thinkific": {
      "command": "npx",
      "args": ["-y", "@ackbarguppi-ai/thinkific-mcp@latest"],
      "env": {
        "THINKIFIC_API_TOKEN": "your-api-token",
        "THINKIFIC_SUBDOMAIN": "your-subdomain"
      }
    }
  }
}
```

**Local Development**:
```json
{
  "mcpServers": {
    "thinkific": {
      "command": "node",
      "args": ["/Users/gregsmith/Documents/thinkific-mcp/dist/index.js"],
      "env": {
        "THINKIFIC_API_TOKEN": "your-api-token",
        "THINKIFIC_SUBDOMAIN": "your-subdomain"
      }
    }
  }
}
```

### CLI Usage

```bash
# Install globally
npm install -g @ackbarguppi-ai/thinkific-cli

# Configure
thinkific config set-token your-token
thinkific config set-subdomain your-site

# Use in Claude conversations
"List all courses using the Thinkific CLI"
"Create a new course with name 'Intro to Python'"
```

### Skill Integration

The Skill file (`SKILL.md`) can be:
1. Pasted directly into Claude Projects
2. Referenced via the skill file path
3. Used with Claude Code for enhanced context

---

## 2. ChatGPT (OpenAI)

### Custom GPT with Actions

**Setup Steps**:
1. Go to [chat.openai.com/gpts](https://chat.openai.com/gpts)
2. Create a new GPT
3. Add Actions for Thinkific API

**OpenAPI Schema** (for GPT Actions):

```yaml
openapi: 3.1.0
info:
  title: Thinkific API
  version: 1.0.0
servers:
  - url: https://api.thinkific.com/api/public/v1
paths:
  /courses:
    get:
      operationId: listCourses
      summary: List all courses
      parameters:
        - name: X-Auth-API-Token
          in: header
          required: true
          schema:
            type: string
        - name: X-Auth-Subdomain
          in: header
          required: true
          schema:
            type: string
      responses:
        '200':
          description: List of courses
```

**Authentication**: API Key (stored in GPT settings)

### CLI via Code Interpreter

ChatGPT Plus with Code Interpreter can run the CLI:

```python
import subprocess

# Set environment
import os
os.environ['THINKIFIC_API_TOKEN'] = 'your-token'
os.environ['THINKIFIC_SUBDOMAIN'] = 'your-subdomain'

# Run CLI commands
result = subprocess.run(['thinkific', 'courses', 'list'], capture_output=True, text=True)
print(result.stdout)
```

### Skill as Custom GPT Instructions

Copy the Skill content into the GPT's "Instructions" section.

---

## 3. Gemini (Google)

### Function Calling Setup

**Google AI Studio**:
1. Create new prompt
2. Enable "Function calling"
3. Add Thinkific function declarations

**Function Declaration Example**:

```json
{
  "name": "list_courses",
  "description": "List all courses in the Thinkific site",
  "parameters": {
    "type": "object",
    "properties": {
      "page": {
        "type": "integer",
        "description": "Page number for pagination"
      }
    }
  }
}
```

**Implementation** (Node.js example):

```javascript
const { GoogleGenerativeAI } = require('@google/generative-ai');

const genAI = new GoogleGenerativeAI(process.env.GEMINI_API_KEY);

const functions = {
  list_courses: async () => {
    // Call Thinkific API
    const response = await fetch('https://api.thinkific.com/api/public/v1/courses', {
      headers: {
        'X-Auth-API-Token': process.env.THINKIFIC_API_TOKEN,
        'X-Auth-Subdomain': process.env.THINKIFIC_SUBDOMAIN,
      }
    });
    return response.json();
  }
};

const model = genAI.getGenerativeModel({
  model: 'gemini-pro',
  tools: { functionDeclarations: [/* declarations */] }
});
```

### CLI Integration

Gemini can generate commands for the CLI:

```
"Generate a thinkific CLI command to list all users enrolled in course ID 123"
```

### Vertex AI (Enterprise)

For Google Cloud Vertex AI, deploy the MCP server as a Cloud Function and connect via Function Calling.

---

## 4. Grok (xAI)

### xAI API Integration

Grok supports tool use via the xAI API:

```python
import openai

client = openai.OpenAI(
    api_key="your-xai-api-key",
    base_url="https://api.x.ai/v1"
)

completion = client.chat.completions.create(
    model="grok-2-latest",
    messages=[{"role": "user", "content": "List my Thinkific courses"}],
    tools=[{
        "type": "function",
        "function": {
            "name": "list_courses",
            "description": "List all Thinkific courses"
        }
    }]
)
```

### CLI Usage

Grok can help construct CLI commands but cannot directly execute them. Use the CLI externally:

```bash
# Ask Grok for help
grok "What's the thinkific CLI command to create a coupon?"

# Then run the suggested command
thinkific coupons create --name "SUMMER2024" --percent 20
```

### Limitations

- No native MCP support yet
- No persistent skill memory
- Best used for CLI command generation and API guidance

---

## Platform Comparison

| Feature | Claude | ChatGPT | Gemini | Grok |
|---------|--------|---------|--------|------|
| MCP Native | ✅ | ❌ | ⚠️ | ❌ |
| Function Calling | ✅ | ✅ | ✅ | ✅ |
| CLI Execution | ✅ Code | ✅ Interpreter | ⚠️ API | ❌ |
| Skill Persistence | ✅ Projects | ✅ Custom GPT | ✅ AI Studio | ❌ |
| Best For | Full integration | User-friendly GPTs | Google ecosystem | Quick queries |

---

## Security Notes

1. **Never commit API tokens** to repositories
2. Use environment variables or secure secret management
3. Rotate tokens regularly
4. Use read-only tokens where possible
5. Monitor API usage for anomalies

---

## Next Steps

1. **Claude**: Use MCP for full integration
2. **ChatGPT**: Build Custom GPT with Actions
3. **Gemini**: Implement Function Calling
4. **Grok**: Use for CLI assistance and exploration
