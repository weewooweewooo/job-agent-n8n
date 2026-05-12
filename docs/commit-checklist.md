# Commit Checklist

Use this checklist before committing.

## Secret Scan Checklist

- .env is not tracked
- No API keys in tracked files
- No OAuth client secrets in tracked files
- No access_token/refresh_token in tracked files
- No real Notion database IDs in tracked files
- No real webhook URLs in tracked files

## Files Safe to Commit

- .env.example
- README.md
- docs/*.md
- docker-compose.yml
- sanitized workflow templates

## Files That Must Not Be Committed

- .env
- raw credential exports
- token dumps/logs with secrets

## Workflow Sanitization Checklist

- Replace real IDs with placeholders
- Remove live tokens/secrets
- Remove or redact sensitive personal/contact details if repo is public
- Re-import sanitized workflow locally to verify

## Screenshot Redaction Checklist

- Blur keys/tokens
- Blur emails/phone numbers
- Blur IDs and private URLs
- Blur sensitive personal/job data

## Commands to Run Before Commit

```powershell
git status
git diff
git diff --cached
git ls-files .env
git grep -n "sk-ant\|AIza\|OPENAI_API_KEY\|N8N_ENCRYPTION_KEY\|NOTION\|client_secret\|refresh_token\|access_token" .
docker compose config
docker compose ps
```

## Decision Rule

Commit only if:

- Secret scan is clean for tracked files
- .env is untracked
- Compose config is valid
- Local n8n container is running
