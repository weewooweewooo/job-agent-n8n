# Setup Guide

This guide covers the current working local setup only.

## Requirements

- Docker Desktop
- Git
- n8n running locally through Docker
- Notion account + integration token
- Gmail OAuth credentials
- Claude/Gemini API key
- MyCareersFuture API access through HTTP request/code node
- .env file created from .env.example

## 1. Clone the Repository

```powershell
git clone <your-repo-url>
cd job-agent-n8n
```

## 2. Create .env from .env.example

```powershell
Copy-Item .env.example .env
```

## 3. Generate N8N_ENCRYPTION_KEY

```powershell
docker run --rm node:20-alpine node -e "console.log(require('crypto').randomBytes(32).toString('base64'))"
```

Set it in .env:

```bash
N8N_ENCRYPTION_KEY=YOUR_N8N_ENCRYPTION_KEY
GENERIC_TIMEZONE=Asia/Singapore
TZ=Asia/Singapore
N8N_HOST=localhost
N8N_PROTOCOL=http
WEBHOOK_URL=http://localhost:5678/
```

## 4. Start Local n8n

```powershell
docker compose up -d
```

Open n8n:

http://localhost:5678

## 5. Create Owner Account

Complete first-run owner setup in the n8n UI.

## 6. Configure Credentials in n8n

Create credentials for:

- Notion integration token
- Gmail OAuth
- Claude/Gemini API

## 7. Import Workflows

1. Workflows -> Import from file
2. Import workflow JSON templates
3. Rebind each required credential
4. Save and test each workflow

## 8. Test in Stages

- Start with 1 job
- Then 5 jobs
- Then 20 jobs

This keeps debugging and API cost under control.

## 9. Verify Running Services

```powershell
docker compose ps
docker compose logs -f n8n
```
