# Workflows

This document describes the current workflows in the local n8n setup.

## 01 Job Discovery

Purpose:

- Fetch jobs from source APIs
- Normalize fields
- Deduplicate by UUID/URL
- Save new records to Notion

Input:

- Source API responses (including MyCareersFuture)

Output:

- Notion rows with discovery status

Main nodes:

- HTTP Request
- Code (normalize/flatten)
- Loop Over Items
- Notion duplicate check
- Notion save

## 02 Job Evaluation

Purpose:

- Evaluate each discovered job with AI
- Save score and recommendation

Input:

- Notion rows pending evaluation

Output:

- Updated Notion rows with:
  - score
  - recommendation
  - matched skills
  - missing skills
  - reason
  - red flags

Main nodes:

- Notion query
- Loop Over Items
- Claude/Gemini node
- Parse output
- Notion update

Loop-safe usage:

- Use $json for current job fields
- Do not use .first() for current loop job

## 03 Cover Letter Generator

Purpose:

- Generate tailored cover letters for selected jobs

Input:

- Jobs that pass evaluation threshold

Output:

- Cover letter text saved to Notion
- Route jobs by application method

Application method detection:

- Email available -> prepare for Gmail draft
- No email -> portal apply path

## 04 Gmail Draft Creator

Purpose:

- Create Gmail drafts only when application email exists

Input:

- Notion rows with cover letter and email

Output:

- Gmail draft
- Notion status update

## Status and Checkpoint Model

Notion is used as the operational checkpoint layer for all stages.
This allows controlled reruns and clear tracking across discovery, evaluation, writing, and drafting.
