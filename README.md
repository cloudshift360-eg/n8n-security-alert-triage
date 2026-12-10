# Security alert triage for n8n

An n8n workflow that takes security alerts from any tool, drops the ones it has already seen, normalises the fields, sends high-severity alerts to a Microsoft Teams channel, and logs every alert to a Google Sheet.

## What it does

1. **Webhook** receives a JSON alert on `POST /webhook/security-alert`.
2. **De-duplicate** drops an alert whose key was already seen in an earlier execution. The key is `alert_id`, falling back to `id`, then to `title|host|detected_at`.
3. **Normalise and enrich** maps whatever severity you send onto one scale (`critical`, `high`, `medium`, `low`, `info`, `unknown`). Labels such as `severe` and `warning` are mapped, and a numeric CVSS score is bucketed (`9+` critical, `7+` high, `4+` medium, below that low). It fills in defaults for missing fields and stamps `logged_at`.
4. **Route** sends `critical` and `high` to Teams; everything else goes straight to the log.
5. **Notify** posts an Adaptive Card to a Microsoft Teams incoming webhook.
6. **Log** appends one row per alert to a Google Sheet.
7. **Respond** answers the caller with the alert id, severity and whether Teams was notified.

## Requirements

- n8n 1.x, self-hosted or cloud
- A Microsoft Teams channel incoming webhook URL
- A Google Sheet, and a Google Sheets credential added in n8n

## Import

1. Download `security-alert-triage.json`.
2. In n8n, open **Workflows**, then **Import from File**, and pick the file.
3. Fill in the fields in the table below.
4. Activate the workflow. The webhook URL becomes `https://<your-n8n>/webhook/security-alert`.

## What you must fill in

| Node | Field | What to put there |
| --- | --- | --- |
| Notify Teams | URL | Your Teams incoming webhook URL, replacing `REPLACE_WITH_TEAMS_WEBHOOK_URL` |
| Log Alert to Sheet | Document ID | The Google Sheet id, replacing `REPLACE_WITH_SHEET_ID` |
| Log Alert to Sheet | Sheet Name | The tab name, `Alerts` by default |
| Log Alert to Sheet | Credential | Select your own Google Sheets credential |

Nothing runs end to end until those are set. There is no bundled credential and no sample data in the repo.

## Sheet columns

Row 1 of the `Alerts` tab:

```
alert_id  title  severity  source  host  detected_at  description  raw_severity  logged_at  notify_teams
```

## Example payload

```json
{
  "alert_id": "ALRT-1042",
  "title": "Impossible travel sign-in",
  "severity": "high",
  "source": "Microsoft Entra ID",
  "host": "user@example.com",
  "detected_at": "2026-12-10T14:02:00Z",
  "description": "Sign-in from two countries within 10 minutes."
}
```

A numeric score works too: `"severity": 8.1` is logged as `high` and goes to Teams.

## What this workflow does not do

- It does not open tickets in Jira, ServiceNow or Linear.
- It does not close, suppress or auto-resolve alerts.
- It does not de-duplicate on alert content, only on the key described above. The key history is kept by n8n, so a fresh n8n instance starts with an empty history.
- It does not retry a failed Teams post. If the Teams node errors, the workflow stops there and that alert is not written to the sheet.
- It holds no customer data, credentials or vendor configuration.

## Where this comes from

This workflow is free to use. I build n8n workflows like this on Fiverr: [n8n automation workflows for IT and security teams](https://www.fiverr.com/cloudshift360/build-n8n-automation-workflows-for-your-it-and-security-team).
