# Thinkific CLI Quick Start

## Installation

```bash
npm install -g @ackbarguppi-ai/thinkific-cli
```

## Configuration

```bash
# Set your credentials
thinkific config set-token your-api-token
thinkific config set-subdomain your-subdomain

# Verify setup
thinkific config get
```

## Common Commands

```bash
# List resources
thinkific courses list
thinkific users list
thinkific groups list

# Get details
thinkific courses get 12345
thinkific users get 67890

# Create resources
thinkific courses create --name "New Course" --description "A great course"
thinkific users create --email "student@example.com" --first-name "Jane"

# Export to JSON
thinkific courses list --json > courses.json
```

## Environment Variables

```bash
export THINKIFIC_API_TOKEN="your-token"
export THINKIFIC_SUBDOMAIN="your-site"
```
