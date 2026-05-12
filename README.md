# n8n-job-agent

Local self-hosted n8n job-hunting automation project.

This repository documents the current working local setup only.

## Project Overview

This project automates key parts of job hunting:

- Discovers jobs from MyCareersFuture and related HTTP/code-node sources
- Deduplicates jobs by UUID and URL
- Evaluates job fit using Claude/Gemini
- Generates cover letters for selected roles
- Saves workflow state and outputs to Notion
- Creates Gmail drafts only when an application email exists

## Current Runtime

- Local Docker n8n
- n8n default local SQLite storage
- Persistent Docker volume for /home/node/.n8n
- Notion integration
- Gmail integration
- Claude/Gemini AI workflow
- MyCareersFuture job discovery

PostgreSQL/Redis are not part of the current setup.

## Requirements

- Docker Desktop
- Git
- n8n running locally through Docker
- Notion account + integration token
- Gmail OAuth credentials
- Claude/Gemini API key
- MyCareersFuture API access through HTTP request/code node
- .env file created from .env.example

## What Has Been Completed

- Local Docker n8n setup
- SQLite/default local n8n storage
- Persistent n8n volume
- .env.example
- .gitignore
- Docker Compose config
- Workflow documentation
- Notion database documentation
- Security documentation
- Troubleshooting documentation
- Commit checklist
- Schedule Trigger testing guide
- Job discovery workflow
- Job evaluation workflow
- Cover letter generation workflow
- Gmail draft creation workflow
- Duplicate job checking by UUID/URL
- Application method detection: Email vs Portal
- Cover letter saved to Notion
- Gmail draft only created when application email exists

## Local Run

```powershell
git clone <your-repo-url>
cd job-agent-n8n
Copy-Item .env.example .env
notepad .env
docker compose up -d
start http://localhost:5678
```

## Workflow Import and Credential Setup

1. Import workflow JSON files in n8n.
2. Reconnect credentials in n8n UI.
3. Configure Notion nodes with your database and token.
4. Configure Gmail OAuth credential and test draft creation.
5. Configure Claude/Gemini credential and test evaluation output.
6. Run staged tests with 1 job, then 5, then 20.

## Loop-Safe Pattern

Inside Loop Over Items, use current item data from $json for job fields:

- {{ $json.title }}
- {{ $json.company }}
- {{ $json.url }}
- {{ $json.description }}

For single-item resume extraction, .first() is acceptable:

- {{ $('Extract from File').first().json.text }}

## Application Routing Logic

- If application email exists:
  - Generate cover letter -> Save to Notion -> Create Gmail draft
- If no application email:
  - Generate cover letter -> Save to Notion only -> Apply via portal manually

## Security Reminder

- Never commit .env
- Never commit API keys, OAuth secrets, access tokens, or real IDs
- Never expose N8N_ENCRYPTION_KEY
- Sanitize workflow exports before making repo public

See docs/security.md and docs/commit-checklist.md.
