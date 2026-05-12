# Troubleshooting

## Quick Checks

```powershell
docker compose ps
docker compose logs -f n8n
```

## n8n Not Loading

1. Confirm Docker Desktop is running.
2. Check container state:

```powershell
docker compose ps
```

3. Inspect logs:

```powershell
docker compose logs -f n8n
```

4. Restart stack:

```powershell
docker compose down
docker compose up -d
```

## Credential Issues After Key Change

If N8N_ENCRYPTION_KEY changes, existing encrypted credentials can stop working.

Fix:

- Restore original key in .env, or
- Recreate credentials in n8n UI

## Notion Not Visible

- Ensure the integration is invited to the target database
- Ensure integration capabilities are sufficient
- Re-save credential in n8n

## Gmail OAuth 403

- Verify Gmail API is enabled
- Verify OAuth redirect URI matches n8n callback
- Reconnect Gmail credential

## Duplicate Jobs Still Appearing

- Confirm duplicate checks include UUID and URL
- Confirm Notion query/update paths are using correct properties

## Loop Over Items Using Wrong Job

Cause:

- .first() used for current loop item

Fix:

- Use current item from $json for job fields
- Restore loop item data after lookup nodes when needed

## Schedule Trigger Testing

Schedule Trigger only runs automatically when the workflow is active.
Manual Execute Workflow is not the same as scheduled execution.

Requirements for schedule tests:

- Docker and n8n must be running
- Local laptop must stay on
- Timezone should be Asia/Singapore

Set timezone in .env:

- GENERIC_TIMEZONE=Asia/Singapore
- TZ=Asia/Singapore

Test flow:

1. Create workflow: Schedule Trigger every 1 minute -> Set/Code node -> log or Notion test row
2. Save workflow
3. Activate workflow
4. Wait 2-3 minutes
5. Check Executions tab

Check logs while testing:

```powershell
docker compose logs -f n8n
```
