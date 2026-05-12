# Security Guide

This repository is intended to be portfolio-ready and safe for public sharing.

## Never Commit

- .env
- API keys
- N8N_ENCRYPTION_KEY
- Notion token
- Google OAuth client secret
- Gmail access/refresh tokens
- Claude/Gemini/OpenAI keys
- Real webhook URLs
- Real Notion database IDs

## Required Placeholder Style

Use placeholders in tracked files:

- YOUR_NOTION_DATABASE_ID
- YOUR_GOOGLE_CLIENT_ID
- YOUR_GOOGLE_CLIENT_SECRET
- YOUR_ANTHROPIC_API_KEY
- YOUR_GEMINI_API_KEY
- YOUR_N8N_ENCRYPTION_KEY

## Local Secret Handling

- .env should exist locally and stay ignored
- Credentials should be configured in n8n UI
- Do not paste live secrets into docs or workflow exports

## Personal Info Policy

Profile-style example content in workflow prompts is acceptable for this repo.
Before making repo public, still review and redact if needed:

- resume text
- personal email
- phone number
- real job history
- real cover letters

## If Secret Exposure Happens

1. Rotate affected keys immediately
2. Revoke tokens
3. Replace tracked values with placeholders
4. If exposed in git history, clean history and rotate again
