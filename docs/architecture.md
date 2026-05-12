# Architecture

This document describes the current working local setup only.

## Runtime

- Single local n8n container via Docker Compose
- n8n default SQLite database in /home/node/.n8n/database.sqlite
- Persistent Docker volume mounted to /home/node/.n8n

## Core Integrations

- Notion: job tracking and checkpoint state
- Gmail: draft generation
- Claude/Gemini: evaluation and cover letter generation
- MyCareersFuture: job discovery source via HTTP/code nodes

## Workflow Design

The pipeline is intentionally split into stages with Notion checkpoints:

1. Job Discovery
2. Job Evaluation
3. Cover Letter Generator
4. Gmail Draft Creator

This structure improves reliability, traceability, and rerun control.

## Loop-Safe Data Handling

Inside Loop Over Items, use current item data from $json for job fields:

- {{ $json.title }}
- {{ $json.company }}
- {{ $json.url }}
- {{ $json.description }}

For single-item resume extraction, .first() is valid:

- {{ $('Extract from File').first().json.text }}

## Application Logic

- If application email exists:
  - Generate cover letter
  - Save to Notion
  - Create Gmail draft
- If no application email:
  - Generate cover letter
  - Save to Notion
  - Apply manually through portal

## Current Scope

This repository is local-only and documents the current working environment.
PostgreSQL/Redis are not part of the current setup.
