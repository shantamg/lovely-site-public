# Lovely Website - Staging/Development Version

This directory now contains the **FULL website** and is used for staging/development.

## Current Setup

```
┌─────────────────────────────────────┐
│  PRODUCTION (lovely-ai.com)         │
│  Project: website                   │
│  Content: Full website              │
└─────────────────────────────────────┘
```

## Deployment URLs

- **Production**: https://lovely-ai.com

## Workflow

### Deploy Website to Production

```bash
cd website
vercel --prod
```

This deploys the website to production at lovely-ai.com.

## File Backups

- `index.html.placeholder-backup` - The simple logo-only version
- `index.html` - Currently the full website
- `index.html.full-version.bak` - Backup of full website
